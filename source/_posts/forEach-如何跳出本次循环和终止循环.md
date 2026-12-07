---
title: forEach 如何跳出本次循环和终止循环
top: false
cover: /medias/featureimages/9.jpg
toc: true
mathjax: false
abbrlink: 46254
date: 2022-12-05 00:00:00
updated: 2023-07-30 00:00:00
password:
summary:
tags:
- js
categories:
- 前端
---

通常，在 for 循环中跳出循环可以用 break 或者 continue 来跳出循环，那么这两个在 forEach 函数中好使吗，为此我们来试一试。

##### 1、forEach 跳出本次循环

可使用 return 语句跳出本次循环，执行下一次循环

```js
var arr = [1,2,3,4,5,6]
arr.forEach((item) => {
    if (item === 3) {
        return
    }
    console.log(item)
})
将输出 1 2 4 5 6，3不会输出
```

可以看到，forEach 中使用 return 语句的作用只能跳出当前循环（实现了 continue 的效果），并不能跳出整个循环，没达到期待的效果，满足条件后还继续执行了循环。

在 forEach 中使用 break：

```js
let arr = [1,2,3,4,5,6,7,8,9];

arr.forEach((item)=>{
if(item == 6) {
    break;
}
console.log('item',item);
})
console.log(123)
//运行结果：SyntaxError: Illegal break statement ：语法错误：非法的break语句
```

直接报错了，后面的代码也没执行。

在 forEach 中使用 continue：

```js
let arr = [1,2,3,4,5,6,7,8,9];
arr.forEach((item)=>{
if(item == 6) {
continue;
}
console.log('item',item);
})
console.log(123)

//打印结果：SyntaxError: Illegal continue statement: no surrounding iteration statement ：非法的continue语句：没有周围的迭代语句
```

直接报错了，后面的代码也没执行。

##### 2、forEach 终止循环

forEach 无法通过正常流程(如 break)终止循环，但可通过抛出异常的方式实现终止循环

```js
var arr = [1,2,3,4,5,6]
try{
  arr.forEach((item) => {
        if (item === 3) {
            throw new Error('End Loop')
        }
      console.log(item)
  })
} catch (e) {
    if(e.message === 'End Loop') throw e
}
将只输出 1 2
```

注意上面这段 catch 里写的是 `throw e`，也就是**把异常原样重新抛出**了，所以它其实并没有"结束循环并继续往下走"，而是异常继续向上冒泡。实测（node v18.19.0）：

```js
try {
  try {
    [1, 2, 3].forEach((v) => { if (v === 3) throw new Error('End Loop'); console.log(v); });
  } catch (e) {
    if (e.message === 'End Loop') throw e;   // 重新抛出
  }
} catch (e) {
  console.log('外层才捕获到:', e.message);
}
// 1
// 2
// 外层才捕获到: End Loop
```

更常见的写法是**只吞掉我们自己抛出的那个异常**，其它异常照常抛出：

```js
try {
  [1, 2, 3].forEach((v) => {
    if (v === 3) throw new Error('End Loop');
    console.log(v);
  });
} catch (e) {
  if (e.message !== 'End Loop') throw e;   // 不是我们抛的就继续往上抛
}
console.log('循环已终止，程序继续');
// 1
// 2
// 循环已终止，程序继续
```

用异常终止循环属于"取巧"，副作用是会打断正常的调用栈（外层的 finally、async 函数的状态都会被影响），而且 `forEach` 之后也拿不到"是在哪一项终止的"。能用 `some` / `find` / `for...of` 就别用 throw。

##### 3、forEach 的返回值与回调参数

`forEach` 的返回值恒为 `undefined`，回调里的 `return` 只是结束当前这一次回调，返回值会被直接丢弃，所以它**不能链式调用**：

```js
const ret = [1, 2, 3].forEach((v) => { return v * 2; });
console.log('ret =', ret);          // ret = undefined
console.log([1, 2, 3].forEach((v) => v).map((v) => v));
// TypeError: Cannot read properties of undefined (reading 'map')
```

要"遍历并拿到新数组"得用 `map`，要"筛选"用 `filter`，要"聚合成一个值"用 `reduce`。`forEach` 只适合**纯副作用**（打印、写 DOM、push 到外部数组）。

回调一共接收三个参数 `(value, index, array)`，第三个参数就是被遍历的原数组（同一个引用）：

```js
[10, 20].forEach(function (value, index, array) {
  console.log('value=' + value, 'index=' + index, 'array=' + JSON.stringify(array));
});
// value=10 index=0 array=[10,20]
// value=20 index=1 array=[10,20]
```

`forEach` 还支持第二个参数 `thisArg`（箭头函数无效，因为箭头函数的 `this` 在定义时就绑定了）：

```js
'use strict';
const ctx = { prefix: 'x' };
[1, 2].forEach(function (v) { console.log(this.prefix + v); }, ctx);
// x1
// x2
[1, 2].forEach(function (v) { console.log('this === undefined:', this === undefined); });
// this === undefined: true
```

