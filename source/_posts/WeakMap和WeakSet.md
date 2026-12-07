---
title: WeakMap 和 WeakSet
top: false
img: /medias/featureimages/4.jpg
toc: true
mathjax: false
summary: >-
  WeakMap / WeakSet 到底“弱”在哪：从强引用为什么会导致内存泄漏讲起，用一段可运行的 Node 脚本亲眼验证垃圾回收，再逐项对齐
  Map/Set 的区别，说明“不可遍历、没有 size、没有 clear”是弱引用的必然结果而不是设计缺陷， 最后给 6 个实战场景和面试高频追问。
tags:
  - 前端面试
  - JavaScript
  - ES6
  - 内存管理
categories:
  - 前端面试
abbrlink: 64813
date: 2026-12-04 13:00:00
updated: 2026-12-04 13:00:00
password:
---

**一句话：`WeakMap` / `WeakSet` 是“弱引用”版的 `Map` / `Set`——它们持有的对象不会阻止垃圾回收，键（成员）一旦被回收，条目就自动消失。代价是不能遍历、没有 `size`、没有 `clear`。**

面试里这道题几乎不会单独问，它总是跟在“内存泄漏怎么排查”“Vue3 响应式为什么用 WeakMap”“怎么给对象写私有属性”后面出现。所以光背四条特点是不够的，真正要能回答的是：**为什么弱引用必然导致不可遍历？**说不清这一点，面试官一句“那如果我要遍历怎么办”就把你问死了。

> ⚠️ 先纠正一个流传很广的错误说法：**不是“键和值都必须是对象”**。`WeakMap` 只有**键**必须是对象，**值可以是任意类型**（数字、字符串、函数都行）；`WeakSet` 的**成员**必须是对象。这本身就是一个高频陷阱。

<!-- more -->

## 一、先看 Map / Set 是怎么把内存吃掉的

`Map` 和 `Set` 存对象时，持有的是**强引用**。这意味着：**只要这个 Map 还活着，它里面的 key 和 value 就永远活着**——哪怕那个对象在业务上早就“没用了”。

最典型的两个场景：

```js
// 场景 1：给 DOM 节点存扩展数据
const nodeData = new Map();

function bind(node) {
  nodeData.set(node, { count: 0, history: [] });  // Map 强引用了 node
}

function remove(node) {
  node.parentNode.removeChild(node);  // DOM 树上摘掉了
  // 但 nodeData 里还有它 → 节点和整棵子树都回收不掉 → 泄漏
}
```

节点从页面上删掉了，用户看不见了，但 `Map` 这条引用还在，GC 判定它“可达”，于是这个 DOM 节点连同它的属性、事件监听、子树全部留在内存里。列表页反复刷新几十次，内存就是几十 MB 地涨。

```js
// 场景 2：缓存以对象为 key 的计算结果
const cache = new Map();
function compute(configObj) {
  if (cache.has(configObj)) return cache.get(configObj);
  const r = expensive(configObj);
  cache.set(configObj, r);   // configObj 被永久"钉住"了
  return r;
}
// 想不泄漏只能自己写淘汰策略：LRU、上限、定时清理……
```

所以问题的根源是：**我把对象当 key 用了，但对象明明才是“主人”，我这个附属数据反而把它的生命拉长了。** `WeakMap` 就是专门治这个的。

## 二、WeakMap / WeakSet 的 API（很短，必须记牢）

```js
const wm = new WeakMap();
const key = { id: 1 };

wm.set(key, '任意值都可以');  // ✅ 值不做限制
wm.get(key);                  // '任意值都可以'
wm.has(key);                  // true
wm.delete(key);               // true / false

wm.set('字符串', 1);          // ❌ TypeError: Invalid value used as weak map key
wm.set(Symbol('s'), 1);       // ❌ 同样报错！Symbol 不是对象
wm.set(42, 1);                // ❌ 原始值一律不行
```

