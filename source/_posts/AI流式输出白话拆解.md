---
title: AI 流式输出白话拆解：一个分片不等于一行、不等于一个字符、也不等于一段完整的 Markdown
top: false
img: /medias/featureimages/40.jpg
toc: true
mathjax: false
summary: >-
  流式输出的难点从来不是「怎么读」，而是三个错位：一个网络分片不等于一行，一个分片不等于一个完整字符，
  一个分片更不等于一段完整的 Markdown。本文用可控分块的本地探针把这六个坑逐个跑出真实输出，
  再给出带缓冲、流式解码、取消、错误分类和增量渲染的完整实现。
tags:
  - AI
  - 网络请求
  - JavaScript
  - 前端面试
categories:
  - 前端面试
abbrlink: 71426
date: 2026-12-08 14:00:00
updated: 2026-12-08 14:00:00
password:
---

**一句话结论：流式输出的全部难点在于三个错位——一个网络分片不等于一行（JSON 会被切开）、不等于一个完整字符（一个汉字的三个字节会被切开）、也不等于一段完整的 Markdown（代码块围栏只到一半）。解法只有三句话：半行留到下次、解码器开流式模式、未闭合的结构先补全再渲染。**

先看最常见的「能跑但会偶发报错」的写法：

```js
const res = await fetch('/api/chat', { method: 'POST', body: JSON.stringify({ prompt }) });
const reader = res.body.getReader();
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  const text = new TextDecoder().decode(value);
  for (const line of text.split('\n')) {
    if (!line.startsWith('data: ')) continue;
    const data = JSON.parse(line.slice(6));      // ← 这里会偶发抛错
    append(data.choices[0].delta.content);
  }
}
```

它错在哪？不是错在没用 `EventSource`，而是错在**假设「一个分片里装的是若干完整的行」**。真实网络按字节切分，切点可以落在任何位置——包括一行 JSON 的中间、一个汉字的中间。**这类错误是偶发的**：本地测试全绿，线上偶尔炸一次。

为了不把结论写成口号，我写了一个探针 `sse-lab.js`：把一段 SSE 文本按指定切点切成若干 `Uint8Array` 分片（切点故意落在 JSON 中间、汉字中间、围栏中间），六种场景各跑一遍，真实输出如下：

```bash
S1 半行     | 朴素逐块 parse 报错：SyntaxError: Unexpected end of JSON input
S1 半行     | 带缓冲的解析结果：你好（应为 你好）
S2 编码     | stream:false → 含替换字符 U+FFFD：true；解出 "data: {\"delta\":\"???文\"}"
S2 编码     | stream:true  → 解出 "data: {\"delta\":\"中文\"}"（完整）
S3 杂项     | 忽略空行/注释行 6 行，收到结束标记=true，拼接结果=AB
S4 残留     | 已解析：完整；未 flush 的残留半行："data: {\"delta\":\"被截"
S5 中断     | 中断后抛错类型=AbortError，已渲染内容保留=12（后续分片不再处理）
S6 Markdown | 当前围栏数=1（奇数=未闭合）；朴素渲染：文本里残留反引号=true
S6 Markdown | 补闭合后：围栏成对=true，可安全渲染
```

第一行就是问题本身：**逐块 parse 直接抛 `Unexpected end of JSON input`**。第二、三行是解法，第五行是「流被截断」时的残留，第六行是中断行为。

> 说明一下本文范围：只讲**前端消费流**这一侧（SSE 解析、取消、错误处理、增量渲染），不讲服务端怎么生成流、不讲 WebSocket 方案、不讲具体厂商的 SDK 差异。
> 探针里的分片是我手动切出来的（用 `TextEncoder` 编码后按字节切片），用来稳定复现问题；真实网络的行为与之一致，只是切点不可控。
> 另外 S5 的中断在探针里是显式抛出模拟的，真实浏览器中 `abort()` 会让 `read()` 以 `AbortError` reject，行为一致。

<!-- more -->

## 一、先把「流」说白

### 1. 流式输出的数据长什么样

大模型接口普遍用 **SSE（Server-Sent Events）**，它就是一个纯文本流，格式规则很少：

```text
data: {"delta":"你"}

data: {"delta":"好"}

: 这是注释行（心跳）
event: message
data: [DONE]

```

规则只有四条：

