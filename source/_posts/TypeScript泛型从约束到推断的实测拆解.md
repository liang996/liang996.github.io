---
title: TypeScript 泛型实测：约束、推断、逆变报错与三个手写工具类型
top: false
img: /medias/featureimages/29.jpg
toc: true
mathjax: false
summary: >-
  把泛型的约束、推断、分布律、可变性全部丢给本机 tsc 5.9.3 跑一遍，用四种自研探针把编译器推断出的真实类型印出来， 再用 typescript
  7.0.2 全量交叉复跑。最反直觉的是：约束到索引签名这种「看起来很稳」的写法，会让普通 interface 直接调不动函数； 而朴素版 Paths
  类型留下的洞，能让任意 retry 开头的错误路径字符串蒙混过关。
tags:
  - TypeScript
  - 类型系统
  - 前端面试
categories:
  - 前端面试
abbrlink: 33623
date: 2026-12-09 10:00:00
updated: 2026-12-09 10:00:00
password:
---

**先给结论**：泛型里真正会咬人的不是语法，而是三件事——**约束的门槛**（`extends` 写严了函数根本调不动，写松了返回值退化成 `any`）、**推断的位置**（同一个 `T` 出现在协变位和逆变位，TS 分别给你联合和交叉）、**分布律**（裸类型参数会自动分发，`[T]` 一包就停）。这三件事在面试八股里通常被写成「`extends` 是约束、`infer` 是提取」这种正确但没用的话。我本机跑了 17 个用例，让 `tsc` 把每一条结论的证据打出来：**keyof 约束是唯一既不牺牲调用体验、又不丢返回类型的写法**，而 `T extends Record<string, unknown>` 会直接在调用点报 TS2345。

> 面试里最常见的三种答法是：「`extends` 就是给类型参数设上限，约束越严格越好」「`T[K]` 必须写显式返回类型才能推准，不写就变成 `unknown`」「泛型不影响运行时，所以也不影响编译速度」。
> 第一条实测是反的：约束过严的代价是**根本传不进去**（普通 `interface` 不满足索引签名）。第二条也是反的：不写 `: T[K]`，`gp3` 照样推出 `string`。第三条要看规模：8 层嵌套和 16 层嵌套的两个用例，Types 从 15504 涨到 244064，Check 耗时从 0.42s 涨到 1.23s。

说明一下我搭了什么：在仓库外的一个临时目录里建了一个纯编译实测台（脚本和用例都不进仓库），用 npmmirror 装了 **typescript 5.9.3** 作为主版本，另建 `ts-lab7\` 装 **typescript 7.0.2** 做交叉复跑，Node 是 v18.19.0，命令行统一是 `tsc --noEmit --strict --pretty false`，个别用例加 `--noErrorTruncation`（否则长联合会被截成 `and N more`）或 `--declaration`。用例 17 个 `.ts` 文件，每个只验证一个行为，由一个 manifest 驱动的 `drive.js` 逐条跑并把 stderr 追加进 `ts-report.log`（621 行，本文所有数字都能在里面找到那一行）。推断结果取证一共设计了四种探针，其中两种互相验证：**赋值探针**（把结果赋给 `0`，让 TS2322 把源类型原文印出来）和 **用 --declaration 生成声明文件**独立复核，两者结论一致我才写进正文，原因见第二节。另外我核对了已生成页面里 `language-ts` 代码块确实带 Prism token，所以本篇围栏可以直接用 `ts`。

```bash
【环境】typescript 5.9.3（主）+ 7.0.2（交叉复跑）· Node v18.19.0 · Windows · 主命令 tsc --noEmit --strict
【规模】17 个用例文件 / ts-report.log 共 621 行 / 5.9.3 跑 14 段，7.0.2 全量复跑 12 段
【四种签名】无约束版 -> any（两条探针全静默）；keyof 版 -> string；显式 T[K] 版 -> string
【约束门槛】T extends Record<string, unknown> 直接拒普通 interface：TS2345 Index signature for type 'string' is missing in type 'User'
【默认值陷阱】<T, U extends T = string> 声明本身即 TS2344（默认值不满足约束），调用处再报 TS2554 Expected 2 arguments, but got 1
【多候选冲突】merge(1, "x") -> TS2345 Argument of type '"x"' is not assignable to parameter of type '1'，结果类型 '1'
【字面量保留】merge(1, 2) -> 探针印出 '1 | 2'（不是 widening 后的 number）；merge(true, false) -> boolean
【NoInfer】push2(arrNum, "bad") -> TS2345 'string' 不能赋给 'number'（错误信息里拿的是 number 而不是 unknown）
【逆变开关】同一份 c03 用例：--strict 报 4 条，--strictFunctionTypes false 降为 2 条，裸 --noEmit 也是 2 条
【方法豁免】接口里写成 handle(e: T) 的双向兼容在三种模式下全部 0 条错误
【候选签名】TS2769: No overload matches this call / Overload 1 of 2, '(ev: "click", cb: (e: MyMouseEvent) => void): number', gave the following error
【分布律】Bare<string | number> -> "S" | "N"；Wrapped（包元组）-> "N"；ToArr -> string[] | number[]，包元组版 -> (string | number)[]
【三种性格】needStr(1 as any) 与 needStr<any>(1) 零报错（any 穿透约束）；Bare<never> 静默即 never；Exclude<any, "a"> 静默即 any
【手写工具】DeepReadonly 全展开 8 个字段、Paths 朴素版 10 成员且留洞、修正版 12 成员、SafeGet 四条路径全推中
【Paths 的洞】getNaive("retry.随便写") 通过；getFixed 同位置报 TS2345 并列出 5 个合法键
【真实成本】deep16：Types 244064 / Check 1.23s / Total 1.47s（5.9.3）；同一文件在 7.0.2 上 Total 0.424s
```

**最反直觉的是** `gp2` 那一行：`function gp2<T extends Record<string, unknown>>(obj: T, key: string)`——这个签名在网上的回答里出现频率极高，被当成「比 `any` 安全」的标准写法。实测它在调用点就死了：

```text
cases/c01-get-signatures.ts(20,16): error TS2345: Argument of type 'User' is not assignable to parameter of type 'Record<string, unknown>'.
  Index signature for type 'string' is missing in type 'User'.
