---
title: Flex 布局的属性
top: false
img: /medias/featureimages/5.jpg
toc: true
mathjax: false
summary: >-
  Flex 面试完整版：容器 7 个属性 + 项目 6 个属性一次列全，讲清 flex:1 / flex:auto / flex:initial /
  flex:none 各自展开成什么、为什么 flex:1 是平分而 flex:auto 不平分，附上 flex-shrink
  的加权收缩公式、min-width:auto 导致子项撑破容器这个必踩坑，以及 IE11 的兼容处理。
tags:
  - 前端面试
  - CSS
  - 布局
categories:
  - 前端面试
abbrlink: 37412
date: 2026-12-04 13:30:00
updated: 2026-12-04 13:30:00
password:
---

**一句话：Flex 的属性分两组——设在容器上的（`flex-direction`、`flex-wrap`、`flow`、`justify-content`、`align-items`、`align-content`、`gap`）和设在子项上的（`order`、`flex-grow`、`flex-shrink`、`flex-basis`、`flex`、`align-self`）。容器决定“轴线怎么摆、怎么对齐”，子项决定“自己怎么伸缩”。**

面试问这题，第一层是“背属性名”，第二层是 `flex: 1` 到底等于什么，第三层才是真正区分人的：**为什么 `flex:1` 平分而 `flex:auto` 不平分**、**为什么子项加了一堆收缩属性还是撑破了容器**。大多数人停在第一层，所以这题答不全。

> 先纠正一处常见口误：`align-content` 不是“设置侧轴上的<strong>所有</strong>子元素排列方式”，`align-items` 也不只是“子元素自己的排列方式”。准确说法是——<strong>`align-items` 管单行内每个 item 在交叉轴上怎么放；`align-content` 管“多行”这个整体在交叉轴上怎么分布，只有一行时它完全不生效。</strong>

<!-- more -->

## 一、容器上的属性（7 个）

| 属性 | 作用 | 常用值 | 默认值 |
| ---- | ---- | ---- | ---- |
| `display` | 开启 Flex | `flex`（块级） / `inline-flex`（行内） | — |
| `flex-direction` | **主轴方向** | `row` / `column` / `row-reverse` / `column-reverse` | `row` |
| `flex-wrap` | 是否换行 | `nowrap` / `wrap` / `wrap-reverse` | `nowrap` |
| `flex-flow` | 上面两个的简写 | `row wrap` | `row nowrap` |
| `justify-content` | **主轴**上的对齐与分配 | `flex-start` / `flex-end` / `center` / `space-between` / `space-around` / `space-evenly` | `flex-start` |
| `align-items` | 交叉轴上**单个 item** 的对齐 | `stretch` / `flex-start` / `flex-end` / `center` / `baseline` | `stretch` |
| `align-content` | 交叉轴上**多行整体**的分布 | `stretch` / `flex-start` / `flex-end` / `center` / `space-between` / `space-around` / `space-evenly` | `stretch` |
| `gap` / `row-gap` / `column-gap` | 行列间距（不用再加 margin） | 长度，如 `16px` / `12px 20px` | `normal`(0) |

三个必须记住的点：

**1）主轴决定一切语义。** `flex-direction: column` 之后，`justify-content` 变成管**垂直**方向、`align-items` 管**水平**方向。很多人写竖向导航时“怎么 justify 都不生效”，就是因为还在按横向的直觉理解它——它俩管的永远是“主轴/交叉轴”，不是“水平/垂直”。

**2）`flex-wrap` 默认是 `nowrap`。** 这意味着容器放不下时，**浏览器不会换行，而是压缩子项**（`flex-shrink` 生效）。这是“我没设宽度为什么元素被压扁了”的直接答案。

**3）`align-content` 在单行下是死属性。** 只有 `flex-wrap: wrap` 且实际产生了多行时它才有意义；同理，`flex-wrap: nowrap` 时写 `align-content` 一点反应都没有。

```css
.box {
  display: flex;
  flex-direction: column;   /* 主轴竖直 */
  justify-content: center;  /* 于是这里管的是竖直居中 */
  align-items: center;      /* 这里管的是水平居中 */
  gap: 16px;                /* 行间距，替代 .item + .item { margin-top } */
}
```

## 二、子项（flex item）上的属性（6 个）

