---
title: JS 数组常见去重方法
top: false
img: /medias/featureimages/19.jpg
toc: true
mathjax: false
summary: >-
  数组去重大概是前端面试里最像「送分题」的一问：new Set
  一行搞定。但我把十种常见写法放在同一台机器上、用同一批边界用例跑了一遍，发现它们给出的答案长度都不一样——NaN、稀疏位、-0、原型链键名，每一个都能让某一种写法静默给出错误结果，而且不报错。至于性能，filter+indexOf
  的真实成本不是 O(n²)，而是 n 乘以独立值个数，重复率换一下能差出近千倍。
tags:
  - JavaScript
  - 性能优化
  - 前端面试
categories:
  - 前端面试
abbrlink: 60471
date: 2026-12-05 16:00:00
updated: 2026-12-05 16:00:00
password:
---

**先给结论**：数组去重没有「标准答案」，只有「先定规则再挑写法」。判等规则、保序要求、能不能改原数组这三件事先说清楚，剩下的 Set、Map、对象哈希、filter+indexOf、排序相邻，不过是同一套逻辑在不同容器上的五种投影。真要背，就背一句：**三套判等规则互不相同**——`new Set` 走 SameValueZero，`indexOf` 走 `===`，对象键走 ToString，它们对 NaN、-0、`0` 和 `'0'` 的判定结果全都不一样。

> 面试里最常见的答法是「用 Set 啊，`[...new Set(arr)]` 一行」，
> 然后被追问「为什么这行对 `[NaN, NaN]` 有效但对稀疏数组会多出一个 undefined」时卡住；
> 或者反过来背一段 `filter + indexOf`，被追问「这个是 O(n²) 吗」时点头，
> 再被追问「那数组里全是同一个值的时候它还是 O(n²) 吗」——这题真正的答案是「不是，它约等于 n 乘以独立值个数」，
> 我把这条曲线实测过，从 u=1 到 u=n 差了近千倍。

**说明一下我搭了什么**：为了把这篇文章里的每一个数字都落到地上，我用 Node 开了两套命令行探针（`dedup-edge.js` 系列三个脚本跑正确性，`dedup-perf.js` 加 `dedup-verify.js` 跑性能基准，另外单独写了个 `dedup-mem.js` 把每种方法的内存增量按进程隔开测），又在本地 5452 端口起了一个纯静态的浏览器实测台（`dedup-lab.js`，页面 D1~D7，带 COOP/COEP 头把 `performance.now()` 的精度恢复到 5 微秒，跑完自动把结果 POST 回服务端写日志）。下面是这批实测里我认为最能改变判断的一部分原始输出：

```bash
【判等】Set 与 Map 走 SameValueZero：NaN 等于自身、-0 与 0 算同一个键
        indexOf 与 === 走严格相等（NaN 失效）；includes 认 NaN；对象键走 ToString（0 和 '0' 会合并）
【长度分歧】[1,NaN,2,NaN,NaN] —— Set 版给 [1,NaN,2]；filter+indexOf 给 [1,2]，NaN 凭空消失
            filter+findIndex 同样给 [1,2]（与 indexOf 版同因）；sort+相邻版给长度 5，等于完全没去重
【-0】[...new Set([1,-0,0,-0])] 出来是 +0，Object.is 校验为 false；filter+indexOf 版会保留 -0
【稀疏】[1,<空洞>,3]：Set 版长度 3（空洞变 undefined）、filter+indexOf 长度 2、sort 版长度 3 但顺序乱了
【对象哈希】Object.keys({0:1,'0':2,true:3,'true':4}).length 就是 2（键名 ToString 后合并）；['constructor','toString'] 用 !m[x] 判重会被原型链吞成空数组
            换成 !m.hasOwnProperty(x) 又对 __proto__ 完全不去重，两种错法方向相反
【复杂度】n=20000 固定，独立值 u 依次取 1/10/100/1000/5000/10000/20000
          filter+indexOf = 0.167 / 1.055 / 8.193 / 39.526 / 78.806 / 158.216 ms，相差 947 倍
          成本约等于 n × u 的一半，而不是恒定的 n²
【二次曲线】全不同数组 n 从 2500 到 40000：2.507 / 9.909 / 39.358 / 157.489 / 631.619 ms，翻倍即四倍
【同规模对照】n=20000 全不同：filter+indexOf 157.489ms | Set+展开 1.226ms | 对象哈希 0.697ms
【百万级】100 万个整数：Set+展开 60.9ns/元素 | 对象哈希 30.0ns/元素 | sort+相邻 69.6ns/元素
【内存】100 万个数去成 50 万且结果活着：Set+展开 +3.8MB | 对象哈希 +8.8 | Map 版 +18.4 | sort 版 +12.1
【展开上限】arr.push(...a) 在 Node 125518 / Chromium 124642 个元素处抛 RangeError
            push.apply 同样崩，但 [...new Set(a)] 处理 100 万个元素毫无问题
【TypedArray】100 万个整数：Int32Array 排序后相邻去重 94.6ms，比 Set 的 383.5ms 快 4.05 倍，但 NaN 会被静默写成 0
【浏览器】100 万个数：主线程同步 40.2ms | 克隆喂 Worker 端到端 188.5ms（postMessage 阻塞主线程 77.4ms）
          transferable 105.9ms（阻塞 2.7ms）| setTimeout 分片 278.3ms | MessageChannel 分片 90.1ms
【真实占比】2 万行塞表格：去重 1.0ms、拼 HTML 2.3ms、innerHTML 插入 32.1ms、绘制 0.7ms，去重只占 3%
【反复去重】搜索联想 2 万候选：每次全量 new Set 611.7 微秒/次，增量 Set 1.5 微秒/次
```

**最反直觉的是**：`filter` 加 `indexOf` 这种「人人都知道慢」的写法，它的慢根本不来自「O(n²)」这个标签，而来自数组里独立值的个数。我把它在 u=1（两万个一模一样的数）的情况下测到 0.167 毫秒，比某些「优化过」的写法还快；而在 u=n 的情况下是 158 毫秒。也就是说，**同一个函数、同一个长度，换一种数据分布能差出近千倍**。第二反直觉的是那批静默错误：`filter+indexOf` 遇到 NaN 不是判等失败，是**直接把这个元素从结果里删掉**——不报错、类型对、长度变了，只有单测能救你。

> 本文的范围：只谈「一个数组，去掉重复的元素」这件事，以及它的对象数组变体（按某个 key 去重）。
> 不谈 lodash `uniqWith` 的内部实现、不谈 Immutable、不谈后端 SQL 的 `DISTINCT`。
> 明确未实测的部分：Node 20 与 22 上的同类数字（本文全部来自 Node v18.19.0）；
> 生产浏览器环境的真实帧率影响（我的浏览器数据来自自动化标签页，前台可见但非真实用户设备，移动端一律未实测）；
> 以及 `performance.memory` 在浏览器里的内存增量——那组数我测了，全是 0，本文会用 Node 侧的进程隔离数据代替并说明原因。
> 数组方法本身的清单与用法，在[前端 JS 常用的字符串、数组与对象方法清单](/2026/120442378.html)里已经列过，这篇只讲去重相关的行为差异。

<!-- more -->

## 一、先把「去重」拆成三个独立的问题

绝大多数关于去重的争论，都是把三个问题混在一起吵。你把它们拆开，选择就自动出来了。

**第一个问题是判等规则**：凭什么说两个元素「重复」？JavaScript 里至少并存四套规则：

```js
// 四套规则的差异，一次看完
const pairs = [
  [NaN, NaN],
  [-0, 0],
  [1, '1'],
  [1, 1n]
];

for (const [a, b] of pairs) {
  console.log(
    String(a) + ' vs ' + String(b),
    '| ===:', a === b,
    '| Object.is:', Object.is(a, b),
    '| Set.size:', new Set([a, b]).size,
    '| Map.size:', new Map([[a, 1], [b, 2]]).size,
    '| 对象键:', Object.keys({ [a]: 1, [b]: 2 }).length,
    '| indexOf:', [a].indexOf(b)
  );
}
```

实测输出（Node v18.19.0，浏览器里除 `1n` 那行的对象键列外完全一致）：

```
NaN vs NaN   | ===: false | Object.is: true  | Set.size: 1 | Map.size: 1 | 对象键: 1 | indexOf: -1
-0 vs 0      | ===: true  | Object.is: false | Set.size: 1 | Map.size: 1 | 对象键: 1 | indexOf: 0
1 vs 1       | ===: false | Object.is: false | Set.size: 2 | Map.size: 2 | 对象键: 1 | indexOf: -1
1 vs '1'     | ===: false | ...              | Set.size: 2 | 对象键: 1                        ← 键名 ToString 后碰撞
```

`===` 和 `Object.is` 在 NaN 和 -0 上刚好错开，`Set`/`Map` 用的第三种叫 SameValueZero（等价于 `===` 但把 NaN 视为等于自身，且不管 -0），而对象键用的是第四种——`ToPropertyKey`，也就是先 ToString。所以 `{ [1]: 'a', ['1']: 'b' }` 只有一个键。这就是为什么「对象当哈希表」的写法会在这四个地方全部给出与 Set 不同的答案。

**第二个问题是保不保序**：结果要不要保持第一次出现的相对顺序。`Set`、`Map`、`filter`、`reduce` 都保序；`sort` + 相邻比较**天生不保序**，它给的是「排序后的顺序」。这条看着像废话，但它是一个真实的分水岭——去重之后的数组如果会被当成「最近使用列表」或者日志流来渲染，排序版就把业务语义改掉了。

顺带一个我实测时才注意到的小陷阱：对象版本 `{}` 哈希表也**不保序**。`Object.keys` 会把整数形态的键提前并按数值升序排：

```js
const m = {};
const out = [];
for (const x of ['b', 2, 'a', 10, 1]) if (!m[x]) { m[x] = 1; out.push(x); }
console.log(Object.keys(m)); // ["1","2","10","b","a"]  ← 不是插入顺序
console.log(out.join(','));  // b,2,a,10,1              ← 结果数组保序，但键对象已经不保序了
```

结果数组本身是按 push 顺序的，所以这一条通常不影响去重结果；但如果你顺手拿 `Object.keys(m)` 当返回值——也就是很多人写的 `return Object.keys(map)`——顺序就悄悄变了，而且元素全变成了字符串。

**第三个问题是能不能改原数组**。实测：

