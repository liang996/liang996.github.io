---
title: js浅拷贝与深拷贝理解
top: false
cover: false
toc: true
mathjax: true
summary: 所谓拷贝就是把父对象的属性，全部拷贝给子对象。 而深拷贝与浅拷贝是js中一个比较重要的问题，这里我来为大家总结一下深拷贝和浅拷贝。
tags: javaScript
categories: javaScript
abbrlink: 62661
date: 2020-12-19 10:10:40
password:
---


## 深拷贝与浅拷贝理解

**浅拷贝**：浅拷贝会对对象逐个成员依次拷贝，但只复制内存地址，而不复制对象本身，新旧对象成员还是共享同一内存；

**深拷贝**：会另外创建一个一模一样的对象，新对象跟原对象不共享内存，修改新对象不会改到原对象。

**补充1**：如果是基本数据类型，名字和值都会储存在栈内存中。如果是引用数据类型，名字存在栈内存中，值存在堆内存中，但是栈内存会提供一个引用的地址指向堆内存中的值


**补充2**：深浅拷贝是相对于引用类型的，以便于我们对引用类型父对象的保存

## 深拷贝与浅拷贝区别

**相同点**：深拷贝和浅拷贝都只针对引用数据类型。基本类型（number / string / boolean / null / undefined / symbol / bigint）赋值时本身就是“值拷贝”，压根不存在深浅之分。

**不同点**：浅拷贝只拷贝一层对象的属性，而深拷贝则递归拷贝了所有层级。

一句话记：**浅拷贝 = 新对象 + 旧成员引用；深拷贝 = 新对象 + 新成员（递归到基本类型为止）。**


## 浅拷贝例子及解析

```js
var a = [1, 2, 3]
var b = a
b[0] = 3
console.log(a) // [ 3, 2, 3 ]

```
对数组b进行修改时，而a内数据也会随之改变。

因为JavaScript存储对象都是存地址的，所以这种直接赋值会让 a 和 b 指向同一块内存地址，当修改b中的数据时，由于a也指向此处，所以a的数据也就被“修改了”。

> ⚠️ 这里要补一句：上面这个例子严格来说**不是浅拷贝**，而是**引用赋值（别名）**——根本没有发生任何拷贝，a 和 b 就是同一个对象。真正的浅拷贝会新建一个对象，只是不递归。
> 判断方法很简单：`var b = a` 时 `a === b` 为 `true`；浅拷贝得到的对象 `a === b` 为 `false`，只是内部的引用类型成员仍然共享。
> 这段代码我最早写的时候把它当成了“浅拷贝现象”，现在更正一下。

```js
var a = [1, 2, 3]
var b = a
console.log(a === b) // true —— 同一个对象，没有任何拷贝

var c = a.slice()
console.log(a === c) // false —— 新数组，这一步才叫拷贝
```

## 深拷贝例子及解析


```js

var a = { name: "张山", age: 14 }
var b = { name: a.name, age: a.age }
b.name = "李四"
console.log(a, b)// { name: '张山', age: 14 } { name: '李四', age: 14 }

```
可以看出，对 b 进行修改时，a 内数据不会随之改变。

因为这种写法不会导致 a 和 b 指向同一块内存地址，而是另外创造了一个新对象，所以修改 b 时不会改变原对象 a。

> ⚠️ 同样要更正：这段代码**也不能算“深拷贝”**，它只是“新建一个对象字面量 + 手工把基本类型的值抄了一遍”。
> - 一旦 a 里出现引用类型成员（比如 `a = { name: '张山', pets: { cat: 1 } }`），`b.pets` 和 `a.pets` 立刻又共享同一块内存了；
> - 而且它要求你提前知道 a 有哪些键，不能通用。
>
> **深拷贝的定义是“递归拷贝所有层级”，而不是“值没跟着变”**。这个例子之所以看起来像深拷贝，纯粹是因为 a 只有一层、且全是基本类型——这种情况下浅拷贝和深拷贝的结果一模一样，看不出区别。

## 形象总结

**浅拷贝**：

a同学有一台笔记本电脑并且配置了触感舒爽的鼠标、按键响亮的机械键盘等。b同学没钱买电脑，但是又很想体验，所以先买了和a同学一样的鼠标键盘自个先看着爽。然后向a同学借电脑过来玩。a同学和b同学各自的鼠标键盘出了啥问题，两个人之间互不影响对方的使用。而对电脑的操作就是谁最后操作了电脑，电脑就是显示最后那个人的操作界面（数据修改）。

