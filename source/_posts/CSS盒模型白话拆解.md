---
title: CSS 盒模型白话拆解：content-box 与 border-box 差在哪，宽度到底算了谁
top: false
img: /medias/featureimages/24.jpg
toc: true
mathjax: false
summary: >-
  盒模型就是「一个盒子占多大地方」的四层账单：content、padding、border、margin。盒模型只有两种算法：标准盒模型（content-box，width 只管内容）和怪异盒模型（border-box，width 含 padding 与 border）。
  而「标准模式 / 怪异模式」由 DOCTYPE 决定，和盒模型种类不是一回事——实测现代浏览器进了怪异模式，默认仍是 content-box。
  本文用无头浏览器把 16 种情形逐条量出真实数值，包括一条最容易踩的坑——getComputedStyle().width 在两种模式下都返回 100px，不能直接当内容宽度用。
tags:
  - CSS
  - 布局
  - 前端面试
  - 基础原理
categories:
  - 前端面试
abbrlink: 38995
date: 2026-12-07 17:00:00
updated: 2026-12-09 15:00:00
password:
---

**一句话结论：盒模型就是「一个盒子占多大地方」的四层账单——content、padding、border、margin；它只有两种算法：标准盒模型（`content-box`，`width` 只管内容）和怪异盒模型（`border-box`，`width` 含 padding 与 border）。而 `box-sizing` 决定的不是「要不要 padding」，而是「你写的 `width` 到底从哪一层开始算」。另外「标准模式 / 怪异模式」由 DOCTYPE 决定，和盒模型种类是两回事。绝大多数「宽度莫名其妙多了 40px」「`width: 100%` 溢出」「垂直 padding 百分比怎么这么离谱」都是这一条没搞清。**

先看三个几乎每个人都踩过的现场。

**现场一：`width: 100%` 溢出了**

```css
.parent { width: 400px; }
.child  { width: 100%; padding: 20px; }
```

`child` 明明写的是 100%，结果它比父容器宽了 40px，把布局撑破、出现横向滚动条。

**现场二：垂直方向的百分比 padding 算出来是宽度**

```css
.parent { width: 400px; }
.child  { padding-top: 10%; }
```

`padding-top` 是垂直方向，但 `10%` 算出来是 **40px**（父容器的**宽度**的 10%），不是高度。

**现场三：行内元素加 padding 撑不开行高**

```css
span { padding: 20px; background: #ccc; }
```

padding 确实画出来了，但**父容器的高度一点没变**，上下 padding 直接压到了相邻行的内容上。

为了不把结论写成口号，我写了一个探针页面，用无头浏览器把 16 种情形逐条量了一遍。**下面所有数字都来自同一次真实运行，没有一条是凭印象写的**：

```bash
ENV | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/158.0.0.0 Safari/537.36
ENV | 视口宽=764
01 content-box | rect宽=160 offsetWidth=160 clientWidth=140 计算width=100px
02 border-box  | rect宽=100 offsetWidth=100 clientWidth=80 计算width=100px
03 100%+padding content-box | 子宽=440 父宽=400 溢出=40
04 100%+padding border-box  | 子宽=400 父宽=400 溢出=0
05 百分比 padding/margin | 父宽=400 paddingTop=40px paddingLeft=40px marginBottom=40px
06 行内元素 | span rect宽=88 rect高=52 计算width=200px 计算height=100px 父行高=20
06b 对照普通行内 | span rect高=12 父高=20
07 不占空间 | 普通 offsetWidth=100 outline=100 box-shadow=100
08 margin auto | 有宽度 left=150 宽=100
08b margin auto | 无宽度 left=0 宽=400
09 box-sizing 继承 | 父计算值=border-box 子计算值=content-box
10 滚动条 | scroll clientWidth=185 offsetWidth=200 hidden clientWidth=200
11 inline-block 间隙 | 间距=6
11b font-size:0 | 间距=0
12 min-width | rect宽=200 max-width rect宽=150
13 四种量法 | rect宽=160 offsetWidth=160 clientWidth=140 scrollWidth=140 计算width=100px
```