```
输入 [3,1,3,2,1]
  [...new Set(arr)]        -> 1,3,2   原数组仍是 3,1,3,2,1   未改动
  arr.filter(...)          -> 1,3,2   原数组仍是 3,1,3,2,1   未改动
  arr.sort() 后相邻比较     -> 1,2,3   *** 原数组被排成了 1,1,2,3,3 ***
  倒序 splice 原地版        -> 原地变成 3,1,2  *** 原数组被改 ***
```

`sort` 是原地排序，所以「sort 一遍再扫相邻」这套看似 O(n log n) 的优化，副作用是把调用方的数组给洗了。要么先 `slice()`，要么接受副作用并在函数名里写清楚（比如叫 `dedupeMutating`）。我在[复杂表单状态管理组件的设计思路](/2026/120548727.html)里反复强调「谁持有数据」，这里是同一件事：一个会改入参的工具函数，在表单场景里能直接把用户正在编辑的数组顺序打乱。

### 十种写法的清单

下面这张表是我这次要逐条实测的十种实现，也是日常代码里能见到的全部主流写法。复杂度那一列我先按教科书口径写，第五节会用数字把其中几条修正掉。

| 写法 | 判等 | 保序 | 改原数组 | 复杂度 | 能处理对象吗 |
| --- | --- | --- | --- | --- | --- |
| `[...new Set(arr)]` | SameValueZero | 是 | 否 | O(n) | 按引用 |
| `Array.from(new Set(arr))` | 同上 | 是 | 否 | O(n) | 按引用 |
| `for` + `Set.has/add` | 同上 | 是 | 否 | O(n) | 按引用 |
| `reduce` + `Set` | 同上 | 是 | 否 | O(n) | 按引用 |
| 对象哈希 `Object.create(null)` | ToString | 见上文陷阱 | 否 | O(n) | 全部变字符串键 |
| `Map` 哈希 | SameValueZero | 是 | 否 | O(n) | 按引用，可作键 |
| `filter` + `indexOf` | `===` | 是 | 否 | 约 O(n·u) | 按引用 |
| `filter` + `findIndex` | `===`（回调） | 是 | 否 | 约 O(n·u) | 按引用 |
| `reduce` + `includes` | SameValueZero | 是 | 否 | 约 O(n·u) | 按引用 |
| `sort` + 相邻比较 | `!==` | **否** | **是** | O(n log n) | 会 ToString 比较 |

顺带把「循环里 push 到结果数组 + `includes` 判重」和「倒序 splice 原地版」也算进探针集合里跑过，行为分别和 `reduce+includes`、`sort+相邻` 同类，前者不改原数组、后者改。数组的基础遍历与增删改查写法，在[js 遍历数组及对数组进行增删改查方法汇总](/2020/102142099.html)里已经写过，这里不重复。

### 本节速查

| 你要定的事 | 选项 | 不定的后果 |
| --- | --- | --- |
| 判等规则 | `===` / `Object.is` / SameValueZero / ToString | NaN、-0、`0` 与 `'0'`、`1` 与 `1n` 四组输入上四种结果 |
| 是否保序 | 保序 / 排序序 | 「最近使用列表」变成「字典序列表」 |
| 是否改原数组 | 纯函数 / 原地 | 调用方的数组被悄悄洗掉顺序 |
| 元素类型 | 原始值 / 对象引用 | 对象一律按引用比，`{id:1}` 写两次就是两条 |

一句话：先回答「我这三项各选什么」，再去挑写法。选项组合确定了，可选实现往往只剩一两个，不存在「最优写法」。

## 二、边界用例：同一份数据，十种写法给出四种长度

这是我这次实测收获最大的一节。我准备了 13 个边界用例，十种实现逐个跑，把输出原样贴下来。以下全部是原始输出，没有加工。

### 2.1 NaN：三种不同的错法

```js
const arr = [1, NaN, 2, NaN, NaN];   // 3 个 NaN
```

| 实现 | 输出 | 长度 | 判定 |
| --- | --- | --- | --- |
| `[...new Set(arr)]` | `[1, NaN, 2]` | 3 | 正确 |
| `Map` 键哈希 | `[1, NaN, 2]` | 3 | 正确 |
| `reduce` + `includes` | `[1, NaN, 2]` | 3 | 正确 |
| `for` + `Set.has/add` | `[1, NaN, 2]` | 3 | 正确 |
| `filter` + `indexOf` | `[1, 2]` | **2** | NaN 被静默删除 |
| `filter` + `findIndex` | `[1, 2]` | **2** | NaN 被静默删除（同因） |
| `sort` + 相邻 `!==` | 5 个元素 | **5** | 完全没去重 |

把上面这张表变成可复跑的断言，以后改代码时直接跑一遍：

```js
// 2.1 论证：同一份输入，四种写法三种长度，全部用断言钉死
const arr = [1, NaN, 2, NaN, NaN];

const bySet = [...new Set(arr)];
const byIndexOf = arr.filter((x, i, a) => a.indexOf(x) === i);
const byFindIndex = arr.filter((x, i, a) => a.findIndex(y => y === x) === i);
const bySort = (() => {
  const s = arr.slice().sort();
  return s.filter((x, i) => i === 0 || x !== s[i - 1]);
})();

console.assert(bySet.length === 3, 'Set 应保留一个 NaN');
console.assert(byIndexOf.length === 2, 'indexOf 版会把 NaN 全部删掉');
console.assert(byFindIndex.length === 2, 'findIndex 版同样把 NaN 全部删掉');
console.assert(bySort.length === 5, 'sort 相邻版把 NaN 全留下');

// 根因只有一条：=== 认不出 NaN
console.assert([NaN].indexOf(NaN) === -1, 'indexOf 内部用 ===，认不出 NaN');
console.assert((NaN === NaN) === false, '=== 认不出 NaN');
console.assert(arr.findIndex(y => y === NaN) === -1, '回调里写 === 的 findIndex 同样认不出');
console.assert([NaN].includes(NaN) === true, 'includes 用 SameValueZero，认 NaN');
console.assert(new Set([NaN, NaN]).size === 1, 'Set 同样认 NaN');
```

三种错法可以归成两个方向，这是我最想强调的一点：

- `filter` + `indexOf` 的写法是 `a.indexOf(x) === i`。对 NaN 来说 `indexOf` 永远返回 `-1`（因为它内部用 `===`），于是**所有 NaN 都被判为「不是第一次出现」而被丢弃**。注意它不是「没去掉重复」，是「把这一类元素整个删了」——输入三个 NaN，输出零个 NaN，长度从 5 变成 2。这种错误在日志里看不出来，只能靠断言长度发现。
- `filter` + `findIndex` 的写法是 `a.findIndex(y => y === x) === i`。回调里用 `===`，NaN 和谁都不等，`findIndex` 返回 `-1`，**永远不等于 `i`，判定为 false，于是所有 NaN 同样被丢弃**——和 `indexOf` 版同因、同结果（长度 2），只是慢一点。这一条我一开始凭直觉写成了「全部保留」，是断言脚本纠正了我：`-1 !== i` 意味着被 filter 掉，不是被留下。
- `sort` + 相邻比较用 `s[i] !== s[i-1]`。`NaN !== NaN` 成立，所以三个相邻的 NaN 全部保留——这才是「完全没去重」的那一个。

`includes` 是唯一一个「额外认 NaN」的查找方法（它内部用 SameValueZero），所以 `reduce + includes` 版恰好是对的。但这属于巧合：你把 `includes` 换成 `indexOf !== -1`，同一个函数立刻变错。

### 2.2 稀疏数组：长度都能不一样

```js
const arr = [1, , 3];          // index 1 是空洞，不是 undefined
console.log(arr.length);       // 3
console.log(1 in arr);         // false
```

实测：

```
[...new Set(arr)]        -> [1, undefined, 3]   len=3   空洞被读成 undefined 并保留
mapHash(arr)             -> [1, undefined, 3]   len=3
arr.filter(x => a.indexOf(x) === i)  -> [1, 3]  len=2   回调根本不会在空洞上触发
arr.reduce((r,x)=>(...includes...))  -> [1, 3]  len=2   同上，reduce 也跳过空洞
sort + 相邻               -> [1, 3, undefined]   len=3   顺序乱了
```

`filter`、`reduce`、`forEach`、`map` 都跳过空洞位（这是规范里 `HasProperty` 的行为），而 `Set` 的构造函数走的是迭代器，迭代器会把空洞读成 `undefined`。**结果长度直接差 1**。如果这个数组来自 `new Array(n)` 或者被 `delete` 过元素，去重之后你可能少了一个元素，也可能多一个 `undefined`。

同样用断言把「空洞不是 `undefined` 元素」这件事钉死：

```js
// 2.2 论证：空洞与 undefined 是两回事，且回调类方法会跳过它
const sparse = [1, , 3];
console.assert(sparse.length === 3, 'length 仍是 3');
console.assert((1 in sparse) === false, 'index 1 不存在，是空洞');
console.assert(sparse[1] === undefined, '读出来是 undefined，但它不是 undefined 元素');

// Set 走迭代器：空洞被读成 undefined 并保留
console.assert([...new Set(sparse)].length === 3, 'Set 版长度 3');

// filter / reduce 走 HasProperty：回调不会在空洞上触发
let calls = 0;
sparse.filter(x => { calls++; return true; });
console.assert(calls === 2, 'filter 只回调 2 次，空洞被跳过');
console.assert(sparse.reduce(n => n + 1, 0) === 2, 'reduce 同样跳过空洞');

// 极端情况：全空洞数组
console.assert([, , ,].length === 3, '三个空洞');
console.assert(new Set([, , ,]).size === 1, 'Set 只留一个 undefined');
```

再补一个更极端的：`[, , ,]`（只有空洞）。`sort` 版本给出长度 3 的空洞数组，其余所有写法给出长度 1。

### 2.3 -0：Set 会把它规范化成 +0

```js
const r = [...new Set([1, -0, 0, -0])];
console.log(r);                    // [ 1, 0 ]
console.log(Object.is(r[1], -0));  // false   ← 负号丢了
```

这是 V8 的实际行为，我在 Chromium 页面和 Node v18 上各验了一遍，结论一致（浏览器侧 `D7` 页的 `_setMinus0` 断言为 `false`）。SameValueZero 把 -0 和 0 判为同一个键，而 V8 在 Set 内部存储时选了 +0。

把符号这件事用断言和 `1 / x` 一起验证（`1 / +0` 得 `Infinity`，`1 / -0` 得 `-Infinity`）：

