---
title: JSON.parse(JSON.stringify(obj)) 深拷贝白话拆解：它丢的、变的、炸的，逐条跑给你看
top: false
img: /medias/featureimages/36.jpg
toc: true
mathjax: false
summary: >-
  这行代码不是「拷贝」，而是「翻译两遍」：先把对象翻译成字符串，再把字符串翻译回对象。 凡是 JSON
  表达不了的东西，它只有三种处理方式——静默丢掉、悄悄改写、或者直接抛错。 本文用本地探针把 19
  种情形逐条跑出真实输出，再给出「什么时候它其实没问题」的判断清单和替代方案。
tags:
  - JavaScript
  - 前端面试
  - 基础原理
categories:
  - 前端面试
abbrlink: 18621
date: 2026-12-07 15:00:00
updated: 2026-12-07 15:00:00
password:
---

**一句话结论：`JSON.parse(JSON.stringify(obj))` 做的不是拷贝，而是「序列化 + 反序列化」——先把对象翻译成一段字符串，再把字符串翻译回一个新对象。凡是 JSON 这门语言表达不了的东西，它只有三种下场：静默丢掉、悄悄改写、或者直接抛错。真正危险的从来不是抛错的那两种，而是那些不报错的。**

几乎每篇讲深拷贝的文章都会给出这行代码：

```js
const copy = JSON.parse(JSON.stringify(obj));
```

它错在哪？不是错在「不够优雅」，而是错在**它把「拷贝一个对象」偷偷换成了「把这个对象用 JSON 描述一遍，再照着描述重建一个」**。这两件事在很多情况下结果一样，但在下面这些情况下完全不是一回事：

- 你的对象里有 `Date`、`Map`、`Set`、`RegExp`、类实例
- 你的对象里有 `undefined`、函数、`Symbol`、不可枚举属性、getter
- 你的对象里有 `NaN`、`Infinity`、`-0`、稀疏数组、共享引用、`BigInt`
- 你的对象里有循环引用

为了不把结论写成口号，我写了一个探针脚本，把 19 种情形逐条跑了一遍。**下面所有输出都来自同一台机器的 Node v18.19.0，没有一条是我凭印象写的**：

```bash
ENV | node v18.19.0 | structuredClone function
01 Date       | typeof=string | 值=2026-12-07T00:00:00.000Z | 是 Date 实例=false
02 属性丢失   | 原 keys=a,u,f,s | 拷贝 keys=a
03 数组元素   | [1,null,null,null]
04 特殊数字   | {"n":null,"i":null,"ni":null}
05 负零       | 序列化文本={"z":0} | Object.is(-0)=false
06 BigInt     | 抛错 TypeError: Do not know how to serialize a BigInt
07 循环引用   | 抛错 TypeError: Converting circular structure to JSON
08 Map/Set    | {"m":{},"s":{}} | 是 Map=false | 是 Set=false
09 RegExp     | {"r":{}} | 是 RegExp=false
10 类实例     | constructor.name=Object | typeof greet=undefined
11 键丢失     | 原 ownKeys=3 | 拷贝 ownKeys=1 | 拷贝 keys=visible
12 getter     | 拷贝有 getter=false | 拷贝是普通值=true | 值=computed
13 稀疏数组   | 原 length=3 | 原 1 in=false | 拷贝 length=3 | 拷贝 1 in=true | 拷贝=[1,null,3]
14 共享引用   | 原 a===b=true | 拷贝 a===b=false
15 toJSON     | {"replaced":true}
16 大整数     | 原=9007199254740992 | 往返=9007199254740992 | 相等=true
17 耗时       | JSON 往返 2 万条=11.4ms
17 耗时       | structuredClone 同一份=12.8ms
17 体积       | JSON 文本长度=807790 字符
18 sc 类型    | Date=true | Map=true | Set=true | RegExp=true
18 sc 循环    | 克隆后 self.n=1
18 sc 函数    | 抛错 DOMException / DataCloneError
18 sc Symbol值| 抛错 DOMException / DataCloneError
18 sc 原型    | 类实例克隆后 constructor.name=Object
19 纯数据     | 改副本后原值=1 | 副本=999 | 嵌套已解耦=true
```

第 02、03、10、11、12 行是最该记住的：**它们一声不响地把你的数据改掉了**。第 19 行则是它唯一真正安全的情形。

