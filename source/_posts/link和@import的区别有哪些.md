---
title: link和@import的区别有哪些
top: false
cover: /medias/featureimages/16.jpg
toc: true
mathjax: false
abbrlink: 65068
date: 2022-02-22 00:00:00
updated: 2022-02-22 00:00:00
password:
summary:
tags:
- css
categories:
- css
---

## 相同点

都属于外部引用 CSS 方式

## 不同点

#### 1.写法不同

```html
<link rel="stylesheet" href="style.css" media="all" />
```

```css
<style media="screen">
  @import url("style.css");
</style>
```

> 勘误：原文里的 `rev="stylesheet"` 是 HTML4 时代的反向关系属性，HTML5 中已废弃，保留无意义；`type="text/css"` 也已被浏览器忽略（省略即可）。另外 `<link>` 是 HTML 标签，代码块应标 `html` 而不是 `css`。

`@import` 也可以带媒体条件：

```css
@import url("print.css") print;
@import url("mobile.css") screen and (max-width: 600px);
```

#### 2.加载顺序区别

原说法「@import 需要页面完全载入以后加载」是不准确的，纠正如下：

```
A.link 写在 <head> 里的样式表是「渲染阻塞资源」：浏览器解析到它就开始下载，
  下载并解析完成前不会首次渲染（但 HTML 解析可以继续，preload scanner 还能提前发现更多资源）。

B.@import 是被「包含它的那个样式表」解析到时才发起请求的：
  浏览器必须先下载并解析父样式表，才能发现 @import 的地址，所以是「瀑布式」串行。

C.两者都不是「等页面完全载入才加载」。真正晚的是 defer/async 脚本、load 事件之后的动态插入。
```

结论：多个 `<link>` 可以被预加载扫描器一次性发现、并行下载；`@import` 链（a.css 里 @import b.css，b.css 里再 @import c.css）只能一层一层串行。

#### 3.兼容不同

```
link 是 HTML 标签（早期只有 XHTML 的说法，HTML4/HTML5 里就是普通 HTML 标签），无兼容问题；

@import 是 CSS 语法，最早出现在 CSS1，规范上很老，现代浏览器全部支持。
早年的「低版本浏览器不支持」主要指 IE5 之前的极老环境，现在可以不考虑。
```

### 4、从属关系区别

```
link 是 HTML 标签，除了加载 CSS 外，还能做别的事：rel="preload" / rel="prefetch" /
rel="icon" / rel="canonical" / rel="alternate"（RSS、hreflang 等）；

@import 是 CSS 提供的语法规则，只有导入样式表的作用。
```

### 5.DOM 可控性区别

原说法「@import 不支持 JS 控制」需要修正：

```
link 元素是 DOM 节点，可以 JS 动态创建、删除，也可以改 media / 置 disabled 属性来「按需启用、关闭」某一份样式表。

@import 不是 DOM 节点，无法单独「禁用」或「单独切换」被导入的那份样式表。
但它并不是「JS 完全管不了」：用 JS 动态插入 <style> 里写 @import 是可以生效的，
只是粒度更粗（要删就把整个 <style> 删掉），而且动态插入的 @import 同样要等父 style 解析后才开始下载。
```

示例（按需启用样式表）：

```js
const link = document.createElement('link');
link.rel = 'stylesheet';
link.href = 'theme-dark.css';
document.head.appendChild(link);   // 需要时加载；之后可用 link.disabled = true 关闭
```

## 补充 1.写法最优方法

原说法「`@import url(style.css)` 和 `@import url("style.css")` 兼容的浏览器最多」没有依据，已删除。

准确的说法是：

- 语法上 `@import` 后面接字符串或 `url()` 都合法（`@import "style.css";` / `@import url(style.css);`）。实际写 `url()` 最稳妥，兼容历史写法；`url(style.css)` 与 `url("style.css")` 在现代浏览器里等价，差别只有几个字节。
- **位置限制（重要）**：`@import` 必须出现在样式表最前面，除了 `@charset` 和 `@layer` 声明之外，不能有任何其它规则（包括普通样式规则）排在它前面，否则该 `@import` 会被忽略。写在 `<style>` 里同理，必须是 `<style>` 内的第一批规则。

```css
@charset "UTF-8";        /* @charset 必须是文件第一个东西，且一个文件只能有一个 */
@import url("base.css"); /* 紧跟其后 */
@import url("theme.css");
body { margin: 0; }      /* 普通规则必须排在所有 @import 之后 */
```

## 补充 2.link 与@import 区别与选择

首页 link 和 import 语法结构不同，前者`<link>`是 html 标签，只能放入 html 源代码中使用，后者可看作为 css 样式，作用是引入 css 样式功能。import 在 html 使用时候需要`<style type="text/css">`标签，同时可以直接“@import url(CSS 文件路径地址);”放如 css 文件或 css 代码里引入其它 css 文件。

