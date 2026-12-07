---
title: JS 操作字符串、数组、对象的方法大全
top: false
img: /medias/featureimages/11.jpg
toc: true
mathjax: false
summary: >-
  字符串、数组、对象三块，只挑记错率最高、面试最爱追问的行为差异讲：谁改原值、谁返回新值、空位怎么处理、 sort 为什么把 10 排在 9
  前面、structuredClone 和 JSON 往返各自丢什么、freeze 之后 push 为什么不声不响就抛错。 全文输出均在 Node
  v18.19.0 实测，不做 API 罗列，只补“背过”和“答得对”之间那段差距。
tags:
  - JavaScript
  - 前端面试
  - 基础原理
categories:
  - 前端面试
abbrlink: 42378
date: 2026-12-04 17:00:00
updated: 2026-12-04 17:00:00
password:
---

**一句话结论：这三个对象上的方法真正需要记的只有两件事——会不会改动原值，以及遇到边界输入（空位、`NaN`、`undefined`、越界、负数、`null`）时它怎么处理；剩下的签名背不背都得出来。**

写这篇的起因是最近几次面试里被问到的都是同一类问题：`sort` 的比较函数返回布尔会怎样、`map` 遇到空位是跳过还是保留、`structuredClone` 能不能拷函数。这些问题没有一个需要你知道 API 全貌，但答错任何一个都说明你只是“用过”而不是“知道”。所以本文的组织方式不是按字母表罗列，而是按**行为差异**分组：第一节立主线（改原值 / 返回新值 / 返回判定值），第二到四节填字符串和数组，第五、六节单独展开空位和 `sort` 这两个最容易翻车的地方，第七节对象，第八节是运算符层面的三个语法糖，第九节按 ES 版本收口并标注 Node 18 的支持情况。

所有结论都是实测的，跑在 `v18.19.0` 上（`process.version` 打印出来的就是这个）。凡是我写了输出的地方，你复制到 Node REPL 或浏览器控制台都能复现；凡是 Node 18 上还不存在的方法（`toSorted` 那一族、`Object.groupBy`、Set 的集合方法、iterator helpers），我会明确标出来，免得你照着写代码然后报 `is not a function`。

<!-- more -->

## 一、先分清三件事：改原值、返回新值、返回判定值

### 1. 会改动原数组的方法只有这一张表

数组是引用类型，方法又分成两类截然不同的写法。第一类是**原地（in-place）修改**，一共 10 个，背下来就行：

| 方法 | 改动位置 | 返回值 | 实测 |
| --- | --- | --- | --- |
| `push` | 末尾追加 | **新长度**，不是数组 | `[1].push(2, 3)` 得 `3`，原数组变 `[1, 2, 3]` |
| `pop` | 删末尾 | 被删的元素 | `[].pop()` 得 `undefined`，不抛 |
| `shift` | 删头部 | 被删的元素 | `[].shift()` 得 `undefined`，不抛 |
| `unshift` | 头部插入 | **新长度** | `[2].unshift(0, 1)` 得 `3`，原数组变 `[0, 1, 2]` |
| `splice` | 任意位置增删改 | **被删掉的元素组成的新数组** | `[1,2,3,4].splice(1,2)` 返回 `[2,3]`，原数组变 `[1,4]` |
| `sort` | 全数组 | **同一个引用** | `[2,1].sort()` 后 `a === b` 为 `true` |
| `reverse` | 全数组 | 同一个引用 | `[1,2,3].reverse()` 原数组变 `[3,2,1]` |
| `fill` | 指定区间 | 同一个引用 | `Array(3).fill({})` 三个位置指向同一个对象 |
| `copyWithin` | 自身区间覆盖 | 同一个引用 | `[1,2,3,4,5].copyWithin(0,3)` 变 `[4,5,3,4,5]` |
| `length` | 改长度即增删 | — | 变小截断，变大会造出空位 |

- `push` 和 `unshift` 返回的是**长度**，所以 `arr.push(4).map(...)` 一定报错；想链式得先 `arr.push(4)` 再单独用 `arr`。
- `splice` 的返回值不是“剩下的数组”而是“被删掉的数组”，很多人写 `const rest = arr.splice(1, 2)` 之后发现 `rest` 只有两个元素，其实原数组已经被改过了。纯插入（`deleteCount` 传 `0`）时它返回空数组，新元素插进原数组。

十个变异方法各跑一遍（注释里是 Node v18.19.0 的真实输出）：

```js
const a1 = [1];
console.log(a1.push(2, 3), JSON.stringify(a1));        // => 3 [1,2,3]，返回长度
console.log([].pop(), [].shift());                     // => undefined undefined，空数组不抛
const a2 = [2];
console.log(a2.unshift(0, 1), JSON.stringify(a2));     // => 3 [0,1,2]
const a3 = [1, 2, 3, 4];
console.log(JSON.stringify(a3.splice(1, 2)), JSON.stringify(a3)); // => [2,3] [1,4]
const a4 = [2, 1];
console.log(a4.sort() === a4, JSON.stringify(a4));     // => true [1,2]，返回值就是原数组
const a6 = [1, 2, 3];
console.log(a6.reverse() === a6, JSON.stringify(a6));  // => true [3,2,1]
const a8 = Array(3).fill({});
a8[0].x = 1;
console.log(JSON.stringify(a8));                       // => [{"x":1},{"x":1},{"x":1}]，同一个引用
const a9 = [1, 2, 3, 4, 5];
console.log(JSON.stringify(a9.copyWithin(0, 3)));      // => [4,5,3,4,5]
const a10 = [1, 2, 3];
a10.length = 1;
console.log(JSON.stringify(a10));                      // => [1]，变小即截断
const a11 = [1];
a11.length = 3;
console.log(a11.length, 1 in a11);                     // => 3 false，变大造出空位
```

最后两行是 `length` 那一格的具体表现：改小直接截断（连元素带索引一起丢），改大新增的位置是**洞**而不是 `undefined`（`1 in a11` 为 `false`）。

### 2. 不改原值的那一批

| 方法 | 返回 | 实测 |
| --- | --- | --- |
| `slice` | 新数组（浅拷贝） | 复制的是元素引用，改副本里对象的属性会同步到原数组（见下方代码块） |
| `concat` | 新数组，只扁平一层 | `[1].concat([2,[3]])` 得 `[1,2,[3]]`，原数组仍是 `[1]` |
| `map` / `filter` / `reduce` | 新数组 / 新值 | `[1,2].map(x=>x*2).filter(x=>x>2)` 跑完原数组仍是 `[1,2]` |

这里最容易被追问的是 `slice` 那句“浅拷贝”。`slice` 复制的是元素本身，元素是对象时复制的是引用，所以嵌套层仍然是同一个对象：

```js
const a = [{ x: 1 }];
const b = a.slice();   // 新数组，同一个元素引用
b[0].x = 2;
console.log(JSON.stringify(a)); // => [{"x":2}]
```

非变异这一族再补一组可运行的对照（重点看“数组是新的、元素是同一个”）：

```js
const a = [{ x: 1 }];
const b = a.slice();
console.log(b === a, b[0] === a[0]);   // => false true —— 数组新开，元素同一个引用
const c = [1];
console.log(JSON.stringify(c.concat([2, [3]])), JSON.stringify(c)); // => [1,2,[3]] [1]
const d = [1, 2];
console.log(JSON.stringify(d.map(x => x * 2).filter(x => x > 2)), JSON.stringify(d)); // => [4] [1,2]
console.log(JSON.stringify(d.slice(0, 1)), d.slice(0, 1) === d); // => [1] false
```

判定值那一族（返回类型各不相同，找不到时给什么）：

```js
const e = [1, 2, 3];
console.log(e.indexOf(2), e.indexOf(9), e.includes(2), e.includes(9)); // => 1 -1 true false
console.log(e.find(x => x > 1), e.find(x => x > 9));                 // => 2 undefined
console.log(e.findIndex(x => x > 1), e.findIndex(x => x > 9));       // => 1 -1
console.log(e.some(x => x > 2), e.every(x => x > 0), [].some(() => true), [].every(() => false));
// => true true false true
console.log(Object.keys({}), Object.keys({ a: 1 }).length);          // => [] 1
const withUndef = [undefined, 1];
console.log(withUndef.find(x => x === undefined), withUndef.findIndex(x => x === undefined));
// => undefined 0 —— find 分不清“命中 undefined”和“没找到”，findIndex 可以
```

最后两行就是 `find` 那个歧义的具体形态：数组里真存了 `undefined` 时，`find` 返回的 `undefined` 和“没找到”一模一样，必须靠 `findIndex`（返回 `0` 而不是 `-1`）才能区分。

链式调用之所以“感觉安全”，是因为 `map`、`filter` 每一步都返回新数组，原数组始终没被碰过。但要注意中间数组的分配成本，这在长列表里是真问题，参看 [虚拟列表](/2026/120445140.html) 里对窗口切片的处理。

### 3. 返回判定值的方法，返回值类型各不相同

面试里“这个方法返回什么”比“这个方法干什么”更常问：

| 方法 | 返回类型 | 找不到时 |
| --- | --- | --- |
| `indexOf` / `lastIndexOf` | 数字索引 | `-1` |
| `includes` | 布尔 | `false` |
| `find` | **元素本身** | `undefined` |
| `some` / `every` | 布尔 | 空数组时 `some` 为 `false`、`every` 为 `true` |
| `Object.keys` / `values` / `entries` | 数组 | 空数组 |

`find` 返回元素而不是索引，这一点在需要位置时必须换成 `findIndex`；而 `find` 返回 `undefined` 又带来一个歧义：如果数组里本来就存了 `undefined`，你分不清是“没找到”还是“找到的值是 `undefined`”。

关于 `forEach` 是否改变原数组，答案是不改变（它没有返回值），但**回调里改动原数组会影响后续迭代**，这个坑单独写在第四节。更完整的遍历选型见 [forEach是否改变原数组](/2021/01062693.html) 与 [js遍历数组及对数组进行增删改查方法汇总](/2020/102142099.html)。

### 4. 字符串为什么天生不用担心这个问题

字符串是原始类型，索引写入是静默失败的：

```js
const s = 'abc';
s[0] = 'X';
console.log(s); // => 'abc'
```

所以在 Node 里非严格模式下改字符串下标不会抛错，值也不会变。任何“修改”字符串的方法（`slice`、`replace`、`trim`、`padStart`……）返回的都是**新字符串**。这条是字符串和数组最大的行为分水岭，也是为什么数组需要 `toSorted` 这类非变异版本而字符串从来不需要。

### 5. 本节速查

| 问题 | 答案 |
| --- | --- |
| 数组里哪些方法改原值 | `push pop shift unshift splice sort reverse fill copyWithin` 加 `length` |
| 字符串能被原地改吗 | 不能，索引写入静默失败 |

## 二、字符串方法大全

### 1. `length` 数的是 UTF-16 码元，不是字符

```js
'👍'.length;                      // => 2
[...'👍a'].length;                // => 2
'👍'.codePointAt(0).toString(16); // => '1f44d'
JSON.stringify('👍'.charAt(1));   // => "\udc4d"
[...'👍'][1];                     // => undefined —— 展开后只有 1 个元素，下标 1 越界
[...'👍a'][1];                    // => 'a' —— 这才是“第二个字符”
```

常见错误说法是“`length` 就是字符数”。实测是：emoji 的 `length` 为 2，因为它由一对代理项（surrogate pair）组成；`charAt(1)` 会返回那个**下半代理项**（一个无法独立显示的孤立码元）；而展开语法和 `Array.from` 走的是迭代器，按码点切，所以 `👍a` 被正确分成 2 个元素。

为什么：`length` 与索引访问是 1997 年按 UTF-16 码元定的，BMP 之外的字符要占两个码元；迭代器是 ES2015 加的，规范明确要求按码点产出。所以规律是：

| 需求 | 用什么 |
| --- | --- |
| 只要快、内容保证是 BMP | `length` / `charAt` / 下标 |
| 要按“人眼字符”计数 | `[...str]` 或 `Array.from(str)` |
| 要真实码点值 | `codePointAt` |

同理还有组合字符：一个视觉上带重音的 `e`，`length` 可能是 1 也可能是 2，取决于输入是预组合还是分解序列。`normalize` 就是用来对齐这两者的：

```js
'\u00e9'.length;                     // => 1，预组合形式
'\u0065\u0301'.length;               // => 2，同一个视觉字符的分解形式
'\u00e9'.normalize('NFC').length;    // => 1
'\u00e9'.normalize('NFD').length;    // => 2
```

顺带一条：`String.fromCharCode` 的参数会被截成 16 位，传超出 BMP 的码点得到的是一个无法显示的字符；要按码点构造字符串必须用 `String.fromCodePoint`。

### 2. 查找与判断：第二个参数全是“位置”，没有一个是“开关”

下面这张表的“实测”一列统一以 `const s = 'abcabcabc'` 为被测串，全部在 Node v18.19.0 上跑过：