第 01、02 行和第 13 行是最该记住的：**同一个 `width: 100px`，两种模式量出来的盒子宽度差了 60px，而 `getComputedStyle().width` 两边都告诉你 100px。**

> 本文只讨论盒模型本身的行为，不做浏览器兼容性对比，也不涉及任何 CSS 框架的重置方案。

<!-- more -->

## 一、先把「四层账单」说白

一个块级盒子从里到外四层：

| 层 | 是什么 | 占布局空间吗 | 备注 |
| --- | --- | --- | --- |
| `content` | 内容区，放文字/子元素 | ✅ | `width` / `height` 默认指这一层 |
| `padding` | 内边距，内容与边框之间的留白 | ✅ | 背景默认会画到这一层 |
| `border` | 边框 | ✅ | 边框宽度也算进盒子 |
| `margin` | 外边距，盒子与其他盒子的距离 | ✅（但**不计入**盒子自身宽度） | 可以是负值 |

**记住一句：前两层 + 第三层构成「盒子本身」，第四层 margin 是盒子之外的空地。**

所以「这个盒子多宽」这个问题，必须先问清楚：**你问的是哪一层？**

## 二、盒模型有哪几种：标准盒模型、怪异盒模型与文档模式

这一节是学盒模型时最容易缺的一块——<strong>「盒模型有几种」和「文档处于什么模式」是两个不同维度的问题</strong>，混在一起就会得出「怪异模式就是 IE 盒模型」这种今天已经不成立的结论。

先把三个名词摆清楚：

| 名词 | 是什么 | 由谁决定 |
| --- | --- | --- |
| <strong>标准盒模型</strong>（W3C 盒模型） | `width` / `height` 只管 content，padding + border 往外加 | `box-sizing: content-box`（默认值） |
| <strong>怪异盒模型</strong>（IE 盒模型 / 传统盒模型） | `width` / `height` 含 padding + border，内容区被往里挤 | `box-sizing: border-box` |
| <strong>标准模式 / 怪异模式</strong> | 文档的<strong>解析模式</strong>，决定浏览器用哪套默认行为 | 有没有写对 `<!DOCTYPE>` |

### 1. 两种盒模型：差别就在「`width` 从哪一层算」

同一段声明 `width:100px; padding:20px; border:10px solid`，实测：

| 盒模型 | `box-sizing` | 盒子实际宽度 | `clientWidth` | 内容区宽度 |
| --- | --- | --- | --- | --- |
| 标准盒模型 | `content-box` | <strong>160</strong>（100 + 40 + 20） | 140 | 100 |
| 怪异盒模型 | `border-box` | <strong>100</strong> | 80 | <strong>40</strong>（100 − 40 − 20） |

`box-sizing` 就这两个有效值。<strong>`padding-box` 已经从规范里移除，浏览器不认</strong>——实测把 `box-sizing: padding-box` 写上去，计算值直接回落成 `content-box`，盒子宽度还是 160。

### 2. 标准模式 vs 怪异模式：由 DOCTYPE 决定

```bash
标准模式（有 DOCTYPE） | compatMode=CSS1Compat
怪异模式（无 DOCTYPE） | compatMode=BackCompat
```

- 写了 `<!DOCTYPE html>` → <strong>标准模式</strong>（`document.compatMode === 'CSS1Compat'`）
- 没写 DOCTYPE，或写了 IE6 时代那种老 DOCTYPE → <strong>怪异模式</strong>（`'BackCompat'`）

### 3. 关键结论：怪异模式 ≠ 怪异盒模型

这条最容易记错。实测同一个 `div`（不写 `box-sizing`）：

```bash
标准模式 | 不写box-sizing | 计算boxSizing=content-box rect宽=160
怪异模式 | 不写box-sizing | 计算boxSizing=content-box rect宽=160
```

<strong>现代浏览器进了怪异模式，普通元素默认仍然是标准盒模型（`content-box`），并不会退回 IE 盒模型。</strong>今天想拿到「怪异盒模型」，只能自己显式写 `box-sizing: border-box`。

那怪异模式到底「怪」在哪？实测抓到三条：