> 本文不讨论任何第三方库的 API 细节，只讲这行代码本身的行为边界。理解了边界，选哪个方案是顺带的事。

<!-- more -->

## 一、先把「它到底做了什么」说白

### 1. 它是翻译，不是复印

你可以把深拷贝想成**复印**：把原件原样复制一份，日期还是日期，方法还是方法。

而 `JSON.parse(JSON.stringify(obj))` 干的是**翻译**：

```
对象  ──stringify──►  一段 JSON 文本  ──parse──►  新对象
（Date、Map、函数、原型…）      （只有 6 种数据形态）     （只剩文本里有的东西）
```

JSON 文本里能表达的只有这些：`number`、`string`、`boolean`、`null`、数组、**纯数据对象**（键值都是上面这些）。

**其余一律表达不了。** 而「表达不了」在代码里有三种处理方式：

| 处理方式 | 典型例子 | 你能发现吗 |
| --- | --- | --- |
| 静默丢掉 | `undefined`、函数、`Symbol` 键、不可枚举属性、原型方法 | ❌ 没有任何报错 |
| 悄悄改写 | `Date`→字符串、`Map`/`Set`/`RegExp`→`{}`、`NaN`→`null`、`-0`→`0`、空洞→`null` | ❌ 没有任何报错 |
| 直接抛错 | 循环引用、`BigInt` | ✅ 至少你知道出事了 |

**抛错反而是最友好的**——它把问题摆到你面前。真正要命的是前两行：数据已经不对了，代码继续往下跑。

### 2. 记住一句口诀

> **JSON 是一份「值」的描述，不是「对象」的描述。**
> 它记得住你的数据长什么样，记不住你的数据是什么东西。

## 二、静默丢掉的四类（不报错，最危险）

### 1. `undefined`、函数、`Symbol` 值

```js
const src = { a: 1, u: undefined, f() {}, s: Symbol('x') };
const copy = JSON.parse(JSON.stringify(src));
Object.keys(src);   // => ['a', 'u', 'f', 's']
Object.keys(copy);  // => ['a']
```

对应输出第 02 行。**属性连键一起消失了**，不是变成 `undefined`。

数组里更阴险——它不会消失，而是<strong>占位变成 `null`</strong>：

```js
JSON.parse(JSON.stringify([1, undefined, () => {}, Symbol('y')]));
// => [1, null, null, null]
```

对应输出第 03 行。也就是说：**对象里是「删掉」，数组里是「填 null」**。这两套规则不一致，很容易在处理列表数据时踩到。

### 2. `Symbol` 键和不可枚举属性

```js
const sym = Symbol('k');
const src = { [sym]: 1, visible: 2 };
Object.defineProperty(src, 'hidden', { value: 3, enumerable: false });

const copy = JSON.parse(JSON.stringify(src));
Reflect.ownKeys(src).length;   // => 3（symbol 键 + visible + hidden）
Reflect.ownKeys(copy).length;  // => 1
Object.keys(copy);             // => ['visible']
```

对应输出第 11 行。`JSON.stringify` 只序列化**自有可枚举**属性，所以：

- `Symbol` 键 → 丢
- `Object.defineProperty` 定义的不可枚举属性 → 丢
- 原型链上的属性 → 丢（`for...in` 能看到，但 `stringify` 不看原型）

### 3. 原型与方法（类实例变成普通对象）

```js
class Person {
  constructor(name) { this.name = name; }
  greet() { return 'hi ' + this.name; }
}

const copy = JSON.parse(JSON.stringify(new Person('张三')));
copy.constructor.name;  // => 'Object'
typeof copy.greet;     // => 'undefined'
```

对应输出第 10 行。方法定义在原型上，JSON 只搬自有属性，所以**克隆体只剩下数据，方法全没了**。

这类问题在实际项目里最常见的形式是：**后端返回的 DTO 被 `JSON.parse(JSON.stringify())` 过一遍之后，你再调 `instanceof` 判断、或者调实例方法，直接失效**。

### 4. getter / setter 变成静态值

```js
const src = { get now() { return 'computed'; } };
const copy = JSON.parse(JSON.stringify(src));

Object.getOwnPropertyDescriptor(copy, 'now').get;    // => undefined
Object.getOwnPropertyDescriptor(copy, 'now').value;  // => 'computed'
```