```js
// 2.3 论证：长度相同，但保留下来的零的符号不同
const src = [1, -0, 0, -0];
const bySet = [...new Set(src)];
const byIdx = src.filter((x, i, a) => a.indexOf(x) === i);

console.assert(bySet.length === 2 && byIdx.length === 2, '两者长度都是 2');
console.assert(Object.is(bySet[1], -0) === false, 'Set 版把 -0 规范化成 +0');
console.assert(Object.is(byIdx[1], -0) === true, 'filter+indexOf 版原样保留 -0');
console.assert(1 / bySet[1] === Infinity, '用 1/x 验符号：+0');
console.assert(1 / byIdx[1] === -Infinity, '用 1/x 验符号：-0');

// 判等规则本身就不一致：=== 说相等，Object.is 说不等
console.assert((-0 === 0) === true, '=== 认为 -0 与 0 相等');
console.assert(Object.is(-0, 0) === false, 'Object.is 认为不相等');
console.assert(new Set([-0, 0]).size === 1, 'SameValueZero 也不区分 -0');
```

对比 `filter + indexOf` 版：因为 `-0 === 0` 成立，`indexOf` 能找到，所以第一次出现的 `-0` **原样保留**，输出是 `[1, -0]`。

也就是说：**同一个输入，两种写法不仅长度可能不同，保留下来的那个零的符号也不同**。如果你的业务对 -0 敏感（比如做坐标、法线、方向角的序列化，`JSON.stringify(-0)` 会给出 `"0"`，而某些二进制协议里符号位是有意义的），那 `[...new Set()]` 和 `filter+indexOf` 不是等价替换。

### 2.4 混合类型与对象

```js
[0, '0', 1, '1', 2]
  Set 版        -> [0, '0', 1, '1', 2]  长度 5，正确（数字与字符串不等）
  对象哈希版     -> [0, 1, 2]            长度 3，'0' 和 0 被键名合并吃掉了

[true, 'true', false, 'false', 1, '1']
  Set 版        -> 6 个，正确
  对象哈希版     -> [true, false, 1]      3 个

[{id:1}, {id:1}, {id:2}]
  Set 版        -> 3 个（两个 {id:1} 是不同引用，本来就该保留）
  对象哈希版     -> 1 个  ← 三个对象的键名都是 'object Object'，全被当成重复
```

最后一行是最危险的一行：`[{id:1},{id:1},{id:2}]` 在对象哈希版里返回长度 1，也就是**把整个列表压成一条**，而且看起来「跑通了、没有报错、结果还是个数组」。第八节会给对象数组的正确做法。

`Symbol` 是反向的情况：`new Set([Symbol('a'), Symbol('a')]).size` 是 2（两个 Symbol 永远不等），但拿它当对象键会 **抛 TypeError**（Symbol 不能隐式 ToString）。所以对象哈希版遇到 Symbol 直接崩，Set 版正常工作。

### 2.5 Array.from 的第二参数，和 Set 没有 filter

```js
Array.from(new Set([1, 2, 2]), x => x * 2)   // [2, 4]
[...new Set([1, 2, 2])].map(x => x * 2)      // [2, 4]  等价，少一次中间数组
typeof new Set([1]).filter                      // undefined  ← Set 没有 filter
```

`Array.from(set, fn)` 值得记住，因为「去重后立刻转换」是很常见的链路，少一个中间数组。而 `Set` 上没有 `filter`/`map`/`reduce`，写完 `new Set` 想链式 `.filter` 会直接 TypeError。

`new Set` 还能吃字符串：`new Set('aab')` 得到 `{'a','b'}`，因为字符串可迭代。所以 `Set` 版去重对 `'aab'` 这种非数组入参会**静默地按字符处理**而不是报错；相反，传一个类数组对象（`{0:1, length:1}`）会抛 `not iterable`。这两条决定了你要不要在函数入口加 `Array.isArray`。

### 本节速查

| 输入特征 | 会出问题的写法 | 症状 |
| --- | --- | --- |
| 含 NaN | `filter`+`indexOf` | 元素被静默删除，长度变短 |
| 含 NaN | `filter`+`findIndex` | 与 `indexOf` 版同因，NaN 被静默删除 |
| 含 NaN | `sort` 相邻 | 完全不去重，长度不变 |
| 稀疏位 | `filter`、`reduce` | 空洞被跳过，与 Set 版差 1 个元素 |
| 含 -0 | `[...new Set()]` | -0 被规范化成 +0（V8 实测） |
| 数字与字符串混合 | 对象哈希 | `0` 与 `'0'`、`true` 与 `'true'` 合并 |
| 元素是对象 | 对象哈希 | 全部键名为 `object Object`，整个数组压成 1 条 |
| 元素是 Symbol | 对象哈希 | 抛 TypeError |

## 三、把 `{}` 当哈希表：三种错法，方向还相反

对象哈希版是所有「不记得有 Map」的人的首选写法，也是我这次踩得最狠的一个坑。它的典型形态是：

```js
function dedupe(arr) {
  const map = {};              // 问题就在这行
  const out = [];
  for (const x of arr) {
    if (!map[x]) {            // 问题还在这行
      map[x] = 1;
      out.push(x);
    }
  }
  return out;
}
```

**错法一：原型链污染导致值被吞。** `map[x]` 在 `x` 是 `'constructor'`、`'toString'`、`'valueOf'`、`'hasOwnProperty'` 时，即使你从没写入过，读出来也是函数，真值。实测：

```
输入 ['__proto__', '__proto__', 'ok']   输出 ["ok"]            ← __proto__ 两条全被吞
输入 ['constructor','constructor','toString','toString']
                                        输出 []                ← 四条全被吞，函数返回空数组
```

`__proto__` 更特殊：`map['__proto__'] = 1` 这个赋值**不会创建自己的属性**，而是在设置原型（且赋的是数字，静默无效）。所以 `!map['__proto__']` 永远是 `true`，永远不会被 push——两个方向都坏。

**错法二：换成 `hasOwnProperty` 之后变成完全不去重。** 这是我最喜欢的一个反例，因为它和错法一的方向正好相反：

```js
if (!map.hasOwnProperty(x)) { map[x] = 1; out.push(x); }
```

同一批输入跑出来：

```
输入 ['__proto__','__proto__','ok']   输出 ["__proto__","__proto__","ok"]   ← 完全没去重
```

因为 `map['__proto__'] = 1` 没有创建自己的属性，`hasOwnProperty('__proto__')` 一直是 `false`，于是每条都被当成第一次出现。**一个写法把元素全删了，另一个写法一个都没删掉**，而它们看起来只差一处判空方式。这两种错误都不会抛异常。

**错法三：ToString 合并**，就是 2.4 里那批数字与字符串混合的案例，加上一个「整数键排序」的保序陷阱。

三种写法放在一起跑一遍，方向相反的两种错法一眼可见：

```js
// 3.x 论证：两种错法方向相反，且都不抛异常
const input = ['__proto__', '__proto__', 'constructor', 'constructor', 'toString', 'toString', 'ok'];

// 错法一：!m[x] 判空 —— 原型链上的真值把元素吞掉
function v1(arr) {
  const m = {}, out = [];
  for (const x of arr) if (!m[x]) { m[x] = 1; out.push(x); }
  return out;
}
// 错法二：hasOwnProperty —— __proto__ 赋值不创建自有属性，于是完全不去重
function v2(arr) {
  const m = {}, out = [];
  for (const x of arr) if (!m.hasOwnProperty(x)) { m[x] = 1; out.push(x); }
  return out;
}
// 正确：Object.create(null) + undefined 判空
function v3(arr) {
  const m = Object.create(null), out = [];
  for (const x of arr) if (m[x] === undefined) { m[x] = true; out.push(x); }
  return out;
}

console.assert(v1(input).join() === 'ok', 'v1 只剩 ok，其余被原型链吞掉');
console.assert(v2(input).length === 5, 'v2 对 __proto__ 完全不去重');
console.assert(v3(input).join() === '__proto__,constructor,toString,ok', 'v3 正确');

// 键名相关的另外两条
console.assert(Object.keys({ 0: 1, '0': 2, true: 3, 'true': 4 }).length === 2, '对象键走 ToString：0 与 "0"、true 与 "true" 各自合并');
console.assert(Object.keys({ 0: 1, b: 2, 1: 3, 10: 4 }).join() === '0,1,10,b', '整数键被提前并数值排序');
```

**唯一正确的对象写法**（如果你的运行环境真的老到没有 `Map`）：

```js
const map = Object.create(null);   // 没有原型，'__proto__' 也只是个普通键
if (map[x] === undefined) { map[x] = true; out.push(x); }
```

实测 `['constructor','constructor','toString','toString','__proto__','__proto__','ok']` 在这个版本下得到 `["constructor","toString","__proto__","ok"]`，正确。但注意它依然会合并 `0` 与 `'0'`，这一点 `Object.create(null)` 救不了——那是 `ToPropertyKey` 的规则。

所以我的结论很直接：**别用 `{}` 做去重哈希。用 `Map`。** `Map` 在 2026 年的前端环境里没有兼容性成本，判等是 SameValueZero（对象按引用、Symbol 正常、数字和字符串不合并），而且保证插入序。对象哈希唯一的优势是速度，这个数字我在第五节给出来——在纯整数场景它能比 Set 快 1.5 到 3 倍——但为了这点速度你要承担上面三种静默错误，这笔账在业务代码里怎么算都不划算。除非你在写一个内部数据结构并且已经确认输入域是纯整数 ID，否则不要用它。

### 本节速查

| 现象 | 根因 | 修复 |
| --- | --- | --- |
| 特定字符串消失 | 原型链上的同名属性是真值 | `Object.create(null)`，或改用 `Map` |
| 完全不去重 | `__proto__` 赋值不创建自有属性 | 同上 |
| `0` 和 `'0'` 合并 | 键名走 `ToPropertyKey` | 无法修，只能用 `Map` |
| Symbol 崩掉 | Symbol 不能隐式转字符串 | 只能用 `Map` |
| `Object.keys` 顺序不对 | 整数形态键被提前并数值排序 | 返回值用结果数组，不要返回键对象 |

## 四、性能：`filter + indexOf` 的复杂度根本不是 O(n²)

教科书说 `filter` + `indexOf` 是 O(n²)。这个说法在「数组里全是不同元素」时成立，但它掩盖了真正决定成本的变量。我先给结论，再给数：**它的成本约等于 n × u / 2，其中 u 是独立值的个数**。换句话说，**数据分布比数据规模更能决定这件事有多慢**。

### 4.1 先纠正我自己记错的数

