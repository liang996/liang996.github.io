---
title: 批量请求失败只弹一个 Toast：聚合、去重与重试的实测拆解
top: false
img: /medias/featureimages/24.jpg
toc: true
mathjax: false
summary: >-
  一个页面并发二十个请求，接口全挂，用户看到二十条 Toast 叠在一起——这是拦截器写法的必然结果。
  本文用浏览器实测台把「朴素写法弹几条、Promise.all 会不会取消其它请求、in-flight 去重能省几条、退避重试要几轮」
  跑成真实数字，然后给出一套按批次收口的错误提示方案。
tags:
  - 网络请求
  - 工程实践
  - 前端面试
categories:
  - 前端面试
abbrlink: 28037
date: 2026-12-08 09:00:00
updated: 2026-12-08 09:00:00
password:
---

**先给结论**：一个请求失败对应一个 Toast，是「请求层直接弹提示」这种写法必然带来的后果——它没有批次的概念。正确做法是把提示从请求层拿走，交给一个按批次收口的错误聚合器：同一轮并发只汇总一次，同一种错误只保留一条，能自愈的先重试，不能自愈的合并成一句「N 项加载失败，点击重试」。另外要记住一点，`Promise.all` 第一个失败就返回，但**其它请求一个都不会被取消**，所以「弹一条」是 UI 层的事，不是并发控制层能顺手解决的。

> 面试里最常见的答法是：「用一个标志位，第一个错误弹 Toast，后面的忽略，几百毫秒后重置。」
> 这个答案方向对，但经不起追问。标志位加定时器重置，本质是「时间窗口聚合」，它有两个致命问题：
> 一是窗口结束前到底来几条不知道，二十条挤在 44 毫秒内到达和散在四秒内到达，聚合结果完全不同；
> 二是它会吞掉不同类别的错误——网络断开、登录过期、单个业务码错误被压成同一条，用户看到的提示就失去了意义。
> 真正的收口点是「批次边界」：这一批请求全部 settled 之后统一汇总，而不是靠一个猜测的时间窗。

说明一下我搭了什么：一个 Node 脚本 `toast-lab.js`（监听 127.0.0.1:5458）提供六个页面，服务端 `/fail` 恒定返回 500、`/dup` 延迟 120ms 返回 200、`/flaky` 前两次 500 第三次 200，并且**在服务端统计每一组真实收到的请求次数**；驱动脚本 `toast-run.js` 用 headless Chrome 打开页面并把结果回传。运行环境 Node v18.19.0、Chrome 158，每页 20 个并发请求。

```bash
【朴素写法 T1】toasts=20 条，第一条出现在 44ms，sent=20，fail=20，服务端收到 20 次
【all 行为 T2 】Promise.all 首个错误 err=HTTP 500，但服务端仍然收到全部 20 次请求 —— 没有取消
【all 行为 T2 】unhandledrejection=0，因为我在 then 的第二个参数里处理了失败
【allSettled T3】rejected=20，fulfilled=0，sent=20 —— 批次边界清晰，可以直接汇总
【聚合写法 T4 】toasts=1 条，failCount=20 —— 二十条失败只弹一条，文案里带上数量
【合并去重 T5 】sent=1，results=20，服务端只收到 1 次 —— 二十个调用方共享一条 in-flight 请求
【退避重试 T6 】服务端 3 次命中（2 次失败 + 1 次成功），前端 tries=2，总耗时 1239ms
【对照】      T1 与 T4 服务端都是 20 次 —— 少弹 Toast 不等于少发请求，这是两件事
```

**最反直觉的是** T2 这一条：`Promise.all` 在第一个请求失败时就 reject 了，页面逻辑已经往下走了，可服务端还是老老实实收到了 20 次请求。也就是说，**「我已经用 all 提前结束了」和「我把无用的请求停掉了」之间隔着一个 AbortController**。这一点的实践后果是：批量失败时后端仍然被打满、带宽仍然被消耗、埋点里仍然有 20 条失败记录，而 UI 上你只弹了一条，于是所有人都以为「只失败了一个」。取消、聚合、告警这三件事必须分别做，不能指望一个 `Promise.all` 全包。