对应输出第 12 行。`stringify` 会**把 getter 求值一次**，然后把结果当成普通值写进文本。所以克隆体不再「计算」，只保留那一刻的值——对于依赖 `get` 做惰性计算或缓存失效的模型，这是行为级的改变。

## 三、悄悄改写的五类（值还在，但已经不是那个东西了）

### 1. `Date` 变成字符串

```js
const copy = JSON.parse(JSON.stringify({ d: new Date('2026-12-07T00:00:00Z') }));
typeof copy.d;            // => 'string'
copy.d;                   // => '2026-12-07T00:00:00.000Z'
copy.d instanceof Date;   // => false
```

对应输出第 01 行。`Date` 有 `toJSON`，所以它能被序列化——但序列化出来的是 ISO 字符串，<strong>回来的是字符串，不是 `Date`</strong>。后续再调 `copy.d.getTime()` 直接报错。

### 2. `Map` / `Set` 变成空对象

```js
const copy = JSON.parse(JSON.stringify({
  m: new Map([['k', 1]]),
  s: new Set([1, 2]),
}));
// => { m: {}, s: {} }
copy.m instanceof Map;   // => false
copy.s instanceof Set;   // => false
```

对应输出第 08 行。**数据没丢，是「装着数据的容器」丢了**——`Map`/`Set` 的内容对 JSON 来说不是可枚举的自有属性，所以序列化成 `{}`。这是最容易被误判的一种：你以为「拷过去了」，其实里面是空的。

### 3. `RegExp` 变成空对象

```js
JSON.parse(JSON.stringify({ r: /ab+c/gi }));  // => { r: {} }
```

对应输出第 09 行。同一个道理，正则的 `source`、`flags` 都在内部槽里，不是自有属性。

### 4. 特殊数字被改写

```js
JSON.parse(JSON.stringify({ n: NaN, i: Infinity, ni: -Infinity }));
// => { n: null, i: null, ni: null }

const z = JSON.parse(JSON.stringify({ z: -0 }));
Object.is(z.z, -0);  // => false（已经变成 0）
```

对应输出第 04、05 行。JSON 语法里没有 `NaN` / `Infinity` / `-0`，`stringify` 统一处理成 `null` 和 `0`。做数值计算、坐标、金额这类场景要特别小心。

### 5. 结构被改写：空洞、共享引用、`toJSON`

**稀疏数组的空洞被填成 `null`：**

```js
const sparse = [1, , 3];
1 in sparse;                                    // => false（这是空洞）
const copy = JSON.parse(JSON.stringify(sparse));
1 in copy;                                      // => true（变成真实元素了）
copy;                                           // => [1, null, 3]
```

对应输出第 13 行。**「空洞」和「值为 `undefined` 的元素」在 JSON 里无法区分**，于是统一变成 `null`。

**共享引用被拆开：**

```js
const shared = { id: 1 };
const src = { a: shared, b: shared };
src.a === src.b;                                // => true（同一个对象）

const copy = JSON.parse(JSON.stringify(src));
copy.a === copy.b;                              // => false（变成两个独立对象）
```

对应输出第 14 行。这其实是深拷贝的正确语义，但很多人没意识到：**引用关系（谁和谁是同一个对象）在拷贝后全部消失**。做撤销栈、快照、diff 比较时，这一点会让你对「哪些东西该一起变」的判断全部失效。

**`toJSON` 会劫持结果：**

```js
const src = { real: 1, toJSON() { return { replaced: true }; } };
JSON.parse(JSON.stringify(src));  // => { replaced: true }
```

对应输出第 15 行。只要对象上带了 `toJSON`（`Date`、`Moment` 之类的对象都有），**你拿到的根本不是原对象的结构**，而是 `toJSON` 返回的那个东西。

## 四、直接抛错的两类

### 1. 循环引用

```js
const cyc = { name: 'root' };
cyc.self = cyc;
JSON.parse(JSON.stringify(cyc));
// TypeError: Converting circular structure to JSON
```

对应输出第 07 行。父节点引用子节点、子节点又引用父节点的树形结构，以及双向链表式的结构，都会在这里炸。

### 2. `BigInt`

```js
JSON.parse(JSON.stringify({ b: 1n }));
// TypeError: Do not know how to serialize a BigInt
```

对应输出第 06 行。`BigInt` 没有对应的 JSON 形态，`stringify` 不做兜底，直接抛。

