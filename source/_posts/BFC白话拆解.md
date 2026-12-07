---
title: BFC 白话拆解：它到底是什么、怎么触发、能解决哪三个问题
top: false
img: /medias/featureimages/22.jpg
toc: true
mathjax: false
summary: >-
  BFC 不是一条 CSS 属性，而是渲染引擎给一块区域画的「独立记账范围」：内部怎么排自己算，外面的浮动和 margin 进不来，里面的也漏不出去。
  本文用无头浏览器把 32 种情形逐条跑出真实布局数值，包括一条最容易记错的结论——BFC 拦得住父子 margin 穿透，却拦不住相邻兄弟的 margin 折叠。
tags:
  - CSS
  - 布局
  - 前端面试
  - 基础原理
categories:
  - 前端面试
abbrlink: 32911
date: 2026-12-09 16:00:00
updated: 2026-12-09 16:00:00
password:
---

**一句话结论：BFC（Block Formatting Context，块级格式化上下文）不是一条 CSS 属性，而是渲染引擎给一块区域画的「独立记账范围」——这块区域内部的布局自己算，外面的浮动和 margin 进不来，里面的东西也漏不出去。你没法直接「设置」它，只能用某些声明去「触发」它。它真正解决三件事：包含浮动、挡住父子 margin 穿透、做两栏自适应；而它拦不住相邻兄弟的 margin 折叠（这条实测过，很多人记反了）。**

先看三段最直觉的写法，它们几乎每个人都写过：

```html
<!-- 写法一：父元素高度塌成 0 -->
<div class="parent">
  <div class="child" style="float:left;width:100px;height:60px"></div>
</div>

<!-- 写法二：子元素的 margin 顶穿了父元素 -->
<div class="parent" style="background:#f5f5f5">
  <div class="child" style="height:20px;margin-top:30px"></div>
</div>

<!-- 写法三：两栏布局被浮动盖住 -->
<div class="wrap">
  <div class="left" style="float:left;width:100px;height:60px"></div>
  <div class="right" style="height:60px">文字文字文字</div>
</div>
```

结果分别是：父高变成 0、背景边框全不显示；子元素的 30px margin 把整个父元素一起往下推；右栏从 `left: 0` 开始、宽度吃满 400px，文字直接压在浮动下面。

它们错在哪？不是错在「CSS 写错了」，而是错在<strong>把浮动和 margin 当成了普通流里的东西，以为它们会老实待在容器内部</strong>。实际上普通文档流是「大通铺」——所有块级盒子排在一起，谁的 margin、谁的浮动都互相影响。

所以这一类布局事故，本质上都在回答同一个问题：**这块区域的布局，到底由谁负责记账。**

为了不把结论写成口号，我写了一个探针页面，用无头浏览器把 32 种情形逐条量了一遍。文中所有数字都来自同一次真实运行的 `getBoundingClientRect()`，没有一条是凭印象写的，包括一条我事先也想错的。跑出来的关键几行先摆在这里：

```bash
05 浮动塌陷        | 父高=0 子高=60
07 display:flow-root | 父高=60
03 父子塌陷        | 父 top=150 子 top=150 父高=20
04 父是 BFC        | 父 top=170 子 top=200 父高=50
02 BFC 阻止折叠    | 间距=20（第二个加了 overflow:hidden）
19 两个 BFC 兄弟   | 间距=20
```

最后两行是我最想让你记住的：<strong>给其中一个兄弟加 `overflow: hidden` 之后，间距还是 20</strong>；<strong>两个兄弟都是 BFC，间距依然是 20</strong>。也就是说「BFC 能阻止相邻兄弟 margin 折叠」这条流传很广的说法，实测是错的。它管的是父子，不是兄弟。

> 本文只讨论 BFC 本身的行为边界，不做浏览器兼容性对比，也不涉及任何 CSS 框架的实现细节。

<!-- more -->

## 一、先把「格式化上下文」说白

### 1. 一个记账范围的比喻

你可以把普通文档流想成一间<strong>大通铺</strong>：所有块级盒子都排在一起，谁的 margin、谁的浮动都互相影响。

而 BFC 相当于在这间大通铺里<strong>隔出一个单间</strong>：