另外 `forEach` 是定义在 `Array.prototype` 上的，可以借用来遍历类数组：

```js
const arrayLike = { 0: 'a', 1: 'b', length: 2 };
Array.prototype.forEach.call(arrayLike, (v, i) => console.log(v, i));
// a 0
// b 1
```

##### 4、各遍历方式能否中断对照表

| 写法 | 跳出本次（continue） | 终止整个循环（break） | 返回值 |
| --- | --- | --- | --- |
| `for` / `while` | `continue` | `break` | — |
| `for...of` | `continue` | `break` | — |
| `for...in` | `continue` | `break` | — |
| `forEach` | `return` | ✘（语法错误，只能 throw） | `undefined` |
| `map` / `filter` | `return` | ✘ | 新数组 |
| `some` | — | 回调返回 `true` 即终止 | `boolean` |
| `every` | — | 回调返回 `false` 即终止 | `boolean` |
| `find` / `findIndex` | — | 回调返回 `true` 即终止 | 元素 / 下标 |
| `reduce` | — | ✘（只能 throw） | 聚合值 |

`for...of` 是最省心的替代品，`break` / `continue` 都能正常用，还能配合 `await`：

```js
for (const item of [1, 2, 3, 4, 5, 6]) {
  if (item === 3) break;
  console.log(item);
}
// 1
// 2

for (const item of [1, 2, 3, 4, 5, 6]) {
  if (item === 3) continue;
  console.log(item);
}
// 1
// 2
// 4
// 5
// 6
```

需要下标就配 `entries()`：

```js
for (const [i, v] of ['a', 'b', 'c'].entries()) {
  if (v === 'b') break;
  console.log(i, v);
}
// 0 a
```

##### 5、some / every / find / findIndex 的短路行为

这几个是"可以中断"的遍历方法，因为它们的语义本身就是"找到就停"。

`some`：回调返回 `true` 就立刻终止并返回 `true`；全部不满足才返回 `false`。

```js
const visited = [];
const found = [1, 2, 3, 4, 5].some((v) => { visited.push(v); return v === 3; });
console.log('some =', found, 'visited =', JSON.stringify(visited));
// some = true visited = [1,2,3]
```

`every`：回调返回 `false` 就立刻终止并返回 `false`；全部满足才返回 `true`。注意它跟 `some` 的短路方向是相反的。

```js
const visited2 = [];
const res = [1, 2, 3, 4, 5].every((v) => { visited2.push(v); return v !== 3; });
console.log('every =', res, 'visited =', JSON.stringify(visited2));
// every = false visited = [1,2,3]
```

用 `every` 模拟 `continue` 时有个坑：必须始终 `return true` 才会继续遍历。

```js
[1, 2, 3, 4, 5].every((v) => {
  if (v === 3) return true;   // 相当于 continue
  console.log(v);
  return true;                // 必须返回 true 才会继续
});
// 1
// 2
// 4
// 5
```

`find` / `findIndex`：回调返回 `true` 就终止，返回命中的元素 / 下标。

```js
const visited3 = [];
const hit = [1, 2, 3, 4, 5].find((v) => { visited3.push(v); return v === 3; });
console.log('find =', hit, 'visited =', JSON.stringify(visited3));
// find = 3 visited = [1,2,3]

console.log([1, 2, 3, 4].findIndex((v) => v > 2));   // 2
console.log([1, 2].find((v) => v > 5));              // undefined
console.log([1, 2].findIndex((v) => v > 5));         // -1
```

注意 `find` 找不到返回 `undefined`，`findIndex` 找不到返回 `-1`，判断"没找到"要分别处理。

空数组的边界情况也容易记混：

```js
console.log('[].some() =', [].some(() => true));    // [].some() = false
console.log('[].every() =', [].every(() => false)); // [].every() = true
```

`every` 对空数组返回 `true`（"没有反例"），`some` 对空数组返回 `false`（"没有正例"），这是逻辑上的"空真"。

如果想"找到就 break，并且拿到那个值"，`some` + 外部变量也可以：

```js
let target = null;
[1, 2, 3, 4].some((v) => { if (v > 2) { target = v; return true; } return false; });
console.log('target =', target);   // target = 3
```

##### 6、reduce 能不能提前终止

不能。`reduce` 的语义是"把整个数组折叠成一个值"，它必须走完每一项，回调里写 `return` 只是提前结束当前这一次的累加：

```js
const log3 = [];
const red = [1, 2, 3, 4].reduce((acc, v) => { log3.push(v); return acc + v; }, 0);
console.log('reduce =', red, 'visited =', JSON.stringify(log3));
// reduce = 10 visited = [1,2,3,4]
```

想提前终止只能靠 `throw`：