| 规则 | 含义 |
| --- | --- |
| 一个字段一行，形如 `字段名: 值` | 常见字段是 `data`、`event`、`id`、`retry` |
| 空行表示一帧结束 | 一帧里的多个 `data` 行会用换行拼起来 |
| 以 `:` 开头的行是注释 | 常被用作心跳保活 |
| 默认事件类型是 `message` | `event:` 字段可以改 |

### 2. 为什么不用 `EventSource`

`EventSource` 只支持 GET、自动重连、不方便带请求体。而调用大模型需要 POST 一个 JSON，所以绝大多数场景只能手写 `fetch` + `ReadableStream` 解析——**这也是为什么必须自己处理半行和编码问题。**

### 3. 三个错位就是全部难点

| 错位 | 表现 | 解法 |
| --- | --- | --- |
| 分片 ≠ 行 | JSON 被切开，`JSON.parse` 抛错 | 残留缓冲，半行留到下次 |
| 分片 ≠ 字符 | 汉字的三字节被切开，出现替换字符 | `TextDecoder` 开 `{ stream: true }` |
| 分片 ≠ 结构 | Markdown 围栏只到一半 | 未闭合结构先补全再渲染 |

### 4. 本节速查

| 问题 | 答案 |
| --- | --- |
| SSE 的四个规则 | 字段行、空行分帧、`:` 注释、默认 event |
| 为什么不用 EventSource | 只能 GET，不能带请求体 |
| 三个错位是什么 | 分片 ≠ 行 / 字符 / 结构 |

## 二、坑一：半行（最常见）

### 1. 复现

```js
// 切点落在 JSON 中间
const sse = 'data: {"delta":"你"}\n\ndata: {"delta":"好"}\n\ndata: [DONE]\n\n';
const chunks = [sse.slice(0, 10), sse.slice(10, 25), sse.slice(25)];  // 第二个分片是半截 JSON
```

朴素做法逐块 `JSON.parse`：

```bash
S1 半行 | 朴素逐块 parse 报错：SyntaxError: Unexpected end of JSON input
```

### 2. 正确做法：残留缓冲

```js
const decoder = new TextDecoder();
let buf = '';
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buf += decoder.decode(value, { stream: true });
  const lines = buf.split('\n');
  buf = lines.pop();              // 关键：最后一段可能不完整，留到下次
  for (const line of lines) {
    if (!line.startsWith('data: ')) continue;
    const payload = line.slice(6);
    if (payload === '[DONE]') return;
    handle(JSON.parse(payload));
  }
}
```

```bash
S1 半行 | 带缓冲的解析结果：你好（应为 你好）
```

`lines.pop()` 这一行是整个流式解析的核心：**它把「可能是半行」的那一段留下来，等下一个分片补全。**

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| 半行的典型报错 | `Unexpected end of JSON input` |
| 解法 | 累积缓冲，`split('\n')` 后 `pop()` 留残余 |
| 为什么偶发 | 切点是否落在行中间由网络决定 |

## 三、坑二：UTF-8 跨分片

### 1. 复现

一个汉字在 UTF-8 里占三个字节。如果切点落在这三个字节中间：

```bash
S2 编码 | stream:false → 含替换字符 U+FFFD：true；解出 "data: {\"delta\":\"???文\"}"
S2 编码 | stream:true  → 解出 "data: {\"delta\":\"中文\"}"（完整）
```

**不开流式模式时，解码器不知道「这个字节还没完」，直接吐出一个替换字符**，而且这个字符会永久留在文本里——用户看到的是乱码。

### 2. 正确做法

```js
const decoder = new TextDecoder();
// 每次都传 { stream: true }，告诉解码器「后面还有」
buf += decoder.decode(value, { stream: true });
// 流结束时再 flush 一次（通常返回空串，但语义上该调）
decoder.decode();
```

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| 乱码的根因 | 多字节字符被切在两个分片里 |
| 解法 | `decode(value, { stream: true })` |
| 流结束要做什么 | 再调一次 `decode()` 做 flush |

## 四、坑三：杂项行与结束标记

真实流里不止 `data:` 行：

```text
: ping            ← 注释/心跳，必须忽略
event: message    ← 事件类型，不是数据
                  ← 空行，帧结束
data: [DONE]      ← 结束标记
```

```bash
S3 杂项 | 忽略空行/注释行 6 行，收到结束标记=true，拼接结果=AB
```