- 单间<strong>里面</strong>怎么排，由单间自己算（垂直排列、相邻 margin 折叠）
- 单间<strong>外面</strong>的浮动和 margin <strong>进不来</strong>
- 单间<strong>里面</strong>的浮动和 margin <strong>漏不出去</strong>

### 2. 三条内部规则

| 规则 | 含义 | 对应实测 |
| --- | --- | --- |
| 垂直排列 + 相邻 margin 折叠 | 内部块级盒子从上到下排，相邻的上下 margin 会合并成一个 | 第 01、10 行 |
| 计算高度时包含浮动 | 浮动子元素也参与父容器的高度计算 | 第 05 → 06、07 行 |
| 边界隔离 | 内部不泄漏到外部，外部也不影响内部 | 第 03 → 04、08 → 09 行 |

### 3. 最关键的一句

> <strong>BFC 是渲染结果，不是 CSS 属性。</strong>

你写不出 `bfc: true` 这种东西。你能做的是<strong>用某些声明去触发它</strong>——写完这些声明之后，渲染引擎才会把这个盒子当成一个独立记账范围。

### 4. 完整探针输出（32 种情形）

后面每一节都会引用这里的行号：

```bash
ENV | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) HeadlessChrome/158.0.0.0 Safari/537.36
ENV | 视口宽=764
01 相邻兄弟折叠 | 间距=20（两个 20px margin）
02 BFC 阻止折叠 | 间距=20（第二个加了 overflow:hidden）
03 父子塌陷 | 父 top=150 子 top=150 父高=20
04 父是 BFC | 父 top=170 子 top=200 父高=50
05 浮动塌陷 | 父高=0 子高=60
06 overflow:hidden | 父高=60
07 display:flow-root | 父高=60
07b clearfix::after | 父高=60
08 未隔离 | 右栏 left=0 宽=400 左浮动宽=100
09 右栏是 BFC | 右栏 left=100 宽=300
10 BFC 内部仍折叠 | 间距=20
11 flex 容器内 | 间距=40
12 overflow:hidden 裁剪 | clientHeight=40 scrollHeight=120 overflow=hidden
13 flow-root 不裁剪 | clientHeight=40 scrollHeight=120 overflow=visible
14 矩阵 overflow:visible     | 父高=0 | 塌陷(子top-父top=0)
14 矩阵 overflow:hidden      | 包含浮动 | 不塌陷
14 矩阵 overflow:auto        | 包含浮动 | 不塌陷
14 矩阵 overflow:scroll      | 父高=75 | 不塌陷
14 矩阵 display:flow-root    | 包含浮动 | 不塌陷
14 矩阵 display:inline-block | 包含浮动 | 不塌陷
14 矩阵 float:left           | 包含浮动 | 不塌陷
14 矩阵 position:absolute    | 包含浮动 | 不塌陷
14 矩阵 display:flex         | 包含浮动 | 不塌陷
14 矩阵 display:grid         | 包含浮动 | 不塌陷
14 矩阵 contain:layout       | 包含浮动 | 不塌陷
```

第二组补测，专门用来验证「怎么才能真的阻止相邻兄弟折叠」：

```bash
15 包进 BFC 容器 | 第一段底到容器顶=20 容器顶到子顶=20 视觉总间距=40
16 父加 border-top | 子top-父top=31 父高=51
17 父加 padding-top | 子top-父top=31 父高=51
18 BFC 内部 | 子1顶-父顶=30 子2顶-子1底=30 父高=100
19 两个 BFC 兄弟 | 间距=20
20 空 BFC 分隔 | 第一段底到分隔顶=20 分隔顶到第二段顶=20 视觉总间距=40
```

### 5. 本节速查

| 问题 | 答案 |
| --- | --- |
| BFC 是什么 | 渲染引擎给一块区域画的独立记账范围 |
| BFC 是 CSS 属性吗 | 不是，是渲染结果，只能用声明触发 |
| 单间内部怎么排 | 自己算：垂直排列 + 相邻 margin 折叠 |
| 边界规则 | 外面的进不来，里面的漏不出去 |
| 三条内部规则 | 垂直排列折叠、高度含浮动、边界隔离 |
| 探针环境 | HeadlessChrome 158.0.0.0，视口宽 764，32 种情形 |