本质上两者使用选择区别不大，但为了软件中编辑布局网页 html 代码，一般使用 link 较多，也推荐使用 link。

> 补充：`@import` 的作用就是「把另一个样式表的规则导入到当前样式表的层叠位置」，被导入的规则在层叠顺序上位于 `@import` 出现的位置；多个 `@import` 之间如果选择器权重相同，按 `@import` 出现的先后决定胜负。

## 补充 3.`<link>` 的其它 rel：stylesheet / preload / prefetch

这三个经常被混用，职责完全不同：

| rel | 用途 | 优先级 | 是否阻塞渲染 |
| --- | --- | --- | --- |
| `stylesheet` | 真正生效的样式表 | 高 | 是（渲染阻塞） |
| `preload` | 「这个资源本页马上要用」，只是提前下载 | 高 | 否（不阻塞渲染，但需要自己再切换成 stylesheet） |
| `prefetch` | 「下一个页面可能会用到」，空闲时下载 | 最低 | 否 |

`preload` 配合样式表的常见写法（下载不阻塞渲染，加载完再挂成样式表）：

```html
<link rel="preload" href="style.css" as="style" onload="this.rel='stylesheet'" />
<noscript><link rel="stylesheet" href="style.css" /></noscript>
```

注意：

- `as="style"` 不能省，否则浏览器不知道资源类型，会重复下载。
- `preload` 有缓存窗口：如果下载完在一定时间内没有被使用，浏览器控制台会报警告并且**不再保证**它留在缓存里（未实测具体时长，且各浏览器不同）。
- `prefetch` 面向的是**下一次导航**，不是当前页；当前页用不上它。

## 补充 4.让样式表不阻塞渲染的两种经典技巧

渲染阻塞的样式表越大，首屏越晚出来。常见两种做法：

**（1）`media="print"` 骗过阻塞**

`media` 不匹配当前环境的样式表，浏览器会**降级下载、不阻塞渲染**；等 `onload` 再把 media 改回 `all`：

```html
<link rel="stylesheet" href="non-critical.css" media="print" onload="this.media='all'" />
```

同样的思路也可以用于「按屏幕尺寸拆包」，只下载当前尺寸需要的那一份：

```html
<link rel="stylesheet" href="mobile.css" media="screen and (max-width: 600px)" />
<link rel="stylesheet" href="desktop.css" media="screen and (min-width: 601px)" />
```

`@import` 也能带媒体条件，但它是**无条件先下载父样式表**，再决定要不要导入，所以拆包效果远不如 `media` 属性。

**（2）关键 CSS（Critical CSS）内联**

把首屏真正需要的那一小段 CSS 直接写进 `<head>`，让首屏不依赖任何外部样式表，其余样式再异步加载：

```html
<style>
  /* 首屏必需：导航、布局骨架、背景色等 */
  body { margin: 0; background: #fff; }
  .header { height: 56px; }
</style>
<link rel="preload" href="rest.css" as="style" onload="this.rel='stylesheet'" />
```

关键 CSS 提取可以用 `critical` / `penthouse` 这类工具，也可以人工维护（页面结构稳定时人工往往更靠谱）。

## 补充 5.FOUC（无样式内容闪烁）

FOUC = Flash of Unstyled Content：样式表还没生效，浏览器就把内容画出来了，样式到位后页面「跳」一下。

容易触发 FOUC 的场景：

- 用 JS 动态插入 `<link rel="stylesheet">`（插入前页面可能已经画过一帧）。
- 把 `<link>` 放在 `<body>` 后面 / 文档末尾。
- 用 `media="print"` + `onload` 技巧异步加载样式时，样式晚于内容出现。

传统兜底技巧（让内容先不显示，等样式到位再显示）：

```css
body { visibility: hidden; }
```

```html
<link rel="stylesheet" href="style.css" onload="document.body.style.visibility='visible'" />
```

不过这个技巧有争议：

- `visibility: hidden` 仍会参与布局，只是不可见；如果样式表一直加载失败或 `onload` 因跨域/错误没触发，页面就**永久空白**，所以务必配一个兜底（比如 `setTimeout` 强制显示）。
- 现在更推荐的做法是「关键 CSS 内联 + 其余异步」，从根上避免闪烁，而不是先藏后显。

## 补充 6.`<link>` 写在 `<body>` 里可以吗？

可以。HTML 规范允许 `<link rel="stylesheet">` 出现在 `<body>` 中（`body-ok` 的 link 类型，`stylesheet` 属于其中之一）。但**不推荐**：