| 方法 | 第二参数含义 | 返回 | 实测（源串 `abcabcabc`） |
| --- | --- | --- | --- |
| `indexOf` | **起始下标** | 索引或 `-1` | `s.indexOf('a')` 得 `0`，`s.indexOf('a', 3)` 得 `3` |
| `lastIndexOf` | **向左搜索的起点下标** | 索引或 `-1` | `s.lastIndexOf('a')` 得 `6`，`s.lastIndexOf('a', 3)` 得 `3` |
| `includes` | **起始下标** | 布尔 | `s.includes('a', 1)` 得 `true`，`s.includes('a', 9)` 得 `false` |
| `startsWith` | **起始下标** | 布尔 | `s.startsWith('c', 2)` 得 `true` |
| `endsWith` | **限定的搜索长度** | 布尔 | `s.endsWith('ab', 2)` 得 `true` |
| `search` | 正则 | 索引或 `-1` | `s.search(/b/)` 得 `1`，`s.search(/z/)` 得 `-1` |

完整案例（可直接跑，注释里是真实输出）：

```js
const s = 'abcabcabc';
console.log(s.indexOf('a'), s.indexOf('a', 3));       // => 0 3
console.log(s.lastIndexOf('a'), s.lastIndexOf('a', 3)); // => 6 3
console.log(s.includes('a', 1), s.includes('a', 9));  // => true false
console.log(s.startsWith('c', 2), s.endsWith('ab', 2)); // => true true
console.log(s.search(/b/), s.search(/z/));            // => 1 -1
console.log(s.match(/a/g), s.match(/z/));             // => [ 'a', 'a', 'a' ] null
console.log([...s.matchAll(/a(b)/g)].map(m => [m[0], m[1], m.index]));
// => [ [ 'ab', 'b', 0 ], [ 'ab', 'b', 3 ], [ 'ab', 'b', 6 ] ]
try { [...s.matchAll(/a/)]; } catch (e) { console.log(e.constructor.name, e.message); }
// => TypeError String.prototype.matchAll called with a non-global RegExp argument
```

两个容易被漏掉的点：`match` 在**没命中时返回 `null`**（不是空数组），所以 `str.match(re) || []` 这种写法很常见；`matchAll` 和 `replaceAll` 是同一条约束——正则必须带 `g`，否则直接抛 `TypeError`，实测报错信息就是上面那一行。

常见错误说法是“`includes` 的第二个参数表示是否精确匹配 / 是否区分大小写”。实测：它就是起始下标，`abc` 从下标 1 开始找 `a` 直接得到 `false`。数组的 `includes` 完全一样，第二参也是索引而不是标志位。

| 对比项 | `indexOf` | `includes` |
| --- | --- | --- |
| 返回 | 索引 / `-1` | 布尔 |
| 对 `NaN`（数组上） | `-1` | `true` |
| 对空位（数组上） | 跳过 | 能匹配 `undefined` |

数组上的那两行差异属于“空位与 `NaN`”范畴，第五节单独讲。

### 3. 三种截取：`slice` / `substring` / `substr`

这是字符串部分最常被追问的一张表，必须背：

| 行为 | `slice` | `substring` | `substr` |
| --- | --- | --- | --- |
| 第二参数含义 | 结束下标（不含） | 结束下标（不含） | **长度** |
| 负数第一参 | 从末尾算，取到末尾 | 一律当 `0`，等于没传 | 从末尾算 |
| 两参顺序颠倒 | 不交换，算出负长度直接返回空串 | **自动交换两个参数** | 不适用 |
| 传 `NaN` | 当 `0` | 当 `0` | — |
| 省略第二参 | 到末尾 | 到末尾 | 到末尾 |
| 标准地位 | 正式 | 正式 | **附录 B（Annex B）遗留** |

实测数据（源串都是六位字母 `abcdef`）：

```js
'abcdef'.slice(2, 4);     // => 'cd'
'abcdef'.slice(-3);       // => 'def'，负数从末尾算
'abcdef'.substring(-3);   // => 'abcdef'，负数被当 0，等于整串
'abcdef'.substr(2, 4);    // => 'cdef'，第二参是长度而不是终点
'abcdef'.substring(4, 2); // => 'cd'，参数被自动交换
'abcdef'.slice(4, -2);    // => ''，长度为 0，不交换
```

为什么会有三个：`substring` 是最早的（`slice` 语义借鉴自其他语言，`substr` 是历史遗留），三者都保留下来纯粹是为了向后兼容。工程上的结论是：<strong>新代码只用 `slice`</strong>，理由是它的负数语义（从末尾算）与数组的 `slice` 完全一致，不需要在两套规则之间切换；`substr` 属于 Web 兼容附录里的东西，不要在需要严格标准的场合使用；`substring` 只在你确实需要“参数顺序写反了也能出结果”这种容错时才用。

### 4. 取值：`at`、`charAt`、`charCodeAt`、`codePointAt`

| 方法 | 越界返回 | 返回类型 | 备注 |
| --- | --- | --- | --- |
| `at(i)` | `undefined` | 元素 / 字符 | 唯一支持负索引（从末尾倒数）的一个 |
| `charAt(i)` | 空串 | 恒为字符串 | 索引语义，正数才有意义 |
| `charCodeAt(i)` | `NaN` | 数字 | 返回码元编号 |
| `codePointAt(i)` | `undefined` | 数字 | 返回完整码点，能拿到 BMP 外 |

`at` 同时挂在 `String.prototype` 和 `Array.prototype` 上（两者的 `typeof` 都是 `function`），所以“从末尾倒数第几个”这件事在两种集合上写法终于统一了。

这里唯一需要判断的“为什么”是 `charAt` 越界返回空串而 `charCodeAt` 越界返回 `NaN`：前者要保证返回类型永远是字符串（拿它拼接不会拼出 `undefined`），后者返回的是数字，`NaN` 就是它在数字域里的“取不到”。而 `at` 统一返回 `undefined`，因为它的设计目标就是替代 `arr[arr.length - 1]`，语义上等同于“读取一个不存在的属性”。

越界读到 `undefined` 这件事和变量作用域里“找不到就报错”是两条完全不同的路径，属性访问与标识符解析的区别见 [JS 作用域链找不到变量返回什么](/2026/120433113.html)。

四个取值方法的完整实测：

```js
console.log('abc'.at(-1), 'abc'.at(3));            // => c undefined
console.log(JSON.stringify('abc'.charAt(9)));      // => ""，越界给空串
console.log('abc'.charCodeAt(9), 'abc'.codePointAt(9)); // => NaN undefined
console.log('👍'.charCodeAt(0), '👍'.codePointAt(0));   // => 55357 128077
console.log(String.fromCodePoint(0x1f44d).length); // => 2
console.log(String.fromCharCode(0x1f44d).length);  // => 1，被截成 16 位
```

注意最后两行：`String.fromCharCode(0x1f44d)` 的参数会被 `ToUint16` 截断，得到的是一个孤立的码元（`length` 为 1），要按码点构造必须用 `String.fromCodePoint`。`charCodeAt` / `codePointAt` 的差值也在这里：`charCodeAt(0)` 拿到的是高代理项 `55357`，`codePointAt(0)` 才是完整码点 `128077`。

### 5. 转换与填充

| 方法 | 行为要点 |
| --- | --- |
| `toUpperCase` / `toLowerCase` | 返回新串，原串不动；接收者不必是字符串，用 `call` 借用也能跑 |
| `trim` | 首尾空白一起去掉，`\u00a0`（不换行空格）也算空白 |
| `padStart` / `padEnd` | 只补不裁，目标长度按 `length` 算，填充串循环后截断 |
| `repeat` | 负数<strong>抛 `RangeError`</strong>，`0` 返回空串 |

```js
'  ab '.trim();            // => 'ab'，长度 2；前导那个不换行空格也算空白
' \tab \n'.trimStart();    // => 'ab \n'，尾部原样留着
' \tab \n'.trimEnd();      // => ' \tab'，首部原样留着
'ab'.repeat(2);            // => 'abab'
```

`padStart` 有三个连续坑：

```js
'12345'.padStart(3, '0');      // => '12345'  —— 目标长度小于原长，不截断
'👍'.padStart(4, '0');          // => '00👍'   —— 按 length 算，视觉上只补了 2 个
'ab'.padStart(7, '12345');     // => '12345ab' —— 模板循环后截断
```

第一行：`padStart` 只补不裁，想要定宽必须再 `slice`。第二行：目标长度比较的是**码元数**，emoji 占 2，所以看起来补少了。第三行：填充串会重复到足够长再截断，所以传入 `12345` 得到的是 `12345ab` 而不是把 `ab` 前面补满 `0`。

这一节的五个方法各补一段能直接跑的案例（`padEnd` 与 `padStart` 完全对称，但常被漏掉）：

```js
console.log(JSON.stringify('  a  '.trim()));      // => "a"
console.log(JSON.stringify('  a  '.trimStart())); // => "a  "
console.log(JSON.stringify('  a  '.trimEnd()));   // => "  a"
console.log(' \u00a0a\u00a0 '.trim().length);     // => 1，\u00a0 也算空白
console.log('5'.padStart(3, '0'), '5'.padEnd(3, '0')); // => 005 500
console.log('ab'.padEnd(6, 'xy'));                // => abxyxy，填充串循环后截断
console.log('-'.repeat(5), JSON.stringify('ab'.repeat(0))); // => ----- ""
try { 'a'.repeat(-1); } catch (e) { console.log(e.constructor.name, e.message); }
// => RangeError Invalid count value
console.log('ab'.toUpperCase(), 'AB'.toLowerCase()); // => AB ab
```

`repeat` 是这一节唯一会**抛错**的方法：负数直接 `RangeError`（`Invalid count value`），`Infinity` 也抛，只有 `0` 和正整数合法。`trimStart` / `trimEnd` 在 ES2019 才有更早的别名 `trimLeft` / `trimRight`，实测 `typeof ''.trimLeft` 仍是 `function`，两者行为完全一致。

### 6. `split`：六个边界行为

```js
'abc'.split('');             // => ['a','b','c']，按码元切
'👍a'.split('');              // => ['\ud83d','\udc4d','a']，3 个元素
[...'👍a'];                   // => ['👍','a']，2 个元素
''.split('');                // => []，长度 0
''.split(',');               // => ['']，长度 1
'a,b,c,d'.split(',', 2);     // => ['a','b']，limit 截断结果长度
'a::b::c'.split('::');       // => ['a','b','c']，分隔符可以是多个字符
'a1b2c'.split(/\d/);         // => ['a','b','c']
'a1b2c'.split(/(\d)/);       // => ['a','1','b','2','c']，捕获组保留分隔符
```

空串的两个特例合起来决定了：空字符串按逗号切会得到一个含空串的数组而不是空数组，再 `map(Number)` 就得到 `[0]`。做 CSV、query 解析时“空行”不会被自动过滤掉，必须显式判空。

### 7. 补漏：正文没展开但常被问到的几个

```js
console.log('ab'.concat('c', 'd'));                // => abcd
console.log('abc'.includes(''), 'abc'.indexOf('')); // => true 0
console.log('abc'.startsWith(''), 'abc'.endsWith('')); // => true true
console.log(JSON.stringify(' a '.trimLeft()), typeof ''.trimLeft); // => "a " function
console.log('a'.localeCompare('b'), 'b'.localeCompare('a'), 'a'.localeCompare('a')); // => -1 1 0
console.log(String.raw`a\nb${1}`);                 // => a\nb1
console.log(JSON.stringify('2026-12'.match(/(?<y>\d+)-(?<m>\d+)/).groups)); // => {"y":"2026","m":"12"}
console.log('2026-12'.replace(/(?<y>\d+)-(?<m>\d+)/, '$<m>/$<y>')); // => 12/2026
console.log('a,b'.split(',', 0), 'a,b'.split(',', 1)); // => [] [ 'a' ]
console.log('\u0065\u0301'.normalize('NFC') === '\u00e9'); // => true
console.log(String('ab').valueOf(), 'ab'.toString());     // => ab ab
```

几条值得单独记的：

- **空串是最容易被忽略的入参**：`includes('')`、`startsWith('')`、`endsWith('')` 全部返回 `true`，`indexOf('')` 返回 `0`。做“必填校验”时别用它们判空。
- `split` 的 `limit` 传 `0` 得到**空数组**（不是不限制），传 `1` 只留第一段。
- `localeCompare` 返回的是**数值**（`-1` / `0` / `1`），可以直接喂给 `sort`，但它每次调用都会构造 collator，大数组请复用 `Intl.Collator`。
- 命名捕获组有两条出口：`match(...).groups` 拿对象，`replace` 里用 `$<name>` 引用。`groups` 是**无原型对象**（`Object.create(null)`），所以别指望它有 `hasOwnProperty`。

### 8. 本节速查

| 需求 | 首选 | 不要用 |
| --- | --- | --- |
| 判断包含 | `includes` | `indexOf` 再判 `-1`（除非要位置） |
| 截取 | `slice` | `substr`（附录 B） |
| 按人眼字符切 | 展开语法 / `Array.from` | `split` 传空串 |
| 全部替换 | `replaceAll`（ES2021） | 无 `g` 的正则传给 `replaceAll` |

## 三、`replace` 的 `$` 特殊替换模式