## 二、怎么触发（实测矩阵）

### 1. 11 种声明逐个量

我把 11 种常见声明逐个套到容器上，分别量两件事：<strong>能不能包含浮动</strong>（父高是否等于浮动的 60）、<strong>能不能挡住父子 margin 穿透</strong>（子 top 减父 top 是否等于 30）。

| 声明 | 包含浮动 | 挡住父子穿透 | 备注 |
| --- | --- | --- | --- |
| `overflow: visible`（默认） | ❌ 父高=0 | ❌ 塌陷 | <strong>不触发 BFC</strong> |
| `overflow: hidden` | ✅ | ✅ | 会裁剪溢出内容 |
| `overflow: auto` | ✅ | ✅ | 内容溢出时出滚动条 |
| `overflow: scroll` | ✅ 父高=75 | ✅ | 恒定出滚动条，父高 = 60 + 15 的滚动条占位 |
| `display: flow-root` | ✅ | ✅ | <strong>无副作用，推荐</strong> |
| `display: inline-block` | ✅ | ✅ | 变成行内块，基线与空白间隙要注意 |
| `float: left` | ✅ | ✅ | 脱离文档流 |
| `position: absolute` | ✅ | ✅ | 脱离文档流，定位基准变了 |
| `display: flex` | ✅ | ✅ | 建立的是 flex 格式化上下文，效果同样隔离 |
| `display: grid` | ✅ | ✅ | 同上 |
| `contain: layout` | ✅ | ✅ | 现代方案，布局隔离 |

### 2. 两点要读准

- <strong>`overflow: visible` 是唯一的反例</strong>——它是默认值，不触发 BFC。所以「什么都不写」就是没有 BFC。
- 严格来说 `display: flex` / `grid` 建立的是<strong>各自的格式化上下文</strong>（flex formatting context / grid formatting context），不是 BFC；但从「包含浮动 + 边界隔离」这两个效果看，它们和 BFC 一样，所以工程上可以同等对待。面试里把「flex item 才是 BFC、父容器不是」这类说法说死之前，最好先自己量一遍。

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| 默认值触发 BFC 吗 | 不触发，`overflow: visible` 是唯一反例 |
| 首选哪个声明 | `display: flow-root`（无副作用） |
| `overflow: hidden` 有什么代价 | 会裁剪溢出内容 |
| `overflow: scroll` 实测父高 | 75（60 + 15 滚动条占位） |
| flex / grid 算 BFC 吗 | 严格说不是，但效果同样隔离 |
| 一共量了几种声明 | 11 种 |

## 三、它解决的三个问题（逐个带实测）

### 1. 包含浮动，治好高度塌陷

```bash
05 浮动塌陷       | 父高=0  子高=60
06 overflow:hidden | 父高=60
07 display:flow-root | 父高=60
07b clearfix::after | 父高=60
```

父容器里只有浮动子元素时，父高是 <strong>0</strong>（第 05 行）；加上 `overflow: hidden` 或 `display: flow-root` 之后，父高变成 <strong>60</strong>（第 06、07 行）——浮动被算进了父容器的高度。

### 2. 挡住父子 margin 穿透

```bash
03 父子塌陷 | 父 top=150 子 top=150 父高=20
04 父是 BFC | 父 top=170 子 top=200 父高=50
```

- 第 03 行：子 `margin-top: 30px` 穿透了父，父和子的 `top` <strong>完全相同</strong>（都是 150），父高只有 20
- 第 04 行：父是 BFC 之后，子 top − 父 top = <strong>30</strong>，margin 留在容器内部；父高变成 <strong>50</strong>（20 内容 + 30 margin）

顺带一提，<strong>不用 BFC 也能挡住</strong>：

```bash
16 父加 border-top | 子top-父top=31 父高=51
17 父加 padding-top | 子top-父top=31 父高=51
```

给父加 `border-top: 1px` 或 `padding-top: 1px`，子的 margin 同样穿不出去（1 + 30 = 31）。这是最省事的写法，代价是父容器多了 1px。