```js
const ws = new WeakSet();
const a = {}, b = {};

ws.add(a);
ws.has(a);        // true
ws.has(b);        // false
ws.delete(a);     // true

ws.add(1);        // ❌ TypeError: Invalid value used in weak set
ws.size;          // ❌ undefined —— 没有 size
ws.forEach;       // ❌ undefined —— 不能遍历
ws.clear();       // ❌ TypeError: ws.clear is not a function
```

构造函数支持传一个可迭代的“键值对数组 / 对象数组”，但**不会自动把原始值转成对象**：

```js
new WeakMap([[obj1, 1], [obj2, 2]]);  // ✅
new WeakSet([obj1, obj2]);             // ✅
new WeakMap([[1, 2]]);                 // ❌ 直接抛错，不像 Map 那样能存
```

> 记忆口诀：**WeakMap 只有 `set/get/has/delete` 四个方法，WeakSet 只有 `add/has/delete` 三个。** 除此之外一律没有。

## 三、“弱”到底弱在哪：一条边是不是 GC 的根可达路径

浏览器的 GC 主流是**标记-清除**（mark-sweep）：从一堆“根”（全局对象、当前调用栈、正在使用的变量）出发，沿着引用关系往外走，**走得到的就留着，走不到的就回收**。

```
Map 的情况：  wm(可达) ──强引用──> node(可达) ──> 整棵 DOM 子树   ⇒ 全部存活
WeakMap 情况：wm(可达) ──弱引用──> node(已无其他引用)             ⇒ node 被回收，条目自动消失
```

弱引用的意思是：**这条边不参与“可达性”计算**。`node` 是不是该死，只看它有没有别的**强**引用者，`WeakMap` 不投票。

下面这段可以在 Node 里**真的跑起来**（`node --expose-gc demo.js`），把这件事变成看得见的证据：

```js
// demo.js —— 用 node --expose-gc demo.js 运行
function test(UseWeak) {
  const store = UseWeak ? new WeakMap() : new Map();

  let key = { name: '一个本来该早点死掉的对象' };
  store.set(key, new Array(1e6));        // 附了一个百万元素的大对象当值

  // 拿一个弱引用盯住 key，用来观察它有没有被回收
  const spy = new WeakRef(key);
  key = null;                            // 业务侧彻底丢弃

  global.gc();                           // 手动触发一次 GC

  const alive = spy.deref();
  console.log(UseWeak ? 'WeakMap' : 'Map', '→ key 是否还活着:', alive !== undefined);
}

test(false);  // Map     → key 是否还活着: true    （Map 把它钉住了，百万数组一起陪葬）
test(true);   // WeakMap → key 是否还活着: false   （key 已回收，那个百万数组也被释放了）
```

同一个脚本、同一个 key，唯一区别是容器强引用还是弱引用——这就是“不阻止垃圾回收”的全部含义。

## 四、逐项对照（以及为什么“不可遍历”是必然的）

| 特性 | Map / Set | WeakMap / WeakSet |
| ---- | ---- | ---- |
| 键 / 成员类型 | 任意类型 | **仅对象**（`WeakMap` 的值仍可以是任意类型） |
| 引用强度 | 强引用，参与可达性计算 | 弱引用，不参与可达性计算 |
| 对垃圾回收的影响 | 阻止 key 被回收 | 不阻止，key 死了条目就消失 |
| 可迭代性 | `forEach` / `keys()` / `values()` / `entries()` / `for...of` / 可展开 | **完全不可遍历**，`Symbol.iterator` 都没有 |
| `size` 属性 | 有 | **无**（`undefined`） |
| `clear()` | 有 | **无**，想清空只能重新 `new` 一个 |
| `delete()` | 有 | 有（这个容易漏，它是有的） |
| 条目数量可观测 | 随时可知 | **永远不可知** |
| 能否 polyfill | 可以 | **不能**（弱引用语义依赖引擎，JS 层模拟不出来） |
| 典型用途 | 常规业务数据存储 | 给对象挂元数据 / 临时关联 / 私有数据 / 缓存 |
| 性能 | 需要长期维护强引用与哈希表 | 死键在下一轮 GC 被顺手清掉，不需要你维护 |

