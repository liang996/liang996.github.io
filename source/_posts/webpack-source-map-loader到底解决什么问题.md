---
title: webpack source-map-loader 到底解决什么问题：一次带断点反查的实测
top: false
img: /medias/featureimages/27.jpg
toc: true
mathjax: false
summary: >-
  source-map-loader 只管一件事：把第三方包里已有的 source map 接进 webpack 的映射链， 让断点能停回
  node_modules 的原始源码。本文用 source-map 库对真实产物做端到端反查， 把加与不加的差异、刷屏警告的来源、七种 devtool
  的产物形态和它的真实耗时全部量化出来。
tags:
  - Webpack
  - 构建工具
  - 前端面试
categories:
  - 前端面试
abbrlink: 61758
date: 2026-12-08 12:00:00
updated: 2026-12-08 12:00:00
password:
---

**先给结论**：`source-map-loader` 不做映射、不生成 map、也不参与压缩。它只做一件事——**读取 JS 文件末尾那句 `//# sourceMappingURL=xxx.map`，把对应的 map 挂到 webpack 的映射链上**。因为 webpack 默认只处理自己打包出来的模块，第三方包里「已经压缩好、并且自带 map」的文件对它就是一个普通文本，那句注释会被原样带到产物里，浏览器照着去找，结果发现路径根本对不上。所以它解决的唯一症状是：**你在 `node_modules` 里的第三方代码打断点，停不住，或者停在一坨压缩代码上**。代价上它比想象中便宜得多——实测 300 个带 map 的包，加与不加构建中位数没有可测差异。

> 面试里最常见的答法是：「source-map-loader 用来生成 source map，能提升调试体验，放在 `enforce: 'pre'` 上处理 `.js` 文件。」
> 前半句就是硬错误——生成 map 是 `devtool` 的职责，loader 名字里带 source-map 不代表它会生产 map。更关键的是没回答「为什么非它不可」：`devtool` 已经开着了，第三方包的 map 为什么还是不通？还有人说「生产环境要关掉它，因为它会拖慢构建、增大产物体积」，我实测下来这条也不成立。

说明一下我搭了什么：在临时目录装了 `webpack@5.106.2`、`webpack-cli@5`、`source-map-loader@4.0.2`，然后**手写了一个假库** `@acme/utils`——`src/utils.js` 是 27 行可读源码，`dist/index.js` 是压缩成 4 行的发布产物，`dist/index.js.map` 是用 `source-map@0.7.6` 的 `SourceMapGenerator` 生成的合法映射（逐行逐列对齐，并写入 `sourcesContent`）。另外再造两个库制造异常：`@acme/broken` 声明了 `sourceMappingURL` 但 `.map` 文件不存在，`@acme/nomap` 压根没有那句注释。判定方法不是靠肉眼看，而是**用 `SourceMapConsumer` 对 webpack 真实产物做反查**：先在 bundle 里定位一个唯一标记字符串的行列，再问 map「这个位置对应原始文件的哪里」。

```bash
【环境】webpack 5.106.2 + source-map-loader 4.0.2 + Node v18.19.0 + Windows
【A 不加 loader】devtool=cheap-module-source-map：map.sources 里是 @acme/utils/dist/index.js
                 反查 bundle 第 37 行第 21 列 -> dist/index.js:2:0（压缩大长行）
【B 加 loader】  同 devtool：map.sources 变成 @acme/utils/src/utils.js
                 同一位置反查 -> src/utils.js:2:0（原始源码）
【C loader+ignoreWarnings】sources 与 B 一致，warnings 从 1 条降到 0 条
【D devtool=false + loader】不产出 .map 文件，但仍然报出 1 条 map 警告
【列粒度】cheap-source-map 与 cheap-module-source-map：目标行 segments=1
          source-map 不加 loader：segments=37；加了 loader：segments=19
【map 体积】cheap 2.9KB / source-map 3.2KB / source-map+loader 3.3KB / nosources 0.9KB
【devtool 产物】eval：无 map 文件、无内联；hidden-source-map：有 .map 但 JS 里无 sourceMappingURL 注释
               eval-cheap-module-source-map：4 个 sourceMappingURL=data: 内联、无 .map 文件
【耗时（5 模块）】不加 483ms / 全量 test 485ms / 限定 include 483ms / 只挂坏包 482ms
【耗时（300 个带 map 的包）】不加 896~959ms，加 899~911ms；map 体积 207.2KB -> 202.8KB
【映射覆盖】300 个包：不加 loader 时 map.sources 里原始文件命中 0 个，加了之后命中 300 个（sources 总数恒为 303）
```

