---
title: JSON.parse(JSON.stringify(obj)) 深拷贝白话拆解：它丢的、变的、炸的，逐条跑给你看
top: false
img: /medias/featureimages/36.jpg
toc: true
mathjax: false
summary: >-
  这行代码不是「拷贝」，而是「翻译两遍」：先把对象翻译成字符串，再把字符串翻译回对象。 凡是 JSON
  表达不了的东西，它只有三种处理方式——静默丢掉、悄悄改写、或者直接抛错。 本文用本地探针把 19
  种情形逐条跑出真实输出，包括一条我事先想错的：大整数往返其实不丢精度，精度在建模阶段就丢了。
tags:
  - JavaScript
  - 前端面试
  - 基础原理
categories:
  - 前端面试
abbrlink: 18621
date: 2026-12-09 15:00:00
updated: 2026-12-09 15:00:00
password:
---

**一句话结论：`JSON.parse(JSON.stringify(obj))` 做的不是拷贝，而是「序列化 + 反序列化」——先把对象翻译成一段字符串，再把字符串翻译回一个新对象。凡是 JSON 这门语言表达不了的东西，它只有三种下场：静默丢掉、悄悄改写、或者直接抛错。真正危险的从来不是抛错的那两种，而是那些不报错的。**

几乎每篇讲深拷贝的文章都会给出这行代码：

```js
const copy = JSON.parse(JSON.stringify(obj));
```

它错在哪？不是错在「不够优雅」，而是错在<strong>它把「拷贝一个对象」偷偷换成了「把这个对象用 JSON 描述一遍，再照着描述重建一个」</strong>。这两件事在很多情况下结果一样，但在下面这些情况下完全不是一回事：

- 你的对象里有 `Date`、`Map`、`Set`、`RegExp`、类实例
- 你的对象里有 `undefined`、函数、`Symbol`、不可枚举属性、getter
- 你的对象里有 `NaN`、`Infinity`、`-0`、稀疏数组、共享引用、`BigInt`
- 你的对象里有循环引用

所以这行代码的所有坑，本质上都在回答同一个问题：**JSON 这门语言能不能描述这个东西。**

为了不把结论写成口号，我写了一个探针脚本，把 19 种情形逐条跑了一遍。文中每一个输出都来自同一台机器的 Node `v18.19.0`，没有一条是我凭印象写的，包括一条我事先想错的。跑出来的关键几行先摆在这里：

```bash
02 属性丢失 | 原 keys=a,u,f,s | 拷贝 keys=a
03 数组元素 | [1,null,null,null]
10 类实例   | constructor.name=Object | typeof greet=undefined
12 getter   | 拷贝有 getter=false | 拷贝是普通值=true | 值=computed
16 大整数   | 原=9007199254740992 | 往返=9007199254740992 | 相等=true
17 体积     | JSON 文本长度=807790 字符
```

最后三行是我最想让你记住的：<strong>getter 被求值一次就变成静态值</strong>（克隆体不再「计算」）；<strong>大整数往返前后相等</strong>——丢精度这件事发生在建模阶段，和 JSON 无关；<strong>中间那份文本有 807790 个字符</strong>，意味着峰值内存里同时存在「原对象 + 完整文本 + 新对象」三份数据。这三条都不会报错。

> 本文不讨论任何第三方库的 API 细节，只讲这行代码本身的行为边界。理解了边界，选哪个方案是顺带的事。

<!-- more -->

## 一、先把「它到底做了什么」说白

### 1. 它是翻译，不是复印

你可以把深拷贝想成<strong>复印</strong>：把原件原样复制一份，日期还是日期，方法还是方法。

而 `JSON.parse(JSON.stringify(obj))` 干的是<strong>翻译</strong>：

```
对象  ──stringify──►  一段 JSON 文本  ──parse──►  新对象
（Date、Map、函数、原型…）      （只有 6 种数据形态）     （只剩文本里有的东西）
```

JSON 文本里能表达的只有这些：`number`、`string`、`boolean`、`null`、数组、<strong>纯数据对象</strong>（键值都是上面这些）。