> 本文范围：并发请求的错误聚合与提示，以及请求合并、重试退避的实测行为。
> 本文未实测：真实网关在雪崩时的限流表现、HTTP/2 多路复用对并发上限的影响、以及各 UI 组件库 Toast 实现的差异。
> 文中的时间数字（44ms、1239ms 等）是本机回环地址下的量级，只用于说明相对关系，不能当成线上参考值。

<!-- more -->

## 一、先把三种「批量失败」分开

它们看起来一样，解法完全不同：

| 类型 | 场景 | 特征 | 正解 |
| --- | --- | --- | --- |
| 批次型 | 首屏同时打五六个接口 | 同一时刻发起、同一时刻失败 | 按批次汇总成一条 |
| 雪崩型 | 后端挂了，全站所有接口都 500 | 跨页面持续失败 | 熔断 + 全局状态页，不弹业务 Toast |
| 重复型 | 用户连点、组件重复挂载 | 同一个 key 请求发了很多次 | in-flight 去重，从源头减少 |

**判断依据是「失败的键是否相同」**。同一次会话里 20 个不同接口同时挂，和同一个接口被点出 20 次，处理方式差一个数量级。很多人把三者都交给「节流」解决，结果该合并的没合并、该熔断的在刷屏。

T1 到 T5 这几个实验覆盖的是第一种和第三种，第二种（熔断）我在 [页面请求接口大规模并发白话拆解](/2026/120448621.html) 里从并发调度角度展开过，本文只讲它在提示层该怎么表现。

### 本节速查

| 看到什么 | 属于哪种 | 先做什么 |
| --- | --- | --- |
| 一个页面内多个接口同时红 | 批次型 | 汇总成一条 |
| 全站持续 500 | 雪崩型 | 熔断，进降级态 |
| 同一个接口重复失败 | 重复型 | 请求合并 |

## 二、朴素写法实测：二十条 Toast

最常见的写法是把提示塞在响应拦截器里：

```js
// 典型埋雷写法：请求层直接弹提示
instance.interceptors.response.use(
  res => res.data,
  err => {
    toast.error('请求失败：' + (err.response?.status || 'network'));   // 每个失败都弹
    return Promise.reject(err);
  }
);
```

T1 就是这种写法，页面里并发 20 个必然 500 的请求，回传结果：

```bash
【朴素写法 T1】toasts=20 条，第一条出现在 44ms，sent=20，fail=20，服务端收到 20 次
```

`firstMs=44` 这个数字很关键：**第一条 Toast 出现在 44 毫秒内，剩下 19 条几乎同时到达**。所以任何基于「弹完一条、等它消失、再弹下一条」的排队策略都是无效的——队列会在同一帧里被塞满 20 个元素，用户看到的效果要么是屏幕被叠成一坨，要么是排队排到十几秒后才轮到最后一条。

由此得出第一条设计原则：**提示层的输入必须是已经聚合过的结果，不能是原始错误流。** 拦截器里可以记录、可以上报，但不该直接 `toast.error`。

### 本节速查

| 现象 | 数据 | 结论 |
| --- | --- | --- |
| 二十个失败弹几条 | toasts=20 | 请求层不该弹提示 |
| 到达速度 | 首条 44ms | 排队策略无效 |
| 服务端代价 | 20 次 | 与弹几条无关 |

## 三、批次收口：把汇总点放在 allSettled 之后

替代做法只有一个核心：**等这一批全部 settled，再决定说什么。**

```js
// 首屏聚合加载：一次汇总
async function loadDashboard() {
  const tasks = [
    ['统计', getStats],
    ['图表', getCharts],
    ['列表', getList],
    ['待办', getTodos]
  ];
  const rs = await Promise.allSettled(tasks.map(([, fn]) => fn()));
  const failed = rs
    .map((r, i) => (r.status === 'rejected' ? tasks[i][0] : null))
    .filter(Boolean);

  if (failed.length) {
    notify('fail', failed);           // 交给聚合器，不是直接 toast
  }
  return rs.map(r => (r.status === 'fulfilled' ? r.value : null));
}
```

