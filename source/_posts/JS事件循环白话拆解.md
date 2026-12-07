---
title: JS 事件循环白话拆解：一条主线程、两条队，和那些「谁先谁后」的排序题
top: false
img: /medias/featureimages/26.jpg
toc: true
mathjax: false
summary: >-
  JS 只有一条主线程在干活，它把「现在就能做的」立刻做完，把「等会儿再做的」放进两条队——微任务队（急事，插队优先）和宏任务队（普通排队）。
  每做完一个宏任务，就把微任务队彻底清空（包括执行过程中新加进来的），再去取下一个宏任务；浏览器在这中间多一步渲染，Node 则换成自己的几个阶段。 本文在
  Node 和无头浏览器里把同一批排序题各跑一遍，用真实输出讲清差异，包括两条反直觉结论：嵌套超过 5 层后 setTimeout(0) 每层要等 4
  毫秒以上，而 100 轮 MessageChannel 只要 1 毫秒。
tags:
  - JavaScript
  - 浏览器原理
  - Node.js
  - 前端面试
categories:
  - 前端面试
abbrlink: 60401
date: 2026-12-09 14:00:00
updated: 2026-12-09 14:00:00
password:
---

**一句话结论：JS 只有一条主线程在干活。它把「现在就能做的」立刻做完，把「等会儿再做的」丢进两条队——微任务队（急事，插队优先）和宏任务队（普通排队）。每做完一个宏任务，就把微任务队彻底清空（包括执行过程中新加进来的），再去取下一个宏任务。浏览器在这中间多插一步「渲染」，Node 则换成自己的几个阶段。**

先看三个几乎人人都踩过的现场。

**现场一：以为 `setTimeout(fn, 0)` 是「立刻」**

```js
setTimeout(() => console.log('A'), 0);
Promise.resolve().then(() => console.log('B'));
// 输出：B A
```

`0` 的意思是「尽快」，不是「马上」。它排进的是宏任务队，得等微任务队清空。

**现场二：加了 `await` 之后顺序全乱**

`await` 后面的代码不是「下一行」，它被挂到了微任务队里。排序题答错，八成是不知道这一点。

**现场三：页面卡死，但定时器一次都没跑**

在 `then` 里又 `then` 自己，写了 20 万次——微任务队永远清不空，宏任务（定时器、点击、渲染）**一次都轮不到**。这不是「慢」，是**饿死**。

下面所有结论都在本机跑过：Node `v18.19.0` 和 HeadlessChrome `158.0.0.0` 各跑同一批排序题，两边对照。