<strong>其余一律表达不了。</strong> 而「表达不了」在代码里有三种处理方式：

| 处理方式 | 典型例子 | 你能发现吗 |
| --- | --- | --- |
| 静默丢掉 | `undefined`、函数、`Symbol` 键、不可枚举属性、原型方法 | ❌ 没有任何报错 |
| 悄悄改写 | `Date`→字符串、`Map`/`Set`/`RegExp`→`{}`、`NaN`→`null`、`-0`→`0`、空洞→`null` | ❌ 没有任何报错 |
| 直接抛错 | 循环引用、`BigInt` | ✅ 至少你知道出事了 |

<strong>抛错反而是最友好的</strong>——它把问题摆到你面前。真正要命的是前两行：数据已经不对了，代码继续往下跑。

### 2. 记住一句口诀

> <strong>JSON 是一份「值」的描述，不是「对象」的描述。</strong>
> 它记得住你的数据长什么样，记不住你的数据是什么东西。

### 3. 完整探针输出（19 种情形）

后面每一节都会引用这里的行号：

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

第 02、03、10、11、12 行是最该记住的：<strong>它们一声不响地把你的数据改掉了</strong>。第 19 行则是它唯一真正安全的情形。

### 4. 本节速查

| 问题 | 答案 |
| --- | --- |
| 这行代码本质是什么 | 序列化 + 反序列化，不是拷贝 |
| JSON 能表达什么 | `number`/`string`/`boolean`/`null`/数组/纯数据对象 |
| 表达不了的东西有几种下场 | 三种：静默丢、悄悄改、直接抛 |
| 哪种最危险 | 前两种，因为不报错 |
| 核心口诀 | JSON 描述「值」，不描述「对象」 |
| 探针环境 | Node v18.19.0，19 种情形一次跑完 |

## 二、静默丢掉的四类（不报错，最危险）

### 1. `undefined`、函数、`Symbol` 值

```js
const src = { a: 1, u: undefined, f() {}, s: Symbol('x') };
const copy = JSON.parse(JSON.stringify(src));
Object.keys(src);   // => ['a', 'u', 'f', 's']
Object.keys(copy);  // => ['a']
```

对应输出第 02 行。<strong>属性连键一起消失了</strong>，不是变成 `undefined`。

数组里更阴险——它不会消失，而是<strong>占位变成 `null`</strong>：

```js
JSON.parse(JSON.stringify([1, undefined, () => {}, Symbol('y')]));
// => [1, null, null, null]
```

对应输出第 03 行。也就是说：<strong>对象里是「删掉」，数组里是「填 null」</strong>。这两套规则不一致，很容易在处理列表数据时踩到。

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

对应输出第 11 行。`JSON.stringify` 只序列化<strong>自有可枚举</strong>属性，所以：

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

对应输出第 10 行。方法定义在原型上，JSON 只搬自有属性，所以<strong>克隆体只剩下数据，方法全没了</strong>。

这类问题在实际项目里最常见的形式是：<strong>后端返回的 DTO 被 `JSON.parse(JSON.stringify())` 过一遍之后，你再调 `instanceof` 判断、或者调实例方法，直接失效</strong>。

### 4. getter / setter 变成静态值

```js
const src = { get now() { return 'computed'; } };
const copy = JSON.parse(JSON.stringify(src));

Object.getOwnPropertyDescriptor(copy, 'now').get;    // => undefined
Object.getOwnPropertyDescriptor(copy, 'now').value;  // => 'computed'
```

对应输出第 12 行。`stringify` 会<strong>把 getter 求值一次</strong>，然后把结果当成普通值写进文本。所以克隆体不再「计算」，只保留那一刻的值——对于依赖 `get` 做惰性计算或缓存失效的模型，这是行为级的改变。

### 5. 本节速查