T3 验证了 `allSettled` 的行为，20 个全失败时 `rejected=20, fulfilled=0`，且 `unhandledrejection=0`——它内部已经消化了 rejection，不会污染全局错误监控。这一点比 `Promise.all` 加一堆 `catch` 干净得多。

批次收口的最大好处是**它天生知道总量**，所以能说出「三项加载失败」这种有信息量的话，而不是二十个一模一样的「请求失败」。

### 本节速查

| 做法 | 收益 |
| --- | --- |
| `allSettled` + 汇总 | 有总量、有名字、可重试 |
| 拦截器直接弹 | 无总量，只能刷屏 |
| `all` + 提前返回 | 拿不到剩余结果，别用于展示型请求 |

## 四、`Promise.all` 不会帮你省请求（实测）

T2 专门验证这件事：页面用 `Promise.all` 且不带单个 `catch`，第一个失败就进入 rejection 分支。

```bash
【all 行为 T2 】Promise.all 首个错误 err=HTTP 500，但服务端仍然收到全部 20 次请求 —— 没有取消
```

`Promise.all` 的语义是「不等了」，不是「不发了」。要真的停掉，必须显式取消：

```js
function fetchWithAbort(url, signal) {
  return fetch(url, { signal }).then(r => {
    if (!r.ok) throw new Error('HTTP ' + r.status);
    return r.json();
  });
}

const ac = new AbortController();
Promise.all([
  fetchWithAbort('/a', ac.signal),
  fetchWithAbort('/b', ac.signal)
]).catch(function (err) {
  ac.abort();                 // 让还没发出的 / 在途的同批请求真正终止
  notify('fail', [err]);
});
```

注意这里的顺序：`catch` 里先 `abort()` 再汇总，否则剩余请求已经跑完了，取消就没有意义。另外 `axios` 用的是 `signal`（新版本）或 `CancelToken`（旧版本），语义一样，**关键是取消动作要由批次发起方做，而不是由单个请求做**——单个请求不知道同批还有谁。

一句话记法：**聚合解决「说几次」，取消解决「发几次」，两件事不能互相替代。**

### 本节速查

| 想要什么 | 用什么 |
| --- | --- |
| 提前结束等待 | `Promise.all` |
| 拿到全部结果 | `Promise.allSettled` |
| 真的不发/停掉 | `AbortController.abort()` |

## 五、聚合器怎么写：单例 + 分类 + 计数

这是本文的中心实现。它做三件事：同分类合并、计数进文案、短时间内的重复调用只更新不新增。

```js
const store = new Map();          // key: kind|code -> { count, label, timer }

function notify(kind, errs) {
  const list = Array.isArray(errs) ? errs : [errs];
  list.forEach(function (e) {
    const key = kind + '|' + classify(e);         // 分类决定「算不算同一条」
    const it = store.get(key) || { count: 0, timer: null };
    it.count++;
    it.label = text(key, e);
    store.set(key, it);
    clearTimeout(it.timer);
    // 关键：同一 key 在窗口内只更新文案，不新增提示
    it.timer = setTimeout(function () {
      render(key, it);
      store.delete(key);
    }, 300);
  });
}

function classify(e) {
  if (e && e.name === 'AbortError') return 'abort';
  if (!navigator.onLine) return 'offline';
  const s = e && e.status;
  if (s === 401) return 'unauthorized';
  if (s === 403) return 'forbidden';
  if (s >= 500) return 'server';
  if (s >= 400) return 'biz';
  return 'network';
}
```

T4 用这套思路（每条失败累加计数、400ms 窗口内只维护一条 Toast 并更新文案）跑出来的结果：

```bash
【聚合写法 T4 】toasts=1 条，failCount=20 —— 二十条失败只弹一条
```

这里我要说清一个本文实验的局限：我的窗口是固定 400ms，因为实验里 20 个请求在几十毫秒内全部返回，窗口再短也够用。**线上真实场景里，如果失败散落在两三秒内（比如慢接口逐个超时），固定窗口就会裂成两三条 Toast。** 所以工程上要做的是双触发：窗口到期发一次，批次 `allSettled` 结束时强制 flush 一次，后者优先。这也回答了三节开头那个「时间窗不可靠」的问题——窗口只是兜底，批次边界才是主判据。

