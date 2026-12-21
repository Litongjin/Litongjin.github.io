---
title: "每日基础技术总结 · 2026-12-22 · Python asyncio 单线程并发模型：事件循环 (Event Loop) 的任务挂起与恢复"
date: 2026-12-22 07:01:19
categories: [技术分享]
tags: ["技术分享", "操作系统基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-22 · Python asyncio 单线程并发模型：事件循环 (Event Loop) 的任务挂起与恢复

## 📚 今日主题

> **Python asyncio 单线程并发模型：事件循环 (Event Loop) 的任务挂起与恢复**（操作系统基础）

### 1. 核心概念速览
**定义**：Python asyncio 的 Event Loop 是一个运行在单个 OS 线程上的**协作式调度器**，其状态由三部分组成：就绪回调队列 `_ready`（deque[Handle]）、定时器最小堆 `_scheduled`（heapq）、IO 就绪通知源 `_selector`（epoll/kqueue/IOCP 的封装）。并发单元是 `Task`——它把 `coroutine` 对象包装成一个可被 loop 排程、可被取消、可携带结果与异常的句柄。

**本质**：事件循环把「阻塞等待」从 OS 线程栈上剥离，下沉为用户态堆上的状态机。线程挂起意味着内核态上下文切换（寄存器 + 栈帧保存、µs 级、MB 级栈、受调度器支配）；协程挂起只是一次函数返回 + 对若干堆对象字段的写入（ns 级、KB 级、完全用户态、由应用调度）。`await` 的编译语义等价于把「剩余计算」注册为「某个 Future 完成时的回调」，即 CPS 变换；CPython 用 generator 协议（`send`/`throw`/`close`）实现这一变换，挂起点就是 `yield` 处，协程帧（`cr_frame`）被冻结在 coroutine 对象内部，恢复即 `send`。

**解决什么问题**：IO 密集型高并发（C10K+）下线程数、栈内存与切换开销不可扩展的问题；同时避免回调地狱，保留同步代码的线性控制流（顺序、条件、try/except/finally 都直接可用）。

**机制骨架**：`run_forever` 循环 → `selector.select(timeout)` 阻塞等 fd 就绪或定时器到期 → 就绪事件把对应 Future `set_result` → Future 的 done callback 把 `Task.__step` 压回 `_ready` → `_run_once` 按快照执行 `_ready` 中的回调，回调内推进协程直到下一个 `yield`。

**体系位置**：位于「操作系统基础」层的 IO 多路复用（内核事件表 + 就绪队列）之上、应用框架（aiohttp / FastAPI / asyncpg / grpc-aio）之下，是用户态调度器 + 状态机 + 回调驱动三者的合成体。在 AI 工程中，它是同时挂住成百上千条 SSE/WebSocket 流、上游模型 API 调用与向量库查询的基础设施：理解它才能判断背压、超时、取消传播与吞吐瓶颈。

**为什么必须掌握**：能否回答「这个 await 是不是让出点」「这个同步调用会不会让整个服务停顿」「cancel 为什么没生效」，区别只在于是否掌握 `_run_once` 的三段结构与 `Task.__step` 的恢复协议。

### 2. 底层原理剖析
## 1. 三个核心数据结构

- `_ready: deque[Handle]`：本轮可执行的回调（`call_soon` 入队）。
- `_scheduled: heap[TimerHandle]`：按 `when` 排序的定时器（`call_later`/`call_at`），每轮把已到期的搬进 `_ready`。
- `_selector: BaseSelector`：`epoll_wait` 等系统调用的封装；注册 fd → (mask, callback)，就绪时回调里 `future.set_result()`。

## 2. 主循环伪代码（`BaseEventLoop._run_once`）

    while True:
        timeout = 0 if self._ready else (最近定时器 when - now, 或 None)
        event_list = self._selector.select(timeout)      # 阻塞：内核态等待，CPU 让出给其他进程
        for key, mask in event_list:
            key.data()                                   # 读就绪 -> set_result -> 回调入 _ready
        end_time = self.time() + self._clock_resolution
        while self._scheduled and self._scheduled[0].when < end_time:
            self._ready.append(heappop(self._scheduled))
        ntodo = len(self._ready)                         # 关键：长度快照
        for _ in range(ntodo):
            self._ready.popleft()._run()                 # 本轮回调内部 call_soon 的，留到下一轮

`ntodo` 快照决定了调度器的公平性边界：一次 `_run_once` 内新产生的回调不会在同一轮被消费，因此不存在前端 microtask 那种「一直清空直到队列为空」导致 IO 饿死的风险；代价是单次上下文的时延粒度更粗。

## 3. Task 的挂起/恢复协议（`Task.__step`）

    def __step(self, exc=None):
        try:
            if exc is None: result = self._coro.send(None)   # 首次进入或从挂起点恢复
            else:           result = self._coro.throw(exc)   # 注入异常（CancelledError / 超时）
        except StopIteration as e:
            super().set_result(e.value); return              # 协程 return 值经 StopIteration.value 传出
        except BaseException as e:
            super().set_exception(e); return
        if isinstance(result, Future):
            result.add_done_callback(self.__wakeup)          # 订阅完成事件
        else:
            self._loop.call_soon(self.__step)                # 裸 yield -> 立即重排（yield None 语义）

    def __wakeup(self, future):
        self.__step()      # 实际是 call_soon(self.__step) 的包装

`await x` 的展开是 `yield from x.__await__()`；`Future.__await__` 仅一行 `if not self.done: yield self`。所以**挂起 = 把 Future 对象 yield 出协程栈，恢复 = 该 Future 完成后回调 Task.__step 再次 send(None)**。`asyncio.sleep(delay)` 的实现即：`fut = loop.create_future(); h = loop.call_later(delay, set_result, fut); await fut`。

## 4. 与前端 JS 事件循环的对照

**同构之处**
- 都是单线程 + 协作式：`await` 不阻塞线程，把控制权交回循环；`Future` ≈ `Promise`，`Task` ≈ 被调度器持有的 async function 执行实例，`selector` 就绪回调 ≈ libuv 的 IO 回调。
- 都不能靠单线程获得 CPU 并行；Python 受 GIL 约束，CPU 密集同样要走 `run_in_executor` / `multiprocessing`。
- 取消/超时都是「在挂起点注入一个信号」而非强杀：JS 侧是 AbortController 的约定传递，Python 侧是 `Task.cancel()` 主动 throw `CancelledError`。

**本质差异**
1. **归属权**：JS 的 event loop 由宿主提供（HTML 规范 / libuv），引擎只负责 microtask checkpoint；Python 的 loop 是普通对象，必须显式 `run_forever`/`asyncio.run`，可替换（uvloop）、可嵌套驱动（`run_until_complete`）、可 `call_soon_threadsafe` 跨线程投递。
2. **队列粒度**：JS 有独立的 microtask 队列且在一次宏任务后清空至空；asyncio 只有单一 `_ready` deque + 快照执行，语义上更接近 Node 的 `process.nextTick`/`setImmediate` 边界。
3. **可观测性**：Python 协程是可手动 `send` 的 generator 对象，挂起点、帧状态（`CORO_SUSPENDED`）都可观测；JS async function 的状态机在 V8 内部，不可见。
4. **绑定关系**：`Future`/`Task` 绑定到具体 loop，跨 loop 复用直接抛异常；`Promise` 无 loop 归属概念。
5. **异常通道**：未 await 的协程抛 `RuntimeWarning: never awaited`；未消费的 Task 异常走 `loop.set_exception_handler`，对应 JS 的 `unhandledrejection`。
6. **CPU 侧补充**：JS 有内建 Worker；Python 需显式 `loop.run_in_executor(ThreadPoolExecutor/ProcessPoolExecutor, ...)`，其结果经 `call_soon_threadsafe` 回落到 loop 线程。

### 3. 基础代码与实战验证
```text
# ── 段一：用标准库手写一个最小事件循环，验证挂起/恢复与就绪队列语义 ──
import selectors, heapq, time

class MiniFuture:
    def __init__(self, loop):
        self._loop = loop
        self._done = False
        self._result = None
        self._callbacks = []

    def set_result(self, value):
        self._done, self._result = True, value
        for cb in self._callbacks:
            self._loop.call_soon(cb)      # 关键：完成回调不就地执行，压回 _ready，由下一轮 _run_once 消费

    def __await__(self):
        if not self._done:
            yield self                    # 唯一一行挂起：把 Future 自身 yield 出协程栈，帧被冻结
        return self._result               # 恢复后此值成为 await 表达式的结果

class MiniTask:
    def __init__(self, coro, loop):
        self._coro, self._loop = coro, loop
        loop.call_soon(self._step)        # 不立即执行：先入队，与 JS 中 async 函数同步开始执行不同

    def _step(self):
        try:
            fut = self._coro.send(None)   # 推进到下一个 yield（await 挂起点）或抛 StopIteration
        except StopIteration:
            return                        # 协程 return：调度器不再为它排程
        fut._callbacks.append(self._step) # 订阅完成事件 -> 挂起在此处等待

class MiniLoop:
    def __init__(self):
        self._selector = selectors.DefaultSelector()   # 真实 asyncio 同样封装 epoll/kqueue/IOCP
        self._ready, self._timers, self._stopping = [], [], False

    def call_soon(self, cb, *args):
        self._ready.append(lambda: cb(*args))          # O(1) 入队

    def call_later(self, delay, cb, *args):
        heapq.heappush(self._timers, (time.monotonic() + delay, cb, args))

    def run(self):
        while not self._stopping:
            now = time.monotonic()
            while self._timers and self._timers[0][0] <= now:
                _, cb, args = heapq.heappop(self._timers)
                self.call_soon(cb, *args)              # 定时器到期 -> 转为就绪回调
            timeout = 0 if self._ready else (
                max(0.0, self._timers[0][0] - now) if self._timers else None)
            self._selector.select(timeout)              # 无 fd 事件时等价于按定时精度睡眠，CPU 让出
            ntodo = len(self._ready)                    # 长度快照：本轮新增的回调留到下一轮
            for _ in range(ntodo):
                self._ready.pop(0)()
            if not self._ready and not self._timers:
                self._stopping = True

async def mini_sleep(loop, delay):
    fut = MiniFuture(loop)
    loop.call_later(delay, fut.set_result, None)        # 定时器 = 唤醒源
    await fut                                           # 挂起点

async def main(loop):
    print('t0 = %.3f' % time.monotonic())
    await mini_sleep(loop, 0.1)
    print('t1 = %.3f' % time.monotonic())               # 差值 ≈ 0.1，证明期间线程未忙等

loop = MiniLoop()
MiniTask(main(loop), loop)
loop.run()


# ── 段二：手动 send 观察真正的 asyncio 挂起点 ──
import asyncio, inspect

async def co():
    print('enter')
    await asyncio.sleep(0)          # __sleep0() 是裸 yield，挂起点落在协程帧内部的 yield 处
    print('resume')
    return 42

c = co()                            # 调用 async def 不执行任何字节码，只创建 coroutine 对象
print(inspect.getcoroutinestate(c)) # CORO_CREATED
y = c.send(None)                    # 推进到第一个 yield，y 为 None（裸 yield 出的值）
print(y, inspect.getcoroutinestate(c))   # None CORO_SUSPENDED
try:
    c.send(None)                    # 恢复：打印 resume，然后在 return 处抛 StopIteration
except StopIteration as e:
    print('return value =', e.value) # 42：return 值经 StopIteration.value 回传，这正是 Task 捕获的协议


# ── 段三：验证「非让出点」与取消注入 ──
import asyncio, time

async def io_bound(n):
    print('task%d start' % n)
    await asyncio.sleep(0.05)       # 唯一让出点
    print('task%d end' % n)

async def cpu_hog():
    t = time.monotonic()
    while time.monotonic() - t < 0.1:
        pass                        # 全程无 await：loop 不被让出，期间所有 Task 冻结

async def main2():
    loop = asyncio.get_running_loop()
    t0 = loop.time()
    await asyncio.gather(io_bound(1), io_bound(2), cpu_hog())
    print('elapsed', round(loop.time() - t0, 3))   # ≈0.15：两个 sleep 被 cpu_hog 串行化推迟

asyncio.run(main2())

async def worker():
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print('cancelled at suspension point')     # cancel 在挂起点 throw 进协程栈
        raise                                       # 必须重新抛出，否则取消被吞

task = asyncio.ensure_future(worker())
asyncio.get_event_loop().call_later(0.1, task.cancel)
```

### 4. 常见误区与进阶思考
## 误区一：`await` 就等于让出执行权，asyncio 会自动并发

事实：让出只发生在被 await 对象**确实未完成且实现了 `yield`**的时候。`Task.__step` 收到的是 `Future` 才注册回调并返回；若该 Future 已完成（`done()` 为真），`Future.__await__` 的 `if not self._done` 分支不成立，协程在同一 `send` 调用内继续向后执行，**协程帧从未离开 `_step`，一次线程切换都没发生**。因此 `await asyncio.sleep(0)` 会让出（裸 `yield None`，Task 被重排到 `_ready` 尾部），而 `await done_future` / `await 已完成的 Task` 不会让出。推论：任何不含 `await` 的长计算、`time.sleep`、同步 `requests`/`open().read()`、ORM 同步驱动，都会独占 loop 线程，使该进程内**所有** Task 与所有连接停摆——这不是性能问题，是可用性问题。

## 误区二：单线程不存在竞态，不需要同步原语

事实：协作式切换点本身就是竞态源。任何跨越 `await` 的读-改-写序列都可被其他 Task 交错执行，`await` 前的判断与 `await` 后的使用之间，共享状态可能已被修改（等价于抢占式调度中的临界区被打断）。`asyncio.Lock`/`Semaphore`/`Queue` 的存在理由即此。同时注意「原子性」的边界只在单个字节码层面（GIL 保护的 `list.append`、`dict.__setitem__` 是原子的），但 `d[k] = d.get(k, 0) + 1`、`if x not in s: s.add(x)` 这类复合操作跨多条字节码，即便没有 await 也不可与其它线程共享（`call_soon_threadsafe`、`run_in_executor` 场景）。

## 思考题

一个协程内部执行 `await done_future` 与 `await asyncio.sleep(0)` 都不阻塞线程，但只有后者产生真正的调度让出。现在考虑如下情形：Task A 正在一个**不含任何 `await`** 的长循环中（约 2 秒），此时从另一个线程调用 `loop.call_soon_threadsafe(task_a.cancel)`。请回答：(1) `cancel()` 是何时、以何种形式作用于 A 的？(2) 若 A 的循环体内部还有 `try/finally`，`finally` 会在什么时刻执行？(3) `asyncio.run(main())` 在 main 返回后要等待 A 结束，会发生什么；由此解释为什么「`except CancelledError:` 后继续 `await`」在 Python 3.8 与 3.11（`Task.uncancel()` / `TaskGroup` 语义）下行为不同。提示：从 `Task.cancel` 只设置 `_must_cancel` 与对挂起 Future 调 `cancel()` 两个分支出发，结合 `Task.__step` 中 `coro.throw(exc)` 的注入时机推演。