| 行为 | 标准模式 | 怪异模式 |
| --- | --- | --- |
| 无单位长度 `width: 100` | <strong>被忽略</strong>，div 吃满容器（800） | <strong>生效</strong>，div 宽 100 |
| 表格继承 `font-size` | 继承 body 的 20px | <strong>不继承</strong>，回到 16px |
| `div` 里只放 20×20 的 `img` | div 高 <strong>26</strong>（图片基线留了 6px） | div 高 <strong>20</strong>（没有间隙） |

还有一条容易漏掉：怪异模式下 <strong>UA 默认 `box-sizing` 也变了</strong>——`input` 和 `textarea` 从 `content-box` 变成 `border-box`。

### 4. 别忘了 UA 样式表里的例外

就算在标准模式下，也不是所有元素都默认 `content-box`。实测默认 `box-sizing`：

```bash
标准模式 | div=content-box p=content-box span=content-box a=content-box img=content-box input=content-box textarea=content-box fieldset=content-box video=content-box canvas=content-box legend=content-box button=border-box select=border-box table=border-box progress=border-box meter=border-box
```

也就是说 <strong>`button`、`select`、`table`、`progress`、`meter` 天生就是怪异盒模型</strong>，这是浏览器 UA 样式表写死的，不是你配的。所以「全局改成 `border-box`」这件事，对这几个元素其实没有变化。

### 小结：三个名词别再混

| 你想说的 | 准确说法 |
| --- | --- |
| 标准盒模型 | `box-sizing: content-box` |
| 怪异盒模型 / IE 盒模型 | `box-sizing: border-box` |
| 标准模式 / 怪异模式 | DOCTYPE 决定的文档解析模式，<strong>和盒模型种类不是一回事</strong> |
| 「怪异模式就是 IE 盒模型」 | ❌ 今天不成立，实测默认仍是 `content-box` |

## 三、`box-sizing`：决定 `width` 从哪一层算

同一段声明：

```css
width: 100px;
padding: 20px;
border: 10px solid #999;
```

两种盒模型实测结果：

| 盒模型 | 盒子实际宽度 | `clientWidth` | 内容区宽度 |
| --- | --- | --- | --- |
| `content-box`（默认） | **160**（100 + 40 + 20） | 140 | 100 |
| `border-box` | **100** | 80 | **40**（100 − 40 − 20） |

对应输出第 01、02 行。差别一句话：

- <strong>`content-box`</strong>：`width` 只管内容，padding 和 border <strong>往外加</strong>，盒子越加越大
- <strong>`border-box`</strong>：`width` 就是盒子（含 padding 和 border），内容区被<strong>往里挤</strong>

### 现场一的原因

```bash
03 100%+padding content-box | 子宽=440 父宽=400 溢出=40
04 100%+padding border-box  | 子宽=400 父宽=400 溢出=0
```

`width: 100%` + `padding: 20px` 在 `content-box` 下，子元素宽度 = 400 + 40 = **440**，溢出 40px；
换成 `border-box` 后正好 **400**，溢出 0。

### ⚠️ 一个必须单独拎出来的坑

```bash
01 content-box | ... 计算width=100px
02 border-box  | ... 计算width=100px
```

`getComputedStyle(el).width` 在两种模式下<strong>都返回 `100px`</strong>——它跟着 `box-sizing` 走，不是「内容区宽度」。

- `content-box` 下：100px 恰好等于内容区宽度
- `border-box` 下：内容区其实只有 **40px**，但它还是告诉你 100px

**所以千万别拿 `getComputedStyle().width` 当内容宽度用。** 想要内容宽度，用 `clientWidth` 减去左右 padding，或者用 `getBoundingClientRect()` 减掉 border 和 padding。

## 四、八条反直觉规则（全部实测）

### 1. 百分比 padding / margin 一律相对包含块的**宽度**

```bash
05 百分比 padding/margin | 父宽=400 paddingTop=40px paddingLeft=40px marginBottom=40px
```

父容器宽 400，子元素写 `padding-top: 10%`、`padding-left: 10%`、`margin-bottom: 10%`，三者算出来**全是 40px**。