### 3. 顺便说清「大整数精度」这件事

很多人会顺口说「JSON 往返会丢大整数精度」，实测结果要更准确一点：

```js
const big = 9007199254740993;
big;                        // => 9007199254740992（字面量本身就已经被 Number 抹平了）
JSON.parse(JSON.stringify({ big })).big;   // => 9007199254740992
```

对应输出第 16 行：**往返前后相等**。原因在于 `9007199254740993` 本身就超出 `Number` 的安全整数范围，在写进代码的那一刻就已经变成 `9007199254740992` 了，往返并没有额外制造损失。

所以正确的说法是：

- 用 `Number` 存大整数 → **在建模阶段**就已经丢精度，和 JSON 无关
- 用 `BigInt` 存大整数 → `stringify` **直接抛错**（第 06 行）
- 想让大整数安全过 JSON → **用字符串存**，回来再转

## 五、代价：多出一整份字符串

`JSON` 往返必须先把整个对象变成文本，再解析回来。对一份 2 万条记录的数组：

```bash
17 耗时 | JSON 往返 2 万条=11.4ms
17 耗时 | structuredClone 同一份=12.8ms
17 体积 | JSON 文本长度=807790 字符
```

对应输出第 17 行。两点要读准：

- **单次耗时和 `structuredClone` 是同一量级**，甚至这次还略快一点。所以「JSON 往返性能差」这个说法至少在这个量级上不成立。
- 真正的代价是**中间那份完整字符串**：这次是 807790 个字符。它意味着峰值内存里同时存在「原对象 + 完整文本 + 新对象」三份数据。大对象场景下，字符串带来的峰值内存和 GC 压力才是要盯的东西。

> 说明：这一条我只测了文本长度和单次耗时，**没有测堆内存增量**，所以这里不给内存数字。

## 六、什么时候它其实没问题

看完上面一堆坑，容易走向另一个极端：「这行代码永远不能用」。也不对。

```js
const pure = {
  n: 1, s: 'x', b: true, nil: null,
  arr: [1, 2, { deep: 3 }],
  obj: { a: { b: { c: 1 } } },
};
const copy = JSON.parse(JSON.stringify(pure));
copy.obj.a.b.c = 999;

pure.obj.a.b.c;   // => 1（原对象没变）
copy.obj.a.b.c;   // => 999
```

对应输出第 19 行：**纯数据对象下，嵌套层级确实被解耦了**，它是一个合格的深拷贝。

所以判断标准不是「深不深」，而是**你的数据是不是纯 JSON 数据**。上线前对着这份清单过一遍：

- [ ] 有没有 `Date`？（会变字符串）
- [ ] 有没有 `Map` / `Set` / `RegExp`？（会变 `{}`）
- [ ] 有没有类实例、或者需要保留原型方法的对象？
- [ ] 有没有 `undefined`、函数、`Symbol`（值或键）？
- [ ] 有没有不可枚举属性、getter/setter？
- [ ] 有没有 `NaN` / `Infinity` / `-0`？
- [ ] 有没有稀疏数组？
- [ ] 有没有 `BigInt`、循环引用？（会抛错）
- [ ] 有没有同一对象被多处引用、且你依赖这个引用关系？
- [ ] 有没有对象带自定义 `toJSON`？

**只要有一条命中，这行代码就不是「能用」，而是「能跑但会悄悄错」。**

## 七、该用什么

| 数据形态 | 方案 | 说明 |
| --- | --- | --- |
| 纯 JSON 数据（后端返回的普通对象） | `JSON.parse(JSON.stringify())` 可以用 | 前提是上面清单全部不命中 |
| 含 `Date` / `Map` / `Set` / `RegExp` / 循环引用 | `structuredClone` | 见下方实测 |
| 类实例、需要保留原型和方法 | 手写深拷贝，或 `lodash` 的 `cloneDeep` | 只有这类方案能保住原型链 |
| 不可信来源的 JSON 文本 | 不要把 `JSON.parse` 的结果直接合并进已有对象 | 解析结果里可能带 `__proto__` 这类键名，合并逻辑要显式过滤 |
| 只拷一层 | `{ ...obj }` / `Object.assign({}, obj)` | 别用深拷贝方案杀鸡用牛刀 |

`structuredClone` 的实测边界（第 18 行）：