| 问题 | 答案 |
| --- | --- |
| `undefined` 在对象里会怎样 | 连键一起消失 |
| `undefined` 在数组里会怎样 | 占位变成 `null`（规则不一致） |
| 函数和 `Symbol` 值呢 | 同样丢掉 |
| `Symbol` 键、不可枚举属性呢 | 丢，因为只序列化自有可枚举属性 |
| 类实例呢 | 原型和方法全丢，`constructor.name` 变 `Object` |
| getter 呢 | 求值一次变成静态值，不再计算 |
| 这四类会报错吗 | 都不会 |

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

对应输出第 08 行。<strong>数据没丢，是「装着数据的容器」丢了</strong>——`Map`/`Set` 的内容对 JSON 来说不是可枚举的自有属性，所以序列化成 `{}`。这是最容易被误判的一种：你以为「拷过去了」，其实里面是空的。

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

<strong>稀疏数组的空洞被填成 `null`：</strong>

```js
const sparse = [1, , 3];
1 in sparse;                                    // => false（这是空洞）
const copy = JSON.parse(JSON.stringify(sparse));
1 in copy;                                      // => true（变成真实元素了）
copy;                                           // => [1, null, 3]
```

对应输出第 13 行。<strong>「空洞」和「值为 `undefined` 的元素」在 JSON 里无法区分</strong>，于是统一变成 `null`。

<strong>共享引用被拆开：</strong>

```js
const shared = { id: 1 };
const src = { a: shared, b: shared };
src.a === src.b;                                // => true（同一个对象）

const copy = JSON.parse(JSON.stringify(src));
copy.a === copy.b;                              // => false（变成两个独立对象）
```

对应输出第 14 行。这其实是深拷贝的正确语义，但很多人没意识到：<strong>引用关系（谁和谁是同一个对象）在拷贝后全部消失</strong>。做撤销栈、快照、diff 比较时，这一点会让你对「哪些东西该一起变」的判断全部失效。

<strong>`toJSON` 会劫持结果：</strong>

```js
const src = { real: 1, toJSON() { return { replaced: true }; } };
JSON.parse(JSON.stringify(src));  // => { replaced: true }
```

对应输出第 15 行。只要对象上带了 `toJSON`（`Date`、`Moment` 之类的对象都有），<strong>你拿到的根本不是原对象的结构</strong>，而是 `toJSON` 返回的那个东西。

### 6. 本节速查

| 问题 | 答案 |
| --- | --- |
| `Date` 变成什么 | ISO 字符串，`instanceof Date` 为 false |
| `Map` / `Set` 变成什么 | `{}`（数据没丢，容器丢了） |
| `RegExp` 变成什么 | `{}` |
| `NaN` / `Infinity` 变成什么 | `null` |
| `-0` 变成什么 | `0` |
| 稀疏数组空洞变成什么 | `null`，且 `1 in copy` 变 true |
| 共享引用会怎样 | 被拆成两个独立对象 |
| 带 `toJSON` 的对象会怎样 | 结果被 `toJSON` 的返回值劫持 |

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

对应输出第 16 行：<strong>往返前后相等</strong>。原因在于 `9007199254740993` 本身就超出 `Number` 的安全整数范围，在写进代码的那一刻就已经变成 `9007199254740992` 了，往返并没有额外制造损失。

所以正确的说法是：

- 用 `Number` 存大整数 → <strong>在建模阶段</strong>就已经丢精度，和 JSON 无关
- 用 `BigInt` 存大整数 → `stringify` <strong>直接抛错</strong>（第 06 行）
- 想让大整数安全过 JSON → <strong>用字符串存</strong>，回来再转

### 4. 本节速查

| 问题 | 答案 |
| --- | --- |
| 哪些情况直接抛错 | 循环引用、`BigInt` |
| 抛的是什么错 | `TypeError`（两种都是） |
| 大整数往返会丢精度吗 | 不会，实测往返前后相等 |
| 那精度在哪丢的 | 建模阶段，`Number` 存不下就丢了 |
| 大整数怎么安全过 JSON | 用字符串存，回来再转 |

## 五、代价：多出一整份字符串

### 1. 实测数据

`JSON` 往返必须先把整个对象变成文本，再解析回来。对一份 2 万条记录的数组：