```

也就是说它不是「返回值变差」，而是**你压根传不进去**。原因是一个具名 `interface` 不会自动获得字符串索引签名——`Record<string, unknown>` 要求「任意字符串键都能取值」，而 TS 认为 `User` 只有 `id / name / age / role` 四个已知键。真正的安全写法反而是最朴素的那条：`<T, K extends keyof T>`。

> 本文范围：`extends` 约束与索引签名、类型参数默认值与显式类型实参、多推断点候选选择、`NoInfer`、`strictFunctionTypes` 开关差异与方法豁免、过载候选报错原文、条件类型分布律、`never` / `any` / `unknown` 在条件类型中的行为、三个手写工具类型（DeepReadonly / Paths / SafeGet）、`--extendedDiagnostics` 的真实计时，以及以上全部在 5.9.3 与 7.0.2 两个版本上的差异。
> 本文未实测：装饰器与泛型的组合、`satisfies` 运算符的细节、const 类型参数（5.0 引入）的行为差异、`extends` / `infer` 约束子句在各版本间的边界、tsserver 的 quickinfo 悬浮提示（只用命令行）、`--incremental` 与构建缓存下的真实耗时（本文全部是冷编译）、Vue / React 生态里泛型的具体版本表现、TypeScript 4.x 的历史行为（本机只装了 5.9.3 与 7.0.2）。

<!-- more -->

## 一、一个取值函数，四种签名，四种结局

需求很朴素：写个 `getProperty(obj, key)`，把 `obj[key]` 取出来，类型要准。四种常见写法我全放进一个文件里，配四种探针。

```ts
interface User { id: number; name: string; age?: number; role: "admin" | "guest" }
declare const u: User;

