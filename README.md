# 灯@塔 —— 个人博客操作手册（小白版）

这是一个用 **Hexo** 搭建、**hexo-theme-matery** 主题渲染的个人博客。
线上地址：<https://liang996.github.io>

你只需要会 **复制粘贴命令 + 用记事本/VSCode 改文件**，就能写完一篇博客并发布。

> 本文档所有命令都在**项目根目录**（也就是 `liang996.github.io` 这个文件夹）里执行。
> Windows 下按 `Ctrl+L` 打开地址栏输入 `powershell` 可以直接在这里开终端。

---

## 目录

1. [先搞懂：这个博客是怎么运转的](#1-先搞懂这个博客是怎么运转的)
2. [第一次使用：装环境](#2-第一次使用装环境)
3. [把博客跑起来看效果](#3-把博客跑起来看效果)
4. [写一篇新博客（重点）](#4-写一篇新博客重点)
5. [文章里能用的各种写法](#5-文章里能用的各种写法)
6. [改网站名称、头像、菜单、音乐、评论](#6-改网站名称头像菜单音乐评论)
7. [发布到网上（部署）](#7-发布到网上部署)
8. [常用命令速查表](#8-常用命令速查表)
9. [遇到问题看这里](#9-遇到问题看这里)
10. [这个仓库的分支说明（重要）](#10-这个仓库的分支说明重要)

---

## 1. 先搞懂：这个博客是怎么运转的

一句话：**你只写 Markdown，Hexo 自动把它变成一堆网页。**

```
你写的东西                    Hexo 生成的东西              网上看到的
source/_posts/*.md    ──┐
source/about/index.md   ├──►  public/（自动生成的网页）  ──►  GitHub Pages
_config.yml（设置）     │     你不用管，也不用改
themes/（外观样式）   ──┘
```

**记住三条铁律：**

| 铁律 | 原因 |
|---|---|
| 只改 `source/`、`_config.yml`、`themes/hexo-theme-matery/_config.yml` | 这些是"源码" |
| **永远不要改** `public/` 和根目录下的 `2020/ 2021/ archives/ css/ js/ libs/ medias/ tags/ categories/ index.html atom.xml search.xml 404.html` | 这些是**旧的生成结果**，改了下次就没了 |
| 写完一定要 `hexo server` 先看一眼，再 `hexo deploy` | 发错了要回滚很麻烦 |

> ⚠️ 特别提醒：本仓库根目录里那一堆 `2020/`、`archives/`、`index.html` 等文件夹和文件，
> 是很久以前误提交进 `dev` 分支的**旧网页产物**，Hexo 现在并不会读它们（真正输出目录是 `public/`，已被 `.gitignore` 忽略）。
> 看到它们**不要删、也不要改**，改了就等于是改一份"过期快照"，白费功夫。

### 目录结构

```
liang996.github.io/
├── _config.yml              ← 网站全局设置（标题、地址、每页几篇文章…）★最常改
├── package.json             ← 依赖清单，装插件时用到，一般不用改
├── scaffolds/
│   └── post.md              ← 新建文章时的"模板"（决定新文章开头长什么样）
├── source/                  ← ★你的内容全在这里
│   ├── _posts/              ← 博客文章，一篇一个 .md 文件
│   ├── about/index.md       ← "关于我"页面
│   ├── categories/index.md  ← 分类页（固定格式，别乱动）
│   ├── tags/index.md        ← 标签页（固定格式，别乱动）
│   ├── contact/index.md     ← 留言板
│   ├── friends/index.md     ← 友情链接
│   ├── gallery/             ← 相册（每个子文件夹一个相册，可设密码）
│   ├── _data/               ← 主题的高级数据配置（目前是空的）
│   └── 404.md               ← 404 页面
├── themes/
│   └── hexo-theme-matery/   ← 主题本体
│       └── _config.yml      ← ★主题设置（菜单、头像、音乐、评论…）
├── node_modules/            ← npm 装出来的依赖，不要提交、不要手动改
└── public/                  ← hexo generate 的输出，不要提交、不要手动改
```

---

## 2. 第一次使用：装环境

### 第 1 步：装 Node.js

打开 <https://nodejs.org/>，下载 **LTS 版本**（本项目用的是 v18.x，装最新的也没问题），一路"下一步"。

装完在终端里验证，能看到版本号就说明成功了：

```bash
node -v     # 期望输出 v18.x.x 或更高
npm -v      # 期望输出 10.x.x
```

### 第 2 步：安装博客的依赖

在项目根目录执行：

```bash
npm install
```

这一步会下载 Hexo 和所有插件到 `node_modules/` 文件夹，**大概 1~2 分钟**。
看到最后一行像 `added 500 packages in 12s` 就成功了。

> 国内网络慢/失败的话，换淘宝镜像再装：
>
> ```bash
> npm config set registry https://registry.npmmirror.com
> npm install
> ```

### 第 3 步（可选）：装 hexo 命令工具

本项目自带 hexo，所以**用 `npx hexo` 开头就行**，不必单独装。
如果你觉得每次都写 `npx` 太麻烦，可以全局安装：

```bash
npm install -g hexo-cli
```

装完后本文里所有 `npx hexo xxx` 都可以简写成 `hexo xxx`。

---

## 3. 把博客跑起来看效果

在项目根目录执行：

```bash
npx hexo server
```

看到这样的输出就成功了：

```
INFO  Validating config
INFO  Start processing
INFO  Hexo is running at http://localhost:4000 . Press Ctrl+C to stop.
```

用浏览器打开 **<http://localhost:4000>** 就能看到博客。

**这个模式下：**
- 你改任何 `.md` 文件或配置，**保存后浏览器会自动刷新**，不用重启
- 想停下来，在终端按 `Ctrl + C`，再输 `Y` 回车

### 推荐的写文章流程

```
npx hexo new "我的新文章"   →  用编辑器写内容  →  浏览器实时看效果  →  npx hexo deploy
        (创建)                    (编辑)                 (预览)                 (发布)
```

---

## 4. 写一篇新博客（重点）

### 第 1 步：创建文章文件

```bash
npx hexo new "Vue3 学习总结"
```

输出 `INFO  Created at c:\...\source\_posts\Vue3-学习总结.md`，说明文件建好了。

> 文件名里的空格会自动变成 `-`。你也可以直接自己在 `source/_posts/` 里新建一个 `.md` 文件，效果一样。

### 第 2 步：认识开头的"设置区"（Front-matter）

新建的文件长这样 —— **两条 `---` 之间的部分就是文章的设置**，下面的空白处才是正文：

```markdown
---
title: Vue3 学习总结
date: 2026-12-03 10:00:00
top: false
cover: false
password:
toc: true
mathjax: true
summary:
tags:
categories:
---
```

逐项说明（**只有前两项必填**，其它都可以留着不管）：

| 字段 | 填什么 | 举例 | 说明 |
|---|---|---|---|
| `title` | 文章标题 | `Vue3 学习总结` | 显示在页面大标题、浏览器标签页 |
| `date` | 发布时间 | `2026-12-03 10:00:00` | **决定文章在首页的排序和归档位置**，格式严格 |
| `updated` | 更新时间 | `2026-12-05 00:00:00` | 不填的话会显示文件的修改时间，可能变成"今天"，建议改老文章时手动补上 |
| `tags` | 标签 | 见下方示例 | 出现在文章底部和 `/tags/` 页 |
| `categories` | 分类 | 见下方示例 | 出现在文章标题下方和 `/categories/` 页 |
| `img` | 封面图 | `/medias/featureimages/1.jpg` | 首页卡片 + 文章顶部的大图；不填则主题随机挑一张 |

> 注意：`hexo new` 自动生成的 `cover:` 字段**本主题并不读取**（那是别的主题的写法）。要指定封面必须用 `img:`。老文章里大量的 `cover:` 都是无效的，可以忽略、也可以直接删掉。
| `top` | 是否置顶 | `true` / `false` | `true` 会一直排在首页第一位 |
| `toc` | 是否显示右侧目录 | `true` / `false` | 关掉后右侧目录消失 |
| `mathjax` | 是否渲染数学公式 | `true` / `false` | 不用公式就写 `false`，能加快加载 |
| `summary` | 首页摘要 | `本文讲三点：响应式、组合式API…` | 不填的话自动截取正文开头 |
| `password` | 访问密码 | `123456` | 填了就变成"加密文章"，进页面要输密码 |

### 第 3 步：一个可以直接抄的完整例子

````markdown
---
title: Vue3 学习总结
date: 2026-12-03 10:00:00
updated: 2026-12-03 10:00:00
top: false
img: /medias/featureimages/3.jpg
toc: true
mathjax: false
summary: 从 Vue2 到 Vue3，主要变化是响应式原理和 API 组织方式。
tags:
- Vue
- 前端
categories:
- 前端框架
---

## 一、为什么要用 Vue3

Vue3 使用了 **Proxy** 来做响应式，性能更好。

- 支持多根节点
- Composition API 更好复用逻辑
- TypeScript 支持更完善

## 二、写法对比

```js
import { reactive } from 'vue'

const state = reactive({ count: 0 })

function add() {
  state.count++
}
```

> 提示：`reactive` 只能用于对象，基本类型请用 `ref`。

<!-- more -->

## 三、总结

剩下的细节以后再补充。
````

### 第 4 步：写完怎么办

只要 `npx hexo server` 还开着，**保存文件即可**，浏览器自己刷新。确认没问题后执行[第 7 节的发布步骤](#7-发布到网上部署)。

---

## 5. 文章里能用的各种写法

正文就是标准 **Markdown**，下面是常用几种。

### 文字样式

```markdown
**加粗**   *斜体*   ~~删除线~~   `行内代码`
```

### 标题（会自动进右侧目录）

```markdown
## 二级标题     ← 目录主要抓这一级
### 三级标题
#### 四级标题
```

> 目录默认抓取 `h2, h3, h4`，所以**文章正文请从 `##` 开始用**，别用单个 `#`。

### 代码块（本项目用 Prism 高亮）

在三个反引号后面**紧跟语言名**，颜色才对：

````markdown
```js
console.log('hello')
```

```css
.a { color: red; }
```

```bash
npm install
```
````

常用语言名：`js` `ts` `css` `scss` `html` `bash` `json` `java` `python` `sql` `markdown`

> 注意：`vue` 标记不会有高亮（本项目所用的 Prism 版本没有 vue 语法文件，会原样输出纯文本）。Vue 单文件组件请改用 `html` 标记，`<script>` / `<style>` 里的代码依然会被着色。

### 图片

```markdown
![图片说明](/medias/myphoto/1.png)
```

放图的正确姿势：

1. 把图片文件放进 `themes/hexo-theme-matery/source/medias/` 下（可以自己新建子文件夹，比如 `medias/myphoto/`）
2. 文章里用**从 `/` 开头的绝对路径**引用，例如 `/medias/myphoto/1.png`

> 站内已有的图片都在 `medias/` 里，可以直接用：
> 首页封面图池在 `medias/featureimages/0.jpg ~ 23.jpg`（共 24 张）。

### 链接

```markdown
[GitHub](https://github.com)          ← 外部链接会自动新开标签页
[看我另一篇文章](/2023/07306554.html)  ← 站内链接用绝对路径
```

### 引用 / 提示框

```markdown
> 这是一段引用文字
```

### 列表 / 表格 / 分割线

```markdown
- 无序列表项
1. 有序列表项

| 名字 | 年龄 |
| ---- | ---- |
| 张三 | 18   |

---
```

### 首页摘要分割符 `<!-- more -->`

在 `<!-- more -->` **之前**的内容会作为首页卡片摘要，之后的要点了"阅读更多"才看得到：

```markdown
这一段会显示在首页卡片上。

<!-- more -->

这一段只有点进文章才能看到。
```

---

## 6. 改网站名称、头像、菜单、音乐、评论

**两个配置文件，分工不同：**

| 文件 | 管什么 |
|---|---|
| `_config.yml`（根目录） | 网站名字、网址、文章链接格式、每页显示几篇 |
| `themes/hexo-theme-matery/_config.yml` | 导航菜单、Logo、头像、音乐、封面、评论、打赏 |

改完**都要重启** `npx hexo server`（按 `Ctrl+C` 停掉再重新启动）才生效。

### 根目录 `_config.yml` 常改项

```yaml
# Site
title: 灯@塔              # 网站大标题
subtitle: '灯火阑珊'       # 副标题
description: '专注于Web知识积累' # SEO 描述
author: BiLiang           # 作者名
language: zh-CN           # 语言
timezone: ''              # 建议改成 Asia/Shanghai

# URL
url: https://liang996.github.io   # 你的网址
permalink: :year/:month:day:abbrlink.html  # ★文章链接格式，别改！

# Home page
index_generator:
  per_page: 12            # 首页每页显示 12 篇

# Pagination
per_page: 10              # 归档等其它列表每页 10 篇

# Extensions
theme: hexo-theme-matery  # 使用的主题
```

> ⛔ **`permalink` 和 `abbrlink` 千万不要改。**
> 本博客所有文章的网址都是 `/2023/07306554.html` 这种形态：`年份/月日 + 一个编号`。
> 那个编号（`abbrlink`）由 `hexo-abbrlink` 插件生成，一旦生成就会写进文章的 `.md` 文件开头。
> 改了 `permalink` 格式或删掉 `.md` 里的 `abbrlink` 行，**所有已发布文章的链接全部失效**，
> 别人收藏的、搜索引擎收录的页面会统统 404。

### 主题 `_config.yml` 常改项

```yaml
menu:                        # 顶部导航菜单
  Index:
    url: /
    icon: fas fa-home
  Tags:
    url: /tags
    icon: fas fa-tags
  # 想加一项就照着上面的格式往下写

dream:                       # 首页 banner 的"个人座右铭"
  enable: true
  title: 个人座右铭
  text: 如果你希望成功，当以恒心为良友……

logo: /medias/logo.png       # 左上角 Logo
favicon: /favicon.png        # 浏览器标签页小图标

music:                       # 首页背景音乐（网易云歌单）
  enable: true
  server: netease
  type: playlist
  id: 2544008981             # ← 换成你自己的歌单 ID

indexbtn:                    # 首页 banner 的第二个按钮
  enable: true
  name: Github
  url: https://github.com/liang996

socialLink:                  # 首页社交链接（邮箱/QQ/知乎…）
  github: https://github.com/liang996
  email: 445143561@qq.com

reward:                      # 文章末尾打赏二维码
  enable: true
  wechat: /medias/reward/wx.png
  alipay: /medias/reward/zfb.png

profile:                     # "关于我"页面信息
  avatar: /medias/head.jpeg
  career: Software Engineer
  introduction: A contented mind is the greatest blessing…

valine:                      # 文章评论区（当前启用的评论服务）
  enable: true
```

主题里还有 `gitalk / gitment / disqus / livere` 四种评论服务可切换，
把 `valine.enable` 改成 `false`、再把想要的那个 `enable` 改成 `true` 并填好参数即可。

---

## 7. 发布到网上（部署）

### 前提

必须先把自己的 GitHub 仓库配好访问权限。本仓库用的是 SSH：

```bash
git remote -v
# origin  git@github.com:liang996/liang996.github.io.git
```

如果你是第一次用 SSH，需要先把本机的公钥加到 GitHub → Settings → SSH Keys。
不行的话改用 HTTPS 也行：

```bash
git remote set-url origin https://github.com/你的用户名/你的用户名.github.io.git
```

### 部署命令

```bash
# 1. 先本地确认没问题
npx hexo server

# 2. 停掉 server（Ctrl+C），然后生成 + 部署一把梭
npx hexo clean
npx hexo deploy
```

`hexo deploy` 会：
1. 把文章编译成静态网页
2. 自动切到 **`master` 分支**（见 `_config.yml` 里的 `deploy` 配置）
3. 提交并推送到 GitHub

推送成功后等 1~2 分钟，访问 <https://liang996.github.io> 就是新内容了。
如果没变化，按 `Ctrl+F5` 强制刷新一下浏览器缓存。

### 部署配置长这样

```yaml
deploy:
  type: git
  repo: https://github.com/liang996/liang996.github.io.git
  branch: master
```

---

## 8. 常用命令速查表

| 我想… | 命令 |
|---|---|
| 装依赖（第一次 / 依赖坏了） | `npm install` |
| 本地预览（边写边看） | `npx hexo server` |
| 换个端口（4000 被占用时） | `npx hexo server -p 5000` |
| 新建一篇文章 | `npx hexo new "文章标题"` |
| 新建草稿（预览时不发布） | `npx hexo new --draft "文章标题"` |
| 查看有哪些草稿 | 直接打开 `source/_drafts/` 文件夹（草稿都放这里） |
| 草稿转正式 | `npx hexo publish draft 文件名` |
| 新建一个页面 | `npx hexo new page "about"` |
| 清掉缓存和旧产物 | `npx hexo clean` |
| 只生成静态网页（不部署） | `npx hexo generate` |
| 部署到 GitHub | `npx hexo deploy` |
| 生成 + 部署一起 | `npx hexo d -g` |
| 看看 Hexo 版本 | `npx hexo version` |
| 备份当前源码到 git | `git add source _config.yml themes && git commit -m "新增文章"` |

---

## 9. 遇到问题看这里

### ① 报错 `Cannot find module 'hexo'` / `npx hexo` 找不到命令

`node_modules` 没装或装坏了。

```bash
npx hexo clean
npm install
npx hexo server
```

如果 `npm install` 完还是不行，彻底重装：

```powershell
Remove-Item -Recurse -Force node_modules   # Mac/Linux 用: rm -rf node_modules
npm install
```

### ② 报错 `ENOENT: no such file or directory ... prismjs\themes\prism-tomorrow.css`

这是代码高亮插件找不到自己的样式文件，同样是 `node_modules` 不完整导致的。

```bash
npm install prismjs --force
```

装完确认这个文件真的存在：`node_modules/prismjs/themes/prism-tomorrow.css`。
再急也建议直接走一遍 `Remove-Item node_modules` + `npm install`。

### ③ 启动时报 `Port 4000 has been used`

端口被占用了，两种解法：

```bash
npx hexo server -p 5000          # 方案 A：换个端口
```

或者杀掉占用进程（Windows）：

```powershell
Get-NetTCPConnection -LocalPort 4000 | Select-Object -ExpandProperty OwningProcess | ForEach-Object { Stop-Process -Id $_ -Force }
```

### ④ 改了文章但页面没变化

按顺序试：

1. 确认文件保存在 **`source/_posts/`** 里（不是根目录那些旧文件夹！）
2. 浏览器 `Ctrl+F5` 强刷
3. `Ctrl+C` 停掉 server，再 `npx hexo clean`，再 `npx hexo server`
4. `.md` 文件开头两条 `---` 必须成对且**在最第一行**，否则整篇解析失败

### ⑤ 线上没更新，本地是新的

`hexo deploy` 推的是 `master` 分支。检查：

```bash
git log origin/master -1 --oneline     # 看最新提交时间对不对
```

不对的话重新执行 `npx hexo clean && npx hexo deploy`，注意看有没有 `FATAL` 报错。

### ⑥ 部署时报权限错误 `Permission denied (publickey)` / `403`

SSH 公钥没加到 GitHub，或者仓库地址写错了。参考[第 7 节](#7-发布到网上部署)改用 HTTPS。

### ⑦ 图片显示不出来（小破图/空白）

- 确认图片放在 `themes/hexo-theme-matery/source/medias/` 或 `source/medias/` 下
- 文章里必须用**以 `/` 开头**的路径，比如 `/medias/xxx.png`
- 不要用 `../img/1.png` 这种相对路径，也不要用 `C:\Users\...` 本地路径 —— 别人电脑上没有你的硬盘

### ⑧ 中文标题的文章 URL 特别长、全是乱码

因为本项目用的是 `abbrlink` 编号做链接（`/2023/07306554.html`），中文标题不影响网址，不用处理。

### ⑨ 首页/归档页数量对不上

首页每页 12 篇（`index_generator.per_page`），其它列表每页 10 篇（`per_page`），这是设计如此，不是丢了文章。

---

## 10. 这个仓库的分支说明（重要）

这个仓库有 **两种完全不同性质** 的分支，别搞混了：

| 分支 | 里面是什么 | 你要做什么 |
|---|---|---|
| **`dev`** | **完整源码**：`_config.yml`、`source/`、`themes/`、`package.json` | ✅ 平时**就在这上面写文章、改配置、提交** |
| **`master`** | 只有 `hexo deploy` 生成出来的**静态网页**，没有任何 `.md` 源码 | ⛔ **只读**。这是 GitHub Pages 对外发布的分支，手改会被下次部署覆盖 |
| `bl` | 历史备份分支 | 不用管 |
| `dev-backup-20261203` | 从 `dev` 拉的保险备份 | 出问题时可以对照/回滚 |

### 为什么 `master` 里没有源码？

GitHub Pages 免费版对 `用户名.github.io` 仓库要求网页必须放在 `master`（或 `main`）分支根目录。
`hexo-deployer-git` 插件的做法是：把生成的静态文件**单独**推一份到 `master`，
所以 `master` 和 `dev` 是两条**没有共同祖先**的独立历史。

**结论：换电脑时，从 `dev` 分支克隆，不要从 `master`。** 从 `master` 拿到的只有网页，没有 `.md`，写不了博客。

> 2026-12-03 曾发生过一次事故：`dev` 上丢了 41 篇文章的 `.md` 源码，
> 是从 `master` 的成品 HTML 反向解析回 Markdown 才补回来的（工具脚本是临时脚本，未入库）。
> 反解回来的文章里，`top`（置顶）和 `<!-- more -->`（手工摘要）这类"只在源码里存在"的信息无法还原，
> 已统一填成 `top: false` / `summary:` 留空。如果你记得某篇要置顶或要写摘要，请手动补一下。

### 建议的日常备份习惯

每次写完文章，除了 `hexo deploy`，**记得也把源码提交到 `dev`**：

```bash
git checkout dev
git add source/_posts _config.yml themes
git commit -m "新增文章：Vue3 学习总结"
git push origin dev
```

这样即使哪天 `.md` 又丢了，也能从 `origin/dev` 找回。

---

## 附：本项目环境信息

| 项 | 值 |
|---|---|
| Hexo | 5.2.0 |
| hexo-cli | 4.2.0 |
| Node.js | v18.19.0 |
| npm | 10.2.3 |
| 主题 | hexo-theme-matery |
| 代码高亮 | hexo-prism-plugin（preprocess 模式，tomorrow 主题） |
| 文章链接 | `:year/:month:day:abbrlink.html`，abbrlink 用 crc16 / 十进制 |
| 自定义域名 | `CNAME` = `liang996.github.io` |
| 启用的插件 | abbrlink、deployer-git、filter-github-emojis、generator-archive/category/feed/index/search/tag、prism-plugin、renderer-ejs/marked/stylus、wordcount |