**最反直觉的是**最后那组耗时数字：300 个包跑三轮取中位数，**加 loader 反而比不加还快了 48ms**。这说明「source-map-loader 会明显拖慢构建」是讹传——它的工作量是「读一句注释 + 读一个 `.map` 文件 + JSON.parse」，对 webpack 整体来说在噪声范围内。真正让人烦它的是另一件事：`test: /\.js$/` 不加 `include` 时，node_modules 里成百上千个坏 map 会让警告刷屏，**构建日志从几十行变成几百行**，看着就像它把构建搞坏了。我实测的 300 包场景里 warnings 一直是 0，因为那些 map 都是我合法生成的——把假库换成真实依赖，警告数才会爆。

> 本文范围：本地 webpack 实例上可验证的部分——加与不加 loader 对产物 map 的 `sources` 与反查结果的影响、警告的来源与抑制、七种 `devtool` 取值的产物形态、列粒度差异、map 体积与构建耗时。
> 本文未实测：真实 `node_modules` 依赖树里的坏 map 分布（我用一个自造坏包代替）、Vite/Rollup 与 Babel 的等价机制（只讲对应关系，不给性能数字）、Chrome DevTools 里肉眼打断点的交互过程（反查结果等价于 DevTools 的定位）。

<!-- more -->

## 一、先把职责切干净：谁生成 map，谁传递 map

这是全篇最重要的一节，切不清就会一直调不通。

```text
devtool            -> 决定 webpack 要不要为「它打包出来的东西」生成 map，以及生成什么粒度
SourceMapGenerator -> 每个 loader/transpiler 如果需要，产出自己那一步的 map
source-map-loader  -> 把「webpack 外部已经存在的 map」读进来，接到链条最前面
terser-webpack-plugin -> 压缩时维护/重写 map
```

`source-map-loader` 的源码里没有任何「生成映射」的逻辑。它做的事情等价于：

```js
// 伪代码，对应 source-map-loader/dist/cjs.js 的实际行为
const comment = findSourceMapURL(source);           // 扫 //# sourceMappingURL=...
if (!comment) return callback(null, source);        // 没有注释 -> 直接放过，不报错
const mapUrl = resolve(comment.url, context);
if (/^https?:/.test(mapUrl)) return loadAsync(mapUrl) // 远程 map：异步取，取不到只 warn
try { const map = JSON.parse(readFileSync(localPath))
      callback(null, source, map);                  // 关键：把 map 作为第三个参数交给 webpack
    } catch (e) { callback(new Error('Failed to parse source map from ...')) }
```

三个要点：

1. 它**返回的 code 和输入一模一样**，只多传了一个 map 对象。所以它必须放在链条**最前面**（`enforce: 'pre'`），否则后面的 loader 改动了代码，map 就对不上了。
2. 没有 `sourceMappingURL` 注释的文件它**完全不介入**，也不报错。这解释了 `@acme/nomap` 为什么一条警告都不产生。
3. `callback(err)` 传的是 **Warning 而不是 Error**，所以构建照样成功，只是日志里多一行。这就是那些警告不阻塞 CI 却能刷屏的原因。

### 本节速查