### 1. 第二参数是字符串时，`$` 开头的组合会被解析

```js
'2026-12-04'.replace(/\d+/, '[$&]');           // => '[2026]-12-04'
'2026-12-04'.replace(/(\d+)-(\d+)/, '$2/$1');  // => '12/2026-04'
'a-b-c'.replace('-', '[$`|$\'|]');             // => 'a[a|b-c|]b-c'
'x'.replace('x', '$$');                        // => '$'
```

| 模式 | 含义 | 上面例子中的作用 |
| --- | --- | --- |
| <code>$&#38;</code> | 匹配到的整段文本 | 把首个数字段整体包进方括号 |
| <code>$1</code> ~ <code>$99</code> | 第 n 个捕获组 | 把年月日的顺序换过来 |
| <code>$&#96;</code> | 匹配**之前**的那段前缀 | 得到 `a` |
| <code>$&#39;</code> | 匹配**之后**的那段后缀 | 得到 `b-c` |

这一段是纯粹的规范定义，没有别的原因，记不住就只能查。真正需要理解的是最后两个：前缀与后缀模式让你在替换串里直接引用匹配点两侧的内容，写日志脱敏、URL 重写这类规则时能省掉一次拆分。

### 2. 第二参数是函数时，五个参数的顺序

```js
'ab'.replace(/(a)(b)/, (m, g1, g2, idx, str) => `[${m}|${g1}${g2}|${idx}|${str}]`);
// => '[ab|ab|0|ab]'
```

所以回调参数不是只有“匹配项”一个，把索引和原串也接住能省掉一次 `indexOf`。捕获组数量可变，因此**不要给回调写三个固定形参就以为第三个是索引**——第三个是第二个捕获组，索引永远排在所有组后面。

### 3. 只换第一个、以及 `replaceAll` 的两个约束

```js
'aaa'.replace('a', 'b');   // => 'baa'   —— 只换第一个
'aaa'.replaceAll('a', 'b');// => 'bbb'
try { 'aaa'.replaceAll(/a/, 'b'); } catch (e) {
  console.log(e.constructor.name); // => TypeError
}
'abc'.replace(/z/, 'X');   // => 'abc'  —— 未命中原样返回
```

常见错误说法是“`replaceAll` 传正则时会自动变成全局替换”。实测是直接抛 `TypeError`，报错信息里写得很明确：non-global RegExp argument。为什么这么设计：如果静默加 `g`，同一个函数在传字符串和传正则时的行为就悄悄不一致了，让它在写法错误时立刻炸更符合预期。

写法上如果替换逻辑超过一行，我建议直接用函数回调而不是叠三个 `<code>$</code>` 模式——后者在读代码时几乎每个人都要停下来想一下，见 [js-代码简洁之道](/2022/110437296.html)。

### 4. 本节速查

| 需求 | 写法 |
| --- | --- |
| 把匹配内容原样塞回结果 | <code>$&amp;</code>，左侧切 <code>$&#96;</code>，右侧切 <code>$&#39;</code> |
| 引用捕获组 | `$1` 到 `$n`；组一多就改用命名组的 `$<name>` |
| 全部替换 | `replaceAll`，传正则必须带 `g`，否则抛 `TypeError`；`matchAll` 同源约束 |

## 四、数组方法大全

### 1. 增删改：返回值比行为更容易记错

```js
const a = [1, 2, 3, 4];
a.splice(1, 2);        // 返回 [2,3]，a 变 [1,4]
const b = [1, 2];
b.splice(1, 0, 'x');   // 返回 []，b 变 [1,'x',2]
```

| 方法 | 边界行为 | 实测 |
| --- | --- | --- |
| `splice` 负起点 | 从末尾折算 | 长度为 4 时传 `-2` 命中倒数第二个 |
| `splice` 省略第二参 | 删到数组末尾 | 结果只剩前一个元素 |
| `splice` 起点越界 | 不抛错，退化为末尾插入 | 数组尾部多出插入项 |
| `concat` | 非数组参数当单个元素，只扁平一层，不改原 | 数组参数展开一层，字符串参数整体追加到末尾 |
| `fill` | 用同一个引用填充 | `Array(3).fill({})` 改第一个，三个一起变 |
| `pop` / `shift` 空数组 | 返回 `undefined`，不抛 | 长度仍是 `0` |

`fill` 那一条是最常见的隐性 bug 来源：用它初始化二维数组，`Array(3).fill([])` 得到的是三行**同一个**数组引用，push 一行三行全变。正确写法是 `Array.from({ length: 3 }, () => [])`。

### 2. 查找与判定

| 方法 | 返回 | 关键差异 |
| --- | --- | --- |
| `indexOf` / `lastIndexOf` | 索引或 `-1` | 用严格相等，**找不到 `NaN`** |
| `includes` | 布尔 | 用 SameValueZero，<strong>找得到 `NaN`</strong>；对对象只比引用 |
| `find` / `findIndex` | 元素 / 索引 | 自定义条件 |
| `findLast` / `findLastIndex` | 同上 | 从末尾往前找，ES2023，Node 18 **已有** |
| `some` | 布尔 | 有一个真即停 |
| `every` | 布尔 | 有一个假即停 |

```js
[NaN].indexOf(NaN);              // => -1  —— 因为 NaN !== NaN
[NaN].includes(NaN);             // => true
[[1]].includes([1]);             // => false —— 只比引用
[1, 2].indexOf(9);               // => -1
[1, 2, 3].at(-1);                // => 3
[1, 2, 3].at(99);                // => undefined
[0].includes(-0);                // => true  —— SameValueZero 不分正负零
[-0].indexOf(0);                 // => 0    —— indexOf 用 ===，-0 === 0 成立
Object.is(0, -0);                // => false —— 只有 Object.is 区分
```

上面这组是三个不同相等判定的分水岭：`indexOf` 走严格相等，`[NaN].indexOf(NaN)` 得 `-1`；`includes` 走 SameValueZero，把 `NaN` 视为等于 `NaN`，把 `+0` 与 `-0` 视为相同；`Object.is` 走 SameValue，既认 `NaN` 又区分 `+0/-0`。所以：

| 判定 | `NaN` vs `NaN` | `+0` vs `-0` |
| --- | --- | --- |
| `===` | `false` | `true` |
| `includes`（SameValueZero） | `true` | `true` |
| `Object.is`（SameValue） | `true` | `false` |

顺带回答一个高频追问：判断空数组用 `arr.length === 0`；判断空对象用 `Object.keys` 取长度再比 `0`，实测空对象上确实是 `0`。数组没有原生深比较，`[1,2] === [1,2]` 是 `false`，只能靠 `join` 或序列化做浅比较（`JSON.stringify` 比较两个结构相同的数组相等，实测为 `true`；比 `toString` 结果还能得到字典序大小），真要可靠的深比较得自己递归，见 [js常见判断](/2020/120922090.html)。

空数组上的 `some` / `every` 是另一个必考点：

```js
[].some(() => true);  // => false
[].every(() => false);// => true
```

这一节的查找 / 判定方法各补一段完整案例（含 `at`、`findLast`、`findLastIndex`、`includes` 的第二参）：

```js
console.log([1, 2, 3].at(0), [1, 2, 3].at(-1), [1, 2, 3].at(3), [1, 2, 3].at(-4));
// => 1 3 undefined undefined
console.log([1, 2, 3, 4].findLast(x => x % 2 === 0));      // => 4
console.log([1, 2, 3, 4].findLastIndex(x => x % 2 === 0)); // => 3
console.log([1, 3].findLast(x => x % 2 === 0));            // => undefined
console.log([1, 3].findLastIndex(x => x % 2 === 0));       // => -1
console.log([1, 2, 3].includes(2), [1, 2, 3].includes(2, 2), [1, 2, 3].includes(2, 3));
// => true false false
console.log([1, 2, 3].includes(1, -1), [1, 2, 3].includes(3, -1)); // => false true
console.log([1, 2, 3, 1].indexOf(1, 1), [1, 2, 3, 1].lastIndexOf(1, 2)); // => 3 0
console.log([NaN].includes(NaN), [NaN].indexOf(NaN)); // => true -1
console.log([1, 2, 3].some(x => x > 2), [1, 2, 3].every(x => x > 2)); // => true false
```

要点：`at` 的负索引是**从末尾倒数**，`at(-4)` 在长度 3 的数组上越界返回 `undefined`（不会像 `arr[-1]` 那样恒为 `undefined` 但语义含糊）；`includes` 的第二参和 `indexOf` 一样是**起始下标**，负数同样从末尾折算，所以 `includes(1, -1)` 只看最后一个元素；`lastIndexOf(1, 2)` 是“从下标 2 往左找”，所以命中的是下标 `0` 而不是 `3`。`findLast` / `findLastIndex` 在 Node 18 上**已经可用**（`typeof` 为 `function`），不要和 `toSorted` 那一族混为一谈。

为什么？`some` 是存在量词（找不到任何真元素就是假），`every` 是全称量词（找不到任何反例就是真），空集合上的全称命题在逻辑上恒真（vacuous truth）。写代码时对应的现实后果是：`list.every(isValid)` 在 `list` 为空时返回 `true`，如果你依赖它做表单校验，空列表会被判定为“全部合法”。

### 3. 遍历与转换

| 方法 | 返回 | 陷阱 |
| --- | --- | --- |
| `forEach` | `undefined` | 不能 `break`，`return` 只是跳过本次回调 |
| `map` | 新数组，长度不变 | 回调会收到 `(值, 索引, 数组)` 三个参数 |
| `reduce` | 单个值 | 无初值时以第一个元素为初值；空数组直接抛 |

```js
[].reduce((a, b) => a + b);            // => 抛 TypeError: Reduce of empty array with no initial value
[1, 2, 3].reduce((acc, x) => { acc.push(x); }); // 抛 TypeError: acc.push is not a function（无初值时 acc 是第一个元素 1）
['1','2','3'].map(Number);             // => [1, 2, 3]
['1','2','3'].map(parseInt);           // => [1, NaN, NaN] —— 危险写法
[1, 2, 3, 4].filter(x => x % 2 === 0).map(x => x * 10); // => [20, 40]
[1, 2, 3, 4].reduce((acc, x) => { const k = x % 2 ? '奇' : '偶'; (acc[k] = acc[k] || []).push(x); return acc; }, {});
// => {"奇":[1,3],"偶":[2,4]}
[0, '', null, 'a', false, undefined, NaN].filter(Boolean); // => ['a']
```

`some` / `every` 的**短路**和 `reduceRight` 是这一节最常被漏掉的两个点，补完整案例：

```js
let c1 = 0; [1, 2, 3].some(x => { c1++; return x === 2; });
console.log(c1);                       // => 2，命中即停，第 3 项没跑
let c2 = 0; [1, 2, 3].every(x => { c2++; return x < 2; });
console.log(c2);                       // => 2，遇到第一个假就停
console.log([1, 2, 3].reduceRight((a, b) => a + b));       // => 6
console.log(['a', 'b', 'c'].reduceRight((a, b) => a + b)); // => cba
console.log([[1, 2], [3, 4]].reduceRight((a, b) => a.concat(b))); // => [ 3, 4, 1, 2 ]
console.log([1, 2, 3].reduce((a, b) => a + b, 10));        // => 16
try { [].reduceRight((a, b) => a + b); } catch (e) { console.log(e.constructor.name, e.message); }
// => TypeError Reduce of empty array with no initial value
```

`reduceRight` 与 `reduce` 的差别只有**遍历方向**：`concat` 场景下顺序会整体反过来（上例得到 `[3, 4, 1, 2]` 而不是 `[1, 2, 3, 4]`），字符串拼接得到 `'cba'`。空数组无初值时它和 `reduce` 抛的是同一条 `TypeError`。`some` / `every` 的回调计数能直接证明短路：`some` 在 `x === 2` 命中后不再执行第 3 项，`every` 在 `x < 2` 首次为假时停下，两者都只跑了 2 次。

三个高频错误：

**其一，把函数引用直接交给 `map`。** `map` 传的是 `(value, index, array)`，`parseInt` 恰好有第二参 radix，于是对字符串数组直接 `map(parseInt)` 得到 `[1, NaN, NaN]`：第 1 项是 `parseInt('1', 0)`（radix 为 0 等同默认十进制，得 `1`），第 2 项是 `parseInt('2', 1)`（radix 1 非法，直接 `NaN`），第 3 项是 `parseInt('3', 2)`（二进制里没有 `3`，得 `NaN`）。同理数字数组上 `filter(Boolean)` 没问题，但 `arr.map(Number)` 与 `arr.map(parseInt)` 的命运完全不同。凡是把具名函数直接当回调，都要想一下它有几个形参。

**其二，`reduce` 忘了 `return acc`。** 回调一旦返回 `undefined`，下一轮的累加器就是 `undefined`，于是抛 `TypeError`（报错信息是 reading 属性那个）。写 `reduce` 时把 `return acc` 和初值一起写。

**其三，用 `filter(Boolean)` 过滤假值。** 实测里 `0` 也被删掉了——如果数组是分数、金额、开关位，`0` 是合法值。要保留数字只清 null/undefined 得写显式判断。

`forEach` 无法中断是另一个反复被问的点：

```js
let n = 0;
[1, 2, 3].forEach(x => { n++; if (x === 2) return; });
console.log(n); // => 3，return 只是退出本次回调
```

真要提前退出，用 `some`（返回 `true` 即停）、`every`（返回 `false` 即停）或者 `for` / `for...of`。遍历选型与数学方法另见 [js遍历数组及对数组进行增删改查方法汇总](/2020/102142099.html) 和 [js数学及数组常见方法](/2021/091812614.html)。

**回调里修改原数组**是真实事故来源，实测行为是这样的：

```js
const a = [1, 2, 3];
a.forEach((x, i) => { if (x === 2) a.splice(i, 1); });
console.log(JSON.stringify(a)); // => [1,3]，删掉了，但索引已经错位