关于“性能”这一行我要打个折扣：**别把“性能更高”当成选型理由。** 弱引用不会让 `set/get` 变快（底下同样是哈希结构），它省的是**内存的长期占用**和你的**手动清理成本**。面试时如果照着笔记说“WeakMap 性能更高”，被追问一句“高在哪、有测试数据吗”就很被动。正确说法是：*“ WeakMap 减少了内存驻留和手动维护的生命周期成本，不是让单次操作更快。”*

### 为什么弱引用一定不能遍历？

这是本题最出彩的一问，答案不是“官方没实现”，而是**语义上自相矛盾**：

1. 死键什么时候被清理，取决于 GC 什么时候跑——这在 JS 里是**不可观测、不确定**的时刻。
2. 如果允许遍历，那么“同一个时刻遍历两次结果不同”“`size` 从 100 变成 97 而你什么都没做”就成了正常现象。语言不能把一个**实现细节（GC 时机）**暴露成**可观测行为**，否则代码没法写。
3. 同理，`size`、`clear`、`forEach` 都会间接泄露“某个对象已经被回收了”这个信息，所以一律不给。

> 所以正确表述是：**不可遍历不是功能缺失，而是弱引用语义的必要代价。**（TC39 当年明确讨论过这点。）

## 五、实战场景（六个，都能直接落到项目里）

### 1. 给 DOM 节点 / 第三方对象挂元数据

```js
const meta = new WeakMap();   // node -> 统计信息

function track(node) {
  if (!meta.has(node)) meta.set(node, { views: 0 });
  const m = meta.get(node);
  m.views++;
}
// 节点被 removeChild 掉之后，不用写任何清理代码，这条记录自己就没了
```

这正是老 `jQuery.data()` 那套全局 cache 对象的历史痛点（jQuery 早期就是靠一个内部对象 + expando id 存数据，节点删了 cache 不清就泄漏）。**只要你想“把数据挂在别人的对象上”，第一反应就应该是 WeakMap。**

### 2. 实现真正的私有属性

```js
const _token = new WeakMap();

class Account {
  constructor(token) {
    _token.set(this, token);       // 外部拿不到 _token，就读不出 token
  }
  showMasked() {
    return '****' + String(_token.get(this)).slice(-4);
  }
}
```

实例销毁，私有数据跟着销毁（`this` 是被弱引用的）。ES2022 的 `#token` 语法已经内置了这个能力，但 WeakMap 版本在两种情况下仍有用：① 需要在**多个模块间共享**这个私有字段；② 要兼容不支持 `#` 的运行时。

### 3. 以对象为参数的缓存 / 记忆化

```js
const parsed = new WeakMap();

function parseConfig(cfgObj) {
  if (parsed.has(cfgObj)) return parsed.get(cfgObj);
  const result = deepNormalize(cfgObj);   // 昂贵计算
  parsed.set(cfgObj, result);
  return result;
}
```

`cfgObj` 被业务丢弃后缓存条目自动失效，**缓存不会无限增长**，不用写 LRU。这是 WeakMap 最“教科书”的用法。

### 4. 事件监听 / Observer 注册表，防止忘 `off`

```js
const observers = new WeakMap();   // el -> ResizeObserver

function autoLayout(el) {
  if (observers.has(el)) return;    // 避免重复注册
  const ro = new ResizeObserver(() => layout(el));
  ro.observe(el);
  observers.set(el, ro);
}
// 组件卸载后 el 不可达 → 条目消失 → 不会出现"注册表把整个页面留在内存里"
```

### 5. WeakSet：标记“这个对象我已经处理过了”

```js
const wired = new WeakSet();

function initWidget(el) {
  if (wired.has(el)) return;   // 幂等：同一个元素反复调用只生效一次
  wired.add(el);
  el.addEventListener('click', onClick);
}
```

去重、防循环引用、防止重复注入都属于这一类。注意区分：<strong>遍历过程中临时用的“已访问集合”要用普通 `Set`</strong>（比如手写 `JSON.stringify` 检测循环引用时，那是祖先栈，遍历期间必须强持有）；`WeakSet` 适合<strong>跨时间存活</strong>的“这个对象被我标记过了”记录。