**深拷贝**：
a同学有笔记本+全套装备，b同学羡慕不已，自己让a同学照着买了一整套一模一样的给自己，但是他们各自的使用电脑情况，取决于他们各自的操作，电脑之间互不影响（数据结果）。

## 真正的浅拷贝有哪些

常见的浅拷贝手段：`Object.assign({}, src)`、展开运算符 `{...src}` / `[...src]`、`arr.slice()`、`arr.concat()`、`Array.from(arr)`，以及 lodash 的 `_.clone()`。

关键点：**它们只拷第一层**。第一层的基本类型是值拷贝（互不影响），第一层的引用类型是引用拷贝（共享）。

```js
const src = { n: 1, o: { deep: 1 }, arr: [1, { x: 1 }] }

const o1 = Object.assign({}, src)
const a3 = [...src.arr]

o1.n = 2                 // 第一层基本类型：改了不影响 src
o1.o.deep = 99           // 第二层：共享的，改了会影响 src
o1.arr.push(5)           // arr 是共享引用，push 也会影响 src
a3[1].x = 77             // 同理

console.log('src.n =', src.n)               // 1
console.log('src.o.deep =', src.o.deep)     // 99
console.log('src.arr =', src.arr)           // [ 1, { x: 77 }, 5 ]
console.log('o1 === src ?', o1 === src, '| o1.o === src.o ?', o1.o === src.o)
// false | true
```

`slice` / `concat` 对**嵌套数组**同样是浅的：

```js
const nested = [[1], [2]]
const sliced = nested.slice()
sliced[0].push(9)
console.log('nested =', JSON.stringify(nested))   // [[1,9],[2]]
console.log('sliced =', JSON.stringify(sliced))   // [[1,9],[2]]
```

### 浅拷贝的几个坑

1. **`Object.assign` 会把数组拷成对象**

```js
const arr = [1, 2, 3]
const bad = Object.assign({}, arr)
console.log(bad)                          // { '0': 1, '1': 2, '2': 3 }
console.log(Array.isArray(bad))           // false
```

`Object.assign` 只认“可枚举的 own 属性”，数组的 `length` 不可枚举，所以结果不是数组。拷数组请用 `[...arr]` 或 `arr.slice()`。

2. **原型链、不可枚举属性、getter 都会丢/被改变**

```js
const proto = { fromProto: 1 }
const src = Object.create(proto, {
  visible: { value: 1, enumerable: true, writable: true, configurable: true },
  hidden: { value: 2, enumerable: false, writable: true, configurable: true }
})
Object.defineProperty(src, 'getter', {
  enumerable: true,
  get() { console.log('getter 被执行了'); return 42 }
})

const a = Object.assign({}, src)
// getter 被执行了   ← 拷贝时 getter 就被调用了一次

console.log('a keys =', Object.keys(a))   // [ 'visible', 'getter' ]
console.log('a.fromProto =', a.fromProto) // undefined  ← 原型链没拷
console.log('a.hidden =', a.hidden)       // undefined  ← 不可枚举属性没拷
console.log('a.getter =', a.getter)       // 42，并且变成普通数据属性
```

也就是说 `Object.assign` / 展开是**“取值拷贝”**：访问器属性会被立刻求值并降级成普通数据属性，`hidden` 这种不可枚举属性直接丢，原型链也不保留。

## JSON.parse(JSON.stringify()) 的缺陷

很多文章把它当成“深拷贝的标准答案”，其实它只适用于**纯数据对象**。实测会丢/会变的东西：

```js
const obj = {
  num: 1, str: 'a',
  undef: undefined,
  fn: function () {},
  sym: Symbol('s'),
  nul: null,
  date: new Date('2020-12-19T10:10:40.000Z'),
  reg: /abc/gi,
  map: new Map([['k', 1]]),
  set: new Set([1, 2]),
  nan: NaN,
  inf: Infinity
}
const out = JSON.parse(JSON.stringify(obj))
console.log(Object.keys(out))
// ['num','str','nul','date','reg','map','set','nan','inf']
console.log(out)
// {
//   num: 1, str: 'a', nul: null,
//   date: '2020-12-19T10:10:40.000Z',
//   reg: {}, map: {}, set: {},
//   nan: null, inf: null
// }
console.log(typeof out.date)                 // string   ← Date 变成字符串
console.log(out.reg instanceof RegExp)       // false    ← 正则变成 {}
```

小结一下：