这一段我留着，因为它说明为什么必须实测。我最早一批基准（`dedup-perf.js` 的 P1）里，`n=10000` 的 `filter+indexOf` 我记成了 3.96 毫秒，而另一批（P2）里 `n=20000` 是 157.96 毫秒。这两条对不上——如果真是二次曲线，规模翻倍应该是四倍，`n=10000` 应该落在 39 毫秒附近。我重写了 `dedup-verify.js`，只用一个数组生成器、同一进程内取中位数，结果是 **39.358 毫秒**。也就是说早期那条 3.96 毫秒是我自己记错了小数位，不是引擎的锅。

教训很直白：**跨批次拼接的基准数据一定要重跑一遍自洽性检查**，二次曲线是否每翻倍四倍，就是最好的自洽检查。下面所有数字都来自重跑后的同一批。

在给数字之前，先把两个能自证的脚本摆出来——第二节那张「记错一位小数」的教训，就是靠第一个脚本查出来的：

```js
// 4.x 论证一：二次曲线自洽性检查（任何声称 O(n²) 的表都该先过这一关）
const ns = [2500, 5000, 10000, 20000, 40000];
const cost = ns.map(n => {
  const a = Array.from({ length: n }, (_, i) => i);            // 全不同，u = n
  const t = process.hrtime.bigint();
  a.filter((x, i, arr) => arr.indexOf(x) === i);
  return Number(process.hrtime.bigint() - t) / 1e6;
});
for (let i = 1; i < cost.length; i++) {
  const ratio = cost[i] / cost[i - 1];
  console.assert(ratio > 3 && ratio < 5, `n 翻倍耗时应约 4 倍，实际 ${ratio.toFixed(2)} 倍`);
}
```

```js
// 4.x 论证二：成本由独立值个数 u 决定，而不是恒定的 n²
function scanU(n, u) {
  const a = Array.from({ length: n }, (_, i) => i % u);
  const t = process.hrtime.bigint();
  a.filter((x, i, arr) => arr.indexOf(x) === i);
  const ms = Number(process.hrtime.bigint() - t) / 1e6;
  const compares = Math.max(1, n * (u - 1) / 2);               // 理论比较次数上界
  return { u, ms: +ms.toFixed(3), nsPerCompare: +(ms * 1e6 / compares).toFixed(2) };
}
console.table([1, 10, 100, 1000, 5000, 10000, 20000].map(u => scanU(20000, u)));
// 看两件事：u=1 时几乎不花时间；u>=100 之后 nsPerCompare 稳定成一个常数
```

### 4.2 规模曲线（全不同元素，Node v18.19.0，中位数，单位毫秒）

| n | Set+展开 | 对象哈希 | filter+indexOf | 循环+结果数组 | reduce+includes | filter+findIndex |
| --- | --- | --- | --- | --- | --- | --- |
| 2500 | 0.110 | 0.115 | 2.507 | 2.477 | 2.501 | 1.657 |
| 5000 | 0.208 | 0.167 | 9.909 | 9.845 | 9.865 | 6.332 |
| 10000 | 0.467 | 0.185 | 39.358 | 39.375 | 39.368 | 25.177 |
| 20000 | 1.226 | 0.697 | 157.489 | 157.118 | 158.788 | 100.059 |
| 40000 | 2.301 | 1.302 | 631.619 | 634.229 | 635.875 | 411.199 |

三个看点：

1. 后三列每翻一倍就是四倍，干净的二次曲线；前两列每翻一倍是两倍，干净的线性。
2. **`filter+indexOf`、`循环 push+indexOf`、`reduce+includes` 三者的数字几乎完全一样**（157.489 / 157.118 / 158.788）。这三条经常被当成「三种不同优化程度的写法」，实际是同一个复杂度的三种语法糖，互相替换不会带来任何收益。把 `indexOf` 的查找对象从原数组换成结果数组，也不会降低复杂度——因为在全不同的数组里，结果数组和第 i 个元素前面的长度是一样的。
3. `filter+findIndex` 反而比它们快 1.6 倍（100 对 157 毫秒）。我倾向于解释为 `findIndex` 比较时可以提前退出且回调被内联，而 `indexOf` 要逐一做严格相等；但这个解释我**没有单独验证**，它只是数字上的观察。

### 4.3 重复率才是主导变量（n 固定为 20000，单位毫秒）

数组用 `a[i] = i % u` 构造，所以 u 就是独立值个数，u=n 时全不同：

| u | filter+indexOf | 每次比较 ns | 循环 push | Set+展开 | 对象哈希 |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.167 | 167.00 | 0.054 | 0.084 | 0.084 |
| 10 | 0.179 | 10.00 | 0.071 | 0.084 | 0.088 |
| 100 | 1.055 | 1.05 | 0.959 | 0.130 | 0.104 |
| 1000 | 8.193 | 0.82 | 8.090 | 0.141 | 0.102 |
| 5000 | 39.526 | 0.79 | 39.718 | 0.408 | 0.170 |
| 10000 | 78.806 | 0.79 | — | 0.590 | 0.237 |
| 20000 | 158.216 | 0.79 | 157.371 | 1.158 | 0.592 |

第三列「每次比较 ns」是我拿总耗时除以理论比较次数 `n × (u-1) / 2` 得到的，**它在 u ≥ 100 之后稳定在 0.79 纳秒**，几乎是一个常数。这就是 `n × u / 2` 模型的证据：耗时不是由 n² 决定，而是由「平均要往回看多少个元素才能确认没重复」决定。

最直观的一行是 u=1：两万个完全相同的数，`filter+indexOf` 只要 0.167 毫秒，比 Set+展开的 0.084 毫秒只慢一倍，比很多人以为的「O(n²) 灾难」快了三个数量级。因为 `indexOf` 从下标 0 开始扫，第一个元素就命中了。**从 u=1 到 u=20000，同一个函数差 947 倍。**

### 4.4 数据的排布方式也会影响（同 n=20000，值随机分布）

上一节的数组是 `i % u`，也就是每种值的第一次出现都挤在开头 u 个位置。换成 `Math.random() * u | 0` 随机分布：

| u | filter+indexOf（确定性排布） | filter+indexOf（随机排布） | Set+展开（随机排布） |
| --- | --- | --- | --- |
| 1 | 0.167 | 0.144 | 0.051 |
| 1000 | 8.193 | 13.842 | 0.102 |
| 5000 | 39.526 | 59.953 | 0.272 |
| 20000 | 158.216 | 115.442 | 0.764 |

随机排布在中间段更慢（u=5000 时 60 对 40 毫秒），在 u=n 附近反而更快。原因还是那个模型：随机分布会让「第一次出现的位置」整体上移，平均回看距离变大；而当 u 接近 n 时随机生成必然产生大量重复（100 万次随机里约有 63% 是独立值），实际独立值不足 20000，所以更快。

**这一条的实践含义**：你在业务里测出来的「去重有点慢」，可能换一批真实数据就不慢，或者反过来。基准测试里的数组构造方式必须写清楚，否则数字没有可比性。

### 4.5 字符串比数字贵得多（n=20000，`'tag' + (i % u)`）

| u | filter+indexOf | Set+展开 | 对象哈希 |
| --- | --- | --- | --- |
| 1 | 0.247 | 0.158 | 0.205 |
| 100 | 2.671 | 0.147 | 0.217 |
| 1000 | 23.312 | 0.151 | 0.207 |
| 5000 | 102.637 | 0.313 | 1.084 |
| 20000 | 362.041 | 1.337 | 1.675 |

`filter+indexOf` 从 158 涨到 362 毫秒（字符串比较要额外做指针比较和字符内容比较）。但更重要的是最后一列：**字符串场景下对象哈希不再比 Set 快**，u=20000 时对象哈希 1.675 毫秒，Set+展开 1.337 毫秒，对象哈希反而慢 25%。原因很直白：对象键必须先走 `ToPropertyKey`，字符串本来就已是属性名的形态，省不下任何东西，反而丢掉了 SameValueZero 的正确性。**「对象哈希比 Set 快」这个结论只在整数输入上成立。**

### 4.6 规模曲线：Set 在高负载下会退化（值域固定 50 万，ns/元素）

| n | Set+展开 | 每元素 | 对象哈希 | 每元素 | sort+相邻 | 每元素 |
| --- | --- | --- | --- | --- | --- | --- |
| 1000 | 0.047ms | 46.6ns | 0.044ms | 43.6ns | 0.087ms | 87.1ns |
| 10000 | 0.508ms | 50.8ns | 0.349ms | 34.9ns | 0.324ms | 32.4ns |
| 100000 | 5.728ms | 57.3ns | 3.489ms | 34.9ns | 3.573ms | 35.7ns |
| 500000 | 31.1ms | 62.1ns | 16.6ms | 33.1ns | 35.7ms | 71.3ns |
| 1000000 | 60.9ms | 60.9ns | 30.0ms | 30.0ns | 69.6ms | 69.6ns |

`Set` 的每元素成本从 46 纳秒缓慢爬升到 61 纳秒（哈希表扩容 + 缓存未命中），对象哈希稳定在 30 到 43 纳秒。**纯整数场景对象哈希确实快 1.7 到 2 倍**，`sort+相邻` 在 10000 附近意外地便宜（32 纳秒），因为这时数据基本已经有序，`sort` 的常数项很低。到了 100 万它又回到 70 纳秒，被 `slice` + `sort` 的分配压住。

### 本节速查

| 场景 | 实测结论 |
| --- | --- |
| n < 1000 | 任何写法都在 0.1 毫秒量级，选可读性最好的 |
| n = 1 万左右、全不同 | `filter+indexOf` 约 40 毫秒，`Set` 约 0.5 毫秒，差 80 倍 |
| n 固定、重复率高 | `filter+indexOf` 会掉到亚毫秒，别急着改代码，先看数据 |
| 元素是字符串 | 对象哈希失去速度优势，且丢掉正确性，没有理由用它 |
| 三种「看似不同」的 O(n·u) 写法 | 数字几乎相同，互相替换零收益 |
| 纯整数、超大规模 | 对象哈希比 Set 快约 1.7 倍，但要接受第三节那三种错法 |

## 五、展开运算符有个 12 万个元素的上限

这是那种「写的时候没事，数据一涨就线上报警」的坑。`[...new Set(arr)]` 里的展开要把元素逐个压到调用栈上，超过某个数量就抛 `RangeError: Maximum call stack size exceeded`。我用二分找了这个边界：

```
Node v18.19.0
  arr.push(...a)   最大可展开 n = 125518     125519 起抛 RangeError
  Math.max(...a)   最大可展开 n = 125525
  Array.prototype.push.apply(arr, a)   n = 1000000  -> RangeError

Chromium（实测台 D7 页，两次加载）
  arr.push(...a)   边界 124642 / 124584
  [...arr]              n = 1000000  正常
  [...new Set(arr)]     n = 1000000  正常，长度 500000
  [].concat(arr)        n = 1000000  正常
  d.push(...new Set(d)) 130000 个独立值  -> ERR
```