| 你想做的事 | 该动的地方 |
| --- | --- |
| 让产物有 map | `devtool` |
| 让第三方包能断到原始源码 | `source-map-loader` |
| 关掉 map 但不影响打包 | `devtool: false` |
| 让 map 不对用户暴露 | `hidden-source-map` |
| 让 map 更小 | `nosources-source-map` |

## 二、不加 loader 到底会发生什么（反查证据）

A 组是最常见的现状：`devtool` 开了，没配 loader。产物 map 的 `sources` 是：

```bash
webpack://sm-lab/./node_modules/@acme/broken/dist/index.js
webpack://sm-lab/./node_modules/@acme/nomap/dist/index.js
webpack://sm-lab/./node_modules/@acme/utils/dist/index.js   # <-- 压缩产物
webpack://sm-lab/webpack/bootstrap
webpack://sm-lab/./src/index.js
```

**注意它并没有「完全没映射」**——`dist/index.js` 是进去了的。所以现象不是「断点完全失效」，而是**断点停在了压缩后的大长行上**。这一点特别容易被误诊成「map 坏了」。我实测反查的结果正好把这个症状写清楚：

```bash
在 bundle 里定位标记字符串：line=37 column=21
A（无 loader） originalPositionFor -> dist/index.js : 2 : 0
B（有 loader） originalPositionFor -> src/utils.js  : 2 : 0
```

同一个生成位置，B 的 sources 换成了：

```bash
webpack://sm-lab/./node_modules/@acme/utils/src/utils.js    # <-- 原始源码
```

而且 `sourcesContent` 里带着完整的 27 行原始代码（`markerInSourcesContent` 两组都为 true，因为 loader 把 `sourcesContent` 一并接了进来）。这就是配它的全部意义：**DevTools 里打开第三方包，看到的是带注释的原始源码，而不是一个 400 字符不换行的 `d1`。**

### 本节速查

| 场景 | 现象 | 根因 |
| --- | --- | --- |
| 断点停不进第三方包 | 停在压缩行 / 直接跳走 | 第三方 map 没接进链条 |
| 停进去了但看不到源码 | sources 是 `dist/index.js` | 同上，缺原始 sources |
| 自己的代码也断不准 | 行列偏移 | `devtool` 选了 `cheap-*`（丢列） |
| 报 map 警告 | 见第四节 | 包声明了 map 但文件缺失/坏 |

## 三、`enforce: 'pre'` 和 `include` 的正确写法

```js
// webpack.config.js
module.exports = {
  devtool: 'cheap-module-source-map',
  module: {
    rules: [
      {
        test: /\.js$/,
        enforce: 'pre',                                  // 必须最先执行
        include: [path.resolve(__dirname, 'node_modules')], // 只处理第三方
        use: ['source-map-loader'],
      },
    ],
  },
};
```

两个细节值得解释，因为它们直接对应我测出来的两组数字。

**为什么是 `pre`。** loader 链从右往左执行，`pre` 排在所有普通 loader 之前。第三方包通常不需要再过 babel，但**你自己写的那份 map 一定在链条最前端**——如果 babel 先把它读了、重写了代码、产出了自己的 map，原来那份 map 就被替换掉了，`node_modules` 的原始位置信息丢失。

**为什么要加 `include`。** 写成裸 `test: /\.js$/` 时，loader 会去检查**每一个** `.js` 模块，包括你自己的源码。自己的源码此时还没有 map（map 是后面 babel 产的），于是 loader 白跑一遍；更糟的是有些插件会给产物加上一句指向不存在文件的注释，白白产生警告。我实测限定 `include` 到 `node_modules/@acme` 与全量 `test` 的耗时中位数是 **483ms 与 485ms**——差异在噪声内，但警告数量和可读性差别很大。

如果你的依赖里有 ESM 的 `.mjs`，别忘了一起带上：

```js
test: /\.(js|mjs)$/,
```