| 类型 | JSON 序列化后的结果 |
| --- | --- |
| `undefined` / 函数 / `Symbol`（作为属性值） | 属性直接**丢失** |
| 数组里的 `undefined` / 函数 / `Symbol` | 变成 `null` |
| `Date` | 变成 ISO 字符串（`getTime()` 语义没了） |
| `RegExp` / `Map` / `Set` | 变成空对象 `{}` |
| `NaN` / `Infinity` / `-Infinity` | 变成 `null` |
| `BigInt` | 直接抛 `TypeError: Do not know how to serialize a BigInt` |
| 循环引用 | 直接抛 `TypeError: Converting circular structure to JSON` |
| 对象原型 / 类实例 | 变成普通对象，方法丢失 |

数组里的情况：

```js
console.log(JSON.stringify([1, undefined, function () {}, Symbol('x')]))
// [1,null,null,null]
```

循环引用：

```js
const c = { name: 'c' }
c.self = c
JSON.parse(JSON.stringify(c))
// TypeError: Converting circular structure to JSON
//     --> starting at object with constructor 'Object'
//     --- property 'self' closes the circle
```

## 手写深拷贝：三个常见 bug

先看一份“天真版”实现（只有 6 行，但三个地方都是坑）：

```js
function naive(obj) {
  if (typeof obj !== 'object') return obj
  const out = {}
  for (const k in obj) out[k] = naive(obj[k])
  return out
}
```

**bug 1：`typeof null === 'object'`**

```js
const r1 = naive({ a: 1, b: null })
console.log(r1, '| r1.b === null ?', r1.b === null)
// { a: 1, b: {} } | false
```

`null` 会被当成对象进入递归，`for...in` 一个 `null` 不报错，于是 `null` 悄悄变成了 `{}`。

**bug 2：数组被拷成对象**

```js
const r2 = naive([1, 2, { x: 1 }])
console.log(r2, '| Array.isArray(r2) =', Array.isArray(r2))
// { '0': 1, '1': 2, { x: 1 } } | false
```

**bug 3：循环引用直接栈溢出**

```js
const c = { name: 'c' }
c.self = c
naive(c)
// RangeError: Maximum call stack size exceeded
```

## 循环引用：用 WeakMap 记录

解决思路：用一个 `WeakMap` 存“原对象 → 已创建好的副本”。递归前先查表，命中就直接返回副本，这样环就被打断了。

用 `WeakMap` 而不是 `Map` 的原因：键是对象，`WeakMap` 对键是弱引用，拷贝结束后原对象可以被正常 GC，不会内存泄漏。

```js
const cache = new WeakMap()
function clone(v) {
  if (v === null || typeof v !== 'object') return v
  if (cache.has(v)) return cache.get(v)      // 命中环
  const out = Array.isArray(v) ? [] : {}
  cache.set(v, out)                          // 一定要先 set，再递归
  for (const k of Object.keys(v)) out[k] = clone(v[k])
  return out
}
```

注意顺序：**必须先把空壳 `out` 放进 cache，再递归它的成员**，否则自引用会先于登记发生，还是会爆栈。

## 完整可用的深拷贝

把上面这些都补齐（`null` / 数组 / `Date` / `RegExp` / `Map` / `Set` / 循环引用 / `Symbol` 键）：

```js
function deepClone(value, cache = new WeakMap()) {
  // 基本类型（null / undefined / number / string / boolean / bigint / symbol / function）直接返回
  if (value === null || typeof value !== 'object') return value

  // 循环引用：同一个对象只拷一次，第二次直接返回已经建好的副本
  if (cache.has(value)) return cache.get(value)

  // Date
  if (value instanceof Date) {
    const d = new Date(value.getTime())
    cache.set(value, d)
    return d
  }

  // RegExp
  if (value instanceof RegExp) {
    const r = new RegExp(value.source, value.flags)
    r.lastIndex = value.lastIndex
    cache.set(value, r)
    return r
  }

  // Map（键也要深拷）
  if (value instanceof Map) {
    const m = new Map()
    cache.set(value, m)
    value.forEach((v, k) => m.set(deepClone(k, cache), deepClone(v, cache)))
    return m
  }

  // Set
  if (value instanceof Set) {
    const s = new Set()
    cache.set(value, s)
    value.forEach(v => s.add(deepClone(v, cache)))
    return s
  }

  // 数组 / 普通对象
  const out = Array.isArray(value) ? [] : Object.create(Object.getPrototypeOf(value))
  cache.set(value, out)

  // 用 Reflect.ownKeys 连同 Symbol 键一起拷
  for (const k of Reflect.ownKeys(value)) {
    out[k] = deepClone(value[k], cache)
  }
  return out
}
```