上限不是猜的，是二分出来的；而且要顺手验证「走迭代器的写法不受同一限制」：

```js
// 5.x 论证：二分找出 push(...a) 的栈上限，再验证 [...] 与 Set 不受限
function canSpread(n) {
  const a = new Array(n).fill(1);
  const target = [];
  try { target.push(...a); return true; }
  catch (e) { return !(e instanceof RangeError); }   // 抛 RangeError 记为 false，别写反
}
let lo = 1, hi = 1 << 21;
while (lo < hi) {
  const mid = (lo + hi) >> 1;
  if (canSpread(mid)) lo = mid + 1; else hi = mid;
}
console.log('push(...a) 上限 n =', lo - 1);      // Node v18 实测约 125518

// 走迭代器协议的写法不受参数栈限制
console.assert([...new Array(1000000).fill(1)].length === 1000000, '[...arr] 百万级无碍');
console.assert(new Set(new Array(1000000).fill(1)).size === 1, 'Set 同样不受限');
console.assert([].concat(new Array(1000000).fill(1)).length === 1000000, 'concat 也安全');
```

关键区别在于：**走参数列表的有栈深度上限，走迭代器协议的没有**——`push(...)` 和 `apply` 属于前者，`[...]` 和 `Array.from` 属于后者。所以同一个「把一批元素塞进数组」的动作，写法不同就是一个崩一个不崩。

这也意味着 `Math.max(...arr)`、`arr.push(...other)` 这类看起来很干净的写法，在十万级数据上就是定时炸弹。替代写法：

```js
// 求最大值
arr.reduce((m, x) => (x > m ? x : m), -Infinity)
// 追加另一个数组
for (let i = 0; i < other.length; i++) arr.push(other[i]);
```

### 5.1 顺手测了合并两个大数组再一起去重

两个各 100 万元素的字符串数组，要合成一个再去重：

| 写法 | 耗时 | 结果 |
| --- | --- | --- |
| `d.push(...A); d.push(...B)` | — | RangeError |
| `Array.prototype.push.apply(d, A)` | — | RangeError |
| `A.concat(B)` 再 `new Set` | 26.4ms | 正常 |
| `for` 循环逐个 `push` | 49.2ms | 正常 |
| 先塞进 `Set` 累积再展开 | 90.9ms | 正常 |

`concat` 比 `for + push` 快 1.9 倍，比「Set 累积 + 展开」快 3.4 倍。而且注意第三行：**Set 那一步才是主要成本**——`new Set(A.concat(B))` 里 `concat` 本身只要 26 毫秒，后面 Set 化还要几十毫秒，所以别把「我用了 Set」当成性能保证。

### 本节速查

| 写法 | 安全上限 | 备注 |
| --- | --- | --- |
| `f(...arr)` / `arr.push(...b)` / `apply` | 约 12.5 万（Node）/ 12.4 万（Chromium） | 抛 RangeError，不是静默失败 |
| `[...arr]` / `Array.from` / `concat` | 百万级无碍 | 走迭代器或内部路径 |
| `Math.max(...arr)` | 同样约 12.5 万 | 高频事故点，换 `reduce` |

## 六、百万级：内存实测和 TypedArray 这个特例

### 6.1 每种写法实际多占多少内存

我单独写了个探针 `dedup-mem.js`：每种方法跑一个独立进程（避免互相污染），构造 100 万个整数、值域 50 万（所以结果长度是 50 万），调三次 `global.gc()` 以后取 `heapUsed` 增量。第一次跑完我发现所有增量都是 0——因为我在测量之后只保留了 `.length`，容器直接被回收了。修正成把容器本身留住之后：

| 写法 | 100 万→50 万 | 20 万→20 万 | 说明 |
| --- | --- | --- | --- |
| `[...new Set(arr)]` | +3.8MB | +1.5MB | Set 建完即释放，只剩结果数组 |
| `Array.from(new Set(arr))` | +3.8MB | — | 与展开版同量 |
| 只留 `new Set(arr)` | +10.0MB | +5.0MB | 50 万条目的 Set 本体 |
| 对象哈希（map 与结果数组同时留） | +8.8MB | +3.9MB | |
| `Map`（map 与结果数组同时留） | +18.4MB | +9.0MB | 最贵的一档 |
| `for` + `Set` + 结果数组（双持） | +14.4MB | +7.0MB | |
| `slice` + `sort` + 相邻（双持） | +12.1MB | +3.5MB | |
| 只有输入数组本身 | +0MB，基线 10.6MB | +0MB，基线 4.5MB | |

两个能记住的数：**100 万个整数的数组本身约 8 到 10 兆**；**50 万条目的 `Map`（键加值）约 10 兆，是同规模 `Set` 的 2 倍左右**。所以如果你写的是 `map.set(k, obj)` 这种「把对象存进 Map 再去重」，内存翻倍是必然的，用完记得置空，或者干脆用 Set。

浏览器侧我也试图用 `performance.memory.usedJSHeapSize` 做同样的事，结果是 100 万个元素下只有 Set（+18.5MB）和 Map（+25.9MB）测出了非零增量，其余全是 0——采样粒度不够，加上 GC 时机不可控。所以内存这一节请以 Node 数据为准，浏览器那组只能看量级。

测内存的探针骨架也贴出来，因为「结果没留住」这个坑太容易复现：

```js
// 6.x 论证：必须让结果活着，否则增量全是 0
// 运行：node --expose-gc mem.js
console.assert(typeof global.gc === 'function', '必须用 --expose-gc 运行，否则增量没有意义');

const N = 1000000;
const data = Array.from({ length: N }, (_, i) => i % 500000);

function measure(name, fn) {
  global.gc(); global.gc();
  const before = process.memoryUsage().heapUsed;
  const keep = fn(data);                  // 关键：把容器留住，别只留 .length
  global.gc(); global.gc();
  const after = process.memoryUsage().heapUsed;
  console.log(name.padEnd(26), ((after - before) / 1048576).toFixed(1) + ' MB', 'len=' + keep.length);
  return keep;
}

measure('Array.from(new Set(arr))', d => Array.from(new Set(d)));
measure('只留 Set 本体', d => new Set(d));
measure('Map 键值双持', d => { const m = new Map(); for (const x of d) m.set(x, x); return [...m.keys()]; });
measure('slice + sort 相邻', d => { const s = d.slice().sort(); let w = 0; for (let i = 0; i < s.length; i++) if (i === 0 || s[i] !== s[i - 1]) s[w++] = s[i]; return s.slice(0, w); });
```

### 6.2 纯数字：TypedArray 排序快 4 倍，但会把 NaN 变成 0

如果这堆数据本来就是数值 ID，还有更快的路。100 万个整数（值域 50 万，结果 50 万）：

| 写法 | 耗时 |
| --- | --- |
| `new Set(普通数组)` | 383.5ms |
| `new Set(Int32Array)` | 214.8ms |
| `new Set(Int32Array)`，不转回数组 | 132.0ms |
| `Int32Array` 转成普通数组再排序 | 511.2ms |
| `Int32Array.prototype.sort()` 加相邻比较 | **94.6ms** |

最快那条比 `new Set(普通数组)` 快 4.05 倍。原理是 `Int32Array.sort()` 默认就是数值序（不像 `Array.prototype.sort` 要先 ToString），底层连续内存加原生排序，缓存友好得多，而且原地排序不产生副本。我做了长度校验，Set 版和排序版都得到 1000000 个独立值，结果一致。

**但有两个代价**：

1. `Int32Array` 装不了 NaN，会被静默写成 0。我拿含 NaN 的序列造了用例，浏览器 D7 页的断言结果是 `_typedSortNaN = "[0,1,2,3]"`，Node 侧同样——NaN 换成了一个根本不存在的 0。而 `Array.from(new Set(...))` 会正常保留 NaN。
2. 超过 32 位有符号范围的整数（比如 `2**53` 量级的雪花 ID）会截断。换 `BigInt64Array` 能不能绕开，**本文未实测**，只提示风险。

推荐场景因此很窄但真实：ID 是 32 位整数、量级在百万以上、且你能保证数据里没有 NaN。差任何一条就回去用 `Set`。

### 本节速查

| 问题 | 数字 |
| --- | --- |
| 100 万整数数组本身 | 约 8 到 10 兆 |
| 去重后同时留 Set 和数组 | +14.4MB；只留数组 +3.8MB |
| Map 版（键加值双持） | +18.4MB，最贵的一档 |
| 纯整数百万级最快写法 | `Int32Array.sort()` 加相邻，94.6ms，比 Set 快 4 倍 |
| 该写法的致命代价 | NaN 静默变 0；32 位以上溢出（本文未实测） |

## 七、对象数组按某个 key 去重：日常真正会写的那个

`[{id:1},{id:1}]` 用 `new Set` 是去不掉的，这是现实里去重需求最常见的形态。我在[2026 年春深圳前端面试（二）](/2026/120462783.html)第 13 题里简答过这题，这次把它展开测全。

### 7.1 八种写法的实测耗时

对象形如 `{id, name, tags}`。单位毫秒，Node v18 中位数：

| 写法 | n=10000 全不同 | n=10000 重复 88% | n=100000 全不同 | n=100000 重复 88% |
| --- | --- | --- | --- | --- |
| `filter` + `Set` | 0.77 | 0.25 | 8.77 | 3.06 |
| `Map` 保留首条 | 0.95 | 0.32 | 9.35 | 3.56 |
| `Map` 保留末条 | 0.97 | 0.32 | 9.36 | — |
| `reduce` + `Set` | 1.02 | 0.31 | 9.77 | — |
| 拼接字符串键 + Set | 1.88 | 0.69 | 30.49 | 8.74 |
| `JSON.stringify` 键 + Set | 7.84 | 3.37 | 82.72 | 27.01 |
| 排序后相邻比较 | 0.19 | 0.36 | 2.13 | 1.44 |
| `findIndex` 判重 | **63.02** | 16.60 | 未测（会跑几十秒） | 未测 |

三条值得说的：