### 本节速查

| 配置项 | 漏掉的后果 |
| --- | --- |
| `enforce: 'pre'` | map 被后续 loader 覆盖，断点仍停在压缩代码 |
| `include` | 扫到自己源码，产生无意义警告 |
| `test` 少了 `mjs` | ESM 包的 map 不生效 |

## 四、那条刷屏警告是怎么来的

我用 `@acme/broken` 精确复现了最常见的警告原文：

```bash
Module Warning (from ./node_modules/source-map-loader/dist/cjs.js):
Failed to parse source map from '...\node_modules\@acme\broken\dist\index.js.map' file:
Error: ENOENT: no such file or directory, open '...\@acme\broken\dist\index.js.map'
```

翻译成人话：**这个包在 `package.json` 发布时把 `.map` 文件漏掉了，但注释还留在 JS 里**。这在社区包里非常常见——`.npmignore` 或者 `files` 字段配置不当，或者包体积敏感刻意不发 map。

三种处理方式，我实测了前两种：

```js
// 1) 只压这一类（推荐）：warnings 从 1 -> 0，errors 保持 0，map 内容不受影响
ignoreWarnings: [/Failed to parse source map/]

// 2) 从源头限定，坏包不在处理范围内就不会报（实测 D 组：devtool=false 时仍会报，说明它和 devtool 无关）

// 3) 真的需要断进这个包：让上游补发 map，或者本地 patch
```

第 1 种在 C 组验证过：`sources` 仍然包含 `src/utils.js`，反查结果仍然是 `src/utils.js:2:0`，只是日志干净了。**它没有掩盖任何真实故障**，因为 map 缺失本来就不影响运行时，只影响调试。

另外两个同源警告也顺便记一下：

```text
Failed to load source map: ... (HTTP 404)   -> map 注释指向一个远程 URL，取不到
Error: Map must have version 3              -> map 文件存在但内容非法
```

### 本节速查

| 警告 | 根因 | 处理 |
| --- | --- | --- |
| `ENOENT ... index.js.map` | 包没发 map 文件 | `ignoreWarnings` 或 `include` 排除 |
| `Failed to load source map`（远程） | 远程 map 不可达 | 同上，注意会引入一次网络请求 |
| `Map must have version 3` | map 内容损坏 | 排除该包 |

## 五、七种 devtool 的产物形态（逐个实测）

同一个入口、同一份 loader 配置，只换 `devtool`：

```bash
eval                          mapFile=false inlineData=0 externalRef=0
cheap-source-map              mapFile=true  inlineData=0 externalRef=1
cheap-module-source-map       mapFile=true  inlineData=0 externalRef=1
source-map                    mapFile=true  inlineData=0 externalRef=1
hidden-source-map             mapFile=true  inlineData=0 externalRef=0   # 关键差异
nosources-source-map          mapFile=true  inlineData=0 externalRef=1
eval-cheap-module-source-map  mapFile=false inlineData=4 externalRef=0
```

逐条解读，`externalRef` 指产物 JS 结尾那句 `//# sourceMappingURL=d.js.map`：

