---
title: "每日基础技术总结 · 2026-12-28 · 凸包问题：Graham Scan 算法的角度排序与栈溢出防护"
date: 2026-12-28 07:02:11
categories: [技术分享]
tags: ["技术分享", "算法与数据结构"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-12-28 · 凸包问题：Graham Scan 算法的角度排序与栈溢出防护

## 📚 今日主题

> **凸包问题：Graham Scan 算法的角度排序与栈溢出防护**（算法与数据结构）

### 1. 核心概念速览
凸包（Convex Hull）是包含平面点集的最小凸集，等价于顶点均来自输入点、且所有输入点位于每条有向边同一侧的凸多边形。Graham Scan 解决平面离散点集凸包构造问题：先选基准点（最低 y，若相同取最小 x），再按相对基准点的极角排序，最后用叉积方向谓词维护一个逆时针凸链栈，遇到非左转点即弹出。时间复杂度由排序决定为 O(n log n)，扫描为 O(n)。
其本质是「极角序 + 方向谓词 + 栈式不变量」：极角序保证候选顶点按绕基准旋转的次序到达；叉积符号判断三点转向；栈保存当前凸链，弹出操作持续修复凸性。所谓栈溢出防护，在 Graham Scan 中主要指显式栈的边界不变量：任何 pop 前必须保证栈内至少两个元素；排序前坐标去重；角度比较器必须满足严格弱序；对共线退化输入显式定义保留策略；若改用递归分治凸包，才需要额外限制调用栈深度。
该算法位于计算几何基础层，向上支撑碰撞检测、GIS、点云简化、图像处理、模式识别、线性规划与凸优化预处理。专业工程师必须掌握它，因为其中涉及几何谓词数值稳定性、排序比较器契约、显式栈边界、退化输入处理，这些能力直接迁移到后端几何服务、空间索引与 AI 数据预处理。

### 2. 底层原理剖析
底层运行机制：
1. 基准点选择：取 y 最小点；若并列取 x 最小点。该点必为凸包顶点，且可作为极角排序原点。
2. 极角排序：不能直接依赖 atan2 浮点角度比较。标准做法是先用半平面函数把点分为上半平面与下半平面，再在相同半平面内用叉积比较极角；叉积为 0 时按到基准点距离升序 tie-break。比较器必须满足反对称、传递、自反为 0，即严格弱序，否则 Array.prototype.sort 的 TimSort 行为不可依赖。
3. 方向谓词：cross(o,a,b) = (a.x-o.x)*(b.y-o.y) - (a.y-o.y)*(b.x-o.x)。cross > 0 表示 o→a→b 为左转；cross < 0 为右转；cross = 0 为共线。整数坐标下叉积是精确谓词，浮点坐标下需考虑误差与鲁棒几何谓词。
4. 扫描栈：初始化空栈，按排序序依次处理点。每次 push 前，while 栈长度 >= 2 且 cross(stack[-2], stack[-1], p) <= 0，则 pop 栈顶。该循环把最后一个非左转点移除，直到新点与栈顶两点构成左转或栈内不足两点。
5. 栈防护：while 条件中的 stack.length >= 2 同时承担显式栈下溢防护；若省略该检查，pop 可能把栈弹空，后续 stack[-2] 产生 undefined 或负索引访问。坐标去重避免基准点重复导致比较器把同一坐标视为不同对象，破坏排序契约。共线点使用 <= 会丢弃边上的中间点，使用 < 会保留共线顶点，二者语义不同，必须按输出要求选择。
与前端已有概念对比：JS 调用栈由引擎管理且深度有限，递归过深抛 RangeError；Graham Scan 的 stack 是堆上的 Array，push/pop 是显式数据结构操作，不受调用栈深度限制，但受堆内存与索引边界约束。Array.prototype.sort 的比较器契约要求严格弱序；Graham 的角度比较器同样必须满足该契约，否则排序结果不可靠。事件循环中的任务队列也是显式队列，不受调用栈深度限制，这一心智模型可直接迁移到显式栈算法。

### 3. 基础代码与实战验证
```text
极简 JavaScript 验证代码，不依赖框架：
function convexHull(points) {
  const n = points.length;
  if (n < 3) return points.slice();
  const uniq = [];
  const seen = new Set();
  for (const p of points) {
    const k = p.x + ',' + p.y; // 坐标去重，避免 pivot 重复破坏比较器反对称性
    if (!seen.has(k)) { seen.add(k); uniq.push(p); }
  }
  if (uniq.length < 3) return uniq;
  let pivot = uniq[0];
  for (const p of uniq) {
    if (p.y < pivot.y || (p.y === pivot.y && p.x < pivot.x)) pivot = p; // 最低 y，并列取最小 x
  }
  const cross = (o, a, b) => (a.x - o.x) * (b.y - o.y) - (a.y - o.y) * (b.x - o.x); // 方向谓词，正为左转
  const dist2 = (a, b) => (a.x - b.x) ** 2 + (a.y - b.y) ** 2;
  const half = (p) => {
    const dx = p.x - pivot.x, dy = p.y - pivot.y;
    return dy > 0 || (dy === 0 && dx >= 0) ? 0 : 1; // 半平面分组，避免 atan2 浮点比较
  };
  const sorted = uniq.slice().sort((a, b) => {
    if (a === pivot) return -1; // pivot 必须排在最前
    if (b === pivot) return 1;
    const ha = half(a), hb = half(b);
    if (ha !== hb) return ha - hb; // 先按半平面分组
    const c = cross(pivot, a, b);
    if (c !== 0) return c > 0 ? -1 : 1; // 叉积正表示 a 在 b 的逆时针方向
    return dist2(pivot, a) - dist2(pivot, b); // 共线按距离升序，保证严格弱序
  });
  const stack = [];
  for (const p of sorted) {
    while (stack.length >= 2 && cross(stack[stack.length - 2], stack[stack.length - 1], p) <= 0) {
      stack.pop(); // 弹出非左转点；长度检查防止显式栈下溢
    }
    stack.push(p); // 动态数组扩容在堆上，不受 JS 调用栈深度限制
  }
  return stack;
}
// 验证：全共线输入最终保留线段端点；普通输入返回逆时针凸包顶点序列。
```

### 4. 常见误区与进阶思考
误区一：把栈溢出防护等同于递归深度限制。Graham Scan 使用显式数组栈，主要风险是 pop 前未检查 stack.length >= 2 导致空栈或负索引访问、坐标未去重导致比较器退化、动态数组扩容的内存压力；只有递归实现的分治凸包才直接受调用栈深度限制。
误区二：用 atan2 排序并按浮点角度相等处理共线。atan2 存在精度与分支问题，共线判等不可靠；应使用半平面分组加叉积谓词，并在叉积为 0 时按距离 tie-break，保证严格弱序。共线点弹出条件 <= 与 < 语义不同：前者丢弃边上的中间点，后者保留共线顶点，必须与输出定义一致。
思考题：若输入包含大量共线点且要求凸包返回所有边界点（包括边上的输入点），排序 tie-break 与扫描弹出条件应如何调整，并证明修改后仍满足栈不变量？