- **`findIndex` 版是唯一一个我劝你别写的**：`arr.filter((x,i) => arr.findIndex(y => y.id === x.id) === i)`，10000 条就是 63 毫秒，比 `filter+Set` 慢 82 倍。原因和第四节的模型完全一致——它是 O(n·u)，而且每次比较还要走一遍 JS 回调。
- **`JSON.stringify` 做键比拼接键贵 4 到 10 倍**，因为它序列化了整个对象。这条很多人写的时候没感觉，因为业务里数组通常只有几百条。
- 排序相邻版在 n=10000 全不同时只要 0.19 毫秒（19 纳秒每元素），看着最快，但它有两个前提我上面已经验证过：**结果顺序是排序序，而且它默认会改原数组**（除非先 `slice`）。我测的时候已经加了 `slice`，所以这个 0.19 毫秒是干净的。

### 7.2 组合键的真实成本：每多一个字段都在给字符串买单

10 万条数据，按不同「什么算重复」的口径去重：

| 判重口径 | 耗时 | 相对倍数 |
| --- | --- | --- |
| 只按 `id` 字段建 Set | 7.15ms | 1 倍 |
| 按 `id + '|' + name` 拼接键建 Set | 51.09ms | 7.15 倍 |
| 按整个对象 `JSON.stringify` 建 Set | 169.86ms | 23.76 倍 |

**从单字段换到两字段拼接，成本涨了 7 倍**。这不是拼接本身慢，而是键从「整数」变成了「长字符串」：哈希要按字符算，字符串比较要逐字符。所以如果两个字段就能定身份，最省的做法不是拼字符串，而是**嵌套 Map 或者 Map 里存 id 再判二级**，或者干脆按第四节说的先把字符串映射成整数编号（一个字典表），用整数键去重。

### 7.3 组合键的两个正确性陷阱

这两个都不影响性能，但会让你的去重结果错得很难查：

```js
// 陷阱一：分隔符冲突
const a = { u: 'a|b', t: 'c' };   // 键 -> "a|b|c"
const b = { u: 'a',   t: 'b|c' }; // 键 -> "a|b|c"   同一条！

// 陷阱二：JSON.stringify 不看键的顺序
const x = { a: 1, b: 2 };
const y = { b: 2, a: 1 };
new Set([JSON.stringify(x), JSON.stringify(y)]).size;  // 2，但你以为会是 1
```

陷阱一在任何用分隔符拼键的方案里都存在，除非你保证字段值里绝不含分隔符（对用户名、标签这类自由文本字段基本不可能）。稳妥做法是拼长度前缀，比如 `${u.length}:${u}${t.length}:${t}`，或者直接用 `Map` 套 `Map`。

两个陷阱各配一条断言：

```js
// 7.x 论证一：分隔符冲突会让两条不同数据撞成同一个键
const keyOf = o => o.u + '|' + o.t;
const a = { u: 'a|b', t: 'c' }, b = { u: 'a', t: 'b|c' };
console.assert(keyOf(a) === keyOf(b), '拼接键撞车：两条不同数据被判为重复');

// 长度前缀法可以避开
const safeKey = o => `${o.u.length}:${o.u}${o.t.length}:${o.t}`;
console.assert(safeKey(a) !== safeKey(b), '长度前缀键不撞车');

// 7.x 论证二：JSON.stringify 看键的插入顺序
console.assert(JSON.stringify({ a: 1, b: 2 }) !== JSON.stringify({ b: 2, a: 1 }), '键顺序不同则键不同');
```

陷阱二是相反方向：内容相同但键插入顺序不同的两个对象，会被判为不重复。要真做「深度相等」得自己稳定排序键名，或者上 `fast-deep-equal` 这类库——但那就回到 O(n·u) 的比较代价了。

### 7.4 「保留首条」和「保留末条」的真实语义差别

`Map` 版的两种写法：

```js
// 保留首条
const seen = new Map();
const out = [];
for (const o of arr) if (!seen.has(o.id)) { seen.set(o.id, 1); out.push(o); }

// 保留末条
const map = new Map();
for (const o of arr) map.set(o.id, o);
const out = [...map.values()];
```

我专门验了「保留末条」的顺序语义。输入 `[{id:1,v:'first'},{id:2},{id:1,v:'last'}]`，`map.set` 覆盖值时**不会移动键的位置**：

```
Map 迭代结果 -> 顺序是 id=1, id=2   （第一次插入的位置）
              -> id=1 的内容是 {id:1, v:'last'}   （最后一次赋的值）
```

「位置取首条、内容取末条」这个语义直接用断言固定下来：

```js
// 7.x 论证三：Map「保留末条」是位置取首条、内容取末条
const list = [{ id: 1, v: 'first' }, { id: 2, v: 'x' }, { id: 1, v: 'last' }];
const m = new Map();
for (const o of list) m.set(o.id, o);       // set 覆盖值，但不会移动键的位置
const out = [...m.values()];

console.assert(out.map(o => o.id).join() === '1,2', '顺序按首次插入位置');
console.assert(out[0].v === 'last', '内容是最后一次赋的值');
console.assert(out.length === 2, '去重后两条');
```

也就是「位置取首条、内容取末条」这个混合语义。如果你的业务是「同一个用户的消息，保留最新一条，但按最早出现的时间排序」，这正好是对的；如果不是，请显式写清楚。这是那种文档里不会写、只能靠实测确认的行为。

### 本节速查

| 需求 | 推荐 | 实测依据 |
| --- | --- | --- |
| 单字段（如 id）去重 | `filter` + `Set` 或 Map 保留首条 | 10 万条 8.77 与 9.35 毫秒，差 6% |
| 必须保留末条 | `map.set(k, o)` 后取 values | 注意位置取首条的混合语义 |
| 多字段组合键 | 避免拼字符串，改嵌套 Map 或编号化 | 拼接键 7.15 倍成本、JSON 键 23.76 倍 |
| 深度相等去重 | 上面的方案都不适用，需真深比较 | 本文未实测深比较性能 |
| 任何场景 | 不要写 `findIndex` 版 | 10000 条 63 毫秒，慢 82 倍 |

## 八、浏览器里到底该不该为去重做优化：先看它占多少

前七节都在说怎么把去重做快。但真实的页面里，去重几乎从来不是瓶颈。我用实测台 D5 页做了一件事：把 2 万条数据去重成 1 万条，然后拼成表格塞进 DOM，把链路拆成四段分别计时。两次加载的结果：

| 阶段 | 第一次 | 第二次 | 占比 |
| --- | --- | --- | --- |
| 去重（`new Set` 按 name） | 1.48ms | 1.04ms | 约 3% |
| 拼 HTML 字符串 | 3.70ms | 2.30ms | 约 7% |
| `innerHTML` 插入 | 27.4ms | 32.1ms | 约 87% |
| 样式与布局（`getBoundingClientRect` 逼同步） | 0.3ms | 0.7ms | 约 2% |
| 端到端 | 31.4ms | 35.1ms | 100% |

数据量翻到 5 万行（去重后 2.5 万）：去重 5.16 毫秒、拼串 13.7 毫秒、插入 67.8 毫秒、总 82.2 毫秒，去重占 6.3%。

**结论很直白：你在去重上省下的 2 毫秒，抵不过 `innerHTML` 解析那 30 毫秒的零头。** 真要优化这一屏，顺序应该是「少插 DOM」（虚拟列表、分批）→「少拼字符串」→ 最后才轮到去重。虚拟列表的做法在[虚拟列表：长列表渲染的性能实践](/2026/120445140.html)里写过，那条路能省的是插入成本，不是去重成本。

顺带一提，第一次跑 D5 时我采到一个 488 毫秒的绘制阶段和一个 51 毫秒的长任务，第二次同样代码是 0.7 毫秒、零长任务。这种量级的抖动我没法归因（怀疑是首次样式计算加 GC），所以我不用它下任何结论——这也是我不太信「单次跑出来的浏览器数字」的原因。

### 本节速查

| 你的痛点 | 该动的地方 | 不该动的地方 |
| --- | --- | --- |
| 列表卡顿、掉帧 | 插入与布局（分批、虚拟列表） | 去重写法 |
| 数据只有几百条 | 什么都不用动 | 任何微优化 |
| 去重在请求回来的路上 | 考虑让后端返回时就 distinct | 前端换写法 |
| 每次输入都全量重算 | 见第十节，改增量 | 见第十节，别开 Worker |

## 九、把去重丢进 Worker：我测下来大部分情况是亏的

100 万个整数（值域 50 万）在浏览器里跑，四种方案端到端耗时（Chromium，页面等 3 帧之后再开工，两次加载取接近的一次）：

| 方案 | 端到端 | 去重本体 | 主线程被阻塞的部分 | 长任务 |
| --- | --- | --- | --- | --- |
| 主线程同步 `new Set` | 40.2ms | 40.2ms | 40.2ms | 未采到（见第十二节） |
| Worker + 结构化克隆 | 188.5ms | 37.6ms | postMessage 77.4ms | 89ms 一条 |
| Worker + transferable | 105.9ms | 45.9ms | 转 Int32Array 36.0ms + postMessage 2.7ms | 无 |
| `setTimeout` 分 40 片 | 278.3ms | 累加 92.8ms | 每片让出一次 | 无，最大帧间隔 29.2ms |
| `MessageChannel` 分 40 片 | 90.1ms | 累加 27.9ms | 每片让出一次 | 无，最大帧间隔 25.9ms |

**最直接的结论是：为了「不卡主线程」而把 100 万个数交给 Worker，用结构化克隆传数据会让总耗时从 40 毫秒涨到 188 毫秒，翻 4.7 倍。** 慢的部分不是计算，是搬运——`postMessage` 一个 100 万元素的普通数组，在主线程上同步阻塞了 77.4 毫秒。你想消除的那段卡顿，只是从「Set 那 40 毫秒」换成了「克隆那 77 毫秒」。

D3 页把这 77 毫秒拆开算过账，50 万个数的两次加载：

| 项目 | 第一次 | 第二次 |
| --- | --- | --- |
| 主线程 `postMessage` 普通数组的阻塞 | 31.2ms | 29.2ms |
| 克隆版端到端（发+算+回） | 92.1ms | 90.9ms |
| 主线程 `postMessage(buf,[buf])` 的阻塞 | 0.3ms | 0.1ms |
| transferable 版端到端 | 43.3ms | 40.3ms |
| 主线程生成数据本身 | 26.6ms | 34.1ms |
| 主线程直接去重（对照） | 20.0ms | 18.5ms |

对照最后两行：主线程自己算只要 18.5 毫秒，而光是「把数据发给 Worker」就阻塞了 29.2 毫秒。**传输比计算贵**，这是这类「把纯计算挪进 Worker」优化最常见的翻车点。

### 9.1 什么时候开 Worker 才划算