`classify` 里的分类为什么重要：`unauthorized` 和 `offline` 根本不该弹普通 Toast。401 要做的是静默续期或跳登录，把「未授权」弹二十次纯属打扰；offline 要弹的是全局横幅，因为它会影响后续所有操作，一条不够表达持续状态。

### 本节速查

| 分类 | 提示形态 |
| --- | --- |
| server / biz | 聚合 Toast，带数量 |
| unauthorized | 静默续期或跳登录，不弹 Toast |
| offline | 全局横幅（持续态） |
| abort | 完全不提示 |

## 六、请求合并：从源头把二十次变成一次

前面都是「失败了怎么说」，这一节是「怎么少发」。T5 让 20 个调用方在并发状态下请求同一个 key：

```js
const inflight = new Map();

function deduped(key, loader) {
  if (inflight.has(key)) return inflight.get(key);        // 复用同一条
  const p = loader().finally(() => inflight.delete(key));  // 结束即释放
  inflight.set(key, p);
  return p;
}

// 二十处组件都要用户信息，只发一条
const ps = [];
for (let i = 0; i < 20; i++) ps.push(deduped('user-info', () => get('/user')));
await Promise.all(ps);
```

实测：

```bash
【合并去重 T5 】sent=1，results=20，服务端只收到 1 次 —— 二十个调用方共享一条 in-flight 请求
```

`results=20` 说明 20 个调用方都拿到了同一个结果对象，没有谁被漏掉。两个必须注意的语义边界：

- 释放时机是 `finally`，不是 `then`。失败也要释放，否则一次失败会让这个 key 永久缓存住一个 rejected Promise，之后所有调用方都拿到同一个错误。
- 这只合并**并发**的相同请求，不合并先后发生的。用户点了两次按钮、隔两秒再刷一次，都是新请求。要合并那些需要显式的缓存层（带 TTL），而带 TTL 缓存又要小心「数据已变更但读到旧值」，这在 [React setState 怎么同步取值](/2026/120450649.html) 那类状态时效问题上是同一个坑的不同面。

### 本节速查

| 要点 | 写法 |
| --- | --- |
| 合并并发同 key | `Map` 存 Promise |
| 释放时机 | `finally`（失败也要释放） |
| 不合并先后 | 需要 TTL 缓存层 |

## 七、重试：把瞬时失败吃掉，但别把用户等死

T6 让 `/flaky` 前两次返回 500、第三次成功，前端做指数退避重试：

```js
function retry(fn, n, base) {
  return fn().catch(function (e) {
    if (n <= 0) throw e;
    const wait = base * Math.pow(2, n - 1) + Math.random() * 50;   // 加抖动，避免同时重试
    return new Promise(r => setTimeout(r, wait)).then(() => retry(fn, n - 1, base));
  });
}
```

实测：

```bash
【退避重试 T6 】服务端 3 次命中（2 次失败 + 1 次成功），前端 tries=2，总耗时 1239ms
```

这里我踩到一个自己代码的细节，值得说：前端计数 `tries=2` 而服务端是 3 次，因为我把计数放在了 `catch` 里，只统计失败次数。**统计口径不一致时，看板和日志会对不上账**——上线前要么统一成「总请求数」，要么明确字段名叫 `retryCount` 而不是 `tries`。

重试的三条硬边界，比写法更重要：

1. 只重试**幂等**操作。GET 可以，POST 下单默认不行——除非有服务端幂等键。
2. 不重试 4xx（除了 429 和个别 403 时序问题）。400 是「你请求错了」，重试一百次还是错。
3. 重试要计入同一个聚合器。否则一次批量失败触发了 20×3=60 次请求，用户看到的错误更多、更慢。

第 3 条是 T4 和 T6 结合起来才看得出来的：聚合窗口 300ms 必须大于重试一轮的间隔，否则你会先弹一条「失败」，三秒后又看到它自己好了。工程上更稳的做法是：**把重试放在 `notify` 之前**——重试全部用尽仍然失败，才进入聚合器。

### 本节速查

| 情况 | 处理 |
| --- | --- |
| 5xx / 网络错误 | 退避重试 2~3 次 |
| 4xx（非 429） | 直接失败，不重试 |
| 非幂等 POST | 无幂等键就不重试 |
| 重试用尽 | 才交给聚合器 |