| 属性 | 作用 | 常用值 | 默认值 |
| ---- | ---- | ---- | ---- |
| `order` | 排列顺序（只改视觉顺序） | 任意整数，可为负 | `0` |
| `flex-grow` | 有剩余空间时**放大**的权重 | 非负数 | `0` |
| `flex-shrink` | 空间不足时**收缩**的权重 | 非负数 | `1` |
| `flex-basis` | 放大/收缩前的**基准尺寸** | `auto` / `content` / 长度 / 百分比 | `auto` |
| `flex` | 上面三个的简写 | `1` / `auto` / `initial` / `none` / `0 1 auto` | `0 1 auto` |
| `align-self` | 覆盖容器的 `align-items` | `auto` + `align-items` 的所有值 | `auto` |

```css
.item { order: -1; }              /* 排到最前面，不动 DOM */
.item { flex-grow: 2; }           /* 剩余空间里拿 2 份 */
.item { flex-shrink: 0; }         /* 打死也不缩小（固定宽度列常用） */
.item { align-self: flex-end; }   /* 只有自己贴底 */
```

关于 `order` 有一个可访问性提醒：**它只改变视觉顺序，键盘 Tab 的焦点顺序仍按 DOM 走**，屏幕阅读器的朗读顺序也可能与画面不一致。所以“把按钮用 `order` 挪到最左边”这种写法，视觉上没问题，交互上会给键盘用户造成焦点跳跃——真正重要的顺序请改 DOM。

## 三、`flex` 简写的四种写法（这题的重点）

`flex` 是 `flex-grow flex-shrink flex-basis` 的简写，而浏览器给了几个“预设档位”：

| 写法 | 等价于 | 行为 |
| ---- | ---- | ---- |
| 不写 / `flex: initial` | `0 1 auto` | **默认**：不放大、放不下就缩、以自己原本宽度为基准 |
| `flex: 1` | `1 1 0%` | 有空间就放大、不够就缩、**基准是 0**，所以各项**平分** |
| `flex: auto` | `1 1 auto` | 有空间就放大、不够就缩、**基准是内容宽度**，所以**不平分** |
| `flex: none` | `0 0 auto` | 完全刚性：不放大不缩小，就是内容多宽占多宽 |
| `flex: 0` | `0 1 0%` | 起点 0，不主动放大，但会被压缩到 0（很危险，容易消失） |

### 为什么 `flex:1` 平分、`flex:auto` 不平分？

差别<strong>只在第三个值 `flex-basis`</strong>，其余两个完全一样：

- `flex: 1` → `basis: 0%`。每个 item 的“起跑线”都是 0，于是**整行容器宽度全都算作剩余空间**，再按 `grow` 权重分。三个 item 都是 `flex:1` 时，各分 1/3，跟内容多少毫无关系 → **平分**。
- `flex: auto` → `basis: auto`。每个 item 先按**自身内容**占好位置，剩下的那点空间才拿去按 `grow` 分。内容宽的起点就宽 → **不平分**（只有内容一样时才恰好等宽）。

```html
<div class="row flex1"><span>短</span><span>中等长度文本</span><span>非常非常长的一段文本内容</span></div>
<div class="row flexauto"><span>短</span><span>中等长度文本</span><span>非常非常长的一段文本内容</span></div>
```

```css
.row { display: flex; width: 600px; }
.row span { border: 1px solid #999; }

.flex1 span   { flex: 1; }      /* 200px / 200px / 200px —— 完全等宽 */
.flexauto span { flex: auto; }  /* 内容多的更宽，剩下的空间才均分 */
```

实际项目里的选法：**“几个区块要等分” → `flex: 1`；“一侧固定一侧吃掉剩余” → `flex: auto` 或 `flex: 1 1 auto`。** 想让固定列不被压扁再加 `flex-shrink: 0`。

> 一个容易忽略的细节：`flex: 1` 的基准是 <strong>`0%`</strong>（百分比），不是 `0`（无单位）。规范如此，浏览器 DevTools 里也显示 `flex-basis: 0%`。带 `%` 时它需要参照容器宽度参与解析，而 `0` 是绝对零——在极老版本 WebKit 上这个差别会影响 `min-width: auto` 的计算。所以稳妥写法是显式写全：`flex: 1 1 0%`。

## 四、面试真正的分水岭：几个“我明明设了却不生效”

**Q1：`flex-basis` 和 `width` 有什么区别？谁是优先级？**

`flex-basis` 是“<strong>主轴</strong>上的基准尺寸”，`width` 是“<strong>水平</strong>方向尺寸”——主轴是 `column` 时，`flex-basis` 对应的其实是高度。优先级上：<strong>`flex-basis` 有具体数值时会盖过 `width`；只有 `flex-basis: auto` 才回退去取 `width`</strong>。