只有一种情况我认可：**数据本来就在 Worker 里产生**。比如 Worker 自己 `fetch` 回来的、自己在解码的、自己从 IndexedDB 读的。D2 里还有个 `worker-gen` 分支测的就是这个：Worker 自己生成 100 万个数再去重，端到端 75.6 毫秒，主线程阻塞 0 毫秒，这才是正确的用法。

另一种是数据本来就是 `ArrayBuffer`/`TypedArray`，transferable 的转移成本接近零（0.1 到 2.7 毫秒）。我实测过一个细节：50 万个数作为普通数组传给 Worker，结构化克隆要走 4000000 字节的表示（约 8 字节每元素），而 `Int32Array` 的 buffer 只有 2000000 字节，**一半大小，且是零拷贝转移**。代价是主线程要先做一次 `Int32Array.from(arr)`，实测 36 到 40 毫秒——跟去重本身一样贵。所以「转成 TypedArray 再交给 Worker」只在数据已经是 TypedArray 时才成立，临时转换是白亏。

### 9.2 分片让出主线程：`MessageChannel` 完胜 `setTimeout`

同一个 100 万元素、切 40 片：`setTimeout` 版 278.3 毫秒，`MessageChannel` 版 90.1 毫秒，差 3.1 倍。两者的帧间隔却差不多（29.2 对 25.9 毫秒），说明差的不是响应性，是**每片之间的事件循环开销**：`setTimeout(fn, 0)` 有最小延迟钳制，而 `MessageChannel` 的消息属于渲染任务之前的微任务后紧邻队列，让出更紧。

这个数据我重测过一次，第一次的结果非常离谱：`setTimeout` 分片总耗时 2035.5 毫秒、最大帧间隔 1853.8 毫秒。原因是那个标签页当时不在前台，Chrome 把后台页面的 `setTimeout` 节流到了每秒一次。修法有两个层面：一是在页面里**显式记录运行环境**（`document.visibilityState` 和 `document.hasFocus()`），把没记录环境的数字全部作废；二是改用 `MessageChannel`，它不受定时器节流影响。这条坑我单独放进第十二节，因为它太容易在无人察觉的情况下污染一整批数据。

### 本节速查

| 你的情况 | 该怎么做 | 实测依据 |
| --- | --- | --- |
| 百万级纯数组，主线程持有 | 直接 `new Set`，40 毫秒，别开 Worker | 克隆版 188.5 毫秒，亏 4.7 倍 |
| 数据在 Worker 里产生 | 就在 Worker 里去重 | 端到端 75.6 毫秒，主线程 0 阻塞 |
| 数据已是 ArrayBuffer | transferable 转移 | 转移阻塞 0.1 到 2.7 毫秒 |
| 只想让出主线程不卡帧 | `MessageChannel` 分片 | 90.1 毫秒对 278.3 毫秒 |
| 后台标签页里跑测量 | 记录 visibilityState，否则数据作废 | 2035 毫秒那次就是这么来的 |

## 十、反复去重同一个池子：增量才是数量级的收益

搜索联想、筛选面板、标签多选这类场景的共同点是：**候选池不变，变的是每次新增的几个关键词**。而大部分人的写法是每次输入都拿全量池重算一遍。

D4 页模拟了这个场景：2 万条候选，6191 个不同的标签，输入 200 次、每次加 3 个字符，四种做法：

| 做法 | 总耗时 | 每次输入 | 相对 |
| --- | --- | --- | --- |
| 每次全量 `filter` + `indexOf` | 14884.8ms | 248.08ms | 约 17 万倍 |
| 每次全量 `new Set(pool.map(...))` | 36.7ms | 0.6117ms | 407 倍 |
| 增量 Set（每次算新关键词） | 0.7ms | 3.5us | 2.3 倍 |
| 增量 Set + 结果缓存 | 0.3ms | 1.5us | 1 倍 |

**从「全量 Set」到「增量 Set 加缓存」是约 408 倍，而从「filter+indexOf」到「全量 Set」是约 406 倍**——两个方向的优化各自都能拿两个数量级，但性质完全不同：前者是算法层面的（别重算），后者是容器层面的（换判等）。真实项目里我见到的浪费几乎都在前者。

Node 侧我用 `mkInt(20000, 6191)` 交叉核对了 `filter+indexOf` 的单次成本：46 到 53 毫秒（整数），换成 `'tag'+v` 的字符串是 115 到 121 毫秒。浏览器给出 248 毫秒，比 Node 的字符串版又高约 2 倍。这个差异我没能定位（浏览器没有 `--allow-natives-syntax`，看不到优化状态），**属于本文未解释清楚的一项**，但三次测量的相对关系是自洽的：模型说 `n × u / 2 ≈ 6.2e7` 次比较，乘上第四节实测的 0.79 到 2 纳秒，落在 49 到 124 毫秒区间，浏览器那 248 毫秒在同一数量级内。

增量版的骨架很简单，值得直接抄：

```js
const cache = new Map();      // 关键词 -> 已去重的候选
const seen = new Set();       // 已确认过的候选 id

function suggest(kw) {
  if (cache.has(kw)) return cache.get(kw);            // 命中缓存：1.5 微秒
  const out = [];
  for (const c of pool) {
    if (seen.has(c.id)) continue;                     // 已处理过的直接跳过
    seen.add(c.id);
    if (match(c, kw)) out.push(c);
  }
  cache.set(kw, out);
  return out;
}
```

增量之所以快，可以用「扫描次数」直接证明，不需要看耗时：

```js
// 10.x 论证：增量的核心是「已处理」集合，把重扫全量变成只扫新来的
const pool = Array.from({ length: 20000 }, (_, i) => ({ id: i, tag: 'tag' + (i % 6191) }));
let scans = 0;
const seen = new Set();

function suggest(kw) {
  const out = [];
  for (const c of pool) {
    if (seen.has(c.id)) continue;        // 已处理过的直接跳过
    scans++;
    seen.add(c.id);
    if (c.tag.includes(kw)) out.push(c);
  }
  return out;
}
suggest('a'); suggest('ab'); suggest('abc');
console.assert(scans === pool.length, '候选池只被完整扫描一次，之后全是跳过');

// 对照：全量版每次都重扫
let fullScans = 0;
function suggestFull(kw) {
  const out = [];
  for (const c of pool) { fullScans++; if (c.tag.includes(kw)) out.push(c); }
  return out;
}
suggestFull('a'); suggestFull('ab'); suggestFull('abc');
console.assert(fullScans === pool.length * 3, '全量版每次输入都重扫整个池');
```

注意 `seen` 这个「处理过」集合才是增量的核心——它把「重扫全量池」变成了「只扫新来的」。这个思路和[页面请求接口的大规模并发控制](/2026/120448621.html)里的「已完成集合」是同一个东西。另外 `cache` 要有上限，否则每敲一个字符就存一份结果，内存会随输入次数线性增长，这一点和[前端常用的缓存方法](/2021/022546100.html)里讨论的淘汰策略是同一类问题。

### 本节速查

| 场景 | 关键动作 | 收益量级 |
| --- | --- | --- |
| 候选池固定、输入高频变化 | 加「已处理」Set，别每次全量重算 | 实测 400 倍以上 |
| 同关键词会被反复敲 | 结果缓存进 Map | 再省一倍 |
| 全量重算无法避免 | 至少把 `filter+indexOf` 换成 `new Set` | 实测 400 倍 |
| 输入还要发请求 | 先[防抖](/2021/120712612.html)再谈去重 | 省的是请求数，不是 CPU |

## 十一、把前面所有结论收成三条能直接抄的写法

绕了一大圈，实际项目里我只用三种形态。选择依据就是第一节那三个问题。

**默认款**，覆盖 95% 的原始值数组：

```js
function dedupe(list) {
  return Array.isArray(list) ? Array.from(new Set(list)) : [];
}
```

`Array.isArray` 那个守卫不是防御式编程的洁癖，是 2.5 节里那个具体事实：`new Set('aab')` 会静默给你两个字符而不是报错。`Array.from` 而不是解构，是因为 6.1 节测到两者耗时相同、但 `Array.from` 还能顺手接第二个参数做映射，少一次中间数组。

**对象数组款**，按 key 去重并明确保留哪一条：

```js
function dedupeBy(list, keyOf, keep = 'first') {
  if (!Array.isArray(list)) return [];
  const out = [];
  if (keep === 'first') {
    const seen = new Set();
    for (const item of list) {
      const k = keyOf(item);
      if (!seen.has(k)) { seen.add(k); out.push(item); }
    }
  } else {
    const map = new Map();
    for (const item of list) map.set(keyOf(item), item);  // 位置取首条，内容取末条
    out.push(...map.values());
  }
  return out;
}
```

这里用 `Set` 而不是 `Map` 存键，是因为第七节测到 `Map` 版内存翻倍（+18.4 对 +8.8 兆）。「保留末条」分支的顺序语义我专门验过，写在注释里，因为它不符合多数人的直觉。

**大数值集款**，只在 32 位整数、百万级、无 NaN 时用：

```js
function dedupeIntIds(typed) {          // 入参必须是 Int32Array，且无 NaN
  typed.sort();                          // 默认数值序，原地，无 ToString
  let w = 0;
  for (let i = 0; i < typed.length; i++) {
    if (i === 0 || typed[i] !== typed[i - 1]) typed[w++] = typed[i];
  }
  return typed.subarray(0, w);           // 零拷贝视图
}
```

94.6 毫秒对 383.5 毫秒（第四节和 6.2 节），快 4 倍，而且 `subarray` 不复制。代价是它改了入参、丢了原始顺序、NaN 会变 0——这三条我都实测过，所以函数名和注释里全写了约束。

### 全篇速查

| 你要做的事 | 直接结论 | 依据章节 |
| --- | --- | --- |
| 原始值数组去重 | `Array.from(new Set(list))` | 第二、三节 |
| 数组里有 NaN | 别用 `filter` 加 `indexOf`，会静默丢元素 | 2.1 |
| 数组可能稀疏 | 先想清楚要不要那个 `undefined` | 2.2 |
| -0 有业务含义 | 别过 `Set`，会被规范化成 +0 | 2.3 |
| 元素是对象 | `Set` 无效，走 `dedupeBy` | 2.4、第七节 |
| 数据量在几千以内 | 随便写，都在 0.2 毫秒以内 | 4.2 |
| 想解释「为什么慢」 | 先数独立值个数 u，再谈 n | 4.3 |
| 要合并两个大数组 | `concat`，别 `push(...)` | 第五节 |
| 十万以上要省内存 | 用完的 Set 及时置空，别 Map 双持 | 6.1 |
| 想让页面不卡 | 优化插入，不是优化去重 | 第八节 |
| 想把计算交给 Worker | 先测传输成本，多数情况是亏的 | 第九节 |
| 每次输入都重算同一个池 | 加「已处理」Set，收益 400 倍 | 第十节 |