### 3. 做两栏自适应

```bash
08 未隔离      | 右栏 left=0   宽=400  左浮动宽=100
09 右栏是 BFC  | 右栏 left=100 宽=300
```

右栏不是 BFC 时，它从 `left: 0` 开始、宽度吃满 400px，<strong>整块压在浮动下面</strong>（第 08 行）。给右栏加 `overflow: hidden` 之后，它自动让出浮动占的 100px：`left: 100`、宽度 `300`（第 09 行）。

这就是「左固定、右自适应」最经典的无 flex 写法。

### 4. 本节速查

| 问题 | 答案 |
| --- | --- |
| 高度塌陷怎么治 | 触发 BFC，父高从 0 变 60 |
| 父子 margin 穿透怎么治 | 父触发 BFC，或父加 1px border/padding |
| 两栏自适应怎么做 | 右栏触发 BFC，自动让出浮动宽度 |
| 右栏是 BFC 后宽多少 | 实测 left=100、宽=300 |
| 加 1px border 的实测 | 子 top − 父 top = 31，父高 51 |

## 四、它拦不住的事（最容易记错的地方）

### 1. ❌ BFC 拦不住相邻兄弟的 margin 折叠

流传很广的说法是「给其中一个兄弟加 `overflow: hidden` 就能阻止折叠」。<strong>实测不行</strong>：

```bash
01 相邻兄弟折叠   | 间距=20（两个 20px margin）
02 BFC 阻止折叠   | 间距=20（第二个加了 overflow:hidden）
19 两个 BFC 兄弟  | 间距=20
```

- 第 01 行：两个兄弟各 20px margin，折叠后间距 20
- 第 02 行：<strong>第二个兄弟已经是 BFC</strong>，间距还是 20
- 第 19 行：<strong>两个兄弟都是 BFC</strong>，间距依然是 20

原因在规范里写得很清楚：BFC 元素「不与它的<strong>在流子元素</strong>折叠」，管的是<strong>父子</strong>关系；相邻兄弟之间的折叠只有浮动、绝对定位这类<strong>脱离文档流</strong>的盒子才不会发生。<strong>BFC 本身还在文档流里，所以照样折叠。</strong>

### 2. ❌ BFC 内部的相邻 margin 照样折叠

```bash
10 BFC 内部仍折叠 | 间距=20
18 BFC 内部 | 子1顶-父顶=30 子2顶-子1底=30 父高=100
```

BFC 只隔离内外，<strong>不改变内部规则</strong>（第一节的三条内部规则里，第一条就是「相邻 margin 折叠」）。第 18 行还能看出另一件事：父高 = 30 + 20 + 30 + 20 = <strong>100</strong>，两个 margin 都在容器内部被正确计算了。

### 3. ✅ 真正能阻止相邻兄弟折叠的三种做法

```bash
15 包进 BFC 容器 | 第一段底到容器顶=20 容器顶到子顶=20 视觉总间距=40
20 空 BFC 分隔   | 第一段底到分隔顶=20 分隔顶到第二段顶=20 视觉总间距=40
11 flex 容器内   | 间距=40
```

- <strong>把其中一个兄弟包进一个 BFC 容器</strong>（第 15 行）：它的 margin 被关在容器里，视觉总间距变成 <strong>40</strong>
- <strong>在两个兄弟之间插一个空的 BFC 元素</strong>（第 20 行）：`display: flow-root; height: 0`，同样得到 <strong>40</strong>
- <strong>把父容器改成 flex / grid</strong>（第 11 行）：flex 容器内相邻 margin 不折叠，间距 <strong>40</strong>

三种都能用，工程上我更推荐第三种——用 flex/grid 布局，而不是为了凑 40px 去插一个空 div。

### 4. 本节速查

| 问题 | 答案 |
| --- | --- |
| BFC 能阻止兄弟 margin 折叠吗 | 不能，实测第 02、19 行都是 20 |
| 它管的是什么关系 | 父子（在流子元素），不是兄弟 |
| BFC 内部还会折叠吗 | 会，第 10、18 行 |
| 真正能阻止的三种做法 | 包进 BFC 容器 / 插空 BFC 分隔 / 父容器改 flex 或 grid |
| 三种做法的实测间距 | 都是 40 |
| 工程上推荐哪种 | 父容器改 flex / grid |