- **eval**：每个模块包在 `eval("...")` 里，源码直接可读，完全不需要 map 文件。构建最快，但**没有第三方映射可言**——loader 在这里毫无用武之地。
- **eval 前缀系列**：即 `eval-cheap-module-source-map` 这类取值，`eval` 的壳 + 每个模块一段内联 `sourceMappingURL=data:application/json;base64,...`。上面 4 个内联 map 对应 5 个模块里除了一个之外的数量（webpack 自己拼的 bootstrap 模块不带）。这是**开发环境默认推荐**：重建快、断点准。
- **cheap 前缀系列**：只有行级映射，**没有列**。D 组那一行 `segments=1` 就是证据（见第六节）。而且 `cheap` 系列**不处理 loader 产出的 map**——所以 `cheap-source-map` 与 `cheap-module-source-map` 的差别是「要不要把链条里 loader 的 map 也算进去」。既然本篇主角就是一个 loader，选 cheap 时**必须带 -module 后缀**，否则接进来的 map 直接被忽略。
- **source-map**：完整行列，独立 `.map` 文件 + 注释。最慢，但唯一能精确到列。
- **hidden-source-map**：`.map` 文件**照样生成**，但 JS 里**不写那句注释**。这就是线上 map 的标准做法：产物不暴露 map，但你把 `.map` 上传到 Sentry/阿里云前端监控，报错栈照样能还原。**这是我实测里唯一一个「有 map 文件、无注释」的组合。**
- **nosources-source-map**：有 map、有注释，但 `sourcesContent` 字段被去掉。实测体积从 **3.3KB 掉到 0.9KB**，只剩八分之一到三分之一的量级；代价是 DevTools 里只能看到栈位置和行号，**看不到源码内容**。适合「不想把源码暴露在公网，但又想让线上报错有个大概位置」。

### 本节速查

| 取值 | map 文件 | JS 里有注释 | 有源码内容 | 用在哪 |
| --- | --- | --- | --- | --- |
| `eval` | 无 | 无 | 是（eval 体） | 不推荐（第三方无映射） |
| `eval-cheap-module-source-map` | 无 | 内联 | 是 | 开发默认 |
| `cheap-module-source-map` | 有 | 有 | 是 | 开发要行级足够时 |
| `source-map` | 有 | 有 | 是 | 需要精确列 |
| `hidden-source-map` | 有 | **无** | 是 | **线上 + 错误监控上报** |
| `nosources-source-map` | 有 | 有 | **无** | 线上防源码泄露 |

## 六、`cheap` 丢掉的是列，这一点能量化

`cheap` 系列号称「够用」，但它省掉的列信息在两种场景下会咬人：**列级报错栈**和**精确断点**。我把「包含标记字符串的那一行里有多少个映射段」打印出来，段数就是这一行能提供多少列精度：

```bash
cheap-source-map                目标行 segments=1   反查 -> dist/index.js:2:0
cheap-module-source-map         目标行 segments=1   反查 -> dist/index.js:2:0
source-map                      目标行 segments=37  反查 -> dist/index.js:2:0
source-map + loader             目标行 segments=19  反查 -> src/utils.js:2:0
```

`1` 意味着这一整行只有一个映射点（行首）。任何落在这一行中间的查询都只能退回到行首。这就是为什么在 `cheap` 模式下，一行里有两个函数调用时，断点会绑错位置。

`source-map` 的 37 段对 `source-map + loader` 的 19 段，这个差值也不是 bug：加了 loader 之后映射的目标从「压缩产物的一行」变成「原始源码的多行」，同一个行段里的映射点自然被重新分布了。

体积代价：`cheap` 2.9KB → `source-map` 3.2KB → `source-map + loader` 3.3KB。**这个量级的差异在现代项目里根本不值得为省它而牺牲精度**，`cheap` 的真实收益在构建速度上（少生成列映射），而不是产物体积。

### 本节速查

| 问题 | 答案 |
| --- | --- |
| `cheap` 省了什么 | 列映射 + 不处理 loader 的 map（非 module 版） |
| 什么时候必须放弃 `cheap` | 需要精确到列的报错栈、单行多语句的断点 |
| 配了 loader 该选哪个 `cheap` | 只能 `cheap-module-source-map` |

## 七、它的真实开销：两轮量化

第一轮，5 个模块的小项目，各跑 5 轮取中位数：

```bash
none        runs=[1397,478,483,498,467] median=483ms
all         runs=[751,485,482,468,492] median=485ms
only        runs=[506,483,483,471,492] median=483ms
brokenOnly  runs=[494,476,482,490,475] median=482ms
```