// S1 无约束 + 内部断言 any
function gp1<T>(obj: T, key: string) { return (obj as any)[key]; }
// S2 约束到索引签名（网传「安全版」）
function gp2<T extends Record<string, unknown>>(obj: T, key: string) { return obj[key]; }
// S3 keyof 约束，返回类型交给推导
function gp3<T, K extends keyof T>(obj: T, key: K) { return obj[key]; }
// S4 keyof 约束 + 显式 T[K]
function gp4<T, K extends keyof T>(obj: T, key: K): T[K] { return obj[key]; }
```

调用四次，每次配一条赋值探针 `const A1: 0 = p1;`——把结果赋给字面量类型 `0`，必然报 TS2322，而报错原文里 **Type 后面那一段就是编译器推断出的真实类型**。四轮实测结果：

| 签名 | 推断结果 | 取证（日志行原文摘要） |
| --- | --- | --- |
| `gp1`（无约束 + `as any`） | `any` | 第 24 行两条探针全部静默，`0` 能接住 `any` |
| `gp2`（`extends Record<string, unknown>`） | 调用失败 | 第 20 行 TS2345，缺索引签名 |
| `gp3`（`keyof` 无显式返回） | `string` | 第 26 行 `Type 'string' is not assignable to type '0'` |
| `gp4`（`keyof` + `T[K]`） | `string` | 第 27 行同上 |

三个结论一次出齐：

- **无约束版的代价是静默**。`gp1` 一个错都不报，但返回值已经是 `any`，后续 `p1.length`、`p1.toFixed()` 全都不会拦你——这是最坏的一种「看起来能用」。
- **keyof 约束版不需要显式返回类型注解**。这是我原本以为必须写、实测发现不写也对的一条：`gp3` 的返回类型直接被推成 `string`。原因是 `obj[key]` 的表达式类型本来就是 `T[K]`，`gp3` 的返回类型注解缺省时走的是「从返回表达式推断」。显式写 `: T[K]` 的价值不在推断，在于**给实现体兜底**（一旦内部加了默认值分支，显式注解会立刻提醒你返回类型不符）。
- **约束越严不等于越安全**。`gp2` 是活生生的反例。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 四种签名选哪个 | 选 `keyof` 约束那一支 | `gp3` 与 `gp4` 都推出 `string` |
| `T extends Record<string, unknown>` 行不行 | 不行，普通 interface 传不进 | TS2345 缺索引签名 |
| 不写 `: T[K]` 会退化吗 | 不会 | 第 26 行探针印出 `string` |

## 二、怎么让编译器把推断结果印出来：四种探针

这是本篇方法论，也是我判断其他博客里那些「泛型结论」真假的尺子。核心困难是：**命令行编译器默认只报错，不告诉你它推成了什么**。四种手段各有能覆盖和覆盖不了的地方。

**手段一，赋值探针。** 把待测类型赋给一个字面量类型 `0`：

```ts
const A1: 0 = p1;   // TS2322: Type '真实类型' is not assignable to type '0'.
```

优点是报错原文直接带类型，缺点是**两个类型上静默**：`any` 可以赋给 `0`，`never` 也可以赋给 `0`。所以「探针没报错」不能读成「类型是 `any`」，只能读成「是 `any` 或 `never`」，必须再补一发。

**手段二，约束探针。** 用一个只接受 `true` 的函数，把判定结果塞进类型实参：

```ts
type IsAny<T> = 0 extends 1 & T ? true : false;
declare function needTrue<T extends true>(): void;
needTrue<IsAny<typeof p1>>();   // 判定为 false 时报 TS2344
```

`IsAny` 这个写法本身也值得记：`0 extends 1 & T` 只有在 `T` 是 `any` 时成立（`1 & any` 塌成 `any`，`0` 就能赋进去）。实测 `any` 报不出错（判定 `true`），`unknown` / `never` / `string` 三个都报 `TS2344: Type 'false' does not satisfy the constraint 'true'`——四种输入给出干净的二分。两个手段交叉，才把 `gp1` 从「静默」钉成「就是 `any`」。

**手段三，穷举探针。** 想知道一个联合类型到底有哪些成员，把它塞进 `Record` 键位再赋一个空对象：

```ts
const ENUM: Record<keyof User, 0> = {};
// TS2739: Type '{}' is missing the following properties from type
// 'Record<keyof User, 0>': name, id, role, age
```

这个写法能列成员，但**只列前 4 个然后按省略号截断**。加上 `--noErrorTruncation` 才能拿到完整列表，而且模板字面量成员在 `TS2739` 里会退化成索引签名，所以我在正文里凡是要给完整联合清单的地方，用的都是赋值探针（手段一）而不是穷举探针——两种都在日志里，差异见第十一节。

**手段四，用声明文件取证。** 这是唯一的「编译器自述」路线：把变量写成不带注解的 `export const`，让 tsc 自己声明类型。

```bash
tsc --strict --declaration --emitDeclarationOnly --outFile dts/c09.d.ts cases/c09-decl.ts
```

实际产出的 `.d.ts` 里是：

```ts
export const r1: any;
export const r2: unknown;
export const r3: string;
export const r4: string;
export const r5: {
    count: number;
};
export const r6: string[];
export const r7: number;
```

七个结论和 `: 0` 探针逐条吻合，所以正文里的推断结果我都当成可信。**这里踩了个坑值得提醒**：如果你写成 `const x: 0 = ...`（已经带注解），`.d.ts` 只会老老实实回显 `0`，等于什么都没测到——必须让变量**不带注解**才有取证价值。

### 本节速查

| 想知道什么 | 用哪个探针 | 坑 |
| --- | --- | --- |
| 单个表达式推成了什么类型 | 赋值给 `0` | `any` 与 `never` 下静默 |
| 判定是不是 `any` | `needTrue<IsAny<X>>()` | 报的是 TS2344 不是 TS2322 |
| 联合类型有哪些成员 | `Record<Union, 0> = {}` | 默认截断，需 `--noErrorTruncation` |
| 独立复核全部结论 | `--declaration` | 变量必须不带类型注解 |

## 三、strict 到底买了什么：两张开关矩阵

先把「关掉 `strictNullChecks` 泛型结论会怎么变」量化。同一个 `c01` 文件跑两遍，`--strict` 与 `--strict --strictNullChecks false`，两边**都是 11 条错误**，逐行对比只有两处不同：

```bash
--strict                        (30,7) TS2322 Type 'number | undefined' -> '0'
--strict --strictNullChecks false  (30,7) TS2322 Type 'number'        -> '0'
```

也就是说 `gp3(u, "age")`（可选属性）在开 `strictNullChecks` 时是 `number | undefined`，关掉之后**只剩 number 这一种**。其他九个探针——包括 `any` 判定、`keyof` 推断、非法 key 的 TS2345——**一条都没变**。11 个探针里 2 个受影响，这就是这个开关的真实作用面积。

第二张矩阵更实用：**裸命令行的默认参数到底包不包含 strict**。我写了个最小用例 `c14-strict-defaults.ts`，四行代码分别触发空值、隐式 any、catch 变量、参数逆变：

| 版本与参数 | 报错条数 | 错误码 |
| --- | --- | --- |
| 5.9.3 `--noEmit` | 0 | 无 |
| 5.9.3 `--strict` | 4 | TS2322 / TS7006 / TS2322 / TS2322 |
| 7.0.2 `--noEmit` | 4 | 同上四条，一字不差 |
| 7.0.2 `--strict` | 4 | 同上四条 |

**TS 7.0.2 的命令行默认就是 strict 全家桶**。这解释了一个我在交叉复跑时撞见的怪事：同一份 `c03` 用例，5.9.3 裸跑只有 2 条错，7.0.2 裸跑变成 4 条（详见第七节）。不是泛型规则变了，是默认开关变了。跨版本对比时必须把参数写全，否则你对比的其实是默认值。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 关 `strictNullChecks` 会翻盘吗 | 只影响可空那两处 | 11 个探针里 2 个变化 |
| `strict` 买到的最小集合 | 空值、隐式 any、catch 未知、逆变 | 0 条变成 4 条 |
| 裸 `--noEmit` 是宽松的吗 | 5.9.3 是，7.0.2 不是 | 同参数 0 条与 4 条 |

## 四、约束的边界：any 穿透、unknown 与空对象、object 与 Record

约束在 `any` 面前形同虚设，这一条我有三行证据：

```ts
declare function needStr<T extends string>(x: T): T;
needStr(1 as any);        // 第 6 行：零报错，结果类型 any
needStr<any>(1);          // 显式塞 any 进约束：同样零报错
needStr(1 as unknown);    // TS2345: Argument of type 'unknown' is not assignable to parameter of type 'string'.
needStr<boolean>(true);   // TS2344: Type 'boolean' does not satisfy the constraint 'string'.
```

`any` 既能穿过 `extends string`，还能反过来把返回类型污染成 `any`；`unknown` 则被老实拦住；而显式写错的类型实参报的是 **TS2344（约束不满足）而不是 TS2345（实参不匹配）**——这两码的分工值得背下来：**TS2344 是类型实参层面，TS2345 是值实参层面**。

`unknown`、`{}`、`object`、`Record<string, unknown>` 这四者的差别我一并测了，`unknown` 赋给谁都拦：

```bash
(12,7) TS2322 Type 'unknown' is not assignable to type 'null'.
(13,7) TS2322 Type 'unknown' is not assignable to type 'string'.
(14,7) TS2322 Type 'unknown' is not assignable to type 'string | null'.
(15,7) TS2322 Type 'unknown' is not assignable to type '{}'.
(18,7) TS2322 Type 'null' is not assignable to type '{}'.
(19,7) TS2322 Type 'undefined' is not assignable to type '{}'.
```

**空对象类型这个约束顺带挡掉了空值**，所以 `T extends {}` 作为「是个对象」的约束是有额外效果的——它顺手把空值也挡了（第 22 行 `fT<T extends {}>(null)` 报 TS2345）。而 `object` 与 `Record<string, unknown>` 的差别在**能不能取值**：

```bash
(28,14) TS2339 Property 'foo' does not exist on type 'object'.
(29,13) TS7053 Element implicitly has an 'any' type because expression of type '"foo"'
        can't be used to index type '{}'.