const b = [1, 2];
b.map((x, i) => { b[i] = x * 2; return x; });
console.log(JSON.stringify(b)); // => [2,4]，副作用直接写进了原数组
```

删除元素永远用 `filter` 反向表达（`arr.filter(x => x !== 2)` 得 `[1,3]`），不要在遍历里 `splice`。`map` 的回调应该是纯函数，返回新值而不是写回原数组。

### 4. `flat` / `flatMap`

```js
[1, [2, [3, [4]]]].flat();       // => [1,2,[3,[4]]]
[1, [2, [3, [4]]]].flat(2);      // => [1,2,3,[4]]
[1, [2, [3, [4, [5]]]]].flat(Infinity); // => [1,2,3,4,5]
[1, 2].flatMap(x => [x, x * 10]);// => [1,10,2,20]
[1, 2].flatMap(x => [[x, x]]).flat(); // => [1,1,2,2] —— 说明 flatMap 只展一层
```

再补三条边界（深度为 `0`、洞、非数组返回值）：

```js
console.log([1, [2]].flat(0));           // => [ 1, [ 2 ] ]，深度 0 等于只做浅拷贝
console.log([1, , 2].flat());            // => [ 1, 2 ]，洞被直接丢掉
console.log(1 in [1, , 2].flat());       // => true，结果里没有洞了
console.log([1, 2].flatMap(x => x * 2)); // => [ 2, 4 ]，回调返回非数组时等价于 map
```

### 5. `join`、`toString` 与转换

```js
[null, undefined, 1].join('|');     // => '||1'，null 和 undefined 都变空串
[null, undefined, 1].toString();    // => ',,1'
[1, , , 4].join('-');               // => '1---4'，空位同样当空串
Array.prototype.slice.call({ length: 3, 0: 'a', 2: 'c' }); // => ['a',undefined,'c']
```

规律是：`join` 与 `toString` 都把 `null`、`undefined`、空位处理成空串，所以 `join` 的结果不能反推出原数组里到底是 `null` 还是 `undefined` 还是洞。`toString` 就是不带参数的 `join`，默认分隔符是逗号。

类数组转数组的三条路：`Array.from`（能吃 `length` 和迭代器，还能带 map 函数）、`Array.prototype.slice.call`（老写法，实测可用）、展开语法（**必须有迭代器**）。

```js
Array.from({ length: 3 }, (v, i) => i); // => [0,1,2]，有 length 就够
Array.from([1, , , 4]);                 // => [1,undefined,undefined,4]，洞当 undefined
[...{ length: 2 }];                     // 抛 TypeError: {(intermediate value)} is not iterable
({ ...{ length: 2 } });                 // => { length: 2 }，展开对象不需要迭代器
```

（展开语法吃的是**迭代器**，`{ length: 2 }` 只是类数组，所以报 `is not iterable`；实测报错信息里的主体是 `{(intermediate value)}`，写 `try / catch` 时别去匹配 `not iterable` 之外的措辞。）

### 6. 静态方法

| 方法 | 实测 |
| --- | --- |
| `Array.isArray` | 判的是真数组，`{ length: 0 }` 得 `false` |
| `Array.from` | 吃迭代器或类数组（有 `length`），可选第二个参数当 map |
| `Array.of` | `Array.of(3)` 得长度 1 的 `[3]` |
| `Array(3)` | 得长度 3 的**全空位**数组，不是 `[3]` |

`Array` 作为函数调用时“单个数字参数表示长度”这个历史包袱，就是 `Array.of` 存在的唯一理由。写 `Array(someLen)` 是有意造空位（然后配 `fill` 或带 map 的 `from` 填上），写 `Array.of` 才是造元素。

静态方法与几个变异方法的完整实测：

```js
console.log(Array.from('abc'));                          // => [ 'a', 'b', 'c' ]
console.log(Array.from({ length: 3 }, (_, i) => i * 2)); // => [ 0, 2, 4 ]
console.log(Array.from(new Set([1, 1, 2])));             // => [ 1, 2 ]
console.log(Array.from('ab', c => c.toUpperCase()));     // => [ 'A', 'B' ]
console.log(Array.of(3), Array.of(1, 2), Array(3), Array(3).length);
// => [ 3 ] [ 1, 2 ] [ <3 empty items> ] 3
console.log(Array.isArray([]), Array.isArray({ length: 0 }), Array.isArray('ab')); // => true false false
console.log([...['a', 'b'].entries()], [...['a', 'b'].keys()], [...['a', 'b'].values()]);
// => [ [ 0, 'a' ], [ 1, 'b' ] ] [ 0, 1 ] [ 'a', 'b' ]
console.log([1, 2, 3].fill(0), [1, 2, 3].fill(0, 1), [1, 2, 3].fill(0, 1, 2), new Array(3).fill(7));
// => [ 0, 0, 0 ] [ 1, 0, 0 ] [ 1, 0, 3 ] [ 7, 7, 7 ]
console.log([1, 2, 3, 4, 5].copyWithin(0, 3));    // => [ 4, 5, 3, 4, 5 ]
console.log([1, 2, 3, 4, 5].copyWithin(1, 3, 4)); // => [ 1, 4, 3, 4, 5 ]
console.log([1, 2, 3, 4, 5].copyWithin(-2, 0));   // => [ 1, 2, 3, 1, 2 ]
const arr = [1, 2];
console.log(arr.fill(0) === arr, arr.copyWithin(0, 1) === arr, arr.reverse() === arr); // => true true true
```

三条要记的：`fill` / `copyWithin` / `reverse` **返回的都是原数组引用**（上面最后一行三个 `true`），所以它们和 `sort` 一样不能链式当“副本”用；`fill` 的第二、三参是 `[start, end)` 区间，只写第二参就填到末尾；`copyWithin(target, start, end)` 是“把 `[start, end)` 拷到 `target`”，允许区间重叠，负数从末尾折算。`Array.from` 的第二个参数就是 `map`，能省掉一次中间数组。

### 7. ES2023 非变异方法在 Node 18 上的替代写法

`toSorted` / `toReversed` / `toSpliced` / `with` 在 Node 18.19.0 上**一个都没有**（实测 `typeof` 全是 `undefined`），所以业务里只能自己拷贝。四个替代写法与真实输出：

```js
console.log(typeof [].toSorted, typeof [].toReversed, typeof [].toSpliced, typeof [].with);
// => undefined undefined undefined undefined
const arr = [3, 1, 2];
console.log([...arr].sort((x, y) => x - y));   // => [ 1, 2, 3 ]   替代 toSorted
console.log([...arr].reverse());                // => [ 2, 1, 3 ]   替代 toReversed
console.log(arr.slice(0, 1).concat(9, arr.slice(2))); // => [ 3, 9, 2 ]  替代 toSpliced
console.log(arr.map((v, i) => (i === 1 ? 9 : v)));    // => [ 3, 9, 2 ]  替代 with
console.log(arr);                               // => [ 3, 1, 2 ] —— 原数组没被动过
```

注意 `toSpliced` 的替代写法里 `slice` + `concat` 要写两段，比 `with` 的 `map` 版本更啰嗦，但语义更贴近（`with` 只换单个下标，越界会抛 `RangeError`，而 `map` 版本越界只是不生效——这是两者的真实差异，Node 18 上没法实测 `with`，等升级到 Node 20+ 再验证）。`findLast` / `findLastIndex` **不在这一族里**，Node 18 已经可用。

### 8. 本节速查

| 我要 | 用 | 别用 |
| --- | --- | --- |
| 提前退出遍历 | `some` / `every` / `for` | `forEach` 里 `return` |
| 分组 | `reduce`（或 ES2024 的 `Object.groupBy`，Node 18 无） | 手写双层循环 |
| 安全删除元素 | `filter` 反向条件 | 遍历里 `splice` |

数组去重的两个层次：`[...new Set(arr)]` 对原始值够用，实测 `NaN` 只留一个；但对象按引用比较，两个空对象过 `Set` 长度还是 `2`。按业务字段去重要用 `findIndex` 或建 `Map` 索引。如果这批对象需要“标记已访问”而又不想泄漏内存，`WeakSet` 比 `Set` 更合适，见 [WeakMap 和 WeakSet](/2026/120464813.html)。

## 五、空位（holes）：最容易答错的一节

### 1. 空位从哪来

空位不是“值为 `undefined`”，而是**该索引上根本没有属性**。四个来源：

```js
const a = [1, , , 4];          // 字面量里连续逗号，索引 1、2 是洞
const b = Array(3);            // 长度 3，三个位置全是洞
const c = [1]; c.length = 3;   // 改大 length，新增的两个位置是洞
const d = [1, 2, 3]; delete d[1]; // delete 留下一个洞，长度仍是 3
```

实测：`a.length` 为 `4`；`1 in a` 为 `false` 而 `3 in a` 为 `true`；`Array(3)` 长度是 `3` 但 `0 in Array(3)` 为 `false`；`delete` 之后数组的 `length` 不变，仍是 `3`。

为什么 `Array(3)` 和 `JSON.stringify` 看起来矛盾（打印出来是三个 `null`）：因为 `JSON.stringify` 把“读不到的属性”和 `undefined` 都序列化成 `null`，这是 JSON 的表示限制，不代表数组里真的有 `null`。判断有没有洞只能靠 `in`。

### 2. 遇到空位时的行为总表

以 `[1, , , 4]` 为被测对象，以下全部实测：

| API | 行为 | 实测证据 |
| --- | --- | --- |
| `forEach` | **跳过洞** | 回调只执行 `2` 次 |
| `map` | 跳过洞但**保留洞** | 结果里索引 `1` 仍是洞 |
| `filter` | 跳过洞且**丢弃洞** | 结果长度 `2`，没有洞了 |
| `reduce` | 跳过洞 | 无初值和有初值都得到 `5` |
| `find` | **不能作为判据** | 拿“等于 `undefined`”当条件也返回 `undefined`，无法区分是没找到还是命中了 `undefined` |
| `every` | 跳过洞 | `[1,,,4].every(() => false)` 得 `false`（索引 0 存在，回调跑了）；`Array(3).every(() => false)` 才得 `true`（全是洞，一个回调都没跑） |
| `for...of` | <strong>当 `undefined`</strong>，不跳 | 迭代 `4` 次 |
| `Object.keys` | 跳过洞 | 只拿到 `0` 和 `3` 两个索引键 |
| `entries()` 迭代器 | **不跳过洞** | 索引序列是 `0,1,2,3` |
| `join` / `toString` | 当空串 | 得 `1---4` / `1,,,4` |
| `flat` | **丢弃洞** | `[1,,,4].flat()` 得 `[1,4]` |
| `indexOf(undefined)` | `-1` | 洞被跳过，压根没参与比较 |
| `includes(undefined)` | `true` | 走的是“读到 `undefined`”的路径 |
| `concat` | **保留洞** | 拼接后索引 `1` 仍是洞 |
| `sort` | 洞不参与比较，落在末尾 | 得 `[1,3,undefined,undefined]` 形态 |

把上面这张表里最容易答错的几行落成可运行代码（重点是**全是洞**的数组和**部分洞**的数组结论完全不同）：

```js
console.log([1, , , 4].every(() => false)); // => false —— 索引 0 存在，回调返回了 false
console.log(Array(3).every(() => false));    // => true —— 全是洞，一个回调都没跑，空真
console.log(Array(3).some(() => true));      // => false
let n = 0; Array(3).forEach(() => n++);
console.log(n);                              // => 0，forEach 一次都没回调
console.log(Array(3).filter(() => true));    // => []
console.log(Array(3).map(() => 1), 0 in Array(3).map(() => 1)); // => [ <3 empty items> ] false
try { Array(3).reduce((a, b) => a + b); } catch (e) { console.log(e.constructor.name); } // => TypeError
console.log([1, , 4].find(x => x === undefined)); // => undefined —— 分不清是洞还是没找到
console.log([...[1, , 4].entries()].map(e => [e[0], String(e[1])]));
// => [ [ 0, '1' ], [ 1, 'undefined' ], [ 2, '4' ] ]，迭代器不跳洞
console.log(Object.keys([1, , 4]));          // => [ '0', '2' ]
console.log(JSON.stringify([1, , 4]));       // => [1,null,4]
console.log(1 in [1, , 4], 1 in [1, undefined, 4]); // => false true
```

一句话总结：`every` 的“空真”只在**没有任何非洞下标**时成立，`[1,,,4]` 上它照样会跑索引 0 的回调；`map` 在全洞数组上返回的还是全洞数组（`0 in` 为 `false`），只有 `fill` 之后回调才会执行。

### 3. 为什么会分裂成两派

规范层面：`forEach`、`map`、`filter`、`reduce`、`some`、`every` 这一族在遍历每个下标时都要先做一次 <strong>`HasProperty`</strong> 检查（规范里的 `kPresent` / `bHasElement`），属性不存在就直接 `continue`，回调根本不触发。而 `for...of`、`Array.from`、下标访问、迭代器走的是 <strong>`Get`</strong>，读不到属性就返回 `undefined`，在值域里看不出差别。

所以判断某个方法会不会跳过洞，只需要问一句：**它的实现里有没有 `HasProperty`？**

- 有 `HasProperty`（实测已验证跳过）：`forEach` `map` `filter` `reduce` `some` `every` `Object.keys`
- 只有 `Get`（实测当 `undefined`）：`for...of` `Array.from` `arr[i]` `entries()`

`indexOf(undefined)` 与 `includes(undefined)` 那个分歧最阴险，两者都是“遍历 + 比较”，结果一个 `-1` 一个 `true`。差异不在比较算法，而在 `includes` 的实现里把“不存在”和“值是 `undefined`”合并成了同一次读取，`indexOf` 则保留了存在性检查。

### 4. 洞 vs `undefined` 的三个可观测差异

| 观测点 | 洞 | `undefined` |
| --- | --- | --- |
| `i in arr` | `false` | `true` |
| `forEach` 回调次数 | 不计 | 计 |
| `sort` 后位置 | 与 `undefined` 一起落到末尾，肉眼分不出 | 同 |

`sort` 那一行值得展开：`[3,,,1].sort()` 与 `[2,,1,undefined].sort()` 实测结果分别是 `[1,3,null,null]` 和 `[1,2,null,null]`（`null` 是序列化后的显示），也就是**洞不参与比较、被丢到末尾**，跟 `undefined` 排在一起。所以排序之后你无法从值上区分两者，必须用 `in`。

### 5. 工程结论

需要“长度为 n 且可安全遍历”的数组，标准写法是 `Array.from({ length: n }, (v, i) => i)`，或者先 `fill` 再 `map`。反例是 `Array(3).map(...)`：全是洞时回调一次都不执行，结果仍是三个洞。同理 `Array(3).fill(null).map(() => ({ id: 1 }))` 才是每行独立对象，`Array(3).fill({ id: 1 })` 是同一引用被复制三份。

### 6. 本节速查

| 问法 | 答 |
| --- | --- |
| `filter` 之后洞还在吗 | 不在，被丢弃 |
| `forEach` 会回调几次 | 只算非洞位置 |
| `some` / `every` 的空数组陷阱 | 空数组上 `every` 恒 `true` |

## 六、`sort` 专节

### 1. 默认比较：把元素转成字符串，再比 UTF-16 码元

```js
[10, 9, 1].sort();                // => [1, 10, 9]
[1, 10, 2].sort((a, b) => a - b); // => [1, 2, 10]
['a10', 'a9'].sort();             // => ['a10', 'a9']
const col = new Intl.Collator('en', { numeric: true });
['a10', 'a9'].sort(col.compare);  // => ['a9', 'a10']
```

常见错误说法是“`sort` 默认按数字大小排”。实测 `[10,9,1].sort()` 得到 `[1,10,9]`——默认比较器先把每个元素转成字符串，再逐码元比大小，`10` 变成两位字符串后，第二个码元 `0` 比 `9` 的 `9` 小，于是 `10` 排到了 `9` 前面。同一规则解释了上面那段里 `a10` 为什么排在 `a9` 前面。

要自然序（文件名、版本号、分页标题）不要拿 `sort` 硬凑，用 `Intl.Collator` 配 `numeric: true`；要按数字排必须显式传数值比较函数。

### 2. 比较函数必须返回数值：返回布尔不报错，但结果是错的

```js
[3, 1, 2].sort(() => true);          // => [3, 1, 2]
[3, 1, 2].sort(() => false);         // => [3, 1, 2]
[2, 1].sort(() => -0);               // => [2, 1]
[3, NaN, 1].sort((a, b) => a - b);   // => [3, NaN, 1]，不抛错
```

三段式：

- 错误说法：“比较函数返回 `true` / `false` 表示要不要交换”。这句话在面试里出现频次极高，而且是错的。
- 实测：返回 `true` 和返回 `false` **都不抛错**，结果都保持原顺序。引擎只看返回值与 `0` 的数值关系：`true` 隐式转成 `1`（认为前者更大），`false` 转成 `0`（认为相等）。你实际给出的是一个“所有元素都相等”或“恒定同向”的比较结果，最终顺序取决于引擎的排序实现细节，**不可依赖**。
- 为什么规范不做类型检查：早期存量代码里有大量非数值返回，规范一旦开始抛错会直接破坏兼容，所以选择“行为未定义但不报错”。同理，比较函数里出现 `NaN`（元素是 `undefined` 或非数字字符串时做差就会得到）也不抛，只是顺序乱了。

结论：比较函数要保证三件事——返回数值、对称、可传递。从对象属性取值做差之前先确认那两个属性一定是数字。

### 3. `undefined` 与空位永远排在最后

```js
[undefined, 1, undefined].sort();  // => [1, undefined, undefined]
[3, , , 1].sort();                 // => [1, 3, undefined, undefined]
[2, , 1, undefined].sort();        // => [1, 2, undefined, undefined]
```

`undefined` 之所以特殊，是规范里明确把它排除在比较之外的历史行为；`null` 没有这个豁免，它会被转成那四个字母组成的字符串去跟别的元素比，落在哪里完全取决于其它元素的字符串形式——`[null, 2, 10, 1].sort()` 实测得 `[1, 10, 2, null]`（因为 `null` 这四个字母的码元比所有数字字符都大），但混进字母就会排到中间去。数据来自接口的数组里如果混着 `null`，排序前必须先过滤。

### 4. 稳定性：ES2019 起才保证

```js
const arr = [{ k: 1, v: 'a' }, { k: 1, v: 'b' }, { k: 1, v: 'c' }];
console.log(arr.sort(() => 0).map(x => x.v)); // => ['a','b','c']，保持原序
```

- 错误说法：“V8 的 `sort` 不稳定”。
- 实测：ES2019 起规范要求**必须稳定**，同键元素保持原相对顺序，上面的例子就是最小验证（比较函数恒返回 `0`，输出顺序等于输入顺序）。
- 为什么：ES2019 之前规范确实没写这个要求，各家引擎的排序实现自行决定，所以那句“V8 不稳定”在旧引擎上成立。现在可以依赖稳定性做二次排序，但要兼容很旧的浏览器时，显式写次级键仍然更保险。

### 5. 原地修改且返回同一个引用

```js
const a = [2, 1];
const b = a.sort();
console.log(a === b);                    // => true，返回值就是原数组
```

实测 `a === b` 为 `true`：`sort` 的返回值不是副本，就是原数组本身。后果是 `state.list.sort()` 直接改掉了响应式数据源，diff 和渲染时机都会出问题。组件里排序一律写成 `[...list].sort()` 或 `list.slice().sort()`。`reverse` 同理，原地修改（实测把 `[1,2,3]` 直接变成 `[3,2,1]`）。

### 6. 中文排序：默认是码点序，不是拼音序

```js
['张', '李', '王'].sort();
// => ['张', '李', '王']，码点 5f20 < 674e < 738b
['张', '李', '王'].sort((a, b) => a.localeCompare(b, 'zh-CN'));
// => ['李', '王', '张']，拼音 li < wang < zhang
'阿'.localeCompare('伯', 'zh-CN'); // => -1
```

默认 `sort` 按 UTF-16 码元比，汉字的码点顺序大致跟 Unicode 的收字顺序相关（跟部首笔画有关），跟拼音无关。要做中文排序只有两条路：给 `localeCompare` 传语言标签 `zh-CN`，或者用 `Intl.Collator` 造一个 `compare` 出来复用。大数组建议后者——每次比较都调 `localeCompare` 会重复构造 collator，这是它的主要成本。

### 7. ES2023 的非变异替代（Node 18 全都没有）

| 方法 | 对应变异方法 | Node 18 上 |
| --- | --- | --- |
| `toSorted(cmp)` | `sort` | `typeof` 为 `undefined` |
| `toReversed()` | `reverse` | `typeof` 为 `undefined` |
| `toSpliced(s, d, ...items)` | `splice` | `typeof` 为 `undefined` |
| `with(i, v)` | 下标赋值 | `typeof` 为 `undefined` |

这一族的动机就是第 5 条：不可变数据流里不想每次手写 `[...arr]`。现在 Node 18（以及对应的老浏览器）四个全缺，业务里还得靠展开语法或 `slice` 自己拷。同样缺失的还有 `Object.groupBy`、`Map.groupBy`、`String.prototype.isWellFormed` / `toWellFormed`、`Set.prototype.union` 一族集合方法和 iterator helpers——照新文档抄代码之前先确认构建目标和运行时。

### 8. 本节速查

| 场景 | 写法 |
| --- | --- |
| 对象数组按字段 | 先 `slice()` 或展开，再排 |
| 只要最大/最小值 | 别排序，`reduce` 或 `Math.max`，见 [js数学及数组常见方法](/2021/091812614.html) |
| 比较函数返回值 | 必须数值；返回布尔不报错但结果不可信 |

## 七、对象方法大全

### 1. 属性枚举：七个 API，四种口径

| API | 自身 | 原型链 | 不可枚举 | `Symbol` 键 | 整数键提前排序 |
| --- | --- | --- | --- | --- | --- |
| `Object.keys` | 是 | 否 | 排除 | 排除 | 是 |
| `Object.values` | 是 | 否 | 排除 | 排除 | 是 |
| `Object.entries` | 是 | 否 | 排除 | 排除 | 是 |
| `for...in` | 否 | **是** | 排除 | 排除 | 是 |
| `Object.getOwnPropertyNames` | 是 | 否 | **包含** | 排除 | 是 |
| `Object.getOwnPropertySymbols` | 是 | 否 | 包含 | **只有它** | 不适用 |
| `Reflect.ownKeys` | 是 | 否 | **包含** | **包含** | 是 |

顺序规则（必背）：

1. 能当成数组索引的整数键（`0`、`1`、`2`……）**按数值升序排在最前面**，与写入先后无关；
2. 其余字符串键**按插入顺序**；
3. `Symbol` 键按插入顺序排在最后，且不进 `Object.keys`、不进 `for...in`。

```js
const ord = {};
ord.b = 1; ord[2] = 2; ord.a = 3; ord[10] = 4; ord[1] = 5;
console.log(Object.keys(ord));   // => ['1', '2', '10', 'b', 'a']
console.log(Object.values(ord)); // => [5, 2, 4, 1, 3]
```

上面最狠的是那串顺序：整数键 `10` 排在 `2` 后面却排在 `b` 前面，因为 `1`、`2`、`10` 都是整数键参与数值排序，而 `b`、`a` 保持写入顺序。这条规则有两个现实后果：用对象当映射表存 `page1` / `page10` 这类键时，遍历顺序不等于写入顺序；以及**给数字键 `map(Number)` 才能还原成数组索引**（实测 `Object.keys` 出来的键是字符串，值才是原类型）。

其他实测口径差异：

```js
const pp = { p: 1 };
const cc = Object.create(pp); cc.a = 2;
Object.defineProperty(cc, 'h', { value: 3, enumerable: false });
const ss = Symbol('s'); cc[ss] = 4;
console.log(Object.keys(cc));       // => ['a']
console.log(Reflect.ownKeys(cc));   // => ['a', 'h', Symbol(s)]
console.log('p' in cc);             // => true，Reflect.ownKeys 却拿不到 p
```

`Reflect.ownKeys` 是唯一一个“自有 + 全部（含不可枚举、含 `Symbol`）”的口径，但它**不含原型链**，所以它不等于 `for...in` 的超集。`for...in` 是唯一的“含原型链”口径，而且不可枚举属性（比如类方法）拿不到——这就是为什么 `for...in` 遍历对象时必须自己过滤一层。

另外三个边界：把字符串传给 `Object.keys` 得到的是索引，两个字符就返回 `0`、`1`；传数字或布尔得到空数组（包装对象没有自有可枚举属性），不抛；传 `null` 或 `undefined` <strong>抛 `TypeError`</strong>（Cannot convert undefined or null to object）。`Object.entries` 口径一致：传数字给空数组，传字符串给索引与字符配对的键值对。数字和布尔不抛只给空数组，`null` / `undefined` 才抛——这是判空逻辑里最容易漏的一条。

### 2. 存在判定：三种写法对应三种语义

| 判定 | 查原型链 | 备注 |
| --- | --- | --- |
| <code>key&nbsp;in&nbsp;obj</code> | **是** | 连 `toString` 这类继承属性都判 `true` |
| `hasOwnProperty` | 否 | 挂在 `Object.prototype` 上，依赖原型链、可被遮蔽 |
| `Object.hasOwn` | 否 | ES2022，Node 18 **已有**，推荐 |

```js
const lo2 = Object.create({ inherited: 1 });
lo2.own = 2;
console.log('inherited' in lo2, lo2.hasOwnProperty('inherited')); // => true false
console.log(Object.hasOwn(lo2, 'inherited'));                      // => false
const bare = Object.create(null);
try { bare.hasOwnProperty('x'); } catch (e) { console.log('A', e.constructor.name); } // => A TypeError
const weird = { hasOwnProperty: 1, a: 2 };
try { weird.hasOwnProperty('a'); } catch (e) { console.log('B', e.constructor.name); } // => B TypeError
```

三段式：

- 错误说法：“`hasOwnProperty` 是最安全的属性判断”。
- 实测：裸对象（`Object.create(null)`）上直接调它抛 `TypeError`；实例上如果存在同名的数据键（比如接口返回的 JSON 里恰好有 `hasOwnProperty` 字段），调用同样抛 `TypeError`。
- 为什么：这个方法本来就是靠 `Object.prototype` 继承来的。原型被切断（裸对象）、或者名字被遮蔽（数据键覆盖），它就不存在或不是函数了。这也是 `Object.hasOwn` 被标准化时给出的主要动机——静态函数，不依赖原型链。

结论：优先 `Object.hasOwn`；要兼容旧环境用 `Object.prototype.hasOwnProperty.call(obj, key)`。还有第三个坑：`in` 判的是“键存在”，不是“有值”，`{ a: undefined }` 上 `in` 和 `hasOwn` 都是 `true`，别拿 `in` 当“非空”用，见 [js常见判断](/2020/120922090.html)。

### 3. `delete` 与“置为 `undefined`”不是一回事

| 写法 | 属性还在吗 | 实测后果 |
| --- | --- | --- |
| `delete o.a` | 不在 | `in` 判定变 `false`，`Object.keys` 变空 |
| `o.a = undefined` | **还在** | `hasOwn` 为 `true`，`Object.keys` 仍列出，但序列化结果是空对象 |
| `delete a[1]`（数组） | 不在，索引 `1` 变**空位** | `length` 仍是 `3`，序列化出现 `null` |
| `a.splice(1, 1)`（数组） | 删除并前移 | `length` 变 `2` |
| `delete o.p`（继承来的） | 返回 `true`，但仍读得到 | 自有属性没有 `p`，删了个寂寞 |
| 严格模式 `delete 变量名` | **抛 `SyntaxError`** | 解析阶段就报错，不是运行时 |
| 删不可配置属性 | 非严格返回 `false` | 严格模式抛 `TypeError` |

```js
const od = { a: 1 };
od.a = undefined;
console.log(JSON.stringify(od), Object.keys(od).length, Object.hasOwn(od, 'a'));
// => {} 1 true —— 序列化看不见，但键还在
const ar = [1, 2, 3];
delete ar[1];
console.log(ar.length, 1 in ar); // => 3 false，长度没变，留下一个洞
```

`delete` 的返回值语义很反直觉：属性不存在时也返回 `true`，只有“属性存在但不可配置”才返回 `false`。所以不要用它的返回值判断有没有删掉东西。数组里永远不要用 `delete` 删元素——它留洞且不改长度；删单个用 `splice`，删一批用 `filter`。

### 4. 浅拷贝：`Object.assign` 与展开语法

```js
let n = 0;
const g = { get gg() { n++; return 1; } };
const e1 = Object.assign({}, g);
const e2 = { ...g };
console.log(n);                 // => 2，两次拷贝各触发一次 getter
console.log(e1.gg, e2.gg, n);   // => 1 1 2，已经是静态值，不再触发 getter
```

| 维度 | `Object.assign(target, ...src)` | 展开语法 |
| --- | --- | --- |
| 是否改动第一个参数 | **会**，目标就是它 | 不会，必定产出新对象 |
| 读取源属性 | 只读**自有可枚举**，走 `[[Get]]`，**触发 getter** | 同上，同样触发 getter |
| 结果里是否保留 getter | 不保留，变数据属性 | 不保留 |
| 源是 `null` / `undefined` | **跳过，不抛** | 同样不抛 |
| 源是数组 | 得到索引键对象 `{ 0: 1, 1: 2 }` | 展开进对象同理 |
| 目标是冻结对象 | **抛 `TypeError`** | 不适用（目标总是新对象） |
| `Symbol` 键 | 会复制 | 会复制 |

两条必须记住的实测：`Object.assign(Object.freeze({}), { a: 1 })` 抛 `TypeError`（Cannot add property a, object is not extensible）——给冻结对象**加**属性走的是 `[[DefineOwnProperty]]`，任何模式下都抛，跟“给已有属性赋值静默失败”不是同一条路径；以及展开语法会把 getter **求值一次**变成静态值，拷贝完成后源对象内部状态再怎么变都不会反映到副本上，这条对响应式框架尤其关键：展开一次就把依赖追踪断掉了。

深浅拷贝的完整脉络（含手写递归、`Map` / `Set` 的处理）见 [js浅拷贝与深拷贝理解](/2020/121962661.html)。

### 5. 深拷贝：`structuredClone` 与 `JSON` 往返各自丢什么

| 内容 | `JSON` 往返 | `structuredClone` |
| --- | --- | --- |
| 函数 | 对象里丢键，顶层变 `undefined` | **抛 `DOMException`** |
| `undefined` 值 | 对象里丢键，数组里变 `null` | **保留**，`in` 判 `true` |
| `Symbol` | 键和值都丢 | 值为 `Symbol` 时**抛 `DOMException`**；作为**键**时静默丢弃 |
| `Date` | 变 ISO 字符串 | 保持 `Date` 实例 |
| `RegExp` | 变空对象 `{}` | 保持 |
| `NaN` / `Infinity` | 变 `null` | 保持 |
| `BigInt` | 抛 `TypeError` | 保持类型 |
| `Map` / `Set` | 变空对象 | 保持类型与内容 |
| 原型链 / 类实例 | 只剩普通对象 | **同样只剩普通对象** |
| 循环引用 | 抛 `TypeError` | **正常处理，闭环关系保留** |
| 不可枚举属性 / getter | 不复制 | 不复制 |

```js
const p = { d: new Date(0), m: new Map([[1, 'a']]), s: new Set([1]), r: /x/g, n: NaN, u: undefined, big: 1n };
const c = structuredClone(p);
console.log(c.d instanceof Date, c.m.get(1), c.n !== c.n, typeof c.big, 'u' in c);
// => true 'a' true 'bigint' true