实测（Node v18.19.0）：

```js
const src = {
  num: 1,
  nul: null,
  undef: undefined,
  date: new Date('2020-12-19T10:10:40.000Z'),
  reg: /ab+c/gi,
  map: new Map([['k', { deep: 1 }]]),
  set: new Set([{ deep: 2 }]),
  arr: [1, [2, 3]],
  obj: { deep: { deeper: 1 } },
  [Symbol('s')]: 'symbol value'
}
src.self = src // 循环引用

const copy = deepClone(src)

console.log('copy !== src ?', copy !== src)                                   // true
console.log('copy.self === copy ?', copy.self === copy)                        // true
console.log('copy.obj.deep !== src.obj.deep ?', copy.obj.deep !== src.obj.deep) // true
console.log('copy.nul === null ?', copy.nul === null, '| copy.undef === undefined ?', copy.undef === undefined)
// true | true
console.log('copy.date instanceof Date ?', copy.date instanceof Date, '| toISOString =', copy.date.toISOString())
// true | 2020-12-19T10:10:40.000Z
console.log('copy.reg instanceof RegExp ?', copy.reg instanceof RegExp, '| source =', copy.reg.source, '| flags =', copy.reg.flags)
// true | ab+c | gi
console.log('copy.map instanceof Map ?', copy.map instanceof Map, '| [...copy.map][0][1].deep =', [...copy.map][0][1].deep)
// true | 1
console.log('copy.set instanceof Set ?', copy.set instanceof Set, '| [...copy.set][0].deep =', [...copy.set][0].deep)
// true | 2
console.log('Array.isArray(copy.arr) ?', Array.isArray(copy.arr), '| copy.arr =', JSON.stringify(copy.arr))
// true | [1,[2,3]]
console.log('Symbol 键数量 =', Object.getOwnPropertySymbols(copy).length)
// 1

// 改副本不影响原对象
copy.obj.deep.deeper = 999
copy.arr[1].push(4)
console.log('src.obj.deep.deeper =', src.obj.deep.deeper)  // 1
console.log('src.arr =', JSON.stringify(src.arr))          // [1,[2,3]]
```

顺手提一句：`deepClone` 默认参数是 `cache = new WeakMap()`，每次外部调用都会新建一张表；如果要在多个对象之间共享“同一次拷贝”的映射关系，记得把 cache 显式传进去。

## structuredClone：内置的深拷贝

Node 17+ 和现代浏览器都提供了全局 `structuredClone`，它是目前最省事的方案——底层走的是 HTML 结构化序列化算法。

能力实测（Node v18.19.0）：

```js
const src = {
  nul: null,
  undef: undefined,
  date: new Date('2020-12-19T10:10:40.000Z'),
  reg: /ab+c/gi,
  map: new Map([['k', { deep: 1 }]]),
  set: new Set([{ deep: 2 }]),
  arr: [1, [2, 3]],
  err: new Error('boom')
}
src.self = src

const copy = structuredClone(src)
console.log('copy.self === copy ?', copy.self === copy)              // true  ← 循环引用 OK
console.log('copy.date instanceof Date ?', copy.date instanceof Date) // true
console.log('copy.reg instanceof RegExp ?', copy.reg instanceof RegExp, copy.reg.flags) // true gi
console.log('copy.map instanceof Map ?', copy.map instanceof Map)     // true
console.log('copy.set instanceof Set ?', copy.set instanceof Set)     // true
console.log('copy.err instanceof Error ?', copy.err instanceof Error, '| message =', copy.err.message)
// true | boom
console.log('copy.undef === undefined ?', copy.undef === undefined)   // true ← 不像 JSON 那样丢
```

另外它还支持 `ArrayBuffer` / `TypedArray`（实测 `ArrayBuffer`、`Int32Array` 克隆后 `instanceof` 仍为 `true`），并且**保留共享引用关系**：

```js
const shared = { v: 1 }
const root = { x: shared, y: shared }
const cl = structuredClone(root)
console.log('cl.x === cl.y ?', cl.x === cl.y)      // true ← 同一份只拷一次
console.log('cl.x !== shared ?', cl.x !== shared)  // true
```

限制（都是实测抛错）：