```

`object` 上连点访问都不行；`{}` 上索引会掉进隐式 any（`noImplicitAny` 报 TS7053）。只有 `Record<string, unknown>` 两者都能写，代价是取出来的值一律是 `unknown`，用的时候必须收窄——第 35 行 `const s: string = rec["k"]` 就报了 `TS2322: Type 'unknown' is not assignable to type 'string'`。这就是第一节 `gp2` 那条路的真实体感：**把 any 换掉了，换来满屏收窄**。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| `any` 会被约束拦住吗 | 不会，还能污染返回值 | 两种写法均零报错 |
| 写错类型实参报哪码 | TS2344，不是 TS2345 | `Type 'boolean' does not satisfy...` |
| `object` 和 `{}` 能取值吗 | 都不能 | TS2339 与 TS7053 |
| `Record<string, unknown>` 的代价 | 取值全是 `unknown` | TS2322 要求收窄 |

## 五、类型参数默认值不是「值默认值」

这条我踩过，也想看看编译器到底怎么提醒。写一个自认为合法的签名：

```ts
interface Pair<A, B> { a: A; b: B }
declare function f1<T, U extends T = string>(x: T, y: U): Pair<T, U>;
const r1 = f1(1, "s");
const r2 = f1(1);
```

编译器一口气给了三层不同位置的错：

```bash
(3,38)  TS2344 Type 'string' does not satisfy the constraint 'T'
        'T' could be instantiated with an arbitrary type which could be unrelated to 'string'.
(4,18)  TS2345 Argument of type 'string' is not assignable to parameter of type 'number'.
(5,12)  TS2554 Expected 2 arguments, but got 1.
```

三个要点：

1. **默认值也要过约束**。`U` 的默认值 `string` 得满足 `U extends T`，而 `T` 在那个位置还没定，TS 直接判「`T` 可能被实例化成任意类型」——所以这行声明本身就错，报错列 38 落在 `string` 上。
2. **类型参数默认值不会给值参数补默认值**。`f1(1)` 报的是 **TS2554 参数个数不够**，不是「`y` 用了默认的 `string`」。类型默认值只在你**省略类型实参**时生效（`f1<number>(1, "s")` 这种），对调用参数数量毫无影响。这是面试里最容易答串的一点。
3. 有意思的是 `r1` 和 `r2` 两个探针都印出 `Pair<number, number>`——我原本预期 `r1` 是 `Pair<number, string>`。**先纠正我自己**：因为第 3 行的声明本身已经带错，`U` 的推断被约束拉回到 `T`，最终两个调用点都塌成 `Pair<number, number>`。这条正好说明为什么**用例文件要一个行为一个文件**：把非法声明和非法调用混在一个文件里，编译器会连锁报错，看着像推断规则变了，其实是上游声明已经崩了。

真正干净的默认值用法是「默认值和约束同向」：

```ts
declare function cast<T extends string = "a">(x?: T): T;
const c1 = cast();          // 探针印出 '"a"'，默认值生效
const c2 = cast("zzz");     // 探针印出 '"zzz"'，实参覆盖默认值
```

最后一件事：**显式类型实参必须给全**。

```bash
(41,18) TS2558: Expected 2 type arguments, but got 1.
```

`two<number>(1, 2)` 报 TS2558——一旦你显式写了任何一个类型实参，TS 就不再对剩下的做推断，必须全写。想跳着指定，只能把不关心的参数改成带默认值的形式。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| `T = string` 要过约束吗 | 要，否则声明处即报错 | TS2344 落在默认值上 |
| 类型默认值能省略实参吗 | 不能 | TS2554 Expected 2 arguments |
| 显式实参能只写一个吗 | 不能 | TS2558 Expected 2 type arguments |
| 无参时默认值生效吗 | 生效 | 探针印出 `"a"` |

## 六、同一个 `T` 出现在多个位置：候选怎么选

这是泛型实战里报错最莫名的一类：明明两个参数类型不同，TS 只挑一个来怪你。

```ts
declare function pick<T>(arr: T[], el: T): T;
const badPick = pick([1, 2, 3], "x");
// (11,33) TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
// 第 12 行探针：结果类型 number

declare function merge<T>(a: T, b: T): T;
const m1 = merge(1, "x");       // (16,21) TS2345 '"x"' -> '1'，探针结果 '1'
const m2 = merge(1, 2);         // 探针结果 '1 | 2'
const m3 = merge("a" as const, 1);  // (20,32) TS2345 '1' -> '"a"'，探针结果 '"a"'
```

规则可以这么记：**先产出的候选胜出，后产出的候选只负责报错**。`pick` 里数组先给出 `number`，所以 `T` 定成 `number`，然后拿 `"x"` 去撞墙；`merge(1, "x")` 同理取第一个位置。**注意 m2 那一条**——两个位置都是字面量时，结果不是 widening 后的 `number`，而是字面量联合 `1 | 2`。我又用三个参数的版本验了一遍，5.9.3 报的是 `2 | 1 | 3`（顺序和书写顺序不同），到 7.0.2 变成 `1 | 2 | 3`，说明**联合成员顺序在版本间不保证**，别拿顺序写断言。

`infer` 里同样的规则体现在两个方向上：

```ts
type InferTwice<T> = T extends { a: (x: infer U) => any; b: (x: infer U) => any } ? U : never;
// InferTwice<{ a: (x: {p:1}) => any; b: (x: {q:2}) => any }>  ->  { p: 1; } & { q: 2; }