```css
.a { flex-basis: 300px; width: 100px; }  /* 按 300 起算，width 被忽略 */
.b { flex-basis: auto;   width: 100px; } /* 按 100 起算 */
```

**Q2：`flex: 1` 和 `width: 100%` 有什么区别？**

`width: 100%` 是**死值**——兄弟元素也要 100% 时就会溢出/被压缩，且它不参与“剩余空间分配”这套算法。`flex: 1` 表达的是“**把剩余空间给我一份**”，天然能和别项的 `grow` 权重共存，也和 `gap`、`margin` 一起被算进剩余空间。自适应列一律推荐 `flex: 1`。

**Q3：子项为什么撑破了容器？（Flex 第一大坑）**

Flex 子项有一个<strong>隐藏的默认值 `min-width: auto`</strong>（规范叫 automatic minimum size）。它的含义是：<strong>即使你写了 `flex-shrink: 1`，item 也不能收缩到比“内容的最小宽度”更小</strong>。一段没有空格的长英文、一个 `white-space: nowrap` 的溢出文本、一张超宽的表格，都会把整个容器顶开。

```css
/* 三栏里中间那栏内容过长，导致整体横向溢出 */
.main { flex: 1; min-width: 0; }   /* 一行解决 */
/* 或者 */
.main { flex: 1; overflow: hidden; }  /* overflow 非 visible 同样解除 auto 最小尺寸 */
```

同理，竖向布局（`flex-direction: column`）里出现内容溢出，解法是给子项 <strong>`min-height: 0`</strong>。“文本超长显示省略号”在 Flex 里不生效，八成就是少了 `min-width: 0`：

```css
.row { display: flex; }
.row .txt { flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
```

**Q4：`flex-shrink` 是 1，两个 item 就各缩一半吗？**

**不是。** 收缩量按 **`flex-shrink × flex-basis`** 加权，而不是只按 `flex-shrink`。基准尺寸大的那个，缩得更多。

```css
.wrap { display: flex; width: 300px; }   /* 内容总和 400 → 溢出 100 */
.wrap div { flex-shrink: 1; }            /* 两个收缩权重一样 */
```

```html
<div class="wrap"><div style="flex-basis:100px">A</div><div style="flex-basis:300px">B</div></div>
```

加权：A = 1×100，B = 1×300，总和 400 → A 承担 100×(100/400)=**25px**，B 承担 **75px** → 最终 A≈75px、B≈225px。所以“收缩权重相同但收缩量差 3 倍”是正常现象；真要等量收缩，得把 `flex-basis` 拉成一样（或直接 `flex: 1 1 0%`）。

**Q5：`align-items: center` 不生效？**

逐个排查这四种情况：① 容器其实不是 flex（`display:flex` 没生效，比如它自己也是子项且被 `flex:none` 限死）；② 该 item 写了 `align-self` 覆盖掉了；③ item 的交叉轴尺寸已经写死（如 `height: 60px`），此时 `center` 与 `stretch` 看起来都一样；④ 你其实想要的是 `align-content`（多行场景）。

**Q6：`justify-content: space-between` 只有一个子项时没效果？**

正常。只有一个 item 时“两端对齐”退化成贴左。想让单个 item 靠右，用 `justify-content: flex-end`，或者给 item 设 <strong>`margin-left: auto`</strong>——Flex 里 `auto` 外边距会吃掉全部剩余空间，比再加一层容器干净得多，也常用来做“左标题右按钮”的导航条。

**Q7：设置了 `flex: 1` 却没反应？**

`flex` 是**子项**属性，前提是**父元素是 flex 容器**。检查两件事：父级有没有 `display: flex`；以及父级自己有没有被设成 `flex-basis: auto` 且内容撑不满，导致没有“剩余空间”可以分。没有剩余空间时 `flex-grow` 就是空转。

## 五、常见布局直接抄

**① 水平垂直居中（一行代码）**

```css
.box { display: flex; justify-content: center; align-items: center; }
```

**② 左侧固定 + 右侧自适应（最常用）**

```css
.layout { display: flex; gap: 16px; }
.aside  { width: 200px; flex-shrink: 0; }   /* 固定，不参与收缩 */
.main   { flex: 1; min-width: 0; }          /* 吃掉剩余 + 解除最小宽度 */
```

**③ 圣杯布局（两侧固定、中间自适应且优先渲染主体）**