```bash
17 耗时 | JSON 往返 2 万条=11.4ms
17 耗时 | structuredClone 同一份=12.8ms
17 体积 | JSON 文本长度=807790 字符
```

对应输出第 17 行。两点要读准：

- <strong>单次耗时和 `structuredClone` 是同一量级</strong>，甚至这次还略快一点。所以「JSON 往返性能差」这个说法至少在这个量级上不成立。
- 真正的代价是<strong>中间那份完整字符串</strong>：这次是 807790 个字符。它意味着峰值内存里同时存在「原对象 + 完整文本 + 新对象」三份数据。大对象场景下，字符串带来的峰值内存和 GC 压力才是要盯的东西。

> 说明：这一条我只测了文本长度和单次耗时，<strong>没有测堆内存增量</strong>，所以这里不给内存数字。

### 2. 本节速查

| 问题 | 答案 |
| --- | --- |
| JSON 往返比 `structuredClone` 慢吗 | 不慢，实测 11.4ms vs 12.8ms |
| 真正的代价是什么 | 中间那份完整字符串 |
| 实测文本有多长 | 807790 字符（2 万条记录） |
| 峰值内存里有几份数据 | 三份：原对象 + 文本 + 新对象 |
| 内存增量测了吗 | 没测，所以不给数字 |

## 六、什么时候它其实没问题

### 1. 纯数据对象是合格的深拷贝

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

对应输出第 19 行：<strong>纯数据对象下，嵌套层级确实被解耦了</strong>，它是一个合格的深拷贝。

### 2. 上线前对着这份清单过一遍

所以判断标准不是「深不深」，而是<strong>你的数据是不是纯 JSON 数据</strong>：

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

<strong>只要有一条命中，这行代码就不是「能用」，而是「能跑但会悄悄错」。</strong>

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| 这行代码有安全场景吗 | 有，纯数据对象 |
| 判断标准是什么 | 数据是不是纯 JSON 数据，不是「深不深」 |
| 清单有几条 | 10 条，命中任意一条就危险 |
| 命中了会怎样 | 不报错，但数据已经错了 |

## 七、该用什么

### 1. 方案对照

| 数据形态 | 方案 | 说明 |
| --- | --- | --- |
| 纯 JSON 数据（后端返回的普通对象） | `JSON.parse(JSON.stringify())` 可以用 | 前提是上面清单全部不命中 |
| 含 `Date` / `Map` / `Set` / `RegExp` / 循环引用 | `structuredClone` | 见下方实测 |
| 类实例、需要保留原型和方法 | 手写深拷贝，或 `lodash` 的 `cloneDeep` | 只有这类方案能保住原型链 |
| 不可信来源的 JSON 文本 | 不要把 `JSON.parse` 的结果直接合并进已有对象 | 解析结果里可能带 `__proto__` 这类键名，合并逻辑要显式过滤 |
| 只拷一层 | `{ ...obj }` / `Object.assign({}, obj)` | 别用深拷贝方案杀鸡用牛刀 |

### 2. `structuredClone` 的实测边界

```bash
18 sc 类型    | Date=true | Map=true | Set=true | RegExp=true
18 sc 循环    | 克隆后 self.n=1
18 sc 函数    | 抛错 DOMException / DataCloneError
18 sc Symbol值| 抛错 DOMException / DataCloneError
18 sc 原型    | 类实例克隆后 constructor.name=Object
```

读法：

- `Date` / `Map` / `Set` / `RegExp` <strong>类型保留</strong>，循环引用<strong>能克隆</strong>
- 函数和作为值的 `Symbol` 是<strong>抛错</strong>，不是静默丢——这点和 JSON 正好相反，也是它更适合做「我不确定里面有什么」的场景的原因
- <strong>它同样丢原型</strong>：类实例克隆后 `constructor.name` 变成 `Object`。所以带方法的领域模型不能靠它