```bash
18 sc 类型    | Date=true | Map=true | Set=true | RegExp=true
18 sc 循环    | 克隆后 self.n=1
18 sc 函数    | 抛错 DOMException / DataCloneError
18 sc Symbol值| 抛错 DOMException / DataCloneError
18 sc 原型    | 类实例克隆后 constructor.name=Object
```

读法：

- `Date` / `Map` / `Set` / `RegExp` **类型保留**，循环引用**能克隆**
- 函数和作为值的 `Symbol` 是**抛错**，不是静默丢——这点和 JSON 正好相反，也是它更适合做「我不确定里面有什么」的场景的原因
- **它同样丢原型**：类实例克隆后 `constructor.name` 变成 `Object`。所以带方法的领域模型不能靠它

> `structuredClone` 走的是 HTML 规范里的结构化序列化算法，**不属于 ES 标准**，所以别在面试里把它归到某个 ES 版本上。本文只在 Node v18.19.0 上跑过，浏览器侧行为不在本文结论范围内。

## 八、工程上的三条规矩

### 1. 别让业务代码里裸写这行

封装一个统一的拷贝工具，团队里只有这一处可以出现 `JSON.parse(JSON.stringify())`：

```js
// utils/clone.js
export function clone(obj) {
  return structuredClone(obj);   // 需要兼容旧环境时再换成 fallback
}
```

好处是：将来要换实现、要加埋点、要打日志，只改一个文件。

### 2. Code review 的检查点

看到 `JSON.parse(JSON.stringify(` 出现时，问三句话：

1. **这份数据从哪来？** 后端返回的 JSON → 大概率安全；本地构造的模型对象 → 大概率有坑。
2. **下游怎么用它？** 只读展示 → 丢原型可能无所谓；要调方法、做 `instanceof`、做日期运算 → 会炸。
3. **有没有更合适的方案？** 只需要一层就用展开；需要保类型就用 `structuredClone`；要保原型就手写。

### 3. 用一条单测锁住类型

最容易漏的是「`Date` 变成字符串」。给拷贝工具加一条断言，比在文档里写一百遍都有用：

```js
test('clone 保留 Date', () => {
  const src = { d: new Date(0) };
  const copy = clone(src);
  expect(copy.d).toBeInstanceOf(Date);
  expect(copy.d.getTime()).toBe(0);
});
```

## 九、面试怎么答

如果被问「`JSON.parse(JSON.stringify())` 有什么问题」，分三层说，比背清单强：

**第一层：它是什么。** 它是序列化 + 反序列化，不是拷贝。JSON 只能表达 `number` / `string` / `boolean` / `null` / 数组 / 纯数据对象。

**第二层：三类下场。**

- 静默丢：`undefined`、函数、`Symbol` 键和值、不可枚举属性、原型上的方法
- 悄悄改：`Date`→字符串、`Map`/`Set`/`RegExp`→`{}`、`NaN`/`Infinity`→`null`、`-0`→`0`、稀疏数组空洞→`null`、共享引用被拆开、`toJSON` 劫持结果
- 直接抛：循环引用、`BigInt`

**第三层：为什么这么设计。** 根因只有一句：**JSON 是「值」的描述，不是「对象」的描述**。它记录数据长什么样，不记录数据是什么东西。所以「丢原型」和「`Date` 变字符串」不是两个 bug，而是同一个设计选择的两面。

再补一句收口：抛错的那两类反而安全，**真正危险的是静默丢和悄悄改**——数据已经错了，代码还在继续跑。

## 相关阅读

- [js 浅拷贝与深拷贝理解](/2020/121962661.html) —— 深浅拷贝的基础概念、手写深拷贝的常见 bug、`structuredClone` 与 `lodash` 的对比
- [实现深浅拷贝的几种方式](/2020/122132924.html) —— 几种实现方式的横向梳理
- [JS 操作字符串、数组、对象的方法大全](/2026/120442378.html) —— 其中一节对比了 `JSON` 往返与 `structuredClone` 各自丢什么
- [2023 年面试总结](/2023/07306554.html) —— 面试里被问到的深拷贝相关题目

> 本文所有输出均来自本地探针（Node v18.19.0）的一次真实运行，脚本未入库；耗时数字是单次测量值，会随机器和负载波动，仅用于说明量级。内存占用未测量，故不给内存数字。
