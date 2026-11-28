---
title: "每日基础技术总结 · 2026-11-29 · DNS NXDOMAIN响应中的权威回答（AA）标志位与递归可用（RA）位含义"
date: 2026-11-29 07:01:22
categories: [技术分享]
tags: ["技术分享", "网络基础"]
author: Litongjin
disableNunjucks: true
---

# 每日基础技术总结 · 2026-11-29 · DNS NXDOMAIN响应中的权威回答（AA）标志位与递归可用（RA）位含义

## 📚 今日主题

> **DNS NXDOMAIN响应中的权威回答（AA）标志位与递归可用（RA）位含义**（网络基础）

### 1. 核心概念速览
DNS NXDOMAIN 是响应头 RCODE=3 的域名不存在否定应答。AA（Authoritative Answer）与 RA（Recursion Available）是 DNS 报文头标志位，分别描述响应数据来源与服务器能力：AA=1 表示应答由对 QNAME 所属区域具有权威的名称服务器生成，NXDOMAIN 因此成为区域级否定，并通常伴随 SOA 记录用于负缓存；RA=1 表示该服务器可提供递归查询服务。它解决的核心问题是：在分布式、层级化、可缓存的 DNS 命名系统中，客户端必须区分谁在否定一个名字，以及该服务器是否能替客户端完成完整解析。没有 AA，无法判断 NXDOMAIN 是来自真实区域还是中间缓存或转发器；没有 RA，stub resolver 无法判断是否可以把递归责任委托给该服务器。它位于应用层域名解析与 TCP/TLS 连接建立之前，直接影响前端资源加载、SSR 出站请求、CDN/边缘故障定位、服务发现与内网 split-DNS 调试，是网络栈底层必会内容。

### 2. 底层原理剖析
DNS 报文头第 3-4 字节为 16 位 flags：bit15=QR，bit14-11=Opcode，bit10=AA，bit9=TC，bit8=RD，bit7=RA，bit6=Z，bit5=AD，bit4=CD，bit3-0=RCODE。解析器收到 UDP/TCP DNS 响应后，先看 QR=1 与事务 ID，再读 RCODE；RCODE=3 即 NXDOMAIN。此时 AA 与 RA 的语义彼此正交。
权威路径：stub 或 resolver 向权威服务器查询不存在的名字。权威服务器在自己的区域数据中确认 QNAME 不存在，且无匹配通配符，返回 RCODE=3、AA=1，并在 Authority 段给出该区域 SOA；SOA 的 TTL 与 MINIMUM 决定负缓存 TTL。若权威服务器不提供递归，RA=0。
递归路径：stub 发送 RD=1 给递归解析器。递归解析器若对该区域不具权威，则迭代访问 root、TLD、权威服务器，最终拿到 AA=1 的 NXDOMAIN；它将该否定结果缓存并回给客户端。由于递归解析器不是目标区域的权威，通常回包 AA=0、RA=1，表示这是具备递归能力的服务器给出的结果。RA 是服务器能力声明，不要求本次查询 RD=1；AA 是数据来源声明，不证明 DNSSEC 验证通过。
与前端已有体系对比：NXDOMAIN 类似 HTTP 404，但发生在连接建立前的名字解析层；AA 类似区分源站 404 与代理/CDN 缓存 404，是数据来源可信度标志；RA 类似能力协商或运行时特性探测，如 Service Worker 能力检测，只声明服务器可执行递归，不证明答案来自目标区域权威。若借用 Java/TS 接口差异理解：AA 更接近 Java 运行时真实实现类对契约的背书，RA 更接近 TS 编译期结构能力声明；前者回答数据由谁负责，后者回答服务能否被调用。
伪代码：
flags = read_uint16_be(header[2])
rcode = flags & 0x0F
aa = (flags >> 10) & 1
ra = (flags >> 7) & 1
if rcode == 3 and aa == 1: authoritative_negative_answer; cache_negative_using_soa()
if rcode == 3 and ra == 1 and aa == 0: recursive_or_cached_negative_answer; verify_resolver_trust_and_ttl()