> 说明：本文只讲事件循环机制本身。具体的面试排序题解析（`async1/async2` 那一类）已经在另一篇里逐行拆过，见文末[相关阅读](#相关阅读)。

<!-- more -->

## 一、为什么需要事件循环

JS 是单线程的——同一时刻只有一条执行栈在跑代码。这带来一个致命问题：**如果一个任务要等 3 秒（比如等网络返回），这 3 秒里页面就没法点击、没法滚动、也没法渲染。**

解法不是让 JS 变成多线程，而是**把「等」这件事交出去**：

- 耗时操作（网络、定时器、文件读写）交给**宿主**（浏览器或 Node）去等
- JS 主线程继续往下跑
- 等宿主等完了，再把回调**塞回队列**，等主线程有空时取出来执行

所以「事件循环」这个循环，循环的其实是：**主线程从队列里取任务 → 执行 → 再取下一个**。

用一个办事窗口打比方：

- **主线程** = 窗口后面那个办事员，一次只能办一件
- **宏任务队** = 门口排号的普通队伍
- **微任务队** = 办事员手边的「加急件」托盘
- **宿主** = 后厨，帮你去跑那些要等的事（网络、定时器、I/O）

规矩只有一条：**每办完一个号（宏任务），先把加急件托盘清空，再叫下一个号。**

## 二、两条队：微任务和宏任务

| | 微任务（Microtask） | 宏任务（Task） |
| --- | --- | --- |
| 定位 | 当前这件事的**收尾** | **下一件事** |
| 常见来源 | `Promise.then/catch/finally`、`queueMicrotask`、`MutationObserver`（浏览器）、`process.nextTick`（Node） | 整个 `<script>`、`setTimeout`/`setInterval`、`MessageChannel`、UI 事件回调、Node 的 I/O 回调、`setImmediate`（Node） |
| 队列数量 | **一条**（先进先出） | **多条**（不同来源各排各的） |
| 执行时机 | 每个宏任务跑完后**全部清空** | 一次只取**一个** |
| 能插队吗 | ✅ 优先于所有宏任务 | ❌ 只能排队 |

一句话记法：**微任务是「这件事还没完」，宏任务是「下一件事」。**

注意宏任务队不是一条队——定时器、I/O、UI 事件各有各的队列，宿主决定先取哪条。这也是为什么「两个 `setTimeout` 谁先」有时说不准。

## 三、一轮循环长什么样

```
取一个宏任务
   ↓
跑完它的同步代码
   ↓
清空微任务队列（执行中新加的也一并清掉）
   ↓
浏览器：渲染（rAF / 重排 / 重绘）    Node：进入下一个阶段
   ↓
取下一个宏任务
```

前三条规矩，Node 和浏览器实测**完全一致**：

### 1. 同步代码先跑完

```bash
Node     | sync-1 > sync-2 > nextTick > promise-1 > queueMicrotask > promise-2 > timeout > setImmediate
浏览器   | sync-1 > sync-2 > promise-1 > queueMicrotask > promise-2 > rAF > timeout
```

### 2. 微任务队列会被**彻底**清空，包括执行过程中新加的

```bash
Node     | timer-start > timer-end > m1 > m2 > m1-nested
浏览器   | timer-start > timer-end > m1 > m2 > m1-nested
```

`m1-nested` 是在 `m1` 执行时才新建的微任务，它**没有被打发到下一轮**，而是在本轮就被执行了。**这就是「清空」二字的分量：清到队列真的空为止。**

### 3. 是「每个宏任务之后」清空，不是「所有定时器跑完」才清空

```bash
Node     | t1 > t1-micro > t2 > t2-micro
浏览器   | t1 > t1-micro > t2 > t2-micro
```

两个定时器各自排了一个微任务，结果是 `t1 → t1-micro → t2 → t2-micro`：**微任务插在了两个宏任务中间。** 这条最容易背错成「先把所有宏任务跑完」。

## 四、`await` 后面到底排在哪

实测（两边完全一致）：

```bash
async-start > after-await-1 > then-outside > after-await-2
```

对应代码：

```js
(async () => {
  o4.push('async-start');
  await null;
  o4.push('after-await-1');   // 第一个 await 之后
  await null;
  o4.push('after-await-2');   // 第二个 await 之后
})();
Promise.resolve().then(() => o4.push('then-outside'));
```

白话翻译：

1. `async` 函数**同步**开始跑，打印 `async-start`
2. 遇到 `await`，把「后面的代码」挂到微任务队，回到外面继续跑同步代码
3. 外面那句 `.then` 也入队了
4. 同步跑完，开始清微任务：先 `after-await-1`，再 `then-outside`
5. `after-await-1` 里面又遇到第二个 `await`，于是 `after-await-2` **再次入队**——排在最后

**排序题的关键从来不是「谁先创建」，而是「谁先入队」。** 记住这一句，比背十道题管用。

## 五、浏览器多了一步「渲染」

```bash
浏览器 | sync > micro > rAF > rAF->micro > timeout
```

三点结论：

1. **`requestAnimationFrame` 既不是宏任务也不是微任务**，它挂在渲染环节上，位置在微任务清空之后、下一个宏任务之前
2. **rAF 回调里新加的微任务，在 `timeout` 之前就执行了**（`rAF->micro` 排在 `timeout` 前面）——rAF 回调结束时会清一次微任务
3. 所以：**在微任务里改 DOM，赶得上本次渲染；在 `setTimeout` 里改，就晚了一帧**

> 注意：`rAF` 和 `setTimeout` 谁先，取决于浏览器的调度时机（定时器到期与渲染机会谁先到），**不是规范保证的固定顺序**。本次实测是 rAF 在前，别把它当定律。

顺带一个常见误区：`rAF` 里的 DOM 改动会赶在**本次**绘制前生效，这是它的价值；想「等 DOM 更新完再读」，用微任务（Vue 的 `$nextTick` 就是干这个的）。

## 六、Node 和浏览器不是同一套循环

这是最值得单独拎出来的一节。实测对照：

| | 浏览器 | Node |
| --- | --- | --- |
| `setImmediate` | **不存在**（实测 `false`） | 存在 |
| `process.nextTick` | **不存在**（实测 `false`） | 存在，且**优先于所有 Promise 微任务** |
| 微任务清空时机 | 每个宏任务之后 | 每个宏任务回调之后（实测 `t1 > t1-micro > t2 > t2-micro`） |
| I/O 回调里 `setImmediate` vs `setTimeout` | — | **`setImmediate` 先**（实测 `io->immediate > io->timeout`） |
| 主模块里 `setTimeout` vs `setImmediate` | — | **不确定**（本次实测 `main-timeout` 先） |

### `nextTick` 的两个实测细节

**细节一：同步阶段入队的 `nextTick` 有绝对优先权**

```bash
T1 | sync-1 > sync-2 > nextTick > promise-1 > queueMicrotask > promise-2 > ...
```

`nextTick` 排在所有 Promise 微任务之前——Node 里 `nextTick` 有自己一条队，排在微任务队前面。

**细节二（反直觉）：`nextTick` 不是任何时候都能插队**

```bash
T10 | n1 > n1->nextTick > p1 > n1->promise > p1->promise > p1->nextTick
```

看最后三个：`n1->promise`、`p1->promise` 都在微任务队里，而 `p1->nextTick` 明明是 nextTick，**却排在它们后面**。

原因：`p1->nextTick` 是在**微任务清空过程中**才入队的。Node 只在「每一轮清空开始之前」给 nextTick 优先权；一旦开始清微任务，新来的 nextTick 就不再插队了。

白话：**nextTick 的优先权只在「开门前」有效，开门之后进来的加急件也得排队。**

### Node 的阶段（简述）

Node 的循环按阶段推进：`timers`（定时器）→ `pending callbacks` → `poll`（I/O）→ `check`（`setImmediate`）→ `close callbacks`。

这解释了实测的 `io-callback > io->immediate > io->timeout`：I/O 回调在 `poll` 阶段执行，出来立刻进 `check` 阶段，所以 `setImmediate` 赢；而 `setTimeout` 要等下一轮的 `timers`。

> 说明：本次只实测了 `poll → check` 这条路径，**没有逐个阶段验证**，所以这里只给结构，不给每阶段的实测数据。

## 七、「0 毫秒」不是「立刻」：延迟钳制

### Node 侧

```bash
T9 嵌套 10 层 setTimeout(0) 累计 | 27.76ms
```

平均每层约 2.8ms。Node 会把小于 1ms 的 delay 钳制成 1ms（官方文档行为），实测比 1ms 更长，是因为还叠加了调度和回调执行开销。

### 浏览器侧（累计耗时，单位 ms）

```bash
C7 | 16.8, 20.4, 21.1, 21.1, 21.1, 21.1, 26.0, 31.0, 37.0, 42.1, 48.3, 52.5
```

看相邻两层的间隔：从第 7 层起稳定在 **4.2 ~ 6.2ms**——这正是「嵌套超过 5 层后，最小延迟被钳制到约 4ms」的实证。前几层间隔更短、甚至接近 0，是因为那几个回调被浏览器放在同一批里处理；第一层 16.8ms 还额外包含了页面里另一个测试（20 万微任务）的占用。

### 而 `MessageChannel` 完全绕开这个钳制

```bash
C8 | 100 轮 MessageChannel        | 1.0ms
C8 | 100 轮 嵌套 setTimeout(0)     | 500.2ms
```

**相差约 500 倍。** 两者都是宏任务，但 `MessageChannel` 的消息不受 4ms 钳制。

这就是那条著名工程经验的确切实证：**分片让出主线程要用 `MessageChannel`，不要用 `setTimeout(0)`。**

## 八、微任务饥饿：为什么页面会「卡死但定时器不跑」

两边实测结果一致：

```bash
Node   | 定时器触发时已执行的微任务数 = 200000（上限 200000）
浏览器 | 定时器触发时已执行的微任务数 = 200000（上限 200000）
```

微任务链自我追加 20 万次，**定时器回调执行时，20 万个微任务已经全部跑完**——定时器一次都没插进来。

白话：**微任务队是插队队，只要它不断有新任务进来，宏任务就永远轮不到。** 定时器、点击事件、渲染，全部饿死。

工程后果很直接：**在 `then` 或 `queueMicrotask` 里递归自己，页面会假死。** 正确的做法是把递归改成宏任务（`setTimeout` / `MessageChannel`），或者干脆改写成循环。

## 九、四个最常见的误解

1. **「微任务优先于宏任务」——不精确。** 准确说法是：每个宏任务跑完后，先把微任务队列清空，再取下一个宏任务。微任务并没有「抢在宏任务前面」，它是**插在两个宏任务之间**。
2. **「`setTimeout(fn, 0)` 是立刻执行」——错。** 它是「1ms（Node）/ 嵌套 5 层后约 4ms（浏览器）之后的宏任务」。
3. **「Promise 是异步的」——错。** `new Promise(executor)` 的 `executor` 是**同步**执行的，只有 `.then` 的回调才是微任务。
4. **「`await` 后面是微任务，所以一定最先」——错。** 微任务按**入队顺序**执行，`await` 的恢复回调可能比别的 `.then` 入队更晚（第四节实测）。

## 十、工程建议

1. **要「本轮结束前、DOM 更新后」就做** → 用微任务（`Promise.then` / `queueMicrotask` / Vue 的 `$nextTick`）
2. **要让出主线程** → 用 `MessageChannel`（实测快约 500 倍），别用 `setTimeout(0)`
3. **不要在微任务里递归自己** → 会饿死定时器、渲染和点击
4. **长任务切片 + 状态机** → 切片的正确性靠状态机，不要靠计时器判断「跑完了没」
5. **真要并行** → 用 Worker。事件循环救不了 CPU 密集型任务，它只能帮你「别堵住」
6. **排查顺序问题** → 先画两条队、标出每个回调的**入队时刻**，比背结论快得多

## 十一、面试怎么答

**第一层：一轮循环。** 取一个宏任务 → 跑完同步代码 → 清空微任务队列（含执行中新加的）→ 浏览器做渲染 → 取下一个宏任务。

**第二层：分类。** 微任务：`Promise.then/catch/finally`、`queueMicrotask`、`MutationObserver`、Node 的 `process.nextTick`；宏任务：整个 `<script>`、`setTimeout`/`setInterval`、`MessageChannel`、UI 事件、Node 的 I/O 回调与 `setImmediate`；`rAF` 两者都不是，挂在渲染环节。

**第三层：差异与实战。** Node 比浏览器多 `nextTick`（优先于 Promise 微任务，但只在每轮清空开始前有效）和 `setImmediate`（`check` 阶段，I/O 回调里必然先于 `setTimeout`）；浏览器多一步渲染，`rAF` 挂在这里。再补两句：嵌套 5 层后 `setTimeout(0)` 被钳到约 4ms，所以分片用 `MessageChannel`；微任务递归会饿死宏任务。这两句通常能直接拉开差距。

## 相关阅读

- [2026 年春-前端面试（一）](/2026/120416877.html) —— 事件循环的面试向答法，含 `async1/async2` 排序题逐行解析与「入队时刻」判据
- [网页从请求到渲染：十一个阶段、十一组实测与一份可复现的耗时清单](/2026/120411296.html) —— 事件循环与渲染管线的关系，`MutationObserver` 属于微任务
- [前端性能优化](/2026/120611055.html) —— `MessageChannel` 与 `setTimeout(0)` 分片的实测对比
- [JS 数组常见去重方法](/2026/120560471.html) —— 百万级数据分片时两种调度方式的每片开销实测
- [个人面试记录二](/2021/121522883.html) —— 宏任务与微任务的清单整理

> 本文所有数据均来自本机真实运行：Node `v18.19.0` 与 HeadlessChrome `158.0.0.0`，探针脚本未入库。
> 分类清单（`MutationObserver`、`requestIdleCallback`、UI 事件）依据规范与运行时行为整理，**本次未逐个实测其触发时机**。
> 未测项（故不下结论）：Node 六个阶段的逐阶段验证、Worker 内的循环、`requestIdleCallback`、Safari / Firefox 下的差异、`rAF` 与 `setTimeout` 的稳定先后关系。