const cyc = { n: 1 }; cyc.self = cyc;
const cc = structuredClone(cyc);
console.log(cc.self === cc, cc.self !== cyc); // => true true —— 闭环保留，对象是新开的
```

`structuredClone` 的边界要记准：**函数和作为值的 `Symbol` 是抛错（`DOMException` / `DataCloneError`），不是静默丢**，报错信息里会带上无法克隆的那个值；而 `JSON` 正好相反——静默丢函数 / `undefined` / `Symbol`，把 `Date` 变字符串、`NaN` 变 `null`，只有碰到循环引用才抛。另外克隆结果**丢掉原型**：类实例克隆后 `constructor.name` 变成 `Object`，实例方法在原型上所以拿不到。但**内置容器是保留的**——`Map` / `Set` / `Date` / `RegExp` 克隆后仍是原类型，`get` 依然可调用（这一点常被记反）。带行为的领域模型不能靠它深拷贝，它只适合纯数据结构。

补一段可直接跑的验证：

```js
const src = { m: new Map([[1, 'a']]), s: new Set([1]), d: new Date(0), r: /x/gi };
const c = structuredClone(src);
console.log(typeof c.m.get, c.m.get(1), c.m instanceof Map, c.s instanceof Set);
// => function a true true
console.log(c.d instanceof Date, c.r.flags); // => true gi
class A { constructor() { this.x = 1; } m() { return 2; } }
const k = structuredClone(new A());
console.log(k.constructor.name, typeof k.m); // => Object undefined
try { structuredClone({ f() {} }); } catch (e) { console.log(e.constructor.name, e.name); }
// => DOMException DataCloneError
const sym = Symbol('s');
const keyClone = structuredClone({ [sym]: 1, a: 2 });   // 不抛
console.log(Object.keys(keyClone), Object.getOwnPropertySymbols(keyClone).length); // => [ 'a' ] 0
try { structuredClone({ v: sym }); } catch (e) { console.log(e.name, e.message); }
// => DataCloneError Symbol(s) could not be cloned.
console.log(JSON.stringify(JSON.parse(JSON.stringify({ d: new Date(0), n: NaN, u: undefined, f() {}, r: /x/g }))));
// => {"d":"1970-01-01T00:00:00.000Z","n":null,"r":{}}
```

**`Symbol` 这一格最容易记错**：只有 `Symbol` 出现在**值**的位置（对象属性值、数组元素）才抛 `DataCloneError`；作为**属性键**时它和不可枚举属性、getter 一样被静默丢弃（实测 `Object.getOwnPropertySymbols` 拿到 0 个）。`JSON.stringify` 则两种情况都静默丢。

顺带两条相关实测：`JSON.stringify(undefined)` 返回的是 `undefined` 而不是字符串（所以它不是合法的 JSON 文本，落库前要判类型）；`JSON` 往返会顺手把整数键顺序规范化（实测乱序的整数键对象，往返后 `Object.keys` 已经按数值升序），因此不能用它做顺序敏感的对比。JSON 的更多边界见 [JSON的基本使用说明](/2020/102043700.html)。

### 6. 访问控制：三档强度

| 方法 | 加新属性 | 删已有属性 | 改属性值 | 返回值 |
| --- | --- | --- | --- | --- |
| `Object.preventExtensions` | 否 | 是 | 是 | **同一个对象** |
| `Object.seal` | 否 | **否** | 是 | 同一个对象 |
| `Object.freeze` | 否 | 否 | **否** | 同一个对象 |
| `Object.isExtensible` / `isSealed` / `isFrozen` | 判定 | 判定 | 判定 | 布尔 |

```js
const f = Object.freeze({ x: 1, y: { z: 1 } });
f.x = 2;                        // 非严格：静默失败
console.log(f.x, Object.isFrozen(f)); // => 1 true
f.newKey = 9;                   // 同样静默失败，读回来是 undefined
console.log(JSON.stringify(f)); // => {"x":1,"y":{"z":1}} —— y 没被冻结，这就是浅冻结
try { (function () { 'use strict'; f.x = 3; })(); } catch (e) { console.log(e.constructor.name); } // TypeError
const fa = Object.freeze([1, 2]);
try { fa.push(3); } catch (e) { console.log(e.constructor.name); } // => TypeError，一定抛
```

必须讲清的三点：

1. **`freeze` 是浅冻结**，只锁第一层的属性值。`f.y.z = 2` 完全合法，深冻结得自己递归。
2. <strong>改值和加/删属性的失败方式不一样</strong>：给冻结对象的<strong>已有属性</strong>赋值，非严格模式静默失败、严格模式抛 `TypeError`；<strong>新增属性</strong>在两种模式下都静默失败（实测加完读回来是 `undefined`）。唯一例外是<strong>冻结数组的 `push` 一定抛 `TypeError`</strong>（Cannot add property 2, object is not extensible），因为 `push` 要写索引和 `length`，属于 `[[DefineOwnProperty]]` 操作。
3. 三个方法都返回**同一个引用**（实测 `Object.is(frozen, origin)` 为 `true`），所以 `const o = Object.freeze({ ... })` 与先建后冻等价。

加分点：`Object.assign(Object.freeze({}), src)` 抛错，而 `Object.freeze({ ...src })` 不会——后者冻结的是新建的对象。

### 7. `defineProperty` 与描述符四个键

| 描述符键 | 对象字面量里的默认 | `defineProperty` 新定义时的默认 |
| --- | --- | --- |
| `value` | 你写的值 | `undefined` |
| `writable` | `true` | **`false`** |
| `enumerable` | `true` | **`false`** |
| `configurable` | `true` | **`false`** |

```js