### 6. 框架内部就在用（Vue3 / React）

这一段是回答“你在项目里用过吗”的最好素材：

```js
// Vue3 @vue/reactivity 的简化逻辑
const targetMap = new WeakMap();      // target -> key -> Dep（依赖收集表）
const reactiveMap = new WeakMap();    // target -> Proxy（同一个对象只包一次）

function reactive(target) {
  if (reactiveMap.has(target)) return reactiveMap.get(target);
  const proxy = new Proxy(target, handlers);
  reactiveMap.set(target, proxy);
  return proxy;
}
```

**为什么这里必须是 WeakMap？** 因为 key 是用户的响应式数据对象。组件卸载、数据被丢弃之后，如果依赖收集表还强引用着它，那这棵数据、以及挂在上面的所有 effect/订阅关系都回收不掉，SPA 跑久了必然涨内存。用 `WeakMap` 就正好：**数据对象没了，它的依赖关系也自动没了。**

React 同理——`react-dom` 内部用 `WeakMap` 缓存 `DOM 节点 → 内部实例(Fiber)` 的映射，节点被卸载后不会因为这层映射而留在内存里。

## 六、到底该用哪个（结论清单）

**用 WeakMap / WeakSet，当你：**

- 想把数据**挂在别人的对象上**（DOM 节点、第三方库返回的对象、组件实例），又不想影响它的生命周期
- 需要**自动清理**的缓存：容器只在该对象还活着的时候提供数据
- 实现**私有属性 / 私有状态**、需要跨模块但不希望外部读到的数据
- 做**幂等标记**：“这个对象处理过了没有”
- 不想为“记得 delete”这件事负责——**没有清理成本**

**用 Map / Set，当你：**

- 需要**遍历**集合内容、需要 `size`、需要“清空”这个语义
- key 是**原始值**（字符串、数字、id）——这时根本用不了 WeakMap
- 这份数据**就是要长期存在**，你希望明确控制它的生命周期
- 需要按 key 顺序访问（`Map` 保持插入序），或做集合运算（交集/并集/差集）

> 我的经验是把它当成一个判断题：**“这份数据的生死，应该跟这个对象绑定，还是独立存在？”** 跟对象绑定 → WeakMap；独立存在（是业务主数据）→ Map。

## 七、面试高频追问（附答法）

**Q：`WeakMap` 的键被回收后，`get(key)` 返回什么？**
A：拿不到——因为 key 已经没了，你手上不可能还持有一个“活着的引用”去 `get`。如果你能 `get`，说明 key 还活着（你手里就有强引用），那它压根不会被回收。这题是逻辑陷阱，回答“返回 undefined”其实是不严谨的。

**Q：`value` 是强引用还是弱引用？**
A：<strong>`WeakMap` 只对 key 弱，value 是强引用</strong>——只要 key 还活着，value 就一定活着（哪怕它是个原始值或一个巨大的对象）。`WeakSet` 里只有成员，全部弱。

**Q：那 WeakMap 也会泄漏？**
A：会，而且泄漏方式很隐蔽：<strong>`value` 里反过来引用了 `key`</strong>。

```js
const wm = new WeakMap();
let node = document.querySelector('#big');
wm.set(node, { redraw() { node.style.color = 'red'; } });  // value → node（闭包）
node = null;
// 只要 wm 活着（模块级变量就是全局可达），value 活着 → value 里的闭包引用着 node → node 永远回收不掉
```

解法：在 value 里用 `this` / 参数传递，或者用 `WeakRef` 包一层，**不要在 value 里闭包捕获 key**。

**Q：key 什么时候被清掉？能立即生效吗？**
A：**不能保证。** 弱引用条目只在“某次 GC 之后”才消失，而 GC 时机由引擎决定。所以绝不要靠“`wm.has(obj)` 变成 false”来触发业务逻辑，也不要拿 `WeakMap` 当计数器、状态机。需要“对象被回收时做点事”，用 ES2021 的 `FinalizationRegistry`（但同样不保证一定执行、不保证时机）。