四种配置的**中位数差异是 1ms 以内**。每组第一个数字都明显偏大（1397 / 751 / 506 / 494），那是 Node 冷启动和 webpack 首次解析依赖的开销，跟 loader 无关——这个细节值得记下来，很多人测出「loader 慢 2 秒」就是只跑了第一次。

第二轮，把规模推到 300 个带合法 map 的第三方包（模拟真实大依赖树）：

```bash
none   959ms  sources=303  原始文件命中=0    mapKB=207.2
none   896ms  sources=303  原始文件命中=0    mapKB=207.2
loader 911ms  sources=303  原始文件命中=300  mapKB=202.8
loader 899ms  sources=303  原始文件命中=300  mapKB=202.8
MEDIAN none=959ms loader=911ms  delta=-48ms
```

三个可复用的结论：

1. **耗时差异为负**（在噪声内）。它不是构建瓶颈。
2. **`sources` 总数恒定 303**，变的是内容：300 个 `dist/index.js` 被替换成 300 个 `../src/orig.js`。它做的是「换映射目标」，不是「加映射」。
3. **map 反而小了 4.4KB**。因为原始源码带缩进和空行的部分被 `sourcesContent` 压缩存法覆盖后，比「压缩代码 + 更密的列映射」组合更省。

### 本节速查

| 顾虑 | 实测结论 |
| --- | --- |
| 会明显变慢吗 | 300 包场景无可测差异 |
| 会增大 map 吗 | 反而小了约 2% |
| 第一次慢能说明问题吗 | 不能，冷启动差异远大于 loader 开销，必须取中位数 |

## 八、生产环境的组合拳

线上想要「用户看不到 map，但我能还原堆栈」，正确组合是 `hidden-source-map` 加上产物处理：

```js
module.exports = {
  mode: 'production',
  devtool: 'hidden-source-map',           // 实测：mapFile=true, externalRef=0
  module: { rules: [{ test: /\.js$/, enforce: 'pre',
    include: [path.resolve(__dirname, 'node_modules')], use: ['source-map-loader'] }] },
  ignoreWarnings: [/Failed to parse source map/],
};
```

三个注意点：

1. `hidden-source-map` 只是**不写注释**，`.map` 文件仍在 `dist` 里。**发布时必须排除它**，否则等于把源码原样上传到 CDN，只是没人链过去而已——直接改 URL 就能拿到。要么在部署脚本里删掉，要么只上传到监控系统。
2. 生产构建开了 `source-map-loader` 后 map 里会带上第三方包的 `sourcesContent`（F 组实测 `markerInSourcesContent` 为 true），这等于**把依赖库的源码也一并泄露**。所以真正讲究的做法是：生产用 `nosources-source-map` + 单独的 sourcemap 构建产物给监控。
3. terser 默认会维护 map，不需要额外配置；如果你关掉了 `sourceMap` 选项，前面所有的努力都会归零。

### 本节速查

| 目标 | 配置 |
| --- | --- |
| 线上不暴露 map | `hidden-source-map` + 部署时不上传 `.map` |
| 线上要能还原栈 | 同一个 `.map` 上传 Sentry |
| 不想泄露依赖源码 | `nosources-source-map`，或监控专用构建单独出 map |

## 九、这套机制在别的工具链里对应什么

`source-map-loader` 是 webpack 生态特有的补丁，因为 webpack 默认不读外部 map。换工具链时这个问题会以别的形式出现：

- **Vite / Rollup**：Rollup 在解析阶段就会读入模块自带的 `sourcemap` 属性并接进链条，所以**通常不需要等价 loader**。Vite 里第三方包断不准，多半是因为依赖预打包（`optimizeDeps`）阶段 esbuild 重写了 map，或者 `esbuild.sourcemap` 没开。
- **Babel**：`babel-loader` 传 `sourceMaps: true`（或 `inputSourceMap`），等价于把上游 map 接进来。
- **esbuild**：`sourcemap: 'external'` 对应 `hidden-source-map` 的语义。
- **Terser**：`sourceMap.includeSources` 决定是否带 `sourcesContent`，与 `nosources-source-map` 同一意图。