处理规则：

| 行 | 处理 |
| --- | --- |
| 空行 | 忽略（它是帧分隔符） |
| `:` 开头 | 忽略（注释/心跳） |
| `data: [DONE]` | 结束，停止读取 |
| 其他 `字段: 值` | 按需处理 `event` / `id` / `retry` |
| `data: ` | 解析 JSON |

### 本节速查

| 问题 | 答案 |
| --- | --- |
| 心跳行长什么样 | `: 任意内容` |
| 结束标记 | `data: [DONE]`（厂商约定的常见做法） |
| 空行要不要处理 | 忽略即可 |

## 五、坑四：末尾残留与截断

流可能在任意位置断掉——用户刷新、网络中断、服务端出错。此时缓冲里会留下一段**永远补不完整的半行**：

```bash
S4 残留 | 已解析：完整；未 flush 的残留半行："data: {\"delta\":\"被截"
```

**这段残留必须丢弃或按「不完整」处理，绝不能直接 `JSON.parse`。**它通常意味着流没正常结束，应该走错误分支提示用户「生成中断，可重试」。

### 本节速查

| 问题 | 答案 |
| --- | --- |
| 残留半行说明什么 | 流没有正常结束 |
| 该怎么处理 | 丢弃 + 提示中断，不要 parse |

## 六、坑五：取消与错误分类

### 1. 取消

```js
const ac = new AbortController();
const res = await fetch(url, { method: 'POST', body, signal: ac.signal });
// 用户点停止
ac.abort();
```

```bash
S5 中断 | 中断后抛错类型=AbortError，已渲染内容保留=12（后续分片不再处理）
```

两点要记住：**已渲染的内容要保留**（用户看到的是「说到一半停下」，不是清空），以及 **`AbortError` 要单独放行**，否则会被当成失败弹错误。

### 2. 错误必须分三类

| 类型 | 判断 | 处理 |
| --- | --- | --- |
| 用户取消 | `err.name === 'AbortError'` | 静默结束，保留已渲染内容 |
| 网络/服务端错误 | `fetch` reject，或 `!res.ok` | 提示失败并允许重试 |
| 业务错误 | 流里返回了错误结构 | 按业务码提示 |

**特别提醒：`!res.ok` 时响应体往往不是 SSE 格式**（可能是 JSON 错误信息），所以要先判 `res.ok` 再开始读流，否则会解析出一个莫名其妙的错误。

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| 取消后内容要清空吗 | 不清空，保留已渲染部分 |
| AbortError 怎么处理 | 单独放行，不弹错误 |
| 为什么先判 res.ok | 非 2xx 时响应体不是 SSE |

## 七、坑六：增量 Markdown

### 1. 问题

模型输出的 Markdown 是逐字到达的，**代码块围栏经常只到一半**：

```bash
S6 Markdown | 当前围栏数=1（奇数=未闭合）；朴素渲染：文本里残留反引号=true
S6 Markdown | 补闭合后：围栏成对=true，可安全渲染
```

直接把未闭合的文本丢给 Markdown 渲染器，页面会**显示三个反引号并不断闪烁**——因为每来一个字，渲染结果都在「代码块」和「普通文本」之间来回跳。

### 2. 三种处理策略

| 策略 | 做法 | 适合 |
| --- | --- | --- |
| 补全后渲染 | 统计围栏数量，奇数就补一个结尾围栏 | 通用、便宜 |
| 增量解析 | 用支持增量输入的 Markdown 解析器 | 结构复杂、要求高 |
| 尾部延迟渲染 | 最后几个字符先不渲染，等结构确定 | 简单文本为主 |

**补全是性价比最高的**：统计反引号、表格竖线、未闭合的粗体标记，缺什么补什么，渲染就稳定了。

### 3. 还有两个抖动源

- **表格**：只到表头时渲染成表格、下一帧又变回段落。常见做法是「行数不足时先按纯文本渲染」。
- **列表与引用**：缩进未完成时层级会跳变。可以对尾部若干字符做延迟渲染，等结构稳定再上屏。

### 4. 本节速查

| 问题 | 答案 |
| --- | --- |
| 页面闪烁的根因 | 未闭合结构每帧渲染结果不同 |
| 最省事的解法 | 围栏奇数时补一个结尾围栏 |
| 还有哪些抖动源 | 表格、列表缩进、粗体标记 |