## 五、触发方式的副作用对比（该选哪个）

### 1. 对照表

| 写法 | 包含浮动 | 挡穿透 | 副作用 | 建议 |
| --- | --- | --- | --- | --- |
| `display: flow-root` | ✅ | ✅ | <strong>没有</strong> | ✅ 首选 |
| `overflow: hidden` | ✅ | ✅ | <strong>会裁剪溢出内容</strong> | 只在你本来就想裁剪时用 |
| `overflow: auto` | ✅ | ✅ | 内容溢出时出滚动条 | 需要滚动容器时用 |
| `overflow: scroll` | ✅ | ✅ | 恒定出滚动条（实测父高 60 → 75） | 很少用 |
| `float: left` | ✅ | ✅ | 脱离文档流，父容器高度/宽度都要重新算 | 不推荐 |
| `position: absolute` | ✅ | ✅ | 脱离文档流 + 定位基准改变 | 不推荐 |
| `display: inline-block` | ✅ | ✅ | 变成行内块，有基线和空白间隙问题 | 不推荐 |
| `contain: layout` | ✅ | ✅ | 现代浏览器才支持 | 视项目而定 |

### 2. 「裁剪」这一条实测过

```bash
12 overflow:hidden 裁剪 | clientHeight=40 scrollHeight=120 overflow=hidden
13 flow-root 不裁剪    | clientHeight=40 scrollHeight=120 overflow=visible
```

同样是「容器高 40、内容高 120」：

- `overflow: hidden` 的容器 `overflow` 计算值是 `hidden`，<strong>超出部分被裁掉</strong>
- `display: flow-root` 的容器 `overflow` 计算值是 `visible`，<strong>超出部分照常显示</strong>

所以用 `overflow: hidden` 触发 BFC 时一定要想清楚：<strong>你是不是真的想裁掉溢出的内容</strong>（比如下拉菜单、tooltip、绝对定位的角标）。

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| 首选写法 | `display: flow-root`，零副作用 |
| `overflow: hidden` 的副作用 | 裁剪溢出内容 |
| `overflow: scroll` 的副作用 | 恒定滚动条，父高 60 → 75 |
| flow-root 会裁剪吗 | 不会，`overflow` 计算值是 `visible` |
| 哪些写法不推荐 | `float`、`position: absolute`、`inline-block` |

## 六、clearfix 还要不要写

### 1. 传统写法与实测

```css
.clearfix::after {
  content: '';
  display: block;
  clear: both;
}
```

实测它和 `flow-root` 效果一样：

```bash
07  display:flow-root | 父高=60
07b clearfix::after   | 父高=60
```

### 2. 但两者性质不同

- `clearfix` 是<strong>补丁</strong>：在容器末尾插一个看不见的块去「撑住」高度，容器本身还是普通流
- `flow-root` 是<strong>声明</strong>：直接让容器变成独立记账范围

结论：<strong>新项目用 `display: flow-root`；老项目为了兼容或已有约定，继续用 clearfix 也没问题</strong>，关键是团队里别混着来。

### 3. 本节速查

| 问题 | 答案 |
| --- | --- |
| clearfix 实测有效吗 | 有效，父高 60，和 flow-root 一样 |
| 两者性质差别 | clearfix 是补丁，flow-root 是声明 |
| 新项目用哪个 | `display: flow-root` |
| 老项目呢 | 继续 clearfix 可以，别混用 |

## 七、常见误区清单

### 1. 六条误区逐条实测

| 误区 | 实测结论 |
| --- | --- |
| 「BFC 能阻止相邻兄弟 margin 折叠」 | ❌ 不能（第 01、02、19 行都是 20） |
| 「`overflow: hidden` 就是 BFC」 | ❌ 它是<strong>触发条件</strong>，BFC 是渲染结果 |
| 「BFC 内部不会发生 margin 折叠」 | ❌ 内部照样折叠（第 10、18 行） |
| 「flex 容器不是 BFC，所以不隔离」 | ❌ flex/grid 同样包含浮动、挡住穿透（第 14 行矩阵） |
| 「清浮动就随便用 `overflow: hidden`」 | ❌ 会裁剪溢出内容（第 12 行） |
| 「父元素加了 BFC 就不会有 margin 穿透」 | ✅ 这条是对的（第 03 → 04 行） |