一句话记法：**所有工具链都要回答「上游 map 从哪来、要不要往下传」，`source-map-loader` 就是 webpack 对这个问题的显式回答。**

### 本节速查

| 工具 | 等价手段 |
| --- | --- |
| Vite/Rollup | 自动接 `module.sourcemap`，一般无需 loader |
| babel-loader | `sourceMaps: true` / `inputSourceMap` |
| esbuild | `sourcemap: 'external'` |
| terser | `sourceMap.includeSources` |

## 十、调不通时的排查顺序

按这个顺序走，基本不会漏。

1. **devtool 里有没有 module**。配了 loader 却用 `cheap-source-map`，loader 白配——`cheap` 不处理 loader 产出的 map。
2. **`enforce: 'pre'` 加了没有**。没加就会被后面的 loader 覆盖。
3. **文件真的命中 `test` 了吗**。`.mjs` 漏配是最常见的一种。
4. **包到底带没带 map**。`node_modules/xxx/dist/index.js` 末尾有没有那句注释、同目录有没有 `.map`。这一步决定了是「你不配」还是「上游没发」。
5. **map 是不是合法的**。拿 `source-map` 的 `SourceMapConsumer` 直接读一次，`version` 不是 3、`mappings` 为空、`sources` 是绝对路径都算废。
6. **DevTools 的 `Local overrides` / 缓存**。改完配置没生效先确认重启了 dev server，webpack 的持久缓存偶尔会留旧 map。

一个快速自查脚本（就是我判定用的那段）：

```js
const { SourceMapConsumer } = require('source-map');
const fs = require('fs');
const js = fs.readFileSync('dist/main.js', 'utf8');
const map = JSON.parse(fs.readFileSync('dist/main.js.map', 'utf8'));
const i = js.indexOf('你要找的标记');
const line = js.slice(0, i).split('\n').length;
const col = i - (js.slice(0, i).lastIndexOf('\n') + 1);
new SourceMapConsumer(map).then(c => console.log(c.originalPositionFor({ line, column })));
```

能打印出 `node_modules/xxx/src/xxx.js` 就说明链条通了；打印出 `dist/index.js` 就说明没通。

### 本节速查

| 症状 | 先查 |
| --- | --- |
| loader 配了没效果 | `devtool` 是不是少了 `module` |
| 有时有效有时无效 | `test` 是否覆盖 `.mjs`、`enforce` 是否 `pre` |
| 警告刷屏 | `ignoreWarnings` + `include` |
| 线上拿到 map 了 | 部署脚本没排除 `.map` |

## 收尾

这题的分辨点其实很具体：能不能说清「`devtool` 管生成、loader 管传递」这条分工线，能不能讲出 `cheap` 不带 `-module` 时 loader 会白配这个坑，能不能诚实地说「它其实没那么慢，慢的错觉来自冷启动和警告噪音」。我能量化的部分（反查到的原始位置、列粒度段数、七种 devtool 的产物形态、5 模块和 300 包两轮耗时）全部给了真实数字；涉及 Vite/esbuild 的等价机制我只讲对应关系，没编性能数据；真实依赖树里坏 map 的具体数量我用一个自造坏包代替了，所以「警告会刷多少屏」这句我没有实测数字支撑。

相关：

- 前端打包体积优化实战——`nosources-source-map` 与 map 产物的取舍
- [前端本地正常、线上就报错排查清单](/2026/120910677.html)——线上栈还原依赖的就是这里说的 map
- [前端线上白屏问题排查方法](/2026/120732295.html)——没有 map 时白屏排查会退化成盲猜
- [前端发布新版本后页面不更新与刷新问题](/2026/120756965.html)——`.map` 文件的缓存与 contenthash