**垂直方向的百分比也按宽度算**——这是 CSS 里最容易记错的一条。实际后果是：父容器一宽，垂直留白就跟着变大，响应式下会明显变形。

### 2. 行内元素的 `width` / `height` 布局无效，padding 也不撑行高

```bash
06 行内元素 | span rect宽=88 rect高=52 计算width=200px 计算height=100px 父行高=20
06b 对照普通行内 | span rect高=12 父高=20
```

给 `<span>` 写 `width: 200px; height: 100px; padding: 20px`：

- 布局**完全忽略** width/height：`rect宽=88`（文字宽 + 左右 padding）、`rect高=52`（文字高 + 上下 padding）
- 但 `getComputedStyle()` 会**照样回显** `200px` / `100px`——**声明值有值，不代表布局生效**
- 父容器高度仍是 **20**（第 06 行）——padding 画出来了，却**没有把行盒撑高**，上下 20px 直接压到相邻内容上

对照第 06b 行：普通行内文字 `rect高=12`、父高 20，说明行盒高度由 `line-height` 决定，不由行内盒子的 padding 决定。

**结论：行内元素不要用 padding 做布局。** 需要可控的盒子就改 `display: inline-block` / `flex` / `grid`。

### 3. `outline` 和 `box-shadow` 不占布局空间

```bash
07 不占空间 | 普通 offsetWidth=100 outline=100 box-shadow=100
```

三个元素 `width: 100px`，分别加 `outline: 10px`、`box-shadow: 0 0 0 10px`：`offsetWidth` **都是 100**。

它们只是「画在盒子外面」，不参与布局计算。所以用 `outline` 做调试描边不会弄乱布局——这也是它比 `border` 更适合调试的原因。

### 4. `margin: 0 auto` 居中需要显式宽度

```bash
08  margin auto | 有宽度 left=150 宽=100
08b margin auto | 无宽度 left=0   宽=400
```

- 有 `width: 100px` 时，左右 auto margin 平分剩余空间：`(400 − 100) / 2 = 150` ✓ 居中
- 没有宽度时，块级元素默认吃满容器（宽 400），auto margin 算出来是 0，`left = 0`——**根本不居中**

### 5. `box-sizing` 不继承

```bash
09 box-sizing 继承 | 父计算值=border-box 子计算值=content-box
```

父元素写 `box-sizing: border-box`，子元素的计算值仍然是 <strong>`content-box`</strong>。所以「全局改 border-box」必须写成通配符选择器，不能只写 `body`。

### 6. 滚动条会吃掉内容宽度

```bash
10 滚动条 | scroll clientWidth=185 offsetWidth=200 hidden clientWidth=200
```

同样是 `width: 200px`：

- `overflow: hidden` → `clientWidth = 200`
- `overflow: scroll` → `clientWidth = 185`，**15px 被滚动条吃掉**

这 15px 就是「内容区突然变窄、布局抖动」的元凶之一。

### 7. `inline-block` 之间有空白间隙

```bash
11  inline-block 间隙 | 间距=6
11b font-size:0       | 间距=0
```

两个 `inline-block` 之间因为 HTML 里的换行/空格，会多出 **6px** 间隙；给父容器加 `font-size: 0` 后间隙变成 **0**。

（更推荐的做法是用 flex + `gap`，从根上不产生空白间隙。）

### 8. `min-width` / `max-width` 优先于 `width`

```bash
12 min-width | rect宽=200 max-width rect宽=150
```

- `width: 50px` + `min-width: 200px` → 实际 **200**
- `width: 400px` + `max-width: 150px` → 实际 **150**

它们不是「补充」，是**覆盖**。

## 五、怎么量一个盒子（四种方式对照）

同一个 `content-box` 元素（`width:100; padding:20; border:10; overflow:auto`）：

```bash
13 四种量法 | rect宽=160 offsetWidth=160 clientWidth=140 scrollWidth=140 计算width=100px
```

| 方式 | 值 | 含什么 | 不含什么 |
| --- | --- | --- | --- |
| `getBoundingClientRect().width` | 160 | content + padding + border | margin；支持小数 |
| `offsetWidth` | 160 | content + padding + border | margin；**取整** |
| `clientWidth` | 140 | content + padding | border、滚动条 |
| `scrollWidth` | 140 | 内容实际宽度（含溢出） | 无溢出时等于 `clientWidth` |
| `getComputedStyle().width` | 100px | **跟着 `box-sizing` 走** | 不能当内容宽度 |