## 十二、这次测量踩的坑，以及我不太放心的一部分数字

这一节是我写给未来的自己的，因为里面每一条都会让人误以为「已经测准了」。

**一、我自己记错过一位小数。** 早期批次里 `n=10000` 的 `filter+indexOf` 我记成 3.96 毫秒，重跑才发现是 39.358 毫秒。发现它不是因为我觉得哪里不对，而是我拿「规模翻倍耗时应翻四倍」去校验整张表，那一行怎么都对不上。**任何声称是二次曲线的表格，第一遍就该检查这个比例。**

**二、后台标签页的定时器节流，能凭空造出一个 20 倍假的数字。** 第一次测 `setTimeout` 分片，总耗时 2035 毫秒、最大帧间隔 1853 毫秒，而同批数据同步跑只要 44 毫秒。这个矛盾明显到不可能真，唯一解释是那个自动化标签页不是前台，Chrome 把 `setTimeout` 节流到了每秒一次。修法是两件事：改用 `MessageChannel` 让出，以及在每条测量里附带 `visibilityState` 和 `hasFocus()`——**没有环境记录的数字一律作废重跑**。

**三、`performance.measureUserAgentSpecificMemory()` 在这个环境里从不 resolve。** 我按文档写了 `await`，结果页面卡到 60 秒看门狗超时，日志里只有 `{"fallback":"watchdog"}`。退回到 `performance.memory.usedJSHeapSize` 之后能跑，但增量测不出来（第十节已说明），所以浏览器侧的内存数据我基本放弃了。

**四、测内存时忘了让结果活着，八种方法增量全是 0。** `dedup-mem.js` 第一版写的是 `keep = M[method](data).length`，容器立刻不可达，`gc()` 之后增量当然为 0。这个错误很隐蔽，因为「全是 0」看起来像是「这些方法内存开销都可忽略」，而不是「我的探针坏了」。

**五、D4 那个「全量 filter+indexOf」的用例本身写错了。** 我写的是 `slice.filter((x, i, a) => a.indexOf(x.tags) === i)`，但 `a` 是对象数组、`x.tags` 是字符串，`indexOf` 恒为 `-1`，去重结果长度是 0。修成先 `map` 出字符串数组再跑，耗时从 14913 毫秒变成 14884 毫秒——**数字几乎没变，但那份数据当时是完全无效的**。这是我最想记下来的一条：耗时看着合理，不代表被测的东西是你以为的那个。校验唯一性输出的长度，比校验耗时重要。

**六、同步阻塞发生在首帧之前，长任务采样是空的。** D2 主线程版的 `longtasks` 数组两次都是空的，但帧间隔明明有 56 毫秒。原因是 `PerformanceObserver` 挂在页面首个脚本里，而那段计算就在同一个脚本里同步跑完，观察器还没来得及生效。修法是 `warm()`：等 3 个 `requestAnimationFrame` 之后再开工。

**七、时钟精度默认是 100 微秒。** 非 `crossOriginIsolated` 页面里 `performance.now()` 被降精度，测 0.1 毫秒级别的东西毫无意义。我在服务响应头加了 `Cross-Origin-Opener-Policy: same-origin` 和 `Cross-Origin-Embedder-Policy: require-corp`，实测精度恢复到 0.005 毫秒（日志里 `clk: 0.004999995`）。**任何要测亚毫秒的浏览器实验，第一件事是把这个开关打开并记录。**

**八、同一份代码两次加载能差 40%，个别项差三个数量级。** 浏览器 D1 页对象哈希两次是 0.14 与 0.12 毫秒（正常抖动），但 D5 的绘制阶段两次是 0.3 与 488 毫秒。这种抖动我定位不了，所以本文里所有浏览器侧的结论只在跨数量级时才敢下——「快 20%」这种说法我不写。

还有几项我明确没测，避免读者当成已知：Node 20 与 22 上的同类曲线（V8 的 `Set` 实现换过，很可能不同）；`Array.prototype.toSorted`/`toReversed` 这类新方法的去重表现（Node 18 上没有）；`WeakSet` 在对象引用去重里的实际收益；以及移动端真机上第八节那个插入占比——桌面 Chromium 的 87% 到 92%，手机上大概率更高，但我没测。

## 十三、收尾

去重这题之所以值得写这么长，是因为它把 JavaScript 最不舒服的一个特质暴露得很干净：**判等规则有四套，而你的业务只会用「相等」这一个词去描述它们**。NaN、-0、`0` 与 `'0'`、稀疏位、原型链上的键名，五个输入就能让十种写法给出六种结果，且大部分错法是静默的、不报错的、单测不写就发现不了的。

至于性能，我这次最大的收获是**放弃了「O(n²) 就是慢」这种标签式判断**。`filter` 加 `indexOf` 在 n=20000、u=1 时 0.167 毫秒，在 u=n 时 158 毫秒——同一个函数、同一个长度，近千倍的差。真正该做的优化也不在换容器上：在浏览器里它只占渲染链路的 3%，在反复计算的场景里换成增量能拿 400 倍。**先去数一数你的 u 有多大、你的重算有多少次，再决定要不要动那行 `new Set`。**

相关：
[前端 JS 常用的字符串、数组与对象方法清单](/2026/120442378.html)
[js 遍历数组及对数组进行增删改查方法汇总](/2020/102142099.html)
[2026 年春深圳前端面试（二）](/2026/120462783.html)
[一个页面从输入 URL 到页面展示只要搞定几件事](/2026/120411296.html)

## 附：一段能复跑全部边界断言的脚本

把前面各节的论证代码收成一个文件，`node dedupe-assert.js` 跑一遍，全部通过才输出 `ALL PASS`。它的价值不是「我又测了一遍」，而是**下次你改去重工具函数时，它能告诉你有没有踩回这些静默错误**。

```js
// dedupe-assert.js —— node dedupe-assert.js
const assert = (cond, msg) => {
  if (!cond) { console.error('FAIL: ' + msg); process.exitCode = 1; }
};

// 一、判等规则
assert((NaN === NaN) === false, '=== 不认 NaN');
assert(Object.is(NaN, NaN) === true, 'Object.is 认 NaN');
assert(new Set([NaN, NaN]).size === 1, 'Set 用 SameValueZero');
assert((-0 === 0) === true && Object.is(-0, 0) === false, '-0 与 0：=== 相等、Object.is 不等');
assert(new Set([-0, 0]).size === 1, 'SameValueZero 不区分 -0');

// 二、NaN 的三种错法
const nanArr = [1, NaN, 2, NaN, NaN];
assert([...new Set(nanArr)].length === 3, 'Set 保留一个 NaN');
assert(nanArr.filter((x, i, a) => a.indexOf(x) === i).length === 2, 'indexOf 版静默丢 NaN');
assert(nanArr.filter((x, i, a) => a.findIndex(y => y === x) === i).length === 2, 'findIndex 版同样静默丢 NaN');

// 三、-0 的符号
const src = [1, -0, 0, -0];
const z1 = [...new Set(src)];
const z2 = src.filter((x, i, a) => a.indexOf(x) === i);
assert(Object.is(z1[1], -0) === false, 'Set 把 -0 规范成 +0');
assert(Object.is(z2[1], -0) === true, 'indexOf 版保留 -0');
assert(1 / z1[1] === Infinity && 1 / z2[1] === -Infinity, '用 1/x 验符号');

// 四、稀疏位
const sp = [1, , 3];
assert(sp.length === 3 && (1 in sp) === false, '空洞不是 undefined 元素');
assert([...new Set(sp)].length === 3, 'Set 把空洞读成 undefined');
let cb = 0; sp.filter(x => { cb++; return true; });
assert(cb === 2, 'filter 跳过空洞');
assert(new Set([, , ,]).size === 1, '全空洞数组 Set 只留一个');

// 五、对象哈希三种写法
const ks = ['__proto__', '__proto__', 'constructor', 'constructor', 'toString', 'toString', 'ok'];
const v1 = (() => { const m = {}, o = []; for (const x of ks) if (!m[x]) { m[x] = 1; o.push(x); } return o; })();
const v2 = (() => { const m = {}, o = []; for (const x of ks) if (!m.hasOwnProperty(x)) { m[x] = 1; o.push(x); } return o; })();
const v3 = (() => { const m = Object.create(null), o = []; for (const x of ks) if (m[x] === undefined) { m[x] = true; o.push(x); } return o; })();
assert(v1.join() === 'ok', '!m[x] 被原型链吞掉');
assert(v2.length === 5, 'hasOwnProperty 版对 __proto__ 完全不去重');
assert(v3.join() === '__proto__,constructor,toString,ok', 'Object.create(null) 正确');
assert(Object.keys({ 0: 1, '0': 2, true: 3, 'true': 4 }).length === 2, '对象键走 ToString');
assert(Object.keys({ 0: 1, b: 2, 1: 3, 10: 4 }).join() === '0,1,10,b', '整数键提前并数值排序');

// 六、组合键与 Map 语义
const k1 = { u: 'a|b', t: 'c' }, k2 = { u: 'a', t: 'b|c' };
assert(k1.u + '|' + k1.t === k2.u + '|' + k2.t, '分隔符冲突');
assert(`${k1.u.length}:${k1.u}${k1.t.length}:${k1.t}` !== `${k2.u.length}:${k2.u}${k2.t.length}:${k2.t}`, '长度前缀不冲突');
assert(JSON.stringify({ a: 1, b: 2 }) !== JSON.stringify({ b: 2, a: 1 }), 'JSON 键看插入顺序');
const mm = new Map();
for (const o of [{ id: 1, v: 'first' }, { id: 2, v: 'x' }, { id: 1, v: 'last' }]) mm.set(o.id, o);
const mo = [...mm.values()];
assert(mo.map(o => o.id).join() === '1,2' && mo[0].v === 'last', 'Map 位置取首条、内容取末条');

// 七、展开与迭代器
assert([...new Array(1000000).fill(1)].length === 1000000, '[...arr] 不受参数栈限制');
assert(new Set(new Array(1000000).fill(1)).size === 1, 'Set 同样不受限');

if (!process.exitCode) console.log('ALL PASS');
```

这套断言只覆盖**正确性**，不覆盖性能——性能那部分必须自己跑基准，而且要记住第十二节那几条：跨批次拼接的数字要重跑自洽性检查、没记录运行环境的浏览器数字一律作废。


