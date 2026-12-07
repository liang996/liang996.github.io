# 灯@塔 —— 个人博客操作手册（小白版）

这是一个用 **Hexo** 搭建、**hexo-theme-matery** 主题渲染的个人博客。

- 线上地址：<https://liang996.github.io>
- 仓库地址：`git@github.com:liang996/liang996.github.io.git`

你只需要会 **复制粘贴命令 + 用 VSCode / 记事本改文件**，就能写完一篇博客并发布。

> 本文档所有命令都在**项目根目录**（也就是 `liang996.github.io` 这个文件夹）里执行。
> Windows 下在文件夹地址栏输入 `powershell` 回车，就能直接在这里开终端。

---

## 目录

1. [先搞懂：这个博客是怎么运转的](#1-先搞懂这个博客是怎么运转的)
2. [第一次使用：装环境](#2-第一次使用装环境)
3. [本地启动：边写边看](#3-本地启动边写边看)
4. [写一篇新文章（重点）](#4-写一篇新文章重点)
5. [文章里能用的各种写法](#5-文章里能用的各种写法)
6. [改网站设置（名字、菜单、轮播、评论）](#6-改网站设置名字菜单轮播评论)
7. [发布到网上（部署）](#7-发布到网上部署)
8. [部署完：让所有分支保持同步](#8-部署完让所有分支保持同步)
9. [常用命令速查表](#9-常用命令速查表)
10. [遇到问题看这里](#10-遇到问题看这里)
11. [分支说明](#11-分支说明)
12. [附：环境信息](#附本项目环境信息)

---

## 1. 先搞懂：这个博客是怎么运转的

一句话：**你只写 Markdown，Hexo 自动把它变成一堆网页。**

```
你写的东西                     Hexo 生成的东西                网上看到的
source/_posts/*.md   ──┐
_config.yml（设置）     ├──►  public/（自动生成）  ──►  复制到仓库根目录  ──►  GitHub Pages
themes/（外观）       ──┘                                  （push master 后上线）
```

### 三条铁律

| 铁律 | 原因 |
|---|---|
| ✅ 只改 `source/`、`_config.yml`、`themes/hexo-theme-matery/_config.yml` | 这些是"源码" |
| ⛔ 不要手改根目录的 `2020/ 2021/ 2022/ 2023/ 2026/ archives/ categories/ tags/ about/ index.html atom.xml search.xml 404.html` 等 | 这些是**当前线上的网页**，每次部署都会被整体覆盖，手改等于白改 |
| ⛔ **不要用 `npx hexo deploy`** | 它会强制推送，把 master 上的源码全部抹掉（详见[第 7 节](#7-发布到网上部署)） |

### 目录结构

```
liang996.github.io/
├── _config.yml              ← 网站全局设置（标题、网址、每页几篇…）★常改
├── .nojekyll                ← ★必须保留！删了线上就不更新（见第 7 节）
├── package.json             ← 依赖清单，一般不用改
├── scaffolds/post.md        ← 新建文章时的"模板"
├── source/                  ← ★你的内容全在这里
│   ├── _posts/              ← 博客文章，一篇一个 .md 文件
│   ├── about/index.md       ← "关于我"页面
│   ├── categories/index.md  ← 分类页（固定格式，别乱动）
│   ├── tags/index.md        ← 标签页（固定格式，别乱动）
│   ├── contact/index.md     ← 留言板
│   ├── friends/index.md     ← 友情链接
│   ├── gallery/             ← 相册
│   ├── resume/index.md      ← 简历页
│   ├── _data/               ← 主题的高级数据配置
│   └── 404.md               ← 404 页面
├── themes/hexo-theme-matery/
│   ├── _config.yml          ← ★主题设置（菜单、头像、音乐、轮播白名单、评论…）
│   └── source/medias/       ← ★图片放这里（封面图、头像、打赏码都在这）
├── node_modules/            ← npm 装的依赖，不要提交、不要手动改
├── public/                  ← hexo generate 的输出，被 .gitignore 忽略，不要提交
├── .deploy_git/             ← 旧部署工具的残留目录，已废弃，不要用
├── 2020/ 2021/ … index.html ← 当前线上的网页（产物），不要手改
└── .backup-rewrite-*/       ← 改文章前的备份目录，不要提交
```

> 💡 图片**只能**放 `themes/hexo-theme-matery/source/medias/`。
> 根目录的 `medias/` 是产物，部署时会被覆盖，放进去的图会丢。

---

## 2. 第一次使用：装环境

### 第 1 步：装 Node.js

打开 <https://nodejs.org/>，下载 **LTS 版本**，一路"下一步"。

装完在终端验证，能看到版本号就成功了：

```powershell
node -v     # 期望 v18.x.x 或更高
npm -v      # 期望 10.x.x 或更高
```

### 第 2 步：安装博客依赖

在项目根目录执行：

```powershell
npm install
```

会下载 Hexo 和所有插件到 `node_modules/`，**大概 1~2 分钟**。
看到类似 `added 500 packages in 12s` 就成功了。

> 国内网络慢/失败，换镜像再装：
>
> ```powershell
> npm config set registry https://registry.npmmirror.com
> npm install
> ```

### 第 3 步（可选）：装 hexo 命令工具

本项目自带 hexo，**用 `npx hexo` 开头就行**，不必单独装。
嫌每次写 `npx` 麻烦，可以全局安装：

```powershell
npm install -g hexo-cli
```

装完后本文所有 `npx hexo xxx` 都能简写成 `hexo xxx`。

---

## 3. 本地启动：边写边看

在项目根目录执行：

```powershell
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

- 你改任何 `.md` 文件或配置，**保存后浏览器自动刷新**，不用重启
- 想停下来：终端里按 `Ctrl + C`
- 4000 端口被占用时换个端口：`npx hexo server -p 5000`

### 推荐的写文章流程

```
npx hexo new "我的新文章"  →  用编辑器写内容  →  浏览器实时看效果  →  按第 7 节部署
        (创建)                  (编辑)               (预览)              (发布)
```

---

## 4. 写一篇新文章（重点）

### 第 1 步：创建文章文件

```powershell
npx hexo new "Vue3 学习总结"
```

输出 `INFO  Created at ...\source\_posts\Vue3-学习总结.md` 就建好了。

> 文件名里的空格会自动变成 `-`。
> 你也可以直接在 `source/_posts/` 里新建一个 `.md` 文件，效果一样。

### 第 2 步：认识开头的"设置区"（Front-matter）

文件最上面两条 `---` 之间的部分就是文章的设置，下面才是正文：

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

逐项说明（**只有前两项必填**）：

| 字段 | 填什么 | 举例 | 说明 |
|---|---|---|---|
| `title` | 文章标题 | `Vue3 学习总结` | 显示在页面大标题、浏览器标签页 |
| `date` | 发布时间 | `2026-12-03 10:00:00` | **决定首页排序和归档位置**，格式要严格 |
| `updated` | 更新时间 | `2026-12-05 00:00:00` | 不填会显示文件修改时间，改老文章时建议补上 |
| `tags` | 标签 | 见下方例子 | 出现在文章底部和 `/tags/` 页 |
| `categories` | 分类 | 见下方例子 | 出现在文章标题下方和 `/categories/` 页 |
| `img` | 封面图 | `/medias/featureimages/3.jpg` | **首页卡片图 + 文章顶部大图**；不填则主题随机挑一张 |
| `top` | 是否置顶 | `true` / `false` | `true` 会一直排在首页最前面 |
| `toc` | 是否显示右侧目录 | `true` / `false` | 关掉后右侧目录消失 |
| `mathjax` | 是否渲染数学公式 | `true` / `false` | 不用公式就写 `false`，加载更快 |
| `summary` | 首页摘要 | `本文讲三点…` | 不填自动截取正文开头 |
| `password` | 访问密码 | `123456` | 填了就变成加密文章，进页面要输密码 |
| `abbrlink` | 文章编号 | `22883` | **插件自动生成，千万别删、别改**（原因见第 6 节） |

> ⚠️ 关于 `cover`：它只在你**没有配置轮播白名单**时，用来决定"哪些文章进首页轮播"。
> 现在轮播已经改成白名单控制（见[第 6 节](#6-改网站设置名字菜单轮播评论)），所以 `cover` 基本不用管。
> 模板里默认生成的 `cover: false` 保持不动即可。
> **想让文章在首页卡片显示指定图片，请用 `img`，不是 `cover`。**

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

只要 `npx hexo server` 还开着，**保存文件即可**，浏览器自己刷新。
确认没问题后，执行[第 7 节的部署步骤](#7-发布到网上部署)。

> 💡 改文章前先备份：把要改的 `.md` 复制一份到 `.backup-rewrite-年月日/` 文件夹。
> 这个备份目录不会提交到 git，出问题可以随时拿回来。

---

## 5. 文章里能用的各种写法

正文就是标准 **Markdown**，下面是常用的几种。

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

> 目录默认抓 `h2, h3, h4`，所以**正文请从 `##` 开始用**，别用单个 `#`。

### 代码块（本项目用 Prism 高亮）

三个反引号后面**紧跟语言名**，颜色才对：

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

> 注意：`vue` 标记不会有高亮（本项目的 Prism 没有 vue 语法文件，会原样输出）。
> Vue 单文件组件请改用 `html` 标记，`<script>` / `<style>` 里的代码照样着色。

### 图片

```markdown
![图片说明](/medias/myphoto/1.png)
```

放图的正确姿势：

1. 把图片放进 `themes/hexo-theme-matery/source/medias/`（可以自己新建子文件夹）
2. 文章里用**从 `/` 开头的绝对路径**引用，例如 `/medias/myphoto/1.png`

> 站内现成的封面图在 `themes/hexo-theme-matery/source/medias/featureimages/0.jpg ~ 40.jpg`。
> **不要**把图片放根目录的 `medias/`，那是产物目录，部署时会被覆盖。

### 链接

```markdown
[GitHub](https://github.com)          ← 外部链接自动新开标签页
[看我另一篇文章](/2023/07306554.html)  ← 站内链接用绝对路径
```

### 引用 / 列表 / 表格 / 分割线

```markdown
> 这是一段引用文字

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

## 6. 改网站设置（名字、菜单、轮播、评论）

**两个配置文件，分工不同：**

| 文件 | 管什么 |
|---|---|
| `_config.yml`（根目录） | 网站名字、网址、文章链接格式、每页显示几篇 |
| `themes/hexo-theme-matery/_config.yml` | 导航菜单、Logo、头像、音乐、**首页轮播白名单**、评论、打赏 |

改完**都要重启** `npx hexo server`（`Ctrl+C` 停掉再启动）才生效。

### 根目录 `_config.yml` 常改项

```yaml
# Site
title: 灯@塔                    # 网站大标题
subtitle: '灯火阑珊'             # 副标题
description: '专注于Web知识积累'   # SEO 描述
author: BiLiang                 # 作者名
language: zh-CN                 # 语言

# URL
url: https://liang996.github.io
permalink: :year/:month:day:abbrlink.html   # ★千万别改

# Home page
index_generator:
  per_page: 12                  # 首页每页 12 篇

# Pagination
per_page: 10                    # 归档等其它列表每页 10 篇

# Extensions
theme: hexo-theme-matery
```

> ⛔ **`permalink` 和文章里的 `abbrlink` 千万不要改、也不要删。**
> 本博客所有文章网址都是 `/2023/07306554.html` 这种形态：年份 + 月日 + 一个编号。
> 那个编号（`abbrlink`）由插件生成后写进 `.md` 开头。
> 改了 `permalink` 或删掉 `abbrlink` 行，**所有已发布文章链接全部失效**，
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
  # 想加一项就照着格式往下写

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

socialLink:                  # 首页社交链接
  github: https://github.com/liang996
  email: 445143561@qq.com

reward:                      # 文章末尾打赏二维码
  enable: true
  wechat: /medias/reward/wx.png
  alipay: /medias/reward/zfb.png

profile:                     # "关于我"页面信息
  avatar: /medias/head.jpeg
  career: Software Engineer

valine:                      # 文章评论区（当前启用）
  enable: true
```

主题里还有 `gitalk / gitment / disqus / livere` 四种评论服务可切换：
把 `valine.enable` 改成 `false`，再把想要的那个 `enable` 改成 `true` 并填好参数。

### 首页轮播：白名单（想换轮播只改这里）

首页大轮播**只展示白名单里的文章**，顺序就是白名单的顺序：

```yaml
cover:
  useConfig: false
  # 轮播白名单：按文章 front-matter 里的 title 精确匹配（不是文件名！）
  posts:
    - 个人面试记录一
    - 个人面试记录二
    - 个人面试总结三
    - 2023年面试总结
    - 2026年春前端面试（一）
    - 2026年春深圳-前端面试（二）
    - vue常见面试题
```

要点：

- 填的是文章**标题**（`title:` 的值），不是文件名
- 标题必须**一字不差**。例如文件叫 `2026年春-前端面试（一）.md`，但它里面的 `title` 是 `2026年春前端面试（一）`（没有短横线），白名单就要按 `title` 写
- 轮播图片用文章的 `img`（没有就随机挑一张封面图）
- 把 `posts:` 留空或整段删掉，会退回旧逻辑：所有 `cover` 为真的文章都进轮播

---

## 7. 发布到网上（部署）

### ⛔ 先说最重要的一条：不要用 `npx hexo deploy`

本项目装的 `hexo-deployer-git` 在部署时会执行 **强制推送**，
后果是：**master 上的源码（`source/`、`themes/`、`_config.yml` 等）会被全部抹掉**，
master 会变成"只有网页"的分支。源码不会彻底丢（其他分支还有），但每次都得重新同步，很折腾。

所以本项目改用下面的**手动提交产物**方式。

### 正确的部署步骤

**第 1 步：本地确认没问题**

```powershell
npx hexo server
```

浏览器看一遍，确认无误后 `Ctrl + C` 停掉。

**第 2 步：生成静态网页**

```powershell
npx hexo clean
npx hexo g
```

看到 `INFO  454 files generated in 1 min` 就成功了。

**第 3 步：确认在 master 分支**

```powershell
git checkout master
```

**第 4 步：把 `public/` 的内容覆盖到仓库根目录**

```powershell
robocopy public . /E /IS /NFL /NDL /NJH /NJS /NP
```

> ⚠️ **一定要用 `robocopy`，不要用 `Copy-Item -Recurse`**。
> `Copy-Item` 会把文件夹套一层（变成 `2020/2020/...`），原来的文件不会被覆盖。

**第 5 步：提交并推送**

```powershell
git add -A -- 2020 2021 2022 2023 2026 about archives categories contact css friends gallery js libs medias page resume tags 404.html atom.xml favicon.png index.html search.xml
git commit -m "更新站点构建产物"
git push origin master
```

> 如果 `public/` 里出现了上面列表没有的**新顶层文件夹**（比如新的年份目录），
> 记得把它也加到 `git add` 那一行里。

**第 6 步：等 1~2 分钟，看线上**

打开 <https://liang996.github.io>，没变化就按 `Ctrl + F5` 强制刷新。

### 关于 `.nojekyll`（必须保留）

master 根目录有一个空文件 `.nojekyll`，**不要删**。

原因：GitHub Pages 默认用 Jekyll 构建。master 根目录现在有 `_config.yml`、`source/` 等源码，
Jekyll 构建会失败，线上就一直停在旧版本（可以在仓库的 Actions 页看到 `Build with Jekyll` 报错）。
有了 `.nojekyll`，Pages 会直接把分支里的静态文件发出去，构建才能成功。

### 部署配置（仅供了解，不要用它部署）

```yaml
deploy:
  type: git
  repo: https://github.com/liang996/liang996.github.io.git
  branch: master
```

---

## 8. 部署完：让所有分支保持同步

本仓库要求 **master / dev / bl / dev-backup-20261203 四个分支内容完全一致**。
每次在 master 上提交后，把 master 合并到其他分支并推送：

```powershell
git checkout dev
git merge master --ff-only
git push origin dev

git checkout bl
git merge master -X theirs --no-edit
git push origin bl

git checkout dev-backup-20261203
git merge master --ff-only

git checkout master
```

说明：

- `dev`、`dev-backup-20261203` 能直接快进
- `bl` 有独立历史，必须普通合并；加 `-X theirs` 表示冲突一律取 master 的版本
- `dev-backup-20261203` 是本地备份分支，没有远程，不用 push

**校验是否真的同步了**（应该全部显示"与 master 内容完全一致"）：

```powershell
git diff --stat master dev
git diff --stat master bl
git diff --stat master dev-backup-20261203
```

---

## 9. 常用命令速查表

| 我想… | 命令 |
|---|---|
| 装依赖（第一次 / 依赖坏了） | `npm install` |
| 本地预览（边写边看） | `npx hexo server` |
| 换端口（4000 被占用） | `npx hexo server -p 5000` |
| 新建一篇文章 | `npx hexo new "文章标题"` |
| 新建草稿（预览时不发布） | `npx hexo new --draft "文章标题"` |
| 草稿转正式 | `npx hexo publish draft 文件名` |
| 新建一个页面 | `npx hexo new page "about"` |
| 清掉缓存和旧产物 | `npx hexo clean` |
| 只生成静态网页（不部署） | `npx hexo g` |
| 看 Hexo 版本 | `npx hexo version` |
| 看当前在哪个分支 | `git branch --show-current` |
| 提交源码改动 | `git add source themes _config.yml` → `git commit -m "说明"` → `git push` |
| ⛔ 部署 | **不要用 `hexo d`**，按[第 7 节](#7-发布到网上部署)手动提交产物 |

---

## 10. 遇到问题看这里

### ① 报错 `Cannot find module 'hexo'` / `npx hexo` 找不到命令

`node_modules` 没装或装坏了：

```powershell
npx hexo clean
npm install
npx hexo server
```

还不行就彻底重装（先手动把 `node_modules` 文件夹拖进回收站，再 `npm install`）。

### ② 报错 `ENOENT ... prismjs\themes\prism-tomorrow.css`

代码高亮插件缺文件，同样是依赖不完整：

```powershell
npm install prismjs --force
```

装完确认 `node_modules/prismjs/themes/prism-tomorrow.css` 真的存在。

### ③ 启动时报 `Port 4000 has been used`

```powershell
npx hexo server -p 5000          # 方案 A：换端口
```

方案 B：停掉占用 4000 的进程

```powershell
Get-NetTCPConnection -LocalPort 4000 -State Listen |
  Select-Object -ExpandProperty OwningProcess -Unique |
  ForEach-Object { Stop-Process -Id $_ -Force }
```

### ④ 改了文章但页面没变化

按顺序试：

1. 确认文件保存在 **`source/_posts/`**（不是根目录那些产物文件夹）
2. 浏览器 `Ctrl + F5` 强刷
3. `Ctrl + C` 停掉 server → `npx hexo clean` → `npx hexo server`
4. `.md` 开头两条 `---` 必须成对且在**第一行**，否则整篇解析失败

### ⑤ 线上没更新，本地是新的

按顺序查：

1. 推送成功了吗？`git log origin/master -1 --oneline` 看最新提交
2. 打开仓库的 **Actions** 页，看 `pages build and deployment` 是不是失败
3. 如果失败在 **Build with Jekyll**：确认 master 根目录的 `.nojekyll` 还在
4. 都没问题就等 1~2 分钟再 `Ctrl + F5`

### ⑥ 部署报权限错误 `Permission denied (publickey)` / `403`

SSH 公钥没加到 GitHub（Settings → SSH Keys），或仓库地址写错。
也可以改用 HTTPS：

```powershell
git remote set-url origin https://github.com/liang996/liang996.github.io.git
```

### ⑦ 图片显示不出来（小破图 / 空白）

- 图片必须放在 `themes/hexo-theme-matery/source/medias/` 下
- 文章里必须用**以 `/` 开头**的路径，例如 `/medias/xxx.png`
- 不要用 `../img/1.png` 这类相对路径，也不要用 `C:\Users\...` 本地路径

### ⑧ 中文标题的文章网址很长 / 乱码

本项目用 `abbrlink` 编号做链接（`/2023/07306554.html`），中文标题不影响网址，不用处理。

### ⑨ 首页 / 归档页数量对不上

首页每页 12 篇（`index_generator.per_page`），其它列表每页 10 篇（`per_page`），是设计如此，不是丢文章。

### ⑩ 不小心跑了 `hexo d`，master 源码没了

别慌，源码在其他分支还有：

```powershell
git checkout dev
git merge origin/master        # 如果远程 master 已被强推成纯网页，先别合
```

最稳的做法：master 被强推后，用 `bl` 或 `dev-backup-20261203` 的内容恢复 master，
再重新按第 7 节部署。**下次别再用 `hexo d`。**

### ⑪ 复制产物后出现 `2020/2020/...` 这种嵌套目录

说明用了 `Copy-Item -Recurse` 复制目录。删掉多出来的那层，改用 `robocopy`（第 7 节第 4 步）。

### ⑫ `git status` 一直显示 `tags/JavaScript` 或 `tags/javaScript` 被修改

Windows 文件名不区分大小写，两个只差大小写的路径会互相干扰。
以 `public/tags/` 里实际生成的目录名为准（现在是 `JavaScript`），
另一个路径用 `git rm --cached <路径>` 从版本库移除即可。

---

## 11. 分支说明

**四个分支，内容完全一致**（校验过 tree 相同）：

| 分支 | 说明 |
|---|---|
| `master` | ★ **部署分支**，GitHub Pages 从这里发布。源码和网页产物都在 |
| `dev` | 源码分支（历史主力），现在与 master 同一提交 |
| `bl` | 历史遗留分支（独立历史），内容与 master 一致 |
| `dev-backup-20261203` | 本地备份分支，无远程 |

**日常规则：**

1. 写文章、改配置 → 在 **master** 上做（其他分支也要保持一致）
2. 部署 → 按[第 7 节](#7-发布到网上部署)在 master 上提交产物
3. 部署完 → 按[第 8 节](#8-部署完让所有分支保持同步)同步其他分支

> 📌 换电脑时从**任意分支**克隆都可以（内容一样）。
> 以前"master 只有网页、必须从 dev 克隆"的说法已经过时了。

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
| Pages 发布方式 | master 分支根目录 + `.nojekyll`（不走 Jekyll） |
| 部署方式 | 手动提交 `public/` 产物到 master（**不用 `hexo d`**） |
| 启用的插件 | abbrlink、deployer-git（已停用）、filter-github-emojis、generator-archive/category/feed/index/search/tag、prism-plugin、renderer-ejs/marked/stylus、wordcount |