type InferCov<T> = T extends { a: () => infer U; b: () => infer U } ? U : never;
// InferCov<{ a: () => {p:1}; b: () => {q:2} }>                 ->  { p: 1; } | { q: 2; }
```

**逆变位置多候选取交叉，协变位置多候选取联合**——这不是背出来的口诀，是两条探针原文。

最后是 `NoInfer`（TS 5.4+）的意义，实测对照非常干净：

```ts
declare function push1<T>(arr: T[], el: T): void;
declare function push2<T>(arr: T[], el: NoInfer<T>): void;
const arrNum: number[] = [];
push1(arrNum, "bad");   // T 被两个位置拉扯，报错文案带 unknown
push2(arrNum, "bad");   // (30,15) TS2345: 'string' is not assignable to parameter of type 'number'.
```

加了 `NoInfer` 后，`el` 不再参与推断，`T` 只由数组定成 `number`，于是报错直接是「`string` 不能赋给 `number`」——**这就是 NoInfer 唯一但重要的价值：让错误信息回到你能理解的那一句**。注意它不是运行时开关，纯粹影响推断候选集。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 多候选冲突时 TS 选谁 | 选先产出的那个 | `merge(1,"x")` 结果 `1` |
| 字面量会 widening 吗 | 两位置都是字面量则取联合 | `merge(1,2)` 保留两个字面量 |
| `infer` 两次同一参数 | 协变取联合、逆变取交叉 | 两条探针原文 |
| `NoInfer` 干什么用 | 屏蔽某位置的推断参与 | 报错从 unknown 变 number |

## 七、参数逆变、开关矩阵与方法豁免

先给最小用例：

```ts
interface MyEvent { type: string }
interface MyMouseEvent extends MyEvent { button: number; clientX: number }
type Loose = (e: MyEvent) => void;      // 能吃任意事件
type Tight = (e: MyMouseEvent) => void; // 只吃鼠标事件

const v1: Loose = tightFn;   // 逆变方向：窄函数塞给宽类型
const v2: Tight = looseFn;   // 安全方向：宽函数塞给窄类型
```

`v2` 永远合法（宽函数当然能当窄函数用）。`v1` 是那个「参数逆变」的判定点，五种模式下实测：

| 参数组合（文件同一份） | 5.9.3 条数 | 7.0.2 条数 |
| --- | --- | --- |
| `--noEmit`（裸） | 2 | 4 |
| `--noEmit --strictFunctionTypes true` | 1 | 1 |
| `--noEmit --strictFunctionTypes false` | 0 | 0 |
| `--noEmit --strict` | 1 | 1 |
| `--noEmit --strict --strictFunctionTypes false` | 0 | 0 |

（计数含 `c03` 文件里另外两条与开关无关的过载错误；最小用例 `c13` 的对应数字是 0 / 1 / 0 / 1 / 0，见日志 C13 段。）开关关掉时消失的正是这两条：

```text
cases/c03-variance.ts(12,7): error TS2322: Type 'Tight' is not assignable to type 'Loose'.
  Types of parameters 'e' and 'e' are incompatible.
    Type 'MyEvent' is missing the following properties from type 'MyMouseEvent': button, clientX
cases/c03-variance.ts(23,7): error TS2322: Type 'MouseHandlerP' is not assignable to type 'HandlerP'.
  Types of property 'handle' are incompatible.
    Type '(e: MyMouseEvent) => void' is not assignable to type '(e: MyEvent) => void'.
```

**方法签名豁免是这节最实用的一条**。把同一段逻辑从属性写法换成方法写法：

```ts
interface HandlerM { handle(e: MyEvent): void }        // 方法风格
interface MouseHandlerM { handle(e: MyMouseEvent): void }
const asM: HandlerM = mh;    // 第 18 行：五种模式下全部零报错

interface HandlerP { handle: (e: MyEvent) => void }    // 属性风格
const asP: HandlerP = mp;    // 第 23 行：报 TS2322
```

也就是说：`{ handle(e: T): void }` 是**双向兼容（bivariant）**，`{ handle: (e: T) => void }` 才受逆变检查。这解释了一个常见困惑——为什么真实的 DOM 事件、React 的合成事件经常「不合规却能用」：因为它们的类型声明大量用的是方法写法。反过来说，**你要在库里强制逆变检查，就得写成属性 + 函数类型，或者直接用方差标注**：

```ts
interface ReadGen<out T> { get(): T }      // 强制协变
interface WriteGen<in T> { put(v: T): void } // 强制逆变
```

实测方向全对：`ReadGen<{a:1}>` 赋给 `ReadGen<{a:1,b:2}>` 报 TS2322（`Property 'b' is missing`），反方向无错；`WriteGen` 恰好相反——逆变的正确方向（`WriteGen<{a:1}>` 收 `WriteGen<{a:1,b:2}>`）无错，反方向第 37 行报 TS2322。而**不带标注、成员写成方法**的 `interface Inv<T> { m(v: T): void }`，两个方向都放行（第 42、44 行零报错），与上面的豁免完全一致。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 参数逆变默认检查吗 | 函数类型检查、方法不检查 | `strict` 下 1 条，关开关 0 条 |
| 方法风格为什么能双向 | bivariance 豁免 | 第 18 行五种模式全静默 |
| 怎么强制方差 | 写 `in` / `out` 标注 | 两个反方向各报一条 TS2322 |
| 7.0.2 裸跑为何错更多 | 默认即 strict | 同文件 2 条变 4 条 |

## 八、那条 TS2769 的候选签名到底在读什么

面试里说「过载不匹配会报候选签名」，但很少有人能读出那一大坨在讲什么。原文照抄（5.9.3，`--strict`）：

```text
cases/c03-variance.ts(27,12): error TS2769: No overload matches this call.
  Overload 1 of 2, '(ev: "click", cb: (e: MyMouseEvent) => void): number',
    gave the following error.
    Argument of type '(e: string) => void' is not assignable to parameter of
    type '(e: MyMouseEvent) => void'.
      Types of parameters 'e' and 'e' are incompatible.
        Type 'MyMouseEvent' is not assignable to type 'string'.
  Overload 2 of 2, '(ev: "keydown", cb: (e: MyKeyboardEvent) => void): string',
    gave the following error.
    Argument of type '"click"' is not assignable to parameter of type '"keydown"'.