## 八、渲染性能：别每个分片都更新一次

一个分片可能只带一两个字。如果每收到一个分片就 `setState` / 改响应式数据，渲染开销会远超解析开销。

```js
let pending = '';
let scheduled = false;

function onDelta(delta) {
  pending += delta;
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(() => {     // 一帧合并一次
    scheduled = false;
    fullText += pending;
    pending = '';
    render(fullText);
  });
}
```

要点：**用 `requestAnimationFrame` 把一帧内的多个分片合并成一次渲染**；Markdown 渲染本身也要节流，长文本可以只重渲染尾部变化的部分。

### 本节速查

| 问题 | 答案 |
| --- | --- |
| 为什么不能每个分片都渲染 | 分片很小，渲染开销远大于解析 |
| 怎么合并 | `requestAnimationFrame` 批量提交 |
| Markdown 要不要全量重渲染 | 长文本尽量只重渲染尾部 |

## 九、一个能直接抄的完整实现

```js
/**
 * 消费 SSE 流式响应
 * @param {Response} res        fetch 的响应（必须已通过 res.ok 检查）
 * @param {object}   handlers   { onDelta(text), onDone(usage), onError(err) }
 * @param {AbortSignal} signal  外部传入的中断信号
 */
export async function consumeStream(res, { onDelta, onDone, onError }) {
  const reader = res.body.getReader();
  const decoder = new TextDecoder();
  let buf = '';

  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;

      // 坑二：必须开流式解码，否则多字节字符会被切坏
      buf += decoder.decode(value, { stream: true });
      const lines = buf.split('\n');
      buf = lines.pop();                       // 坑一：半行留到下次

      for (const line of lines) {
        if (line === '' || line.startsWith(':')) continue;   // 空行与注释/心跳
        if (!line.startsWith('data:')) continue;

        const payload = line.slice(5).trimStart();
        if (payload === '[DONE]') { onDone?.(); return; }

        let chunk;
        try { chunk = JSON.parse(payload); }
        catch { continue; }                    // 解析失败不炸整条流

        if (chunk.error) { onError?.(chunk.error); return; }
        const delta = chunk.choices?.[0]?.delta?.content;
        if (delta) onDelta(delta);
        if (chunk.usage) onDone?.(chunk.usage);   // 用量通常在最后一帧
      }
    }

    // 坑四：结束时不 flush 残余，说明流被截断
    if (buf.trim()) onError?.(new Error('stream ended with incomplete frame'));
  } catch (err) {
    if (err.name === 'AbortError') return;      // 坑五：取消是正常路径
    onError?.(err);
  } finally {
    reader.releaseLock?.();
  }
}
```

调用侧：

```js
const ac = new AbortController();
const res = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ messages, stream: true }),
  signal: ac.signal
});
if (!res.ok) throw new Error('HTTP ' + res.status);   // 先判 ok，再读流

let text = '';
await consumeStream(res, {
  onDelta: (d) => { text += d; scheduleRender(text); },
  onDone: () => finalize(text),
  onError: (e) => showError(e)
});
// 停止按钮：ac.abort()
```

## 十、常见翻车清单

| 现象 | 大概率原因 | 修法 |
| --- | --- | --- |
| 偶发 `Unexpected end of JSON input` | 没做半行缓冲 | `split` 后 `pop()` 留残余 |
| 中文偶发乱码 | 解码器没开流式模式 | `decode(value, { stream: true })` |
| 页面显示三个反引号并闪烁 | 未闭合围栏直接渲染 | 围栏奇数时补结尾 |
| 点停止后弹出「请求失败」 | 没放行 `AbortError` | 判断 `err.name` |
| 点停止后内容被清空 | 取消时清了状态 | 保留已渲染文本 |
| 报错信息是一堆 SSE 文本 | 没先判 `res.ok` | 读流前先检查状态码 |
| 输入很快时页面很卡 | 每个分片都触发渲染 | rAF 合并 + 节流 |
| 流结束时内容少一截 | 末尾残留被丢弃但没提示 | 检测残留并提示中断 |
| 重试后内容重复 | 重连时没从断点续 | 重连前清空或做去重 |

## 十一、高频追问

**Q1：流式输出的核心难点是什么？**