```js
try {
  [1, 2, 3, 4].reduce((acc, v) => {
    if (v === 3) throw new Error('stop');
    return acc + v;
  }, 0);
} catch (e) { console.log('caught ' + e.message); }
// caught stop
```

同理，`map` / `filter` 也无法提前终止（它们的返回值依赖遍历完每一项）。

##### 7、异步回调：forEach 不会等待

这是 `forEach` 最隐蔽的坑：**`forEach` 完全不关心回调是不是 async、返回的是不是 Promise**，它只是同步地把回调调用一遍就返回了。

```js
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function main() {
  const order = [];
  [1, 2, 3].forEach(async (v) => {
    await sleep(30 - v * 10);
    order.push(v);
  });
  console.log('forEach 之后立刻执行, order =', JSON.stringify(order));
  await sleep(100);
  console.log('等 100ms 后 order =', JSON.stringify(order));
}
main();
// forEach 之后立刻执行, order = []
// 等 100ms 后 order = [3,2,1]
```

注意两点：① `forEach` 后面的代码立刻执行，此时异步任务一个都还没完成；② 结果顺序是 `[3,2,1]` 而不是 `[1,2,3]`，因为三个任务并发跑、谁先完成谁先 push。

换成 `for...of` + `await` 就是**串行**的，顺序有保证：

```js
const order2 = [];
for (const v of [1, 2, 3]) {
  await sleep(30 - v * 10);
  order2.push(v);
}
console.log('for...of + await, order2 =', JSON.stringify(order2));
// for...of + await, order2 = [1,2,3]
```

顺带一提，`some` / `every` / `find` 同样不等待 async 回调，而且结果往往完全错误——因为 async 函数返回的是 Promise 对象，**恒为真值**：

```js
await Promise.resolve([1, 2, 3].some(async (v) => { await sleep(1); return v === 2; }));
// 返回 true（第一个元素返回的 Promise 就是真值，直接短路）
await Promise.resolve([1, 2, 3].every(async (v) => { await sleep(1); return v === 99; }));
// 返回 true（同样是 Promise 真值，永远不会返回 false）
```

要并发又要等全部完成，用 `Promise.all(arr.map(async ...))`；要串行，用 `for...of` + `await`。

##### 8、稀疏数组与遍历中修改数组

`forEach` 会**跳过空洞**（hole），不像 `for` / `for...of` 那样把空洞当成 `undefined`：

```js
const sparse = [1, , 3];
let count = 0;
sparse.forEach((v) => { count++; console.log('visited', v); });
console.log('visited count =', count, 'length =', sparse.length);
// visited 1
// visited 3
// visited count = 2 length = 3
```

（`map` / `filter` 同样会跳过空洞，但会**保留**空洞位置：`JSON.stringify([1, , 3].map((v) => v * 2))` 得到 `[2,null,6]`。）

遍历过程中修改数组时，`forEach` 的行为：

```js
// ① 遍历中 push：新增元素不会被访问（遍历范围在开始时就确定了）
const a = [1, 2, 3, 4];
a.forEach((v, i, arr) => { if (i === 0) arr.push(5); console.log('v=' + v); });
// v=1 v=2 v=3 v=4   （5 不会被访问）

// ② 遍历中截断 length：后续元素不再访问
const b = [1, 2, 3, 4];
b.forEach((v, i, arr) => { if (i === 0) arr.length = 2; console.log('v=' + v); });
// v=1 v=2

// ③ 遍历中 delete：被删掉的元素不会再访问
const c = [1, 2, 3, 4];
c.forEach((v, i) => { if (i === 0) delete c[2]; console.log('v=' + v); });
// v=1 v=2 v=4

// ④ 非索引属性不会被遍历
const arr = [1, 2];
arr.extra = 'ignored';
const seen = [];
arr.forEach((v) => seen.push(v));
console.log(JSON.stringify(seen), 'length =', arr.length);
// [1,2] length = 2
```

一句话：**别在 `forEach` 里改原数组**，要改就先 `slice()` 一份，或者用 `filter` / `map` 生成新数组。

##### 9、常见替代写法汇总

- 单纯遍历做副作用 → `forEach`
- 跳过某一项 → `forEach` 里 `return`，或 `filter`
- 找到就停（break）→ `some`（返回 `true` 停）/ `every`（返回 `false` 停）/ `find` / `findIndex`
- 需要 `break` / `continue` / `await` → `for...of`
- 要拿到新数组 → `map`；要筛选 → `filter`；要聚合成一个值 → `reduce`
- 并发异步 → `Promise.all(arr.map(async ...))`；串行异步 → `for...of` + `await`

```js
// filter 模拟"跳过 3"
console.log(JSON.stringify([1, 2, 3, 4, 5].filter((v) => v !== 3)));
// [1,2,4,5]

// map 替代"遍历并收集返回值"
console.log(JSON.stringify([1, 2, 3].map((v) => v * 2)));
// [2,4,6]
```

以上所有输出均在 node v18.19.0 下实际运行验证。