```

读法是把每个 `Overload` 当成一次独立的面试：

- **候选 1 死在第二个参数上**（回调类型不兼容），第一个参数 `"click"` 其实是对的；
- **候选 2 死在第一个参数上**（`"click"` 不等于 `"keydown"`）；
- 结论是「每一个候选都试过，各自有各自的死因」，**而不是**「TS 觉得你想要候选 2」。

泛型过载的原文更啰嗦，TS 会**对每个候选分别做一次实例化再报错**：

```text
cases/c03-variance.ts(31,17): error TS2769: No overload matches this call.
  Overload 1 of 2, '(cb: (n: number) => number): number', gave the following error.
    Argument of type '(x: boolean) => number' is not assignable to parameter of type '(n: number) => number'.
      Types of parameters 'x' and 'n' are incompatible.
        Type 'number' is not assignable to type 'boolean'.
  Overload 2 of 2, '(cb: (s: string) => number): number', gave the following error.
    ...Type 'string' is not assignable to type 'boolean'.
```

两个实操提醒。第一，**报错里出现的签名就是你该改成什么**：`Overload 1 of 2, '(cb: (n: number) => number): number'` 直接告诉你要写 `(n: number) => number`。第二，**7.0.2 把这段文案改短了**，同一处变成：

```text
cases/c03-variance.ts(27,15): error TS2769: No overload matches this call.
  The last overload gave the following error.
    Argument of type '"click"' is not assignable to parameter of type '"keydown"'.
```

不再逐个列出每个候选，只保留最后一个。列号也从 12 挪到 15。**所以「TS2769 会打印全部候选签名」这句话在 7.x 上已经不准确了**——这条只能靠自己心里有数，或者降级到 5.x 的编译器看完整解释。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| TS2769 为什么会写两个 Overload | 每个候选都独立失败 | 原文两条各有死因 |
| 泛型过载报错里的奇怪类型 | 是实例化后的候选签名 | `(cb: (n: number) => number): number` |
| 新版本还打印全部候选吗 | 只留最后一个 | 7.0.2 文案变短 |

## 九、分布律：裸 `T` 分发，`[T]` 一包就停

条件类型只要对**裸类型参数**做 `extends`，联合类型就会被逐个分发。这是 `Exclude` / `Extract` / `NonNullable` 能工作的原因，也是大量「泛型不生效」bug 的来源。同一份文件里两种写法对照：

```ts
type Bare<T> = T extends string ? "S" : "N";        // 裸 T -> 分发
type Wrapped<T> = [T] extends [string] ? "S" : "N"; // 包元组 -> 不分发
type ToArr<T> = T extends any ? T[] : never;        // 分发
type ToArrW<T> = [T] extends [any] ? T[] : never;   // 不分发
```

四条探针的原文结果：

| 表达式 | 5.9.3 推断 | 说明 |
| --- | --- | --- |
| `Bare<string \| number>` | `"S" \| "N"` | 分发后两个分支都保留 |
| `Wrapped<string \| number>` | `"N"` | 整体不匹配 `string` |
| `ToArr<string \| number>` | `string[] \| number[]` | 分发把联合搬进数组 |
| `ToArrW<string \| number>` | `(string \| number)[]` | 包元组得到「联合的数组」 |

这四行就是分布律最直观的证据：**要不要分发，只看 extends 左边是不是裸类型参数**，而 `[T]` 这个包法是唯一开关。真实差异不是学术性的——`ToArr` 给你的是「字符串数组或数字数组」，`ToArrW` 给你的是「元素是字符串或数字的数组」，后者才是大多数人的预期。

顺手纠正我在这个用例里写错的预期：`Bare<boolean>` 我在注释里写的是 `"S" | "S"` 化成的联合，**实测走的是 N 那一支**——因为 `boolean` 分发成 `true | false`，两者都不是 `string`。分发确实发生了，只是每个分支都落到 false 分支。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| 什么时候分发 | 左侧是裸类型参数时 | `Bare` 得两个成员的联合 |
| 怎么关掉分发 | 包成元组 `[T]` | `Wrapped` 只走一个分支 |
| 分发的实际影响 | 数组元素联合与联合数组不同 | `string[]` 与 `number[]` 的联合，对比元素为联合的数组 |

## 十、`never` / `any` / `unknown` 在条件类型里的三种性格

这三个类型是条件类型的三个雷区，全部有实测证据。

**never 作为分发入口时直接短路。** `Bare<never>` 的探针（第 13 行）**完全静默**——因为 `never` 分发后是空联合，结果还是 `never`，而 `never` 能赋给 `0`。再用一个判定探针钉死：

```ts
const chk4: 0 = null as unknown as (Bare<never> extends never ? "IS_NEVER" : "NOT_NEVER");
// (15,7) TS2322: Type '"IS_NEVER"' is not assignable to type '0'.
```

所以 `T extends unknown ? never : never` 这个「把一切变 never」的写法对 `never` 输入也是 never。有意思的是它的**包元组那一版同样静默**（两个都不报错，都得 never），但原因不同：非分发版走的是空联合，包元组版走的是 `never extends unknown` 为真的那一支。

**any 不是联合，但会把索引签名吃掉。** `Record<any, 0>` 实测退化成「任意键、值类型 0 的索引签名」：

```bash
(29,35) TS2322 Type '1' is not assignable to type '0'.
(29,41) TS2322 Type '2' is not assignable to type '0'.
```

`const enumAny: Record<any, 0> = { a: 1, b: 2 };` 的两个属性值分别被报出来——说明键位被当作索引签名放行，值位仍然是 `0`。`Exclude<any, "a">` 则是**静默**（也就是 `any`），`Exclude<unknown, "a">` 报出 `unknown`（第 36 行）。合起来记：**any 进条件类型基本原样出来，unknown 不会被分发掉**。

**IsAny 的二分判定表**（用第二节的 `needTrue` 探针）：

| 输入 | `IsAny` 结果 | 报错 |
| --- | --- | --- |
| `any` | `true` | 无（约束满足） |
| `unknown` | `false` | TS2344 |
| `never` | `false` | TS2344 |
| `string` | `false` | TS2344 |

这也解释了为什么 `IsAny` 要用 `0 extends 1 & T` 而不是 `T extends never`：后者对 `never` 也会给出误判，而 `never` 在分发场景里恰恰是最容易和 `any` 混淆的静默来源。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| `never` 进分发型条件类型 | 结果直接是 `never` | 探针静默加判定探针 IS_NEVER |
| `Exclude<any, "a">` 是什么 | `any` | 探针静默 |
| `Record<any, 0>` 的键位 | 退化成索引签名 | 两个值各报一条 TS2322 |
| `unknown` 会被分发吗 | 不会 | 报出 `unknown` |

## 十一、手写工具类型之一与之二：DeepReadonly 与 Paths

**DeepReadonly** 的四个分支顺序是关键：

```ts
type DeepReadonly<T> =
  T extends (infer E)[] ? readonly DeepReadonly<E>[]   // 1. 数组必须先于 object
  : T extends (...a: any[]) => any ? T                 // 2. 函数原样保留
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }  // 3. 递归对象
    : T;                                               // 4. 基础类型