### 2. 本节速查

| 问题 | 答案 |
| --- | --- |
| 最常见的错误说法 | BFC 能阻止兄弟 margin 折叠 |
| 第二常见的 | `overflow: hidden` 就是 BFC |
| 哪条误区是对的 | 父元素加 BFC 能挡住父子穿透 |
| 一共几条误区 | 6 条，5 错 1 对 |

## 八、工程建议

### 1. 五条规矩

1. <strong>默认用 `display: flow-root`</strong>：想清楚意图、零副作用，一行声明搞定。
2. <strong>需要裁剪时才用 `overflow: hidden`</strong>：先问自己「溢出内容被裁掉可以接受吗」。
3. <strong>两栏布局优先用 flex / grid</strong>：`overflow: hidden` 做自适应是兼容写法，不是首选。
4. <strong>别为了凑间距插空 div</strong>：第 20 行那种「空 BFC 分隔」能跑，但代码会越来越难读；用 flex 的 `gap` 或容器 padding 更干净。
5. <strong>团队统一约定</strong>：clearfix 和 flow-root 选一个写进规范，避免同一个仓库里两种都有。

### 2. 本节速查

| 问题 | 答案 |
| --- | --- |
| 默认写法 | `display: flow-root` |
| 什么时候用 `overflow: hidden` | 本来就想裁剪溢出内容时 |
| 两栏布局首选 | flex / grid，不是 BFC |
| 能插空 div 凑间距吗 | 能跑但别用，用 `gap` 或 padding |
| 团队约定 | clearfix 与 flow-root 选一个 |

## 九、高频追问

**Q1：BFC 到底是什么？为什么不能直接设置？**

它是渲染引擎给一块区域画的「独立记账范围」。你写不出 `bfc: true`，因为它不是一个属性，而是某些声明生效后的<strong>渲染结果</strong>——你只能触发它。

**Q2：为什么 `overflow: visible` 是唯一不触发的？**

因为它是默认值。如果默认值也触发 BFC，那「什么都不写」就等于到处是单间，文档流会整体失效。所以规范把默认值排除在外。

**Q3：`display: flow-root` 和 `overflow: hidden` 该选哪个？**

优先 `flow-root`：它零副作用，实测 `overflow` 计算值仍是 `visible`，不裁剪内容。`overflow: hidden` 唯一的优势是兼容老浏览器，代价是会把溢出内容裁掉（下拉菜单、tooltip 会直接消失）。

**Q4：为什么 BFC 拦不住兄弟 margin 折叠？**

因为规范写的是 BFC 元素「不与它的<strong>在流子元素</strong>折叠」，管的是父子关系。相邻兄弟之间的折叠，只有浮动、绝对定位这类<strong>脱离文档流</strong>的盒子才不会发生。BFC 本身还在文档流里，所以照样折叠。

**Q5：那到底怎么才能阻止兄弟折叠？**

实测三种都行：把其中一个兄弟包进 BFC 容器（第 15 行）、在中间插一个空的 BFC 元素（第 20 行）、把父容器改成 flex/grid（第 11 行）。三者实测间距都是 40。工程上推荐第三种。

**Q6：flex / grid 容器算不算 BFC？**

严格说不是——它们建立的是各自的格式化上下文。但从「包含浮动 + 挡住父子穿透」这两个效果看，实测和 BFC 完全一样（第 14 行矩阵），所以工程上可以同等对待。

**Q7：clearfix 和 flow-root 有什么区别？**

效果一样（实测父高都是 60），性质不同：clearfix 是补丁，在容器末尾插一个看不见的块撑住高度，容器本身还是普通流；flow-root 是声明，直接让容器变成独立记账范围。

**Q8：BFC 能解决浮动导致的文字环绕吗？**

不能。BFC 解决的是「盒子被浮动盖住」和「父高塌陷」。文字环绕是浮动本身的特性，BFC 只会让整块内容让开浮动，文字不会贴着浮动排。