**Q：`WeakMap` 和 `WeakRef` 有什么区别？**
A：`WeakMap` 是“一堆键 → 值”，通过“键是否可达”间接工作，你能正常 `get/set`；`WeakRef` 是“单个对象的弱引用”，必须 `.deref()` 才能拿到对象（可能拿到 `undefined`）。要“给对象挂数据、自动清理”用 `WeakMap`；要“我随时可能不需要它、但别拦着它回收”用 `WeakRef`（典型是观察者列表、图片缓存）。`FinalizationRegistry` 则负责“对象被回收后通知我一下”。

**Q：为什么 `Symbol` 不能当 WeakMap 的键？**
A：因为 `WeakMap` 的清理依赖“对象是否可达”，而 **Symbol 是不可见的、无法被强引用住的原始值**——`Symbol('x')` 每次都是新值，你根本没法确定地把它取回来。若允许做键，等于出现“永远查不到也永远清不掉”的条目。

**Q：`WeakMap` 能 polyfill 吗？**
A：不能真正 polyfill。可以用 `Map` + 给对象打 id 标记来模拟接口，但“不阻止 GC”这条核心语义在 JS 层写不出来，所以模拟版本反而会泄漏。`WeakMap` 的 polyfill 从来只能叫“能跑的 API 形状”。

**Q：怎么在项目里排查这类泄漏？**
A：Chrome DevTools → Memory → 拍 Heap Snapshot，按构造函数过滤 `WeakMap` / `Array`，看 Retainers 里有没有一个模块级的 Map 把已经不用的 DOM/对象拖住了。更直接的信号是：**切了十几个页面后 Heap 曲线只涨不降**，而 detached nodes 数量在增长。

**Q：`Map` 也存对象，那我每次用完记得 `delete` 不就行了？**
A：可以，但依赖“每个地方都记得删”——现实里是异步回调、组件卸载钩子、第三方库内部对象，很难保证全覆盖。<strong>`WeakMap` 把“记不记得清理”从正确性问题变成了引擎默认行为。</strong>

## 八、30 秒速答模板

如果只给你半分钟：

> `WeakMap` 和 `WeakSet` 是 ES6 提供的<strong>弱引用</strong>集合。`Map`/`Set` 持有对象时是强引用，会让这些对象一直可达、回收不掉，用它做 DOM 元数据或缓存就得自己写 `delete`、LRU；`WeakMap`/`WeakSet` 的键（成员）只是<strong>弱引用</strong>，不参与 GC 的可达性判断，对象一旦没有别的强引用就被回收、条目自动消失。代价是：<strong>只有 `set/get/has/delete`（`WeakMap`）或 `add/has/delete`（`WeakSet`），不可遍历、没有 `size`、没有 `clear`</strong>——因为清理时机取决于 GC，而 GC 时机是不可观测的，一旦允许遍历就等于把实现细节泄露成了可观测行为。注意 `WeakMap` 只有<strong>键</strong>必须是非原始的对象，<strong>值可以是任意类型</strong>，且值对键的引用仍然是强的（value 里闭包捕获 key 会照样泄漏）。典型用途：给对象挂元数据、私有属性、以对象为 key 的缓存、幂等标记；Vue3 响应式的 `targetMap`、`reactiveMap` 就是用它保证“组件卸载后依赖关系能随数据一起回收”。

## 写在最后

这道题的分层和虚拟列表很像：

1. **能背出“弱引用 / 不可遍历 / 无 size / 无 clear”** —— 及格，看过文档。
2. **能说清 `WeakMap` 的 value 是强引用、`Symbol` 不能当键、`delete` 是有的** —— API 真的用过。
3. **能解释“为什么弱引用必然不能遍历”（GC 时机不可观测）** —— 理解语义，不是背结论。
4. **能说出 value 反指 key 导致的泄漏、`FinalizationRegistry` 的取舍、Vue3 `targetMap` 为什么是 WeakMap** —— 写过代码、踩过内存问题。

第三点是绝大多数人答不上来的，也是我认为这题唯一值得记的东西：<strong>`WeakMap` 不是“少功能的 Map”，它是“用功能换掉了清理责任”的另一套抽象。</strong>