```

数组必须排在 `object` 前面，否则数组会走进映射类型分支，`length`、`push` 全被当成只读属性处理。实测三条探针：

```bash
(18,7) TS2322 Type 'readonly number[]' is not assignable to type '0'.
(19,7) TS2322 Type '{ readonly [x: string]: string; }' is not assignable to type '0'.
(21,7) TS2322 Type 'string' is not assignable to type '0'.
```

索引签名版也正常工作（`Record<string, string>` 变成 `{ readonly [x: string]: string; }`）。最有价值的是第 23 行那条**反向验证**——我把 `DeepReadonly<ApiConfig>` 赋回 `ApiConfig`，故意让它报错，拿到完整展开：

```text
(23,7) error TS2322: Type '{ readonly host: string; readonly port: number;
  readonly retry: { readonly count: number; readonly backoff: readonly number[]; };
  readonly headers: { readonly [x: string]: string; };
  readonly features: { readonly dark: boolean; readonly beta?: { readonly name: string; } | undefined; }; }'
  is not assignable to type 'ApiConfig'.
    The types of 'retry.backoff' are incompatible between these types.
      The type 'readonly number[]' is 'readonly' and cannot be assigned to the mutable type 'number[]'.
```

这一句 `The type 'readonly number[]' is 'readonly' and cannot be assigned to the mutable type 'number[]'` 就是 DeepReadonly 的实际代价：**只读数组不能当可变数组传下去**，一旦被深只读的对象要交给需要 `push` 的函数，编译直接断在这里。顺带注意 `features.beta` 展开后带了 `| undefined`，可选属性在递归映射里不会被丢掉。

**Paths** 是把嵌套配置摊平成点分路径联合。朴素版只要一层对象判断：

```ts
type PathsNaive<T, D extends number = 5> = [D] extends [never] ? never
  : T extends object
    ? { [K in keyof T]-?: K extends string | number
        ? `${K}` | `${K}.${PathsNaive<T[K], Prev[D]>}` : never }[keyof T]
    : never;
```

在 `interface Cfg { host: string; retry: { count: number; backoff: number[] } }` 上，朴素版只得到三个成员（`host`、`retry`，以及一条带 `${string}` 的通配路径）——**number 数组那一支掉进了通配字符串分支，于是任何 retry 开头的路径都算合法**。实测后果：

```bash
getNaive("retry.count");    // 第 18 行：通过，正常
getNaive("retry.随便写");    // 第 19 行：也通过 —— 这就是洞
getFixed("retry.随便写");    // (20,10) TS2345: Argument of type '"retry.随便写"'
                            //   is not assignable to parameter of type
                            //   '"host" | "retry" | "retry.count" | "retry.backoff" | `retry.backoff.${number}`'
getFixed("host.abc");       // (21,10) TS2345 同型
```

修法只有一行：**在递归前先处理数组**，把 `T[]` 折成 `number` 索引：

```ts
type PathsFixed<T, D extends number = 10> = [D] extends [never] ? never
  : T extends readonly any[] ? number                    // 关键分支
  : T extends object
    ? { [K in keyof T]-?: K extends string | number
        ? `${K}` | `${K}.${PathsFixed<T[K], Prev[D]>}` : never }[keyof T]
    : never;
```

修正版得到五个成员（多出了 `retry.count`、`retry.backoff`、`retry.backoff.${number}` 这类精确路径，少了通配的 `retry.${string}`）。深度护栏 `Prev` 也是必需的——`type Prev = [never, 0, 1, 2, 3, 4, 5]` 用「查表减一」实现递归计数，因为类型层面没有 `-1`。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| DeepReadonly 数组为什么先判 | 否则被映射类型吃掉 | 展开出 `readonly number[]` |
| 深只读的真实代价 | 只读数组传不回可变参数 | TS2322 带 readonly 那句原文 |
| 朴素 Paths 的洞 | 数组分支落到 `${string}` | `retry.随便写` 蒙混通过 |
| 为什么需要 Prev 护栏 | 类型层不能做减法 | 递归计数到 5 层 |

## 十二、SafeGet、interface 与 type 的分水岭、以及真实成本

**SafeGet**（`get(config, "retry.backoff")` 返回精确类型）由三块拼起来，全部实测通过：

```ts
type Split<S> = S extends `${infer H}.${infer R}` ? [H, ...Split<R>] : [S];
type GetByPath<T, K> =
  K extends readonly [infer H, ...infer R]
    ? H extends keyof T ? GetByPath<NonNullable<T[H]>, R> : never
    : K extends readonly [] ? T : never;