## 八、Toast 组件层：单例、替换、可操作

聚合器只做决策，最终呈现还依赖 Toast 本身的行为。三个必须有的特性：

| 特性 | 为什么 |
| --- | --- |
| 同类替换而非叠加 | 文案更新为「共 20 条失败」，不是新增一条 |
| 上限保护 | 极端情况下最多同时显示 N 条，超出丢弃最旧 |
| 带操作项 | 「重试」比「知道了」有用一百倍 |

```js
// 带重试操作的聚合提示
function render(key, it) {
  toast.show(it.label, {
    duration: 6000,                     // 聚合后的信息量更大，停留久一点
    action: { text: '重试', fn: () => replay(key) }
  });
}
```

`replay` 依赖你把这一批请求的发起函数存下来（比如以路由或批次 id 为键），否则「重试」只能退化成 `location.reload()`——那会丢用户当前的表单状态和滚动位置，是很多人被忽略的体验损失。

另外一条经验：错误文案要能暴露排查信息但不吓用户。展示「网络异常，已为你重试 2 次」，点击展开或复制时才给状态码、请求 ID。**把 500 直接糊在屏幕上，用户只会截图发给你，而截图里没有你最需要的 traceId。**

### 本节速查

| 要求 | 做法 |
| --- | --- |
| 不叠加 | 同类替换文案 |
| 不失控 | 最大并发条数上限 |
| 有用 | 重试动作 + 批次保存 |

## 九、告警侧也要聚合

线上事故里还有一个对称问题：前端一次性发了二十条错误上报，监控平台被刷屏，真正的告警被淹掉。处理原则和用户提示一模一样——**同指纹、同时间窗、合并计数**。

```js
let buf = new Map();
function reportError(e) {
  const fp = fingerprint(e);            // message + 首个业务栈帧 + status
  const it = buf.get(fp) || { n: 0 };
  it.n++; buf.set(fp, it);
}
setInterval(function () {               // 定时批量发送，天然完成聚合
  if (buf.size) { send(buf); buf = new Map(); }
}, 5000);
```

上报里务必带上「同批次失败总数」和「页面标识」，这样在平台上看到的是「首页 dashboard 批次 20/6 失败」，而不是二十条独立事件。这直接关系到你能不能在三十秒内判断这是一次后端抖动还是全站故障。错误上报本身该在什么时机抓、抓什么字段，我在 [前端线上白屏排查](/2026/120732295.html) 第八节写过一套完整的最小上报代码。

### 本节速查

| 维度 | 合并键 |
| --- | --- |
| 用户提示 | kind + 错误分类 |
| 错误上报 | message + 栈指纹 + status |
| 额外必带 | 批次大小、页面标识、版本号 |

## 十、一套可以直接抄的收口顺序

把所有环节串起来，一个请求从发出到用户看见提示，顺序是固定的：

```bash
1. 发起前   相同 key 并发 -> 复用 in-flight（第六节）
2. 传输层   失败 -> 是否幂等且可重试 -> 退避重试（第七节）
3. 重试用尽 -> 交给聚合器，按分类归并（第五节）
4. 批次结束 强制 flush 一次，不等窗口
5. 展示     单例替换 + 计数 + 重试动作（第八节）
6. 上报     定时批量发送，带批次信息（第九节）
```

顺序错了就会出问题：把上报放在重试之前，一次故障会报出三倍错误；把展示放在批次之外，就回到二十条 Toast。

## 十一、收尾

这个话题面试里真正在考的不是 Toast 怎么写，而是三件事：你知不知道 `Promise.all` 不取消请求、你能不能把「时间窗聚合」和「批次收口」的差别讲清楚、以及你有没有把用户提示和监控上报当作两个独立的聚合链路。**能少弹几条是体验，能少发几条是成本，能把告警合并起来是排障效率**——三个层面都做到才算闭环。

相关：

- [页面请求接口大规模并发白话拆解](/2026/120448621.html)
- [React setState 怎么同步取值](/2026/120450649.html)
- [前端线上白屏排查](/2026/120732295.html)
- [前端常用缓存方法](/2021/022546100.html)