- 解析到它之前的内容可能已经被渲染，容易出现 FOUC。
- 浏览器对它的调度优先级不如放在 `<head>` 里靠前时好（未实测各浏览器的具体调度差异）。

结论：样式表放 `<head>`，`</head>` 之前。

## 补充 7.动态插入 `<link>` 的行为

```js
const link = document.createElement('link');
link.rel = 'stylesheet';
link.href = 'late.css';
document.head.appendChild(link);
```

- 动态插入的 `<link>` **不会阻塞 HTML 解析**（不是 parser-blocking）。
- 但它下载完成前样式未生效，页面可能已经渲染过，所以**可能产生 FOUC**。
- 插入后如果样式表里又有 `@import`，同样要等它下载+解析后才继续，形成串行。
- 想让动态样式加载完再做事，用 `load` 事件：

```js
link.addEventListener('load', () => { /* 样式已生效 */ });
link.addEventListener('error', () => { /* 加载失败，需要降级 */ });
```

## 补充 8.`@import` 串行加载的原理

对比一下请求瀑布：

```
<link>（并行）：
  HTML 解析 → preload scanner 发现 a.css / b.css / c.css → 三个请求同时发出

@import（串行）：
  下载 a.css → 解析 a.css → 发现 @import b.css → 下载 b.css → 解析 → 发现 @import c.css → 下载 c.css
```

根因是 `@import` 的地址写在 CSS 文本内部，浏览器必须拿到并解析完父样式表才知道要请求什么；而 `<link href>` 直接写在 HTML 里，预加载扫描器可以提前发现。

**缓解办法**：

1. 用构建工具在打包期把 `@import` 展开成同一份 CSS（见下一节）。
2. 手工把 `@import` 的内容拆成多个 `<link>` 并行加载。
3. 如果必须用 `@import`，尽量减少层数（只做一层）。

## 补充 9.HTTP/2 下的现状

- HTTP/2 的多路复用让「同一个连接上的多个请求」不再像 HTTP/1.1 那样排头阻塞，`<link>` 并行的收益主要体现在**发现得更早**，而不是「同域并发数上限」了。
- HTTP/2 Server Push 理论上可以把 CSS 主动推给浏览器，省掉一个 RTT；但**主流浏览器（Chrome 等）已经移除/不再默认支持 Server Push**，现在不要再基于它做优化（该结论随浏览器版本变化，属于需要自行核对的现状，未实测）。
- 所以结论没变：**HTTP/2 不会让 `@import` 变快**，因为它的问题是「发现得晚」，属于串行依赖，跟连接复用无关。

## 补充 10.构建工具怎么处理 `@import`

实际项目里，源码里的 `@import` 往往在打包阶段就被消化掉了：

- **webpack**：走 `css-loader` 时，`@import` 和 `url()` 会被解析成模块依赖，最终被 `mini-css-extract-plugin` 之类合并成一份（或几份）CSS 文件；产物里基本看不到 `@import`。
- **Vite**：CSS 管线内置 `postcss-import`，同样会把 `@import` 的文件在构建期**内联合并**掉。

所以「`@import` 串行」这个缺点在工程化项目里通常不明显；它主要影响的是**手写 HTML/CSS、没有构建流程**的场景（以及构建产物里仍然残留 `@import` 的情况）。

> 以上 webpack / Vite 的行为是基于其文档的常见配置推断，具体取决于项目里的 loader / plugin 配置，未在本机实测。

## 补充 11.性能实践小结

1. 样式表放 `<head>`，用 `<link rel="stylesheet">`，不要用 `@import`。
2. 首屏关键 CSS 内联，其余用 `preload` / `media="print"` 技巧异步加载。
3. 按媒体查询拆包（`media` 属性），别指望 `@import` 做条件加载。
4. `@import` 若非用不可，只用一层，且必须放在样式表最前面（`@charset` 之后）。
5. `preload` 要写 `as="style"`；`prefetch` 留给下一个页面。
6. 避免用 JS 动态插入关键样式表，容易 FOUC。
7. 打包阶段让工具把 `@import` 合并掉，产物里最好一份 CSS 都没有 `@import`。

## 关于本文结论的可靠性说明

- 「`@import` 必须写在最前面（除 `@charset` / `@layer` 外）」「`@charset` 必须是文件首项」「`preload` 需 `as` 属性」属于 CSS / HTML 规范层面或长期稳定的浏览器行为，可靠。
- 「`media="print"` 降级下载不阻塞渲染」「动态插入 `<link>` 不阻塞 HTML 解析但可能 FOUC」「Server Push 现状」属于浏览器实现行为，**未在本机实测**，不同版本可能存在差异。
- 各 `rel` 的下载优先级为定性描述，**未实测**具体调度细节；本文不给出任何毫秒数、百分比等环境相关数字。