三个错位：一个分片不等于一行（JSON 会被切开）、不等于一个完整字符（多字节 UTF-8 会被切开）、不等于一段完整的 Markdown（围栏只到一半）。对应三个解法：半行缓冲、流式解码、结构补全。

**Q2：为什么不能用 `EventSource`？**

`EventSource` 只支持 GET、不方便带请求体，而调用大模型通常要 POST 一个 JSON，所以一般用 `fetch` + `ReadableStream` 手写解析。

**Q3：半行怎么处理？**

把已解码的文本累积起来，`split('\n')` 之后 `pop()` 出最后一段留到下一个分片；只有完整行才进入解析。

**Q4：为什么要 `{ stream: true }`？**

告诉解码器「后面可能还有字节」，这样被切开的多字节字符会等后续字节到齐再输出，否则会吐出替换字符造成乱码。

**Q5：心跳和注释行怎么处理？**

以 `:` 开头的行是注释（常用作心跳），空行是帧分隔符，两者都直接忽略。

**Q6：`[DONE]` 之后要做什么？**

结束读取、释放 reader 锁、把最终文本落库或渲染成最终态。注意有些接口的用量统计在最后一帧，别漏读。

**Q7：取消和失败怎么区分？**

`AbortError` 是用户主动取消，静默结束并保留已渲染内容；网络错误和 `!res.ok` 是失败，提示重试；流里返回的业务错误结构按业务码提示。

**Q8：Markdown 闪烁怎么解决？**

最省事的是「未闭合结构先补全」：统计代码围栏数量，奇数就补一个结尾围栏再交给渲染器。表格和列表层级抖动可以对尾部字符做延迟渲染。

**Q9：流被截断怎么办？**

结束时不 flush 残留缓冲：如果还剩下非空内容，说明流没正常结束，应当提示「生成中断，可重试」，而不是直接当成功。

**Q10：为什么点停止还能省 token？**

因为中断后服务端会停止继续生成，未生成的 token 不再计费。这也是流式除了体验之外的另一个实际收益。

## 十二、30 秒速答模板

**「AI 流式输出怎么实现？」**

> 用 `fetch` 的 `ReadableStream` 逐块读 SSE：累积解码后的文本，`split('\n')` 后 `pop()` 留残余（半行缓冲），`TextDecoder` 必须传 `{ stream: true }`（防止多字节字符被切坏），忽略空行与 `:` 注释行，遇到 `data: [DONE]` 结束。取消用 `AbortController`，`AbortError` 要单独放行并保留已渲染内容；读流前先判 `res.ok`；结束时若还有残留说明流被截断。渲染侧用 `requestAnimationFrame` 合并分片，Markdown 未闭合的围栏先补全再渲染，否则页面会闪烁。

**如果只能说一句话：** 流式解析的三条铁律是「半行留到下次、解码开流式、结构先补全」，其余都是细节。

## 写在最后

按你现在处在哪个阶段，建议不一样：

| 你的情况 | 先做什么 | 暂时别管 |
| --- | --- | --- |
| 第一次接流式接口 | 先把半行缓冲和 `stream: true` 做对 | Markdown 增量渲染 |
| 已经能跑但偶发报错 | 加上 `res.ok` 判断与残留检测 | 性能优化 |
| 页面闪烁 | 做未闭合围栏补全 | 换解析库 |
| 高频使用、长文本 | rAF 合并渲染 + 只重渲染尾部 | 增量解析器 |

两个值得带走的习惯：

| 习惯 | 它救过我什么 |
| --- | --- |
| 永远假设分片会切开任何东西 | 半行、乱码、围栏三类问题一次看穿 |
| 先判 `res.ok` 再读流 | 避免把错误响应当成流解析出一堆莫名其妙的信息 |

最后一句：**流式输出看起来只是「读一段显示一段」，但它把网络的不可靠完整暴露给了前端。**把这三条铁律写进你的解析函数里，剩下的问题都会变得很好查。

相关：

- [请求竞态白话拆解](/2026/120714426.html)——多个流/请求互相覆盖时的处理
- [页面请求接口大规模并发白话拆解](/2026/120448621.html)——并发与调度
- [JS 防抖和节流](/2021/120712612.html)——渲染节流的基础
- [网页从请求到渲染白话拆解](/2026/120411296.html)——响应与渲染的时序
- [Http 常见状态码解析](/2020/110529936.html)——`res.ok` 背后的状态码语义