> `structuredClone` 走的是 HTML 规范里的结构化序列化算法，<strong>不属于 ES 标准</strong>，所以别在面试里把它归到某个 ES 版本上。本文只在 Node v18.19.0 上跑过，浏览器侧行为不在本文结论范围内。

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| 纯 JSON 数据用什么 | 这行代码就行 |
| 要保 `Date`/`Map`/`Set`/循环引用用什么 | `structuredClone` |
| 要保原型和方法用什么 | 手写深拷贝或 `lodash.cloneDeep` |
| `structuredClone` 丢什么 | 原型（类实例变 `Object`） |
| `structuredClone` 遇到函数会怎样 | 抛 `DataCloneError`，不是静默丢 |
| `structuredClone` 属于 ES 标准吗 | 不属于，走 HTML 规范 |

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

1. <strong>这份数据从哪来？</strong> 后端返回的 JSON → 大概率安全；本地构造的模型对象 → 大概率有坑。
2. <strong>下游怎么用它？</strong> 只读展示 → 丢原型可能无所谓；要调方法、做 `instanceof`、做日期运算 → 会炸。
3. <strong>有没有更合适的方案？</strong> 只需要一层就用展开；需要保类型就用 `structuredClone`；要保原型就手写。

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

### 4. 本节速查

| 问题 | 答案 |
| --- | --- |
| 业务代码能裸写这行吗 | 不要，统一封装一处 |
| Code review 问哪三句 | 数据从哪来 / 下游怎么用 / 有没有更合适的方案 |
| 最该锁住的类型 | `Date`（最容易漏） |
| 只拷一层用什么 | 展开运算符或 `Object.assign` |

## 九、高频追问

**Q1：为什么大家都在用这行代码？它到底方便在哪？**

因为它短、零依赖、任何环境都能跑，而且对「后端返回的纯 JSON 数据」确实完全够用。问题是很多人把它当成了「深拷贝的通用解法」，而它其实只是「JSON 数据的往返」。

**Q2：`undefined` 在对象里被删掉、在数组里却变成 `null`，为什么不一样？**

因为 JSON 的数组必须保持长度和下标连续，删掉一个元素会让后面全部错位，所以 `stringify` 只能填 `null`；而对象的键本来就可以不连续，直接删掉最省事。这两套规则不一致，是很多人踩坑的根源。

**Q3：为什么 `Date` 是变成字符串，而不是直接报错？**

因为 `Date` 实现了 `toJSON`，它主动把自己翻译成了 ISO 字符串。所以 `stringify` 看到的是一个「可序列化的值」，自然不会报错。**报错只发生在完全没有 JSON 形态的东西上**（循环引用、`BigInt`）。

**Q4：`Map` / `Set` 为什么变成 `{}` 而不是 `[]`？**

因为它们的内部数据存在内部槽里，不是自有可枚举属性。`stringify` 只看自有可枚举属性，看不到内容，于是输出一个空对象。**数据没丢，是容器丢了**——这是最容易被误判的一种。

**Q5：共享引用被拆开算 bug 吗？**

不算，这正是深拷贝的正确语义。但要意识到：拷贝之后「谁和谁是同一个对象」这个信息全部消失。做撤销栈、快照、diff 比较时，如果你依赖这个引用关系，判断会全部失效。

**Q6：`toJSON` 劫持结果有安全风险吗？**

有。如果对象来自不可信来源，它的 `toJSON` 可以返回任意结构，包括带 `__proto__` 这类键名的对象。所以**不要把不可信 JSON 的解析结果直接合并进已有对象**，合并逻辑要显式过滤键名。

**Q7：循环引用一定要抛错吗？该怎么处理？**

`JSON.stringify` 无解，它不会替你解环。要处理只有两条路：换 `structuredClone`（实测能克隆，输出第 18 行），或者在序列化前自己处理环（用 `WeakSet` 记录访问过的对象，或用 `flatted` 这类库）。

**Q8：`structuredClone` 能完全替代这行代码吗？**

不能。它保住了 `Date`/`Map`/`Set`/`RegExp` 和循环引用，但**同样丢原型**（实测类实例克隆后 `constructor.name` 变 `Object`），而且遇到函数会抛 `DataCloneError` 而不是静默丢。带方法的领域模型只能手写或用 `lodash.cloneDeep`。