```js
structuredClone({ fn: function () {} })
// DOMException: function () {} could not be cloned.

structuredClone({ v: Symbol('s') })
// DOMException: Symbol(s) could not be cloned.

structuredClone(new WeakMap())
// DOMException: #<WeakMap> could not be cloned.

structuredClone(Promise.resolve(1))
// DOMException: #<Promise> could not be cloned.
```

还有两个静默的坑：

```js
// 1. Symbol 键被静默丢弃（不报错）
const o = { a: 1, [Symbol('s')]: 'sym' }
const c = structuredClone(o)
console.log(Object.keys(c))                        // [ 'a' ]
console.log(Object.getOwnPropertySymbols(c).length) // 0

// 2. 原型链丢失，类实例会退化成普通对象
class Person {
  constructor(n) { this.n = n }
  say() { return 'hi ' + this.n }
}
const p = structuredClone(new Person('张三'))
console.log('p instanceof Person ?', p instanceof Person) // false
console.log('p =', p, '| p.say =', p.say)
// { n: '张三' } | undefined
```

所以 `structuredClone` 适合拷“纯数据 + 内置容器”，不适合拷带方法/原型的类实例，也不支持函数、`Symbol`、DOM 节点（Node 环境下没有 `document`，这一条我没跑成，浏览器里预期是抛 `DataCloneError`）。

## lodash 的 cloneDeep

如果项目里已经有 lodash，直接用 `_.cloneDeep()`，它是工程上最稳的通用方案：

- `_.clone()` 是浅拷贝，`_.cloneDeep()` 是深拷贝；
- 支持循环引用、`Date`、`RegExp`、`Map`、`Set`、`Buffer`、`TypedArray` 等；
- `undefined` / 函数 / `Symbol` 值会**原样保留引用**（不会被丢掉），`Symbol` 键也会保留。

实测（lodash 4.17.20）：

```js
const src = {
  nul: null, undef: undefined,
  fn: function () {}, sym: Symbol('s'),
  date: new Date('2020-12-19T10:10:40.000Z'),
  reg: /ab+c/gi,
  map: new Map([['k', { deep: 1 }]]),
  set: new Set([{ deep: 2 }])
}
src.self = src
const c = _.cloneDeep(src)

console.log('c.self === c ?', c.self === c)                    // true
console.log('typeof c.fn =', typeof c.fn)                       // function（引用原样保留）
console.log('c.sym === src.sym ?', c.sym === src.sym)          // true
console.log('c.date instanceof Date ?', c.date instanceof Date) // true
console.log('c.reg instanceof RegExp ?', c.reg instanceof RegExp, c.reg.source, c.reg.flags) // true ab+c gi
console.log('c.map instanceof Map ?', c.map instanceof Map, '| c.set instanceof Set ?', c.set instanceof Set)
// true | true

// _.clone 是浅拷贝
const o = { n: { v: 1 } }
const s = _.clone(o)
s.n.v = 2
console.log('o.n.v =', o.n.v) // 2

// Symbol 键会保留
console.log(Object.getOwnPropertySymbols(_.cloneDeep({ [Symbol('s')]: 1 })).length) // 1
```

代价就是体积：只为了一个 `cloneDeep` 把整个 lodash 引进来不划算，用 `lodash/cloneDeep` 单文件引入或者直接用 `structuredClone` 更合适。

## 选型小结

| 方案 | 层级 | 循环引用 | Date/RegExp/Map/Set | 函数/Symbol | 原型 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| `=` 直接赋值 | 不拷贝 | — | — | — | — | 只是别名，`a === b` |
| `Object.assign` / `{...o}` / `slice` / `concat` | 浅（1 层） | 天然支持 | 共享引用 | 共享引用 | 丢 | 拷数组别用 `Object.assign` |
| `JSON.parse(JSON.stringify(o))` | 深 | ❌ 抛错 | ❌ 大多丢失 | ❌ 丢失 | 丢 | 只适合纯数据 |
| `structuredClone(o)` | 深 | ✅ | ✅ | ❌ 抛错 / Symbol 键静默丢 | 丢 | Node 17+，现代浏览器 |
| `_.cloneDeep(o)` | 深 | ✅ | ✅ | ✅ 保留引用 | 保留一部分 | 需要引入 lodash |
| 手写 `deepClone` | 深 | ✅（WeakMap） | 看实现 | 看实现 | 看实现 | 可控、零依赖 |

最后再记一句：**“改了副本原对象没变”不能证明是深拷贝**，只有一层基本类型的时候浅拷贝也是这个表现。判断深拷贝必须看**嵌套的引用类型成员**改没改。