type SafeGet<T, P extends PathsFixed<T>> = GetByPath<T, Split<P>>;
```

四条探针（日志 C05 段第 50 到 53 行）：`retry.count` 得 `number`、`features.beta.name` 得 `string`、`retry.backoff` 得 `number[]`、`Split<"a.b.c">` 得 `["a", "b", "c"]`。两个细节撑起整段实现：一是 `NonNullable<T[H]>` 处理可选属性（否则 `features.beta.name` 会在 `beta` 可能为 `undefined` 这一层断掉）；二是元组模式必须写成 `readonly [infer H, ...infer R]`——递归时路径被拆成不可变元组，少写 `readonly` 就匹配不上尾巴。

顺带把 interface 与 type 在泛型里的差异测干净，四条结论：

- 结构相同的 `interface BoxI<T>` 与 `type BoxT<T>` **互相可赋值**（第 5、7 行零报错）。
- 带条件的递归 type 别名会直接炸：`type LoopT<T> = T extends string ? LoopT<T> : { self: T }` 报 **TS2589**，原文是 `Type instantiation is excessively deep and possibly infinite.`（第 12 行）；同结构的 `interface LoopI<T>` 无错。
- 但**普通的递归别名从 3.7 起是合法的**：`type RecAlias<T> = { v: T; next: RecAlias<T> }` 顺利展开（第 15 行探针印出 `RecAlias<number>`）。分水岭是「递归外面套了条件类型」，不是「用了 type 别名」。
- **声明合并会收紧约束**：同名 `interface Shape` 写两次（`area` 与 `perim`），`useShape({ area: () => 1 })` 报缺 `perim`；交叉类型版 `type Shape2 = { area(): number } & { perim(): number }` 同样报错。差别只在**错误码**：5.9.3 给 TS2345 带嵌套解释，7.0.2 直接给 **TS2741**，原文是 `Property 'perim' is missing in type '{ area: () => number; }' but required in type 'Shape'`。

最后是成本。三个用例分别是 8 / 12 / 16 层的 interface 链（每层两个分支），上面套 `PathsOf` 与 `DeepReadonlyOf`，`--noEmit --strict --extendedDiagnostics` 各跑三轮取中位数：

| 用例 | Types（5.9.3） | Instantiations | Check 时间 | Total 时间 | 7.0.2 Total |
| --- | --- | --- | --- | --- | --- |
| deep8 | 15504 | 3952 | 0.42s | 0.69s | 0.23s |
| deep12 | 28984 | 4200 | 0.48s | 0.71s | 0.226s |
| deep16 | 244064 | 4448 | 1.23s | 1.47s | 0.424s |

三件事值得说：

1. **层数翻倍，Types 数量涨得远比线性快**（8 层到 16 层：15504 到 244064，约 15.7 倍），而 Total 只涨了约 2.1 倍——因为大部分时间是固定的启动成本。真正能预测编译时长的是 **Types 与 Check 时间**，不是行数。
2. **Instantiations 几乎不动**（3952 到 4448），但 Types 暴涨。说明这一类递归映射类型的主要成本是**类型对象的产生**，而不是实例化次数。别拿 Instantiations 做优化指标。
3. **7.0.2 在同一批用例上快约 3.5 倍**（deep16 是 0.424s 对 1.47s），内存也低（116933K 对 143046K）。但**两版本的 Instantiations 完全不可比**（5.9.3 是 3952，7.0.2 是 35235），统计口径变了；而且 7.0.2 的输出里已经没有 `Program time` 与 `I/O Read time` 两个字段（日志里显示 N/A）。顺便纠正一个我记忆里的错：`--extendedDiagnostics` 里**没有「I+D time」这个字段**，我第一次写脚本抓它时抓了个空。

### 本节速查

| 问题 | 答案 | 实测 |
| --- | --- | --- |
| SafeGet 靠什么拿到精确类型 | 元组化路径加递归索引 | 四条探针各得 number / string / number 数组 |
| 条件递归别名能写吗 | 带条件的会炸 | TS2589 那句 excessively deep |
| 泛型影响编译速度吗 | 影响，主要看 Types 数量 | 8 到 16 层 Types 涨 15.7 倍 |
| 新版本有收益吗 | 约 3.5 倍且更省内存 | deep16 0.424s 对 1.47s |

## 收尾

把十二节压缩成五条我会写在代码评审里的规则：

1. **约束优先写 keyof，别写索引签名**。前者既保留调用体验又保留返回类型（实测两者都推出 `string`），后者让普通 interface 直接传不进去（TS2345）。
2. **别信「探针没报错」**。`any` 和 `never` 都会静默，必须再补一发判定探针，或者干脆用 `--declaration` 让编译器自己声明类型。
3. **默认值和实参数量是两回事**。类型参数默认值不会让 `f1(1)` 变成合法调用（TS2554）；显式写了一个类型实参就必须写全（TS2558）。
4. **想控制分发就包元组**。`[T] extends [U]` 与裸 `T extends U` 的差别在真实输出上是 `string[] | number[]` 与 `(string | number)[]` 这种量级的差别。
5. **报错码本身携带位置信息**：TS2344 是类型实参、TS2345 是值实参、TS2554 是参数个数、TS2558 是类型实参个数、TS2769 是过载候选、TS2589 是递归炸了。看到这六码，能直接反推出自己写错的是哪一层。

还有一个跨版本的教训值得单独说：我原本打算把「7.0.2 与 5.9.3 的差异」写成一段泛型规则的变更，跑完才发现**绝大部分差异跟泛型无关**——是默认 strict、是错误文案、是联合成员的打印顺序（`name, id, role, age` 对 `age, id, name, role`）、是 `extendedDiagnostics` 的字段集。所以「网上某个泛型结论在你的版本上不成立」这件事，第一件事该怀疑的是参数和文案，不是规则。

相关：

- [前端 JS 常用的字符串、数组与对象方法清单](/2026/120442378.html)
- [复杂表单状态管理的组件设计拆解](/2026/120548727.html)
- [React setState 批更新与同步刷新](/2026/120450649.html)
- [批量请求失败只弹一个 Toast 的实测拆解](/2026/120828037.html)