**Q9：大整数到底会不会丢精度？**

实测**往返本身不丢**（输出第 16 行往返前后相等）。丢精度发生在你用 `Number` 存超出安全整数范围的值那一刻——也就是建模阶段，和 JSON 无关。想安全过 JSON 就用字符串存，或者用 `BigInt`（但 `BigInt` 会让 `stringify` 直接抛错）。

**Q10：什么时候可以放心用这行代码？**

只有一种情况：**数据是纯 JSON 数据**——后端返回的普通对象、配置项、表单值。判断方法就是第六节那张 10 条清单，全部不命中才用。命中任意一条，它就是「能跑但会悄悄错」。

## 十、30 秒速答模板

**「`JSON.parse(JSON.stringify())` 有什么问题」按这三层答，每层一句：**

1. **它是什么**：它是序列化 + 反序列化，不是拷贝；JSON 只能表达 `number` / `string` / `boolean` / `null` / 数组 / 纯数据对象。
2. **三类下场**：静默丢（`undefined`、函数、`Symbol` 键和值、不可枚举属性、原型方法）；悄悄改（`Date`→字符串、`Map`/`Set`/`RegExp`→`{}`、`NaN`/`Infinity`→`null`、`-0`→`0`、稀疏数组空洞→`null`、共享引用被拆开、`toJSON` 劫持）；直接抛（循环引用、`BigInt`）。
3. **根因与方案**：根因只有一句——<strong>JSON 是「值」的描述，不是「对象」的描述</strong>。所以纯 JSON 数据用它没问题；要保类型用 `structuredClone`；要保原型只能手写或 `lodash`。

**如果只能说一句话：** 抛错的那两类反而安全，真正危险的是静默丢和悄悄改——数据已经错了，代码还在继续跑。

## 写在最后

我按你现在处在哪个阶段给建议，别一上来就背 19 种情形。

| 你的情况 | 先做什么 | 暂时别管 |
| --- | --- | --- |
| 刚接触深拷贝 | 先记住「它是翻译不是复印」+ 三类下场 | 19 种情形的细节 |
| 在写业务代码 | 用第六节那张 10 条清单过一遍数据 | `structuredClone` 边界 |
| 在做 Code review | 看到这行就问「数据从哪来、下游怎么用」 | 手写深拷贝 |
| 数据结构复杂（类实例、领域模型） | 直接上手写深拷贝或 `lodash.cloneDeep` | 这行代码 |
| 在准备面试 | 三类下场 + 根因 + 大整数那条反直觉结论 | 逐条背输出 |

两个我认为最值得带走的东西，不是结论，是习惯：

| 习惯 | 这次救了我几次 |
| --- | --- |
| 结论先跑一遍再写 | 想错一次：以为 JSON 往返会丢大整数精度，实测往返前后相等 |
| 按「能不能发现」给坑排序 | 抛错的两类其实最友好，静默丢和悄悄改才要命 |

第一条这次特别明显：我原本写的是「JSON 往返会丢大整数精度」，跑完第 16 行才发现——`9007199254740993` 在写进代码那一刻就已经被 `Number` 抹成 `9007199254740992` 了，往返前后完全相等。**一个没跑过的结论，比没有结论更危险**，因为它会让你在排查时直接排除正确方向。

## 相关阅读

- [js 浅拷贝与深拷贝理解](/2020/121962661.html) —— 深浅拷贝的基础概念、手写深拷贝的常见 bug、`structuredClone` 与 `lodash` 的对比
- [实现深浅拷贝的几种方式](/2020/122132924.html) —— 几种实现方式的横向梳理
- [JS 操作字符串、数组、对象的方法大全](/2026/120442378.html) —— 其中一节对比了 `JSON` 往返与 `structuredClone` 各自丢什么
- [2023 年面试总结](/2023/07306554.html) —— 面试里被问到的深拷贝相关题目

> 本文所有输出均来自本地探针（Node v18.19.0）的一次真实运行，脚本未入库；耗时数字是单次测量值，会随机器和负载波动，仅用于说明量级。内存占用未测量，故不给内存数字。