```css
.holy { display: flex; }
.center { flex: 1 1 0; order: 2; }   /* DOM 里放第一个，视觉上居中 */
.left   { width: 200px; order: 1; flex-shrink: 0; }
.right  { width: 200px; order: 3; flex-shrink: 0; }
```

**④ 顶栏内容、底栏贴底（`margin-top: auto`）**

```css
.card { display: flex; flex-direction: column; min-height: 300px; }
.card .footer { margin-top: auto; }   /* auto 外边距吃掉剩余空间，把 footer 推到底 */
```

**⑤ 横向等分（表格头 / 底部 Tab）**

```css
.tabs { display: flex; }
.tabs > * { flex: 1 1 0%; text-align: center; min-width: 0; }  /* 平分 + 可省略号 */
```

**⑥ 让一行内容超出时不换行也不压扁（横向滚动列表）**

```css
.list { display: flex; overflow-x: auto; }
.list > * { flex: 0 0 auto; }   /* 等价 flex: none：保留自身宽度，靠容器横向滚动 */
```

## 六、兼容性与现代替代

- **`gap` 在 Flex 里**：Chrome 84+ / Firefox 63+ / Safari 14.1+，**IE 全不支持**。要兼容老浏览器就退回 `margin` + 负 margin 容器，或 `.item + .item { margin-left: 12px }`。
- <strong>`justify-content: space-evenly`</strong>：IE 不支持，老版 Safari 也可能没有；兜底用 `space-around` + 首尾 `margin` 修正。
- **IE11 的两个经典坑**：① 解析 `flex` 简写时会丢掉第二、第三个值，稳妥做法是把三个值写全 `flex: 1 1 0%`；② 竖向 flex 容器里的子项不遵守 `min-height: auto` 语义，导致内容溢出，常见解法是给父级 `height: 0` 或 `overflow: hidden`。
- **`flex-basis: content`** 是较新的关键字，需要兼容就别用，用 `auto` 足够。
- 现在写页面布局的判断：**整体页面骨架/两栏三栏 → Flex；二维网格（行和列都要对齐）→ Grid；一维排列 + 需要伸缩分配 → Flex**。“一维 vs 二维”是区分 Flex 和 Grid 最标准的一句话。

## 七、30 秒速答模板

> Flex 的属性分两组。**容器上**：`flex-direction` 定主轴方向、`flex-wrap` 定是否换行（默认 `nowrap`，所以放不下会压缩而非换行）、`flex-flow` 是这两者简写、`justify-content` 管主轴对齐、`align-items` 管单行内交叉轴对齐、`align-content` 管多行在交叉轴上的整体分布（单行无效）、`gap` 设行列间距。**子项上**：`order` 改视觉顺序、`flex-grow` 放大权重、`flex-shrink` 收缩权重、`flex-basis` 基准尺寸、`flex` 简写、`align-self` 单独覆盖对齐。
>
> 默认值是 `flex: 0 1 auto`——不放大、放不下就缩、以自身宽度为基准。`flex: 1` 等于 `1 1 0%`，因为基准是 0，整行宽度都算剩余空间，所以各项**平分**；`flex: auto` 等于 `1 1 auto`，基准是内容宽度，先占好位置再分剩余，所以**不平分**。区别只在 `flex-basis`。
>
> 最容易踩的坑是 Flex 子项默认 `min-width: auto`，它不允许收缩到比内容最小宽度更小，所以长文本会把容器顶开、`text-overflow: ellipsis` 会失效，解法是给子项 `min-width: 0`（竖向则是 `min-height: 0`）。另外收缩量按 `shrink × basis` 加权，不是按 `shrink` 均分。

## 写在最后

这题的分层：

1. **能报出属性名** —— 看过文档。
2. **能说清 `flex:1` = `1 1 0%`、`auto` = `1 1 auto`、默认是 `0 1 auto`，并解释平分与不平分的原因** —— 真写过布局。
3. **能讲出 `align-content` 单行无效、`flex-basis` 优先于 `width`、收缩按 `shrink × basis` 加权** —— 理解算法。
4. **能主动说出 `min-width: auto` 这个坑和它的解法、`margin: auto` 技巧、IE11 简写要写全** —— 踩过线上问题。

我认为第 4 点才是这题的存在意义：**Flex 的属性本身不难记，难的是它把“尺寸分配”从静态的 width 变成了动态的协商过程**，一旦理解成“先定基准，再把剩余空间按权重分给各项、不够就按加权缩”，所有不生效的现象都能自己推出来。