### 3. 基础代码与实战验证
```text
const dgram = require('dgram');

function encodeName(name) {
  const labels = name.split('.').filter(Boolean);
  const bufs = [];
  for (const label of labels) {
    // DNS 名称编码为长度前缀标签序列，最后以 0 字节结尾。
    bufs.push(Buffer.from([label.length]));
    bufs.push(Buffer.from(label, 'ascii'));
  }
  bufs.push(Buffer.from([0]));
  return Buffer.concat(bufs);
}

function buildQuery(name, rd) {
  const id = Math.floor(Math.random() * 0xffff);
  // RD 位于 flags bit8；查询不应设置 AA 或 RA，它们只由响应方填写。
  const flags = rd ? 0x0100 : 0x0000;
  const header = Buffer.alloc(12);
  header.writeUInt16BE(id, 0);
  header.writeUInt16BE(flags, 2);
  header.writeUInt16BE(1, 4); // QDCOUNT=1
  const qname = encodeName(name);
  const question = Buffer.alloc(qname.length + 4);
  qname.copy(question, 0);
  question.writeUInt16BE(1, qname.length); // TYPE=A
  question.writeUInt16BE(1, qname.length + 2); // CLASS=IN
  return { id, buf: Buffer.concat([header, question]) };
}

function parseResponse(buf) {
  const flags = buf.readUInt16BE(2);
  return {
    qr: flags >>> 15,
    aa: (flags >>> 10) & 1, // AA=1 表示应答来自 QNAME 所属区域的权威数据。
    rd: (flags >>> 8) & 1,
    ra: (flags >>> 7) & 1, // RA=1 表示该服务器声明自己支持递归查询。
    rcode: flags & 0x0f // RCODE=3 表示 NXDOMAIN。
  };
}

function ask(server, name, rd) {
  return new Promise((resolve, reject) => {
    const socket = dgram.createSocket('udp4');
    const { id, buf } = buildQuery(name, rd);
    socket.on('message', (msg) => {
      if (msg.readUInt16BE(0) !== id) return;
      socket.close();
      resolve(parseResponse(msg));
    });
    socket.on('error', reject);
    // 53 是 DNS 标准端口；此处直接发送原始 UDP 报文，绕过 high-level resolver API。
    socket.send(buf, 53, server);
  });
}

(async () => {
  // 向 example.com 权威服务器查询不存在的主机；预期 RCODE=3、AA=1、RA 通常为 0。
  console.log(await ask('a.iana-servers.net', 'no-such-host.example.com', false));
  // 向公共递归解析器查询同一名字；预期 RCODE=3、AA=0、RA=1。
  console.log(await ask('1.1.1.1', 'no-such-host.example.com', true));
})();
```

### 4. 常见误区与进阶思考
误区一：把 AA=1 等同于递归不可用，或把 RA=1 等同于权威回答。两个位完全正交：权威服务器可以声明递归能力，即 AA=1 与 RA=1 同时出现；递归解析器也可能对本地托管区域给出权威否定。root/TLD/权威服务器常见 AA=1、RA=0，公共递归解析器常见 AA=0、RA=1。
误区二：把 NXDOMAIN 当作永久事实，或把 AA=1 当作 DNSSEC 验证通过。NXDOMAIN 会被各级缓存按 SOA 负缓存 TTL 保存，内网 split-DNS、劫持、转发策略都可能改变结果；AA 只表示响应者自认权威，AD 位与完整信任链才表达 DNSSEC 验证状态。
思考题：一个递归解析器对某企业内部域名返回 NXDOMAIN，且 flags 中 AA=1 与 RA=1 同时出现。请解释这在什么配置下合法，并说明此时客户端应依据 AA 还是 RA 判断负缓存可信度，以及为什么。