const t = {};
Object.defineProperty(t, 'x', { value: 1 }); // 只写 value
console.log(Object.keys(t)); // => []，enumerable 默认 false
t.x = 9;                     // 非严格：静默失败
console.log(t.x);            // => 1，writable 默认 false

const bad = {};
try { Object.defineProperty(bad, 'p', { get() { return 1; }, value: 2 }); }
catch (e) { console.log('C', e.constructor.name); } // => C TypeError
try { Object.defineProperty(bad, 'q', { get() { return 1; }, writable: true }); }
catch (e) { console.log('D', e.constructor.name); } // => D TypeError
const ro = {};
Object.defineProperty(ro, 'z', { get() { return 1; } }); // 只有 getter
ro.z = 5;
console.log(ro.z); // => 1，赋值静默失败
```

三个关键点：

- 新定义属性时后三个键默认 <strong>`false`</strong>，跟字面量完全相反。用 `defineProperty` 加完属性发现 `Object.keys` 里没有它、赋值也不生效，就是这个原因（实测如此）。补救是把三个 `true` 写全，或用 `Object.defineProperties` 批量定义（实测两个属性都正常写入）。
- 访问器（`get` / `set`）与数据（`value` / `writable`）**两组互斥**：`get` 与 `value` 共存抛 `TypeError`，`get` 与 `writable` 共存也抛。
- 只有 `get` 没有 `set` 时，赋值是**静默失败**而不是报错。这正是“给只读计算属性赋值没反应也不报错”的底层机制。

要完整拿到描述符（含不可枚举的）用复数版 `Object.getOwnPropertyDescriptors`，它是展开语法替代不了的——展开会丢 getter、丢不可枚举标记、丢 `configurable`。

### 8. `Object.fromEntries` 与 `Object.is`

```js
console.log(Object.fromEntries([['a', 1], ['a', 2], ['b', 3]])); // => { a: 2, b: 3 }，后写覆盖
console.log(Object.entries([1, 2])); // => [['0',1],['1',2]]，键一定是字符串
```

`fromEntries` 吃的是“可迭代的键值对”，实测数组的 `entries()` 和 `Map` 都能直接喂；两个平行数组必须先 `map` 成元组或走 `entries()`，不能直接传进去。整数键在往返中会变成字符串（`Object.keys` 给出字符串，值保持原类型），需要数字时自己 `map(Number)`。

判断“值有没有变”（`memo`、reducer 的短路）用 `Object.is`；如果你的数据里会出现 `±0` 且它们是同一个业务含义，那 `Object.is` 会把它判成变化，这时候反倒该用 `===`。

### 9. 补漏：`Object` 静态方法完整案例

前面几节按“口径”分类，这里把最常用的静态方法各给一段实测（`keys` / `values` / `entries` / `fromEntries` / `assign` / `freeze` / `is` / `hasOwn` / `getOwnPropertyDescriptors`）：

```js
const o = { a: 1, b: 2 };
console.log(Object.keys(o), Object.values(o), Object.entries(o));
// => [ 'a', 'b' ] [ 1, 2 ] [ [ 'a', 1 ], [ 'b', 2 ] ]
console.log(Object.keys([1, 2]), Object.values([1, 2]), Object.entries([1, 2]));
// => [ '0', '1' ] [ 1, 2 ] [ [ '0', 1 ], [ '1', 2 ] ]
console.log(Object.fromEntries(Object.entries(o).map(([k, v]) => [k, v * 10])));
// => { a: 10, b: 20 }
console.log(Object.fromEntries(new URLSearchParams('a=1&b=2'))); // => { a: '1', b: '2' }
console.log(Object.fromEntries([['a', 1], ['a', 2]]));          // => { a: 2 }，后写覆盖
console.log(Object.assign({ a: 1 }, { b: 2 }, { a: 3 }), Object.assign([1, 2], [3]));
// => { a: 3, b: 2 } [ 3, 2 ]
const src = Object.create({ inh: 1 }); src.own = 2;
Object.defineProperty(src, 'ne', { value: 3, enumerable: false });
console.log(Object.assign({}, src), { ...src }); // => { own: 2 } { own: 2 }
const t = {}; console.log(Object.assign(t, { a: 1 }) === t); // => true，返回值就是目标
console.log(Object.freeze({ a: 1 }), Object.isFrozen(Object.freeze({}))); // => { a: 1 } true
const fa = Object.freeze([1, 2]); try { fa[0] = 9; } catch (e) {}
console.log(fa[0], fa.length);  // => 1 2，冻结数组下标赋值静默失败
console.log(Object.is(NaN, NaN), Object.is(0, -0), Object.is('a', 'a'), Object.is({}, {}));
// => true false true false
console.log(Object.hasOwn({ a: 1 }, 'a'), Object.hasOwn({ a: 1 }, 'b'), Object.hasOwn({ a: 1 }, 'toString'), Object.hasOwn([1, , 2], 1));
// => true false false false
const g = { get gg() { return 1; }, h: 2 };
const d = Object.getOwnPropertyDescriptor(g, 'gg');
console.log(typeof d.get, d.set, d.enumerable, d.configurable, d.value);
// => function undefined true true undefined
console.log(JSON.stringify(Object.getOwnPropertyDescriptor({ h: 2 }, 'h')));
// => {"value":2,"writable":true,"enumerable":true,"configurable":true}
console.log(typeof Object.getOwnPropertyDescriptors(g).gg.get, typeof { ...g }.gg); // => function number
console.log(Object.getOwnPropertyDescriptor(o, 'zz')); // => undefined，属性不存在
```

几个高频结论：`Object.keys` / `values` / `entries` 对**数组**给出的是索引字符串（`['0', '1']`），所以数组过一遍 `Object.keys` 再 `map(Number)` 才能还原下标；`Object.hasOwn([1, , 2], 1)` 得 `false`（那个下标是洞），这是判断“数组有没有洞”的最简写法；`getOwnPropertyDescriptor` 对不存在的键返回 `undefined`（不是 `null`），而它对访问器属性返回的是 `{ get, set, enumerable, configurable }`，**没有 `value` / `writable`**——这正是展开语法替代不了它的原因（展开后 `gg` 变成普通数值 `1`）。

`Object.groupBy` / `Map.groupBy`（ES2024）在 Node 18.19.0 上实测 `typeof` 都是 `undefined`，分组只能先用 `reduce`：

```js
console.log(typeof Object.groupBy, typeof Map.groupBy); // => undefined undefined
const list = [{ t: 'a', v: 1 }, { t: 'b', v: 2 }, { t: 'a', v: 3 }];
console.log(list.reduce((acc, x) => { (acc[x.t] = acc[x.t] || []).push(x.v); return acc; }, {}));
// => { a: [ 1, 3 ], b: [ 2 ] }
```

### 10. 本节速查

| 我要 | 用 |
| --- | --- |
| 自有全部键（含不可枚举、`Symbol`） | `Reflect.ownKeys` |
| 含原型链的键 | `for...in`，配 `Object.hasOwn` 过滤 |
| 浅拷贝 | `{ ...o }` 或 `Object.assign({}, o)`，注意 getter 被求值 |
| 深拷贝（含 `Map` / `Date` / 循环引用） | `structuredClone`，不能带函数，值不能是 `Symbol` |
| 完全锁死 | `Object.freeze` + 递归（浅冻结不够） |
| 定义访问器 | `Object.defineProperty`，记得补三个 `true` |

## 八、`??` / `?.` / 解构：默认值到底什么时候生效

### 1. 解构默认值只在 `undefined` 时生效，`null` 不管

```js
const { a = 'D' } = { a: null };
console.log(a); // => null，不是 'D'
const { c = 1, d = 2 } = { d: 3 };
console.log(c, d); // => 1 3
```

这是全篇被答错最多的一条。默认值的触发条件是<strong>读取结果为 `undefined`</strong>，而不是“假值”也不是“空”。接口返回 `null` 时默认值不生效，空串、`0`、`false` 同样不生效。所以：

| 源值 | `const { k = D } = obj` 的结果 |
| --- | --- |
| 键不存在 | `D` |
| 显式 `undefined` | `D` |
| `null` | `null` |
| `0` / 空串 / `false` | 原值 |

要覆盖 `null` 只有两条路：`obj.k ?? D`，或者给整层解构加默认值时明白它救不了 `null`。嵌套解构还有一层容易忘：

```js
const cfg = { a: {} };
const { a: { b } } = cfg;            // b 是 undefined，不抛
console.log(b);                       // => undefined
const { a: { c } = {} } = {};         // 给整层加默认值，a 缺失时不抛
console.log(c);                       // => undefined
const { a: { e: e2 } = { e: 5 } } = {}; // 默认值写整层时，a 缺失就用 { e: 5 }
console.log(e2);                      // => 5
try { const { a: { d } } = {}; } catch (err) { console.log(err.constructor.name, err.message); }
// => TypeError Cannot read properties of undefined (reading 'd')
```

实测第一种（`a` 存在但缺 `b`）拿到 `undefined` 且不抛；第二种是给整个 `a` 层设默认值，用来防 `a` 本身缺失；不写默认值直接解构缺失的 `a` 会抛 `TypeError`（报错信息是 `Cannot read properties of undefined (reading 'd')`）。这两个默认值写在不同位置，语义完全不同——很多人把默认值写在 `b` 上却指望它救 `a`。

### 2. 数组按位置、对象按键名；剩余必须在最后

```js
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b); // => 2 1，交换变量的标准写法
const { n, m } = { m: 1, n: 2 };
console.log(n, m); // => 2 1，对象解构跟书写顺序无关
const { first, ...rest } = { first: 1, b: 2, c: 3 };
console.log(JSON.stringify(rest)); // => {"b":2,"c":3}，剩余会剔掉已解构的键
```

`...rest` 在对象解构里的行为值得单独记：它把**没被前面模式消费掉的所有可枚举自有属性**打包进来（包含 `Symbol` 键），所以 `{ a, ...others }` 是实现“去掉某个键”的最简写法。而数组解构里剩余必须是最后一项，写成 `[a, ...rest, z]` 直接是 `SyntaxError`（Rest element must be last element），连解析都过不去。

另外两条硬约束：

```js
let x, y;
({ x, y } = { x: 1, y: 2 }); // 给已声明的变量解构必须加圆括号
try { const { r } = null; } catch (e) { console.log(e.constructor.name); } // => TypeError
```

顶层的 `{ x } = obj` 会被解析成代码块加非法赋值，报 `SyntaxError`（实测：Unexpected token），这是老坑。解构 `null` / `undefined` 抛 `TypeError`（Cannot destructure property ...），而这条正是可选链存在的意义之一。

### 3. `??` 与 `||`：只有一格不同

| 左侧 | `|| 5` | `?? 5` |
| --- | --- | --- |
| `0` | `5` | **`0`** |
| 空串 | `5` | **空串** |
| `false` | `5` | **`false`** |
| `NaN` | `5` | **`NaN`** |
| `null` | `5` | `5` |
| `undefined` | `5` | `5` |

口诀：`||` 看**假值**（falsy 全部命中），`??` 只看 `null` 和 `undefined`。写分页 `page || 1` 在 `page` 为 `0` 时会被悄悄改成 `1`，这是真实事故。

逻辑赋值三个运算符是同一套语义的赋值版：

```js
let p = null; p ??= 5;   // p => 5
let q = 1; q ||= 9;      // q => 1
let r2 = 0; r2 &&= 100;  // r2 => 0
```

**但 `??` 不能和 `||` / `&&` 裸混用**：

```js
try { eval('1 || 2 ?? 3'); } catch (e) {
  console.log(e.constructor.name); // => SyntaxError: Unexpected token '??'
}
console.log(1 || (2 ?? 3)); // => 1，加括号就合法
```

为什么定成这样而不是给个优先级：历史上大量代码里存在 `a || b ?? c` 这种写法（以前 `??` 不存在所以合法），如果现在赋予它某个优先级，这批代码的行为会静默改变。语言选择直接报错，逼你写明意图。

### 4. `?.`：短路的是整条链，不是下一个点

```js
let called = 0;
const o = { a: null };
console.log(o.a?.b ?? 'U');      // => 'U'
console.log(o?.a?.b);            // => undefined —— 短路发生在 ?.b 上，整条链求值为 undefined
console.log(o.a?.b);             // => undefined，同上
const f = { g: undefined };
console.log(f.g?.());            // => undefined，函数不存在就不调用
let side = 0; const expensive = () => { side++; return 1; };
const of = {};
of.fn?.(expensive());
console.log(side);               // => 0，短路时连参数表达式都不求值
const n = null;
console.log(n?.b.c);             // => undefined，短路吞掉整条后续链
console.log([1, 2]?.[1]);        // => 2，下标形式也可用
```

| 说法 | 对不对 | 实测依据 |
| --- | --- | --- |
| `?.` 遇到空值返回 `undefined` | **对** | 短路时整条链求值为 `undefined`：`o?.a?.b`、`o.a?.b`、`n?.b.c` 实测全是 `undefined`（不是 `null`） |
| `?.` 会执行后面的调用 | 错 | 短路后**整个后续表达式都不求值**，函数不会被调用，参数也不会算（实测 `side` 仍是 `0`） |
| `?.` 之后还能配 `??` | 对 | 链尾再接 `??` 兜底能拿到兜底值，两者互补 |
| `o?.x = 1` 合法 | 错 | `SyntaxError`（Invalid left-hand side in assignment），可选链不能当赋值左侧 |
| `new window?.Foo()` 合法 | 错 | `SyntaxError`（Invalid optional chain from new expression），`new` 后面不能接可选链 |
| `a?.[i]`、`a?.(b)`、`a?.b.c` | 前两个对，最后要小心 | 下标和调用形式都可用；一旦短路，后面 `.c` 也一起不执行 |

“短路后整个后续都不求值”这条最实用也最少被讲：`obj.fn?.(expensive())` 在 `fn` 不存在时<strong>根本不会执行 `expensive()`</strong>。同理 `a?.b.c` 里 `a` 为 `null` 时 `.c` 不会报错——短路吞掉的是整条链，不是只保护紧跟它的那一层。

需要提醒的是：`?.` 不能替代判空逻辑里的 `null` 检查，它只是把 `Cannot read properties of null` 变成了 `undefined`。如果 `undefined` 会继续流入下游运算，问题会挪到更远的位置才爆出来，反而更难查——这也是为什么很多人建议 API 边界显式校验，内部不再堆可选链。

### 5. 本节速查

| 问法 | 答 |
| --- | --- |
| 解构默认值何时生效 | 仅 `undefined`，`null` 不生效 |
| `??` 与 `||` 差别 | `??` 只认 `null` / `undefined`，`||` 认所有假值 |
| `??` 和 `||` 混用 | 必须加括号，否则 `SyntaxError` |
| `?.` 短路范围 | 整条链都不求值，包括调用与参数 |

## 九、按版本归类：新增方法与 Node 18 支持度

### 1. 分版本总表

| 版本 | 字符串 | 数组 | 对象 / 语法 |
| --- | --- | --- | --- |
| ES5 | `trim`、`split`、`substr` | `indexOf`、`lastIndexOf`、`forEach`、`map`、`filter`、`some`、`every`、`reduce`、`reduceRight`、`isArray` | `Object.keys`、`create`、`defineProperty`、`freeze`、`seal`、`preventExtensions`、`getOwnPropertyNames`、`JSON` |
| ES2015 | `codePointAt`、`repeat`、`startsWith`、`endsWith`、`includes`、`normalize`、`fromCodePoint`、`String.raw` | `find`、`findIndex`、`fill`、`copyWithin`、`entries`、`keys`、`values`、`Array.from`、`Array.of` | `Object.assign`、`Object.is`、`Object.getOwnPropertySymbols`、`Reflect.ownKeys`、解构、剩余 / 展开、箭头函数、`Map` / `Set` |
| ES2016 | — | `includes` | 指数运算符 |
| ES2017 | `padStart`、`padEnd` | — | `Object.entries`、`Object.values`、`Object.getOwnPropertyDescriptors` |
| ES2018 | 正则 `s` 标志与命名组 | — | 对象展开与剩余属性、`Promise.prototype.finally` |
| ES2019 | `trimStart`、`trimEnd` | `flat`、`flatMap`、<strong>`sort` 稳定性成为规范要求</strong> | `Object.fromEntries`、可选 `catch` 参数 |
| ES2020 | `matchAll` | — | `?.`、`??`、`globalThis`、`BigInt`、`Promise.allSettled` |
| ES2021 | `replaceAll` | — | `||=`、`&&=`、`??=`、`Promise.any`、数字分隔符 |
| ES2022 | `at` | `at` | `Object.hasOwn`、类字段、顶层 `await` |
| ES2023 | — | `findLast`、`findLastIndex`、`toSorted`、`toReversed`、`toSpliced`、`with` | — |
| ES2024 | `isWellFormed`、`toWellFormed` | — | `Object.groupBy`、`Map.groupBy`、`Promise.withResolvers` |
| ES2025 | — | — | `Set` 的 `union` / `intersection` / `difference` / `isSubsetOf` 等集合方法 |

这张表的用法不是背，而是定位：“这个方法哪年加的”决定了你**要不要考虑兼容**。规律很清楚：ES2019 及以前的字符串 / 数组方法今天可以放心用；ES2022 的 `at` / `Object.hasOwn` 在 2026 年也早已普及；ES2023 的非变异族与 ES2024 / 2025 的新方法要先看构建目标。版本细节的逐个展开见 [ES6(2015)-Es10(2019)的总结](/2020/122845577.html)。

### 2. Node 18 实测的支持度

用 `typeof` 逐个探测，结果分两派（以下每一条都是实测）：

| 已具备 | 不存在（`typeof` 为 `undefined`） |
| --- | --- |
| `String.prototype` 上的 `at`、`replaceAll`、`trimStart`、`padStart`、`codePointAt`、`normalize`、`split`、`matchAll`、`match`、`search`、`localeCompare` | `isWellFormed`、`toWellFormed` |
| `Array.prototype` 上的 `at`、`includes`、`findLast`、`findLastIndex`、`fill`、`copyWithin`、`entries` | `toSorted`、`toReversed`、`toSpliced`、`with` |
| `Object.hasOwn`、`Object.fromEntries`、`structuredClone`（Web API，非 ES 标准） | `Object.groupBy`、`Map.groupBy` |
| `??`、`?.`、逻辑赋值、`globalThis`（Node 下存在，`window` 不存在） | `Set.prototype.union` / `intersection` / `difference` / `symmetricDifference` / `isSubsetOf` / `isSupersetOf` / `isDisjointFrom`、iterator helpers（`map` / `filter` / `take` 等） |

三条衍生结论：

1. `structuredClone` 在 Node 18 可用但它是 **Web / HTML 规范里的 API，不属于 ES 版本**，面试时把版本归属说错比说不知道更扣分；
2. ES2023 里 `findLast` 一族有、非变异四兄弟没有——同一个提案组的东西落地时间能差两年，所以“ES2023 支不支持”这种问法本身就不严谨，要按方法名问；
3. 新 API 缺失时看的是**构建目标 + 运行时**两层：打包器可以把语法降级，但 `Array.prototype.toSorted` 这类原型方法必须靠 polyfill（`core-js`）才能补，语法降级帮不上。

### 3. 本节速查

| 我要用的东西 | 最低版本 | 备注 |
| --- | --- | --- |
| `?.` / `??` | ES2020 | 需要构建降级时最容易出问题 |
| `toSorted` 一族 | ES2023 | Node 18 **没有**，先拷贝 |
| `Object.groupBy` | ES2024 | Node 18 **没有** |
| Set 集合方法 | ES2025 | Node 18 **没有** |

## 高频追问

**`map` 会改变原数组吗？**

不会，`map` 返回新数组，实测原数组保持不变。但回调里如果写 `arr[i] = ...` 就是在改原数组，跟 `map` 本身无关。真正会改原数组的是那十个：`push pop shift unshift splice sort reverse fill copyWithin` 加 `length`。

**`forEach` 和 `for...of` 遇到空位有什么不同？**

`forEach` 先做 `HasProperty`，洞上回调压根不执行；`for...of` 走 `Get`，洞读出来是 `undefined`，照样迭代一次。所以 `[1,,4]` 上前者回调 2 次，后者 4 次。

**`sort` 的比较函数返回布尔会怎样？**

不报错，结果不可信。实测恒返回 `true` 和恒返回 `false` 都保持原顺序，因为引擎只做“返回值与 `0` 比大小”的数值判断。所以比较函数必须返回数值。

**`Object.assign` 和展开语法有什么区别？**

都是浅拷贝、都只取自有可枚举属性、都会把 getter 求值成静态值。区别在：`assign` 会改动第一个参数（目标），展开总是产出新对象；`assign` 遇到 `null` / `undefined` 源会跳过而不抛；目标是冻结对象时 `assign` 抛 `TypeError`。

**`structuredClone` 能替代 `JSON` 深拷贝吗？**

多数场景能，它保留 `Date`、`Map`、`Set`、`RegExp`、`NaN`、`undefined`、`BigInt`，还能处理循环引用。但它遇到函数是<strong>抛 `DOMException`</strong>（`DataCloneError`），`Symbol` 只有出现在**值**的位置才抛、作为**键**时是静默丢弃；而且它丢原型——类实例克隆后变成普通对象，实例方法全没了（内置的 `Map` / `Set` / `Date` 除外，它们保留原类型）。含行为的模型还是得手写或用专门的库。

**`Object.freeze` 之后能 `push` 吗？**

不能，而且一定抛 `TypeError`（Cannot add property 2, object is not extensible）。这跟“给已有属性赋值在非严格模式下静默失败”不同，因为 `push` 要新增索引和改 `length`，属于 `[[DefineOwnProperty]]`，任何模式下都抛。

**`??` 和 `||` 有什么区别？能和 `||` 一起写吗？**

`??` 只在 `null` / `undefined` 时兜底，`||` 对所有假值兜底（`0`、空串、`false`、`NaN` 都会被替换）。不能不加括号混用，直接是 `SyntaxError`，这是语言有意为之，避免静默改变存量代码的行为。

**`?.` 短路之后后面的函数还会执行吗？**

不会。短路时整条链上的后续求值全部跳过，包括调用、下标、甚至参数表达式（实测 `of.fn?.(expensive())` 里 `expensive()` 根本没跑）。另外 `o?.a?.b` 的结果是 `undefined` 而不是 `null`——可选链一旦短路，整条链求值就是 `undefined`，链上那个空值本身不会被保留。

**为什么字符串方法都不改原值，数组却要区分？**

字符串是原始类型，索引赋值在非严格模式下静默失败（实测改完还是原串），根本没有“原地改”的能力。数组是对象，才有可变性这个议题。所以只有数组需要 `toSorted` 这类非变异版本。

## 30 秒速答模板

> 这块我按三层来说。第一层是行为分类：数组会改原值的就那么十个——`push pop shift unshift splice sort reverse fill copyWithin`，再加直接写 `length`；其余 `slice concat map filter reduce flat` 都返回新值，而字符串因为索引赋值静默失败，所有方法天生返回新串，所以只有数组才需要讨论非变异版本。第二层是边界差异，面试里扣分的基本都在这里：空位有 `HasProperty` 检查的方法会跳过（`forEach` 不回调、`map` 保留洞、`filter` 丢洞、`Object.keys` 看不见），只有 `Get` 的（`for...of`、`Array.from`、下标、迭代器）把它当 `undefined`，所以 `indexOf(undefined)` 是 `-1` 而 `includes(undefined)` 是 `true`；`NaN` 同理，`indexOf` 找不到、`includes` 找得到；`sort` 默认把元素转成字符串比码元，比较函数必须返回数值，返回布尔不报错但结果不可信，`undefined` 和洞一律落末尾。第三层是对象口径：`Object.keys` 只取自有可枚举，`Reflect.ownKeys` 才含不可枚举和 `Symbol`，`for...in` 是唯一含原型链的，顺序是整数键升序在前、字符串键按插入顺序。拷贝上，`Object.assign` 和展开都是浅拷且会把 getter 求值成静态值；`structuredClone` 保 `Date/Map/Set/循环引用` 但函数直接抛 `DOMException`、`Symbol` 做值时抛做键时静默丢，还丢原型；`JSON` 往返是静默丢函数、`Date` 变字符串、`NaN` 变 `null`、循环引用抛错。再加一句收口：这些差异不是零散规定，`freeze` 之后 `push` 抛错和 `defineProperty` 默认不可枚举，本质都是同一套 `[[DefineOwnProperty]]` 与描述符默认值在起作用。

## 写在最后

**1. 背过 API 只是入场券。** 每节末尾那张速查表合起来，覆盖了我这几年在面试里被问到过的全部写法，背下来能保证你不说错。但你会发现背诵解决不了“`Array(3).map` 为什么不生效”这种问题，因为它是行为组合而不是单点知识。

**2. 分得清行为差异，才算真正会用。** 我建议按这几条线索自己整理，而不是按字母表：变异与非变异；`HasProperty` 与 `Get`；严格相等、SameValueZero、SameValue 三档；自有可枚举、自有全部、含原型链三种口径；静默失败、抛 `TypeError`、抛 `SyntaxError`、抛 `DOMException` 四种失败方式。这几条线一通，`sort(()=>true)` 为什么不报错、`freeze` 后为什么 `push` 必抛、`replaceAll` 为什么对无 `g` 正则直接抛，全都是同一个答案的不同投影。

**3. 知道为什么这么设计，才答得出追问。** 面试官真正的筛选点在第 3 层：为什么 `sort` 对布尔返回值那么宽容（存量代码不能炸）；为什么 `??` 不许和 `||` 裸混用（宁可报错也不改存量语义）；为什么 `substr` 留在附录 B 而 `trimLeft` 的别名一直没删（向后兼容是硬约束）；为什么 `structuredClone` 对函数是抛错而 `JSON` 是静默丢弃（一个是显式的“我不会”，一个是隐式的“我表示不了”）；为什么 `Object.keys` 对 `123` 给空数组、对 `null` 却抛（前者有合法答案，后者没有）；为什么非变异方法拖到 ES2023 才补齐（不可变数据流在框架里成为主流之后，语言才感受到压力）。

**4. 能在项目里选对，才是这题的满分答案。** 落到工程上只有几条：`map` 的回调必须是纯函数，别在遍历里改原数组；接口数据一律先判存在再兜底，别指望解构默认值处理 `null`；中文排序、自然序、版本号比较一律用 `Intl` 而不是默认 `sort`；框架里排序前先拷贝；新 API 用不用取决于构建目标加运行时，而不是 MDN 上写没写“已支持”；序列化边界上想清楚你要的是“能存”还是“能还原”。这些选择背后没有一个是语法问题，全都是“你知道这个方法的边界在哪”。

顺带一提，这份清单我更建议当成查漏工具用：先照每个小节的速查表自测，答不上的再回到正文看那三段式的“为什么”。类似的题目复盘在 [2026年春前端面试（一）](/2026/120416877.html) 里还有，日常写代码时的取舍另见 [js-代码简洁之道](/2022/110437296.html)。