**Q9：两栏自适应用 BFC 还是 flex？**

用 flex。BFC 写法（给右栏加 `overflow: hidden`）是兼容老浏览器的经典做法，实测能拿到 `left: 100 / 宽 300`，但语义不清、还带裁剪副作用。flex 一行 `gap` 就完事。

**Q10：`contain: layout` 和 BFC 是什么关系？**

`contain: layout` 是现代的布局隔离方案，实测同样包含浮动、挡住穿透（第 14 行矩阵）。它比 BFC 更强（还承诺了性能上的隔离），但依赖现代浏览器支持，老项目要谨慎。

## 十、30 秒速答模板

**「说一下 BFC」按这四层答，每层一句：**

1. **它是什么**：块级格式化上下文，是渲染引擎给一块区域画的独立记账范围；它不是属性，是渲染结果，只能用声明触发。
2. **怎么触发**：首选 `display: flow-root`（零副作用），然后是 `overflow` 非 `visible`、`float`、`position: absolute`、`display: inline-block`、flex/grid 容器、`contain: layout`；补一句 `overflow: visible` 是默认值、不触发。
3. **解决什么**：包含浮动（治高度塌陷，实测父高 0 → 60）、挡住父子 margin 穿透（实测子 top − 父 top 从 0 变 30）、做两栏自适应（右栏让出浮动宽度，实测 left=100 宽=300）。
4. **不解决什么**：相邻兄弟 margin 折叠——BFC 元素本身还在文档流里，兄弟之间照样折叠（实测第 02、19 行都是 20）；要阻止得包进 BFC 容器、插空 BFC 分隔，或把父容器改成 flex/grid。

**如果只能说一句话：** BFC 管的是父子隔离，不是兄弟隔离——记住这一句，80% 的 BFC 题都不会答错。

## 写在最后

我按你现在处在哪个阶段给建议，别一上来就背 11 种触发条件。

| 你的情况 | 先做什么 | 暂时别管 |
| --- | --- | --- |
| 刚遇到高度塌陷 | 直接上 `display: flow-root`，一行搞定 | 11 种触发条件 |
| 在改老项目 | 沿用 clearfix，别混用两种写法 | `contain: layout` |
| 在排查 margin 穿透 | 先分清是父子还是兄弟，再决定用不用 BFC | 触发矩阵 |
| 在做两栏布局 | 用 flex + `gap` | BFC 写法 |
| 在准备面试 | 第四节那条「管父子不管兄弟」+ 第五节的副作用表 | 逐条背 32 行输出 |

两个我认为最值得带走的东西，不是结论，是习惯：

| 习惯 | 这次救了我几次 |
| --- | --- |
| 结论先跑一遍再写 | 想错一次：以为 BFC 能阻止兄弟 margin 折叠，实测第 02、19 行都是 20 |
| 把「流传很广的说法」当成待验证项 | 「`overflow: hidden` 就是 BFC」「BFC 能阻止折叠」两条都是错的 |

第一条这次特别明显：动笔前我原本打算写「BFC 能解决 margin 折叠问题」，跑完第 02、19 行才发现——给第二个兄弟加 `overflow: hidden` 之后间距还是 20，两个兄弟都是 BFC 也还是 20。<strong>一个没跑过的结论，比没有结论更危险</strong>，因为它会让你在排查时直接排除正确方向。

## 相关阅读

- [2026 年春前端面试（一）](/2026/120416877.html) —— 其中有一节专门讲 BFC 的面试答法
- [头部固定、中间自适应白话拆解](/2026/120829517.html) —— 六种布局写法与它们各自的坑
- [个人面试记录二](/2021/121522883.html) —— 盒子塌陷的原因与解决方式
- [JSON.parse(JSON.stringify(obj)) 深拷贝白话拆解](/2026/120918621.html) —— 另一篇「逐条跑给你看」的拆解

> 本文所有数值均来自本机一次真实运行（HeadlessChrome/158.0.0.0，视口宽 764），探针脚本未入库。
> 未在其他浏览器上验证，故不给跨浏览器结论；未测耗时，故不给性能数字。