一句话记忆：<strong>`offsetWidth` 量的是「盒子本身」，`clientWidth` 量的是「盒子里面」，margin 永远不在这两个数里。</strong>

## 六、工程建议

1. <strong>全局统一 `border-box`</strong>：

   ```css
   *, *::before, *::after { box-sizing: border-box; }
   ```

   必须用通配符（因为 `box-sizing` 不继承）。好处：padding / border 不再把盒子撑大，`width: 100%` 不再溢出。

2. **慎用 `width: 100%` + padding**：`content-box` 下必然溢出（第 03 行）。要么改 `border-box`，要么用 `width: calc(100% - 40px)`。

3. **行内元素别用 padding 做布局**：padding 不撑行高（第 06 行）。要可控盒子就改 `inline-block` / `flex`。

4. **注意滚动条的 15px**：需要恒定占位时用 `overflow: scroll`（实测 200 → 185），避免内容忽宽忽窄。

5. **量宽度要选对 API**：想拿内容宽度用 `clientWidth - paddingLeft - paddingRight`，不要信 `getComputedStyle().width`。

6. **`min-width` / `max-width` 当兜底用**：它们会覆盖 `width`（第 12 行），别拿它们做主要尺寸来源。

## 七、面试怎么答

分三层说：

**第一层：四层 + 两种盒模型 + 两种文档模式。** 盒模型四层是 content、padding、border、margin；两种盒模型是标准盒模型（`content-box`，`width` 只管内容）和怪异盒模型（`border-box`，`width` 连 padding/border 一起算）；另外「标准模式 / 怪异模式」由 DOCTYPE 决定，和盒模型种类不是一回事——实测现代浏览器进了怪异模式，默认仍是 `content-box`。

**第二层：几条反直觉规则。** 百分比 padding/margin 一律按包含块**宽度**算（垂直方向也是）；行内元素的 width/height 布局无效、padding 不撑行高；`outline` / `box-shadow` 不占布局空间；`box-sizing` 不继承；`margin: 0 auto` 需要显式宽度；滚动条会吃掉内容宽度。

**第三层：为什么。** 默认 `content-box` 是历史包袱（早期 CSS 只有内容盒概念，`box-sizing` 是后来补的），而工程上几乎都全局改成 `border-box`——因为「我写 100px，它就应该是 100px」更符合直觉，`width: 100%` 也不会因为 padding 溢出。再补一句 `getComputedStyle().width` 跟着 `box-sizing` 走，不能当内容宽度，这一句通常能直接拉开差距。

## 相关阅读

- [BFC 白话拆解](/2026/120732911.html) —— 浮动塌陷、margin 穿透与两栏自适应的另一套解法
- [个人面试记录二](/2021/121522883.html) —— 其中有一节「盒子模型 box-sizing」的面试问答
- [头部固定、中间自适应白话拆解](/2026/120829517.html) —— 六种布局写法与它们各自的坑
- [前端性能优化](/2026/120611055.html) —— 读 `offsetWidth` / `clientWidth` 会触发强制同步布局
- [移动端浏览器兼容性问题与破解办法](/2026/120958532.html) —— `clientWidth` / `scrollWidth` 各自参照哪个视口

> 本文所有数值均来自本机真实运行（HeadlessChrome/158.0.0.0），探针脚本未入库。
> 第一节的 16 种情形来自一次运行（视口宽 764）；第二节的盒模型种类与怪异模式数据来自另一次运行，用两个真实文档（带 / 不带 DOCTYPE）分别加载。
> 复现时注意：用 `srcdoc` 的 iframe 测不出怪异模式——它会继承父文档的解析模式，必须用真实 URL 加载无 DOCTYPE 的文档才能拿到 `compatMode=BackCompat`。
> 未在其他浏览器上验证，故不给跨浏览器结论；未测背景绘制范围与耗时，故本文不涉及这两项。
