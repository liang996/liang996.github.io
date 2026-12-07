---
title: git基本操作笔记
top: false
cover: false
toc: true
mathjax: true
summary: Git是一个免费的开源 分布式版本控制系统，旨在快速高效地处理从小型到大型项目的所有内容。
tags:
  - git
categories:
  - 工具
abbrlink: 51922
date: 2020-11-03 15:57:54
password:
---

目录
===
<!-- TOC -->
  - [目录](#目录)
  - [1. 什么是git](#1-什么是git)
  - [2.git与svn的区别](#2git与svn的区别)
  - [3.git的安装及其配置流程](#3git的安装及其配置流程)
  - [4.git的基本配置](#4git的基本配置)
  - [4.git的核心概念](#4git的核心概念)
  - [5.GIT仓库基本操作（版本库）](#5git仓库基本操作版本库)
  - [6.删除文件](#6删除文件)
  - [7.文件移动或者重命名文件（mv ）](#7文件移动或者重命名文件mv-)
  - [8.git远程仓库](#8git远程仓库)
  - [9.git标签](#9git标签)
  - [10.忽略特殊文件](#10忽略特殊文件)
  - [11. 三种「撤销」方式对比（面试高频）](#11-三种撤销方式对比面试高频)
  - [12. git reset 的三种模式](#12-git-reset-的三种模式)
  - [13. reflog：找回「消失」的提交](#13-reflog找回消失的提交)
  - [14. git stash：临时存一下工作现场](#14-git-stash临时存一下工作现场)
  - [15. cherry-pick：只摘取某几个提交](#15-cherry-pick只摘取某几个提交)
  - [16. merge 与 rebase 的区别](#16-merge-与-rebase-的区别)
  - [17. git switch / git restore：把 checkout 拆开](#17-git-switch--git-restore把-checkout-拆开)
  - [18. 游离 HEAD（detached HEAD）](#18-游离-headdetached-head)
  - [19. submodule：子模块](#19-submodule子模块)
  - [20. 常见事故处理速查](#20-常见事故处理速查)
  - [21. 面试高频问答速记](#21-面试高频问答速记)






Git是一个免费的开源 分布式版本控制系统，旨在快速高效地处理从小型到大型项目的所有内容。

## 1. 什么是git

**简单的理解**

* git是一个开源的分布式控制版本控制系统
* 可以有效记录每一次的修改提交操作
* 可以配合多个开发人员相互协调性的工作
* 可以将工程放在本地和远程操作

## 2.git与svn的区别

* git是分布式的，svn是集中式的，这个区别也是最为核心的区别：因为 Git 是分布式的，所以 Git 支持离线工作，在本地可以进行很多操作。而 SVN 必须联网才能正常工作。
* 在易用性这方面，SVN相对于git会好得多，简单易上手，对新手很友好。而git的使用，必须要先了解git的一些基本命令，如git init 、git pull、git push等等...
* Git 没有一个全局的版本号，而 SVN 有：目前为止这是跟 SVN 相比 Git 缺少的最大的一个特征。

## 3.git的安装及其配置流程

要使用Git，第一步当然是安装Git了

**在Linux上安装Git**

 
首先，你可以试着输入git，看看系统有没有安装Git：
```
$ git
The program 'git' is currently not installed. You can install it by typing:
sudo apt-get install git
```
像上面的命令，有很多Linux会友好地告诉你Git没有安装，还会告诉你如何安装Git。

如果你碰巧用Debian或Ubuntu Linux，通过一条**sudo apt-get install git**就可以直接完成Git的安装，非常简单。

很老的Debian或Ubuntu Linux，要把命令改为 `sudo apt-get install git-core`（现在的发行版基本都已经把包名统一成 `git` 了，`git-core` 属于历史遗留）。

如果是其他Linux版本，可以直接通过源码安装。先从Git官网下载源码，然后解压，依次输入：**./configure，make，sudo make install** 这几个命令安装就好了（注意是 `./configure`，不是 `./config`）。

补充：源码编译依赖 zlib、openssl、libcurl 等开发包，缺了 configure 会报错；Debian/Ubuntu 上可以先 `sudo apt-get install libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev`。

**Mac 平台上安装**

在 Mac 平台上安装 Git 最容易的当属使用图形化的 Git 安装工具，下载地址为：

http://sourceforge.net/projects/git-osx-installer/

> 补充（2026）：上面这个 SourceForge 上的 git-osx-installer 早已不再维护。现在 Mac 上推荐用 Homebrew：`brew install git`，或者直接装 Xcode Command Line Tools（`xcode-select --install`），自带的 git 也能满足日常使用。


**Windows 平台上安装**
  目前我个人的电脑用的是windows,所以我主要记录git在windows上面的安装操作
在 Windows 平台上安装 Git 同样轻松，有个叫做 msysGit 的项目提供了安装包，可以到 GitHub 的页面上下载 exe 安装文件并运行：

安装包下载地址：https://gitforwindows.org/ 或者直接搜索给git的安装

> 补充：msysGit 是早年的项目名，现在统一叫 **Git for Windows**，安装包自带 Git Bash、Git GUI 和 `git` 命令行，装完就能在右键菜单里看到 “Git Bash Here”。

**详细安装步骤如下：**

**1.从git官网下一个git安装包。**


![](https://i.loli.net/2020/11/03/ETc6CvP4uanpe1S.png)


**2.点击git.exe安装程序，点击【next】**

![](https://i.loli.net/2020/11/03/5bsQXZUk8cD4VfT.png)


**3.选择安装目录**


![](https://i.loli.net/2020/11/03/CBvfcdZoHIMLY31.png)


**4、选择组件**


![](https://i.loli.net/2020/11/03/oMqmPt3arcxTsvy.png)



**5、开始菜单目录名设置**


![](https://i.loli.net/2020/11/03/PtWElpKN6ZLg8qJ.png)



**6、选择使用命令行环境**


![](https://i.loli.net/2020/11/03/RoZtjObW4nwzrmp.png)


**7、以下三步默认，直接点击下一步**


![alt text](https://i.loli.net/2020/11/03/Kk6UhYdmEeq9rIw.png)

![](https://i.loli.net/2020/11/03/LZFDJTXVAbIMR4x.png)

![](https://i.loli.net/2020/11/03/OiAhgmCFPW1Sv8q.png)


 **8、安装完成**

 
![](https://i.loli.net/2020/11/03/cdtenhlJL2zI1DY.png)



 **9、检验是否安装成功**


回到电脑桌面，鼠标右击如果看到有两个git单词则安装成功

![](https://i.loli.net/2020/11/03/2JyHgUlkfeZSmFD.png)

## 4.git的基本配置
git提供了一个叫** git config** 的工具，它用于专门配置或读取相应的工作环境变量

在Git安装之后需要进行一些基本信息设置：


 **设置用户名**


```bash
git config --global user.name "你在github上面注册的用户名"
```
 **设置用户邮箱**


```bash
git config --global user.email "你在github上面注册的用户邮箱"
```

> 注意：`user.name` 和 `user.email` 后面是**一个**空格 + 双引号包起来的值，命令末尾**不要**加分号 `;`，也**不要**写成 `【空格】` 这种占位符（原文这里容易误导，实测带全角括号会直接被当成用户名的一部分）。


 **检查是否配置成功**

配置ok之后，我们用如下命令来看看是否配置成功:`git config --list`，或者查看 `~/.gitconfig` 文件（`vim ~/.gitconfig`，Windows 下是 `C:\Users\你的用户名\.gitconfig`）。
命令,如果显示内容是下面信息，则配置成功

```bash
[http]
    postBuffer = 2M
[user]
    name = runoob
    email = test@runoob.com
  ```

其他常用的查看/修改方式：

```bash
git config --list                 # 列出当前生效的所有配置（越靠后优先级越高）
git config --global --list        # 只看全局配置
git config user.name              # 只看某一项
git config --global --edit        # 直接编辑全局配置文件
```

Git 配置的优先级从高到低是：**仓库级（`.git/config`） > 用户级（`~/.gitconfig`，即 `--global`） > 系统级（`--system`）**。所以同一个 `user.name` 可以在某个仓库里单独覆盖全局设置。

 **注意如下：**

* git config命令的--global参数，用了这个参数，表示你这台机器上所有的Git仓库都会使用这个配置，当然也可以对某个仓库指定不同的用户名和Email地址.

* 设置用户名和用户邮箱时，一定不要忘记**在键和值之间打一个空格**（`user.name` 和值之间），值建议用英文双引号包起来；如果干脆没配置过 `user.name` / `user.email` 就直接 `git commit`，会报如下错误：

```bash
*** Please tell me who you are.  
Run
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"
to set your account's default identity.
Omit --global to set the identity only in this repository.
fatal: unable to auto-detect email address (got 'Administrator@V92I2BPQSUKZBCB.(none)')
```

## 4.git的核心概念


**git 最核心的一个概念就是工作流。**

* 工作区(Workspace)是电脑中实际的目录: 主要执行添加，编辑，修改文件等动作。

* 暂存区(Index)类似于缓存区域，临时保存你的改动： 主要是暂存已经修改的文件最后统一提交到git仓库中。

* 仓库区(Repository)，分为本地仓库和远程仓库： 是最终确定文件保存到仓库，成为一个新的版本，并对他人可见。



**简单的说,Git 工作的基本流程是**

* 克隆 Git 资源作为工作目录。
* 在克隆的资源上添加或修改文件。
* 如果其他人修改了，你可以更新资源。
* 在提交前查看修改。
* 提交修改。
* 如果发现错误，可以撤回提交并再次修改并提交。


## 5.GIT仓库基本操作（版本库）

**版本库的介绍（何为版本库）**

版本库又名也叫仓库，英文名 repository，可以简单的理解为一个目录，这个目录里面的使用文件都被给git管理起来，每个文件的修改、删除，git都会实时记录下来，这样方便了将每个每个时刻的更改恢复。

首先，选择一个合适的地方（我选择了D盘，我的电脑是Win 7），创建一个空目录：

```bash
$ cd D:      # 切换到D盘
$ mkdir Git  # 创建文件夹命令
$ cd Git     # 切换到指定文件夹命令
$ git init   # 初始化本地git仓库
```

> 提醒：代码块里 `#` 后面是注释，**不要**把 `//` 当注释写进命令里（bash 里 `//` 不是注释符，会被当成参数）。
**注意**: 如果你使用Windows系统，为了避免遇到各种莫名其妙的问题，请确保目录名（包括父目录）不包含中文。


**1. 初始化本地git仓库（git init）**


Git 使用 git init 命令来初始化一个 Git 仓库，Git 的很多命令都需要在 Git 的仓库中运行，所以 git init 是使用 Git 的第一个命令。

在执行完成 git init 命令后，Git 仓库会生成一个 .git 目录，它是git进行跟踪和管理版本库，禁止修改删改此文件(如果没看到可能是您的电脑不显示隐藏文件,在命令行工具运行 `ls -ah` 可查看);该目录包含了资源的所有元数据，其他的项目目录保持不变（不像 SVN 会在每个子目录生成 .svn 目录，Git 只在仓库的根目录生成 .git 目录）。

补充：`.git` 里最常被提到的几个东西——

* `objects/`：所有 blob / tree / commit 对象，Git 的"对象数据库"。
* `refs/`：分支、标签等引用，`refs/heads/` 是本地分支，`refs/remotes/` 是远程跟踪分支。
* `HEAD`：当前所在位置（通常指向某个分支，如 `ref: refs/heads/main`）。
* `index`：暂存区（是个二进制文件，不是目录）。
* `logs/`：reflog 的存放位置，**误删提交时的救命稻草**，不要随便清。

**2.把文件添加到版本库（git add <文件名>）**



我们新建一个文件，如gitNOte.txt文件，内容随便编辑，不过内容尽可能的有价值，内容编辑好后，一定要放到 你刚才创建的Git目录下（子目录也行），因为这是一个Git仓库，放到其他地方Git再厉害也找不到这个文件。


将一个文件放到Git仓库需要二步：

(1)使用git add将文件添加到仓库


```bash
$ git add gitNOte.txt
```
(2)使用git commit将文件提交到仓库


```bash
git commit -m "提交内容说明"
```

注：git commit命令，-m后面输入的是本次提交的说明，可以输入任意内容，当然最好是有意义的，这样你就能从历史记录里方便地找到改动记录。


**git commit详解**

commit可以一次提交多个自己想要指定提交的文件：
```
$ git add file1.txt
$ git add file2.txt
$ git add file3.txt
$ git commit -m "add 3 files."
```

也可以将全部文件添加

```
$ git add .   # 将当前目录下所有变动（新增/修改/删除）加入暂存区
$ git commit -m "将全部文件添加"
```

> 补充几个 `git add` 的高频变体：
> ```bash
> git add -A          # 把整个工作区的所有变动都加入暂存区（含删除）
> git add -u          # 只处理"已跟踪"文件的修改和删除，不含新建文件
> git add -p          # 交互式挑选要暂存的代码块（hunk），写好 commit 前很好用
> git add "*.js"      # 注意要加引号，交给 git 自己按通配符匹配，而不是先被 shell 展开
> ```
>
> 另外：`git commit -am "msg"` 里的 `-a` 只对**已跟踪**文件生效（等价于先 `git add -u`），**不会**把新建的未跟踪文件加进去（实测验证过）。想连新文件一起提交，还是得先 `git add`。


**git status详解**



我们已经成功地添加并提交了一个gitNOte.txt文件，现在我想继续修改gitNOte.txtt文件，

(1).查看文件内容命令

```
cat  gitNOte.txt  //查看文件内容命令 
```

(2).编辑文件内容命令 

```
vi gitNOte.txt  //编辑文件内容命令 
```

修改完成后现在，运行git status命令看看结果：

```bash
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:  gitNOte.txt

no changes added to commit (use "git add" and/or "git commit -a")

```

这句话的大致意思是，你已经对gitNOte.txt文件进行了修改操作，但还没有准备提交的修改，提交使用 `git add <file>`，放弃工作目录中的更改使用 `git checkout -- <file>`，放弃工作目录中的所有文件更改使用 `git checkout .`（新版 Git 提示的是 `git restore`，见后文「git switch / git restore」一节）。

**注意**：前面讲了我们把文件往Git版本库里添加的时候，是分两步执行的：

第一步是用git add把文件添加进去，实际上就是把文件修改添加到暂存区；
第二步是用git commit提交更改，实际上就是把暂存区的所有内容提交到当前分支。
因为我们创建Git版本库时，Git自动为我们创建了唯一一个master分支（Git 2.28+ 可以用 `git init -b main` 指定默认分支名），所以，现在，git commit就是往master分支上提交更改。
你可以简单理解为，需要提交的文件修改通通放到暂存区，然后，一次性提交暂存区的所有修改。

一旦提交后，如果你又没有对工作区做任何修改，那么工作区就是“干净”的,控制台将显示：

```bash
$ git status
On branch master
nothing to commit, working tree clean
```

> 小技巧：`git status -s`（或 `--short`）输出更紧凑，两列分别表示**暂存区**和**工作区**的状态：
> ```bash
> $ git status -s
> M  a.txt   # 第一列 M：已 add 进暂存区
>  M a.txt   # 第二列 M：工作区有改动但未 add
> MM a.txt   # 两边都有改动
> A  b.txt   # 新增，已暂存
> ?? c.txt   # 未跟踪（untracked）
> D  d.txt   # 已删除，已暂存
> UU e.txt   # 合并冲突（unmerged）
> ```

* git diff(查看修改内容)
比如你想知道gitNOte.txt文件在上一次更新时做了哪些改动 ，所以，需要用git diff这个命令看看，这个命令会显示你没改动前和改动后的内容显示给你，形成对比。

> 重要区分（很多人踩坑，实测验证过）：
> ```bash
> git diff            # 工作区 vs 暂存区（还没 add 的改动）
> git diff --staged   # 暂存区 vs HEAD（已经 add、还没 commit 的改动），也可写 --cached
> git diff HEAD       # 工作区 vs HEAD（add 没 add 都算上）
> git diff <commitA> <commitB>   # 任意两次提交之间
> git diff --stat     # 只看统计，不看具体内容
> ```

**git回退到某个历史版本（版本回退）**


使用`git log`命令查看所有的历史版本 

当你每提交一个更改时，会形成一个新版本，实际上Git就会把它们自动串成一条时间线。如果使用可视化工具查看Git历史，就可以更清楚地看到提交历史的时间线

**注意**：最新的提交版本在最上面，上一个版本就是 `HEAD^`，上上一个版本就是 `HEAD^^`，当然往上100个版本写100个^比较容易数不过来，所以写成 `git reset --hard HEAD~100`（注意 `^` 和 `~` 的区别：`HEAD^2` 表示第二个父提交，用在 merge commit 上；`HEAD~2` 表示往上数两代）。如果觉得上面的 git log 显示的信息太多的话，可以使用命令 `git log --pretty=oneline`（等号两边**不能有空格**，写成 `--pretty = oneline` 会直接报 `fatal: unrecognized argument`，实测过）；更常用的是 `git log --oneline`，效果一样且更短。

`git log` 其他常用参数：

```bash
git log --oneline --graph --all   # 带分支合并图的精简历史（--all 看所有分支）
git log -n 5                      # 只看最近 5 条
git log -p <file>                 # 看某个文件的逐次改动内容
git log --stat                    # 每次提交改了哪些文件、多少行
git log --author="张三"            # 按作者过滤
git log --since="2 weeks ago"     # 按时间过滤
git log --no-merges               # 不看 merge commit
```

回滚到指定的版本

获取某个历史版本的id，假设查到历史版本的id是`139dcfaa558e3276b30b6b2e5cbbb9c00bbdca96`

```bash
git reset --hard 139dcfaa558e3276b30b6b2e5cbbb9c00bbdca96
```

> 原文写的是 `git reset -- hard <id>`（`--` 和 `hard` 中间多了个空格）。这样写**不会报错**，但也**不会回滚**——Git 会把 `hard` 当成路径（pathspec）去匹配，结果什么都不会发生，属于最阴险的一类手误。`--hard` 必须连着写。

(3).把修改推到远程服务器

```bash
git push -u origin master
```

> 原文这里标的是「强制提交」，但 `git push -u origin master` **不是**强制推送，`-u` 的意思是 `--set-upstream`（把本地分支和远程分支建立跟踪关系）。真正的强制推送是：
> ```bash
> git push -f origin master            # --force
> git push --force-with-lease origin master   # 更安全：远程有别人新提交时拒绝覆盖
> ```
> 强推会覆盖远程历史，团队协作里要慎用，公共分支（main/master）上一般禁止。

**回到现在（版本还原）**

当你用 `git reset --hard HEAD^` 回退到过去版本时，再想恢复到回来，就必须找到你现在版本的id。Git提供了一个命令 `git reflog` 用来记录你的每一次命令：

**步骤1**.获取到版本号

```
git reflog   # 查看命令历史，以便确定要回到未来的哪个版本。
```


**步骤2**.根据显示的版本号回到现在

如我现在的版本号是：169dcfaa558e3276b30b6b2e5cbbb9c00bbdca96

```
git reset --hard  169dcfaa558e3276b30b6b2e5cbbb9c00bbdca96
```

> 原文这里是 `git rest --hard`（少了个 `e`），`rest` 不是 git 命令，会直接报 `git: 'rest' is not a git command`。

> 实测验证过的 reflog 恢复流程：
> ```bash
> $ git log --oneline
> cc18f56 c2
> 7ed1eb8 c1
> $ git reset --hard HEAD~1        # 回退，c2 从分支上看不到了
> HEAD is now at 7ed1eb8 c1
> $ git reflog                      # 但 reflog 还记着
> 7ed1eb8 HEAD@{0}: reset: moving to HEAD~1
> cc18f56 HEAD@{1}: commit: c2
> 7ed1eb8 HEAD@{2}: commit (initial): c1
> $ git reset --hard 'HEAD@{1}'     # 回到 c2
> HEAD is now at cc18f56 c2
> ```
> 也可以直接用 commit id：`git reset --hard cc18f56`。注意 `HEAD@{1}` 在 PowerShell / zsh 里要加引号，否则 `{` `}` 会被 shell 拦下。

**撤销修改（git checkout -- 文件名称）**



如果你在修改文件时，发现修改错了，想要撤销的话，可以使用以下命令：

```
git checkout -- <file>     # file指的是文件的名称，-- 和文件名之间要有空格
```

> 原文写成 `git checkout --<file>` / `git checkout --file`，实测 `--file` 会被 git 当成一个**不存在的选项**，直接报 `error: unknown option 'file'`；`--<file>` 虽然能跑，但和 `--` 连在一起时语义容易混。正确写法是 `git checkout -- <file>`。

命令 `git checkout -- gitNOte.txt` 意思就是，把gitNOte.txt文件在工作区的修改全部撤销，这里有两种情况：

一种是gitNOte.txt自修改后还没有被放到暂存区，现在，撤销修改就回到和版本库一模一样的状态；

一种是gitNOte.txt已经添加到暂存区后，又作了修改，现在，撤销修改就回到添加到暂存区后的状态。

总之，就是让这个文件回到最近一次git commit或git add时的状态。

**注意1** ：git checkout -- <file>里面的双杠`--`不能漏掉，如果没有加，则又是一个命令的意思：切换到另一个分支命令

Git同样告诉我们，用命令 `git reset HEAD <file>` 可以把暂存区的修改撤销掉（unstage），重新放回工作区（新版 Git 提示的是 `git restore --staged <file>`，两者等价）：
	
```bash
$ git reset HEAD  文件名
Unstaged changes after reset:
M	gitNOte.txt
```

git reset命令既可以回退版本，也可以把暂存区的修改回退到工作区。当我们用HEAD时，表示最新的版本。

**注意2** ：

* 当你只在工作区修改了文件内容，并且没有将该内容用`git add`命令添加到暂存区时，想直接丢弃工作区的修改时，适用于以下命令：

```
git checkout -- <file>
```

* 当你只在工作区修改了文件内容，并且已经将该内容用`git add`命令添加到暂存区时，想丢弃修改，分两步，适用于以下命令：

（1）回到没有添加到暂存区之前（unstage）

```
git reset HEAD -- <file>   # 在Git中，用HEAD表示当前版本；等价写法：git restore --staged <file>
```
（2）按照只在工作区修改了文件内容，没有将内容添加到暂存区的命令操作

```
git checkout -- <file>
```

> **这两步是不可逆的**：`git checkout -- <file>` 丢弃的是工作区里没提交的内容，丢了就真丢了（reflog 只记录 HEAD/分支的移动，**不记录**工作区文件内容）。所以丢弃前最好先 `git diff` 看清楚，或者先 `git stash` 存一份。


## 6.删除文件

一般情况下，你通常直接在文件管理器中把没用的文件删了，或者用rm命令删了：

```
rm  文件名                         # rm是remove单词的简称 （移除的意思）
```

Git知道你删除了文件，git status命令会立刻告诉你哪些文件被删除了，现在你有两个选择，一是确实要从版本库中删除该文件，那就用命令git rm删掉，并且git commit：

```bash
rm 文件名称
git status
git rm 文件名称
git commit -m "移除文件"
```
**注意1：**

* 先手动删除文件，然后使用 `git rm <file>` 和 `git add <file>` 效果是一样的（准确说是 `git add <file>` / `git add -A` 会把这个删除记录进暂存区）。
如果你不小心把不想删除的删除了，可以使用撤回命令.
	
```bash
git checkout -- <file>
```

> 注意这里只能救回「已提交过、尚未 commit 这次删除」的文件。如果已经 `git commit` 了，就只能用 `git revert <commit>` 或 `git reset --hard <commit>` 找回来（见后文）。

> **高频需求：只想让文件不再被 git 跟踪，但保留本地文件**（比如 `.env`、`node_modules` 被误提交了）：
> ```bash
> git rm --cached <file>          # 从暂存区/索引里移除，工作区文件保留（实测：文件还在，status 显示 D + ??）
> git rm -r --cached <dir>        # 目录要加 -r
> git commit -m "stop tracking <file>"
> # 之后再写进 .gitignore 才生效
> ```

**注意2：**  

*  如果删除之前修改过并且已经放到暂存区域的话，则必须要用强制删除选项 -f

```bash
git rm -f <file>
```

**注意3：**

* 可以递归删除，即如果后面跟的是一个目录做为参数，则会递归删除整个目录中的所有子目录和文件：

```bash
git rm -r *   # 建议这个命令不要轻易用
```
进入某个目录中，执行此语句，会删除该目录下的所有文件和子目录。

> 原文这里是 `git rm –r *`，用的是**破折号**（en dash）而不是减号，复制粘贴过去会直接报错。必须是半角 `-r`。
>
> 另外 `git rm -r *` 会把 `*` 展开成当前目录下所有条目（含未跟踪文件的名字），非常容易误删。删目录更稳妥的写法是直接点名：`git rm -r <目录名>`。

## 7.文件移动或者重命名文件（mv ）

我们先把刚移除的文件添加回来：

```bash
$ git add gitNOte
```
然后对其重命名:

```bash
$ git mv gitNOte  gitNOte.txt
$ ls
gitNOte.txt
```

> `git mv a b` 等价于 `mv a b && git rm a && git add b` 三步，Git 会把它识别成一次**重命名**（`git status -s` 显示 `R  a -> b`），而不是「删一个 + 新增一个」，所以 diff 和历史都更干净。实测确认 `git status --short` 输出的是 `R  a.txt -> a2.txt`。
>
> 如果不先 `git add`，直接手动在文件系统里改名字，Git 也会在 `git status` 时通过内容相似度自动识别成 rename（改得太多就识别不出来了）。




##  8.git远程仓库
Git是分布式版本控制系统，同一个Git仓库，可以分布到不同的机器上。怎么分布呢？

好在这个世界上有个叫GitHub的神奇的网站，从名字就可以看出，这个网站就是提供Git仓库托管服务的，所以，只要注册一个GitHub账号，就可以免费获得Git远程仓库。

由于你的本地Git仓库和GitHub仓库之间的传输是通过SSH加密的，目的（为了确保数据传输的可靠性，因为GitHub需要识别出你推送的提交确实是你推送的，而不是别人冒充的），如果你不配置相关命令，则每次本地仓库和远程仓库提交时，都需要验证密码，为了方便，所以，需要一点设置：

git设置免密码登录,生成ssh秘钥命令



**创建SSH Key**

```bash
ssh-keygen -t rsa -C "<email>"
```

> 原文这里用的是中文引号 `“”`，复制到终端会报 `unknown key type`。要用英文双引号。
>
> 2026 年的补充：现在更推荐 `ssh-keygen -t ed25519 -C "<email>"`（更快、密钥更短更安全）；`rsa` 也够用，但建议加 `-b 4096`。Windows 上 `~/.ssh` 实际路径是 `C:\Users\你的用户名\.ssh`。

**步骤1**：命令输入完成后，一直回车。会在本地生成一个**.ssh**文件夹，打开该文件夹会看到默认保存位置 `~/.ssh/id_rsa`（私钥，**绝不能外泄**） 和 `id_rsa.pub`（公钥），将生成的公钥用记事本打开，并复制。


**步骤2**：把id_rsa.pub里的复制内容添加到github的ssh keys里，一定不能有空格在密钥里面。
如下图：

![](https://i.loli.net/2020/11/03/6aDQ3o8p2LUlEAC.png)

“Add Key”，你就应该看到已经添加的Key：

![](https://i.loli.net/2020/11/03/uZiEL2kOsSdHMrK.png)

点“New SSH Key”，填上任意Title，在Key文本框里粘贴id_rsa.pub文件的内容

![](https://i.loli.net/2020/11/03/2gfhud9L6MSIbG7.png)



**测试连通性**


在git Bash 中输入以下代码

```bash
$ ssh -T git@github.com
```

当你输入以上代码时，会有一段警告代码，如：

```bash
The authenticity of host 'github.com (192.30.255.112)' can't be established.
RSA key fingerprint is 16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48.
Are you sure you want to continue connecting (yes/no)?
```

这是正常的，你输入 yes 回车既可。如果你创建 SSH key 的时候设置了密码，接下来就会提示你输入密码，如：

```
Enter passphrase for key '/home/jeremy/.ssh/id_rsa':
```

当然如果你密码输错了，会再要求你输入，直到对了为止。

密码正确后你会看到下面这段话，如：
```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```
如果用户名是正确的,你已经成功设置SSH密钥。如果你看到 “access denied” ，则表示拒绝访问，那么你就需要使用 https 去访问，而不是 SSH 。

> **重要更新**：GitHub 从 2021 年 8 月起**已经不再支持用账号密码做 HTTPS 推送**了。现在 HTTPS 方式必须用 **Personal Access Token（PAT）** 当密码：
> ```bash
> git clone https://github.com/用户名/仓库.git
> # 弹出的 Username 填 GitHub 用户名，Password 填 PAT（不是登录密码）
> ```
> 配一次免密可以开凭据助手：
> ```bash
> git config --global credential.helper store      # 明文存磁盘，慎用
> # Windows 上默认用 Git Credential Manager（装 Git for Windows 时自带）
> ```
> 所以现在主流做法还是**用 SSH**（如本文所讲）。

可以参考网站：

<a  href ="https://blog.csdn.net/haifeng_gu/article/details/72512026">git使用以及免密码登陆</a>

<a  href ="https://blog.csdn.net/chunyang_guo/article/details/12500577">解决每次push代码到github都需要输入用户名和密码的方法</a>

<a  href ="https://hetaoo.iteye.com/blog/2323944">git-ssh 配置和使用</a>

**注意事项**：在GitHub上免费托管的Git仓库，任何人都可以看到喔（但只有你自己才能改）。所以，不要把敏感信息放进去，造成信息泄露。如果你不想让别人看到Git库，有两个办法，一是：让GitHub把公开的仓库变成私有的，这样别人就看不见了（不可读更不可写）。另一个办法是自己动手，搭一个Git服务器，因为是你自己的Git服务器，所以别人也是看不见的。


**添加远程仓库（git　remote）**

现在的情景是，你已经在本地创建了一个Git仓库后，又想在GitHub创建一个Git仓库，并且让这两个仓库进行远程同步，这样，GitHub上的仓库既可以作为备份，又可以让其他人通过该仓库来协作，真是一举多得。


首先，登陆GitHub，然后，在右上角找到“New repository”按钮，创建一个新的仓库：

![](https://i.loli.net/2020/11/03/ipuMJHz6mKavBy5.png)

在Repository name填入ｓｔｕｄｙｇｉｔ，其他保持默认设置，点击“Create repository”按钮，就成功地创建了一个新的Git仓库：

![](https://i.loli.net/2020/11/03/7gPIEr5M8Uk3ncQ.png)

根据GitHub的提示，在本地的studygit仓库下运行命令

（１）将远程项目和本地项目进行关联

```bash
$ git remote add origin <远程仓库地址>   # origin是远程库的名字，这是Git默认的叫法，也可以改成别的，但是origin这个名字一看就知道是远程库
```

> 原文这里是 `＋　分支地址`（全角加号 + 全角空格）。必须换成真实的 URL，且是**远程仓库地址**而不是分支名，比如：
> ```bash
> git remote add origin git@github.com:你的用户名/studygit.git
> # 或者 HTTPS：
> git remote add origin https://github.com/你的用户名/studygit.git
> ```
> 常用配套命令：
> ```bash
> git remote -v                      # 查看已关联的远程仓库（fetch/push 地址）
> git remote set-url origin <新地址>  # 换地址（比如 HTTPS 改 SSH）
> git remote rename origin upstream  # 改名
> git remote remove origin           # 解除关联
> ```

（２）．第一次推送master分支的所有内容到远程仓库

```bash
$ git push -u origin master   # 第一次提交需要这么做，第二次提交就可以直接用 `git push origin master` 或者 `git push`
```


把本地库的内容推送到远程，用git push命令，实际上是把当前分支master推送到远程。

由于远程库是空的，我们第一次推送master分支时，加上了-u参数，Git不但会把本地的master分支内容推送的远程新的master分支，还会把本地的master分支和远程的master分支关联起来，在以后的推送或者拉取时就可以简化命令。

推送成功后，可以立刻在GitHub页面中看到远程库的内容已经和本地一模一样



**从远程库克隆（git clone）**

使用 git clone 拷贝一个 Git 仓库到本地，让自己能够查看该项目，或者进行修改。

如果你需要与他人合作一个项目，或者想要复制一个项目，看看代码，你就可以克隆那个项目。 执行命令：

```bash
 git clone [url]   # [url] 为你想要复制的项目
```
克隆完成后，在当前目录下会生成一个新目录，即远程仓库的目录名称。

**注意事项**：
要克隆一个仓库，首先必须知道仓库的地址，然后使用git clone命令克隆。另外，Git支持多种协议，包括https和ssh。

```bash
git clone <url> <自定义目录名>          # 指定本地目录名
git clone -b <分支名> <url>            # 克隆下来直接切到某个分支
git clone --depth 1 <url>              # 浅克隆，只拿最新一次提交（大仓库提速用）
git clone --recurse-submodules <url>   # 连子模块一起拉（见后文 submodule 一节）
```


**Git 分支管理**


几乎所有的版本控制系统都以某种形式支持分支。 使用分支意味着你可以把你的工作从开发主线上分离开来，以免影响开发主线。

有人把 Git 的分支模型称为必杀技特性，而正是因为它，将 Git 从版本控制系统家族里区分出来。

**创建分支命令**

```bash
git branch 分支名称
```

**切换分支命令**

```bash
git checkout <branchname>
```
当你切换分支的时候，Git 会用该分支的最后提交的快照替换你的工作目录的内容， 所以多个分支不需要多个目录。

> 提醒：`git checkout` 这个命令被塞了两种语义（切分支 + 还原文件），是 Git 历史上最大的坑。Git 2.23 起拆成了两个新命令（实测本机 git 2.53 都支持）：
> ```bash
> git switch <branchname>          # 只管切分支
> git switch -c <branchname>       # 创建并切过去（等价 checkout -b）
> git restore <file>               # 只管还原工作区文件（等价 checkout -- <file>）
> git restore --staged <file>      # 只管取消暂存（等价 reset HEAD <file>）
> ```
> 新项目建议直接用 `switch` / `restore`，不容易手滑。

**创建并切换分支**


git checkout命令加上-b参数表示创建并切换
```
git checkout -b <分支名称>
相当于以下两条命令
git branch <分支名称>
git checkout <branchname>
```

**列出分支基本命令**

```bash
git branch
```
没有参数时，git branch 会列出你在本地的分支,默认是master。

```bash
$ git branch
* master # 意思是：有一个叫做 master 的分支，并且该分支是当前分支
```

如果需要查看每一个分支的最后一次提交，可以运行 `git branch -v` 命令：

```bash
$ git branch -v
* master 85fc7e7 提交说明
  A      3b1a2c4 提交说明
```

其他常用查看方式：

```bash
git branch -a        # 本地 + 远程所有分支
git branch -r        # 只看远程分支
git branch --merged  # 已经合并进当前分支的分支（可以安全删掉）
git branch --no-merged
```

如果我们要手动创建一个分支。执行 `git branch <branchname>` 即可。

```bash
$ git branch A  # A为分支名称
$ git branch
* master
  A
```
现在我们可以看到，有了一个新分支 A。

当你以此方式在上次提交更新之后创建了新分支，如果后来又有更新提交， 然后又切换到了 A 分支，Git 将还原你的工作目录到你创建分支时候的样子。

使用分支将工作切分开来，从而让我们能够在不同开发环境中做事，并来回切换。


**删除分支**


```bash
git branch -d 分支名称
```

> 原文写的是 `git breach -d`（多了个 `a`），`breach` 不是 git 命令。

例如我们要删除A分支：

```bash
$ git branch
* master
  A
$ git branch -d A
Deleted branch A (was 85fc7e7).
$ git branch
* master
```

> 补充：`-d` 只删**已经合并**的分支；分支还有未合并的提交时它会拒绝（实测报 `error: the branch 't1' is not fully merged`），这时才用 `-D`。另外**不能删除当前所在分支**，要先切走。

**分支合并**

一旦某分支有了独立内容，你终究会希望将它合并回到你的主分支。 你可以使用以下命令将任何分支合并到当前分支中去：

```bash
git merge <branch>
```

> 原文只写了 `git merge`，少了分支名参数。`git merge` 后面必须跟要合并进来的分支。

切换回master分支后，把A分支的工作成果合并到master分支上：
```bash
$ git merge A
```
合并完后就可以删除分支:
```bash
$ git branch -d  A 
```
如果真的想要删除分支并丢掉那些工作，如同帮助信息里所指出的，可以使用 -D 选项强制删除它。

Git鼓励大量使用分支：
```bash
查看分支：git branch

创建分支：git branch <name>

切换分支：git checkout <name>（新版：git switch <name>）

创建+切换分支：git checkout -b <name>（新版：git switch -c <name>）

合并某分支到当前分支：git merge <name>

删除分支：git branch -d <name>
强制删除分支：git branch -D <name>
```


**解决分支合并的冲突**

如果master分支和A分支各自都分别有新的提交，这种情况下，Git无法执行“快速合并”，只能试图把各自的修改合并起来，但这种合并就可能会有冲突，

Git用 `<<<<<<<`，`=======`，`>>>>>>>` 标记出不同分支的内容（实测输出如下）：

```
<<<<<<< HEAD
main
=======
dev
>>>>>>> dev
```

`<<<<<<< HEAD` 到 `=======` 之间是**当前分支**的内容，`=======` 到 `>>>>>>> dev` 之间是**被合并分支**的内容。手动改成想要的样子，把这三行标记删掉，然后：

```bash
$ git add gitnote.txt 
$ git commit -m "conflict fixed"
[master cf810e4] conflict fixed
```

**注意**：
当Git无法自动合并分支时，就必须首先解决冲突。解决冲突后，再提交，合并完成。

解决冲突就是把Git合并失败的文件手动编辑为我们希望的内容，再提交。

用 `git log --graph` 命令可以看到分支合并图（推荐 `git log --oneline --graph --all`）。

冲突处理的完整流程和几个实用命令：

```bash
git status                  # 看哪些文件冲突了（显示 UU / both modified）
git diff                    # 看冲突的具体内容
git merge --abort           # 后悔了：直接放弃这次合并，回到合并前的状态
git checkout --ours <file>  # 冲突文件直接用「我这边」的版本（--ours / --theirs 要配合 checkout）
git checkout --theirs <file>
git add <file>              # 标记冲突已解决（必须 add，commit 才会结束合并）
git commit -m "fix conflict"
```

> 注意 `git merge --abort` 只在**合并还没 commit** 的时候有效。已经提交了想反悔，就用 `git reset --hard HEAD~1` 或 `git revert`。

**多人协作**

当你从远程仓库克隆时，实际上Git自动把本地的master分支和远程的master分支对应起来了，并且，远程仓库的默认名称是origin。

要查看远程库的信息，用`git remote`：
```bash
$ git remote
origin
```
或者，用`git remote -v`显示更详细的信息：
```bash
$ git remote -v
origin  git@github.com:michaelliao/learngit.git (fetch)
origin  git@github.com:michaelliao/learngit.git (push)
```
上面显示了可以抓取和推送的origin的地址。如果没有推送权限，就看不到push的地址。


**推送分支**

推送分支，就是把该分支上的所有本地提交推送到远程库。推送时，要指定本地分支，这样，Git就会把该分支推送到远程库对应的远程分支上：
```bash
$ git push origin master
```
如果要推送其他分支，比如dev，就改成：
```bash
$ git push origin dev
```

创建远程origin的dev分支到本地，于：
```bash
$ git checkout -b dev origin/dev
```

> 上面这条是「本地还没有 dev 分支」时用的：创建并切到 dev，同时跟踪 origin/dev。更通用的写法是：
> ```bash
> git switch -c dev origin/dev     # 新版
> git fetch origin                 # 先把远程分支信息拉下来
> git switch dev                   # 现代 Git 会自动创建跟踪分支
> ```

多人协作的工作模式通常是这样：

首先，可以试图用`git push origin <branch-name>`推送自己的修改；

如果推送失败，则因为远程分支比你的本地更新，需要先用git pull试图合并；

如果合并有冲突，则解决冲突，并在本地提交；

没有冲突或者解决掉冲突后，再用git push origin <branch-name>推送就能成功！

如果`git pull`提示`no tracking information`，则说明本地分支和远程分支的链接关系没有创建，用命令 `git branch --set-upstream-to=<branch-name> origin/<branch-name>`（更简单的写法：`git push -u origin <branch-name>` 推一次就自动建好跟踪关系）。

这就是多人协作的工作模式，一旦熟悉了，就非常简单。

> **`git fetch` 和 `git pull` 的区别（面试常问）**
> ```bash
> git fetch origin            # 只把远程的 commit / 分支信息下载到本地的远程跟踪分支（origin/xxx），不改当前分支、不改工作区
> git pull                    # = git fetch + git merge（或 git rebase，取决于配置）
> git pull --rebase           # 用 rebase 方式整合，避免多出一堆 merge commit
> ```
> 推荐日常流程：先 `git fetch`，用 `git log --oneline HEAD..origin/main` / `git diff` 看看远程改了啥，确认没问题再 `git merge` 或 `git rebase`。直接 `git pull` 省事但更容易意外引入冲突。
>
> 另外，`git pull` 默认会生成 merge commit；团队里通常会配 `git config --global pull.rebase true` 统一成 rebase。


## 9.git标签
发布一个版本时，我们通常先在版本库中打一个标签（tag），这样，就唯一确定了打标签时刻的版本。将来无论什么时候，取某个标签的版本，就是把那个打标签的时刻的历史版本取出来。所以，标签也是版本库的一个快照。你可以使用 git tag 给它打上标签。


**创建标签**

　　在Git中打标签非常简单，首先，切换到需要打标签的分支上
```bash
$ git checkout master
Switched to branch 'master'  # 切换到分支“master”
```

> 原文这里写的是 `git branch -b master`，**这个命令不存在**——`git branch` 没有 `-b` 选项（`-b` 是 `git checkout` / `git switch` 的参数）。实测 `git branch -b master` 会报 `error: unknown switch 'b'`。切换分支要用 `git checkout master` 或 `git switch master`。

现在，我想为我的gitstudy 项目发布一个"1.0"版本。 我们可以用 `git tag -a v1.0 -m "..."` 命令给最新一次提交打上（HEAD）"v1.0"的标签。

指定标签并描述标签信息
	
```bash
$ git tag -a v1.0 -m "描述内容"
```
**注意1.**：`git tag -a <标签名> -m <说明文字>` 里，`-a` 表示创建一个**带注解（annotated）的标签**，后面的 `v1.0` 才是标签名；`-m` 指定说明文字。不用 `-a`（即 `git tag v1.0`）也可以执行，那样创建的是**轻量标签（lightweight tag）**——它只是一个指向 commit 的指针，不会记录这标签是啥时候打的、谁打的，也不能加注解。我推荐一直创建带注解的标签。用 `git show v1.0` 可以看到在提交对象信息上面列出了此标签的提交者和提交时间，以及相应的标签说明。

补充两种标签的区别（面试常问）：

| | 轻量标签 `git tag v1.0` | 附注标签 `git tag -a v1.0 -m "..."` |
|---|---|---|
| 本质 | 指向 commit 的指针（存在 refs/tags） | 独立的 tag 对象，含作者、时间、说明 |
| 可否写说明 | 不能 | 能 |
| `git show` 输出 | 只有 commit 信息 | 先是 tag 信息，再是 commit |
| 能否被签名 | 不能 | 能（`-s` / `-u <keyid>`） |
| 适用场景 | 临时本地标记 | 正式发版 |

> 原文示例里的 `-m “描述内容”` 用的是中文引号，复制进终端会出问题，要用英文双引号。

**查看标签**

默认标签是打在最新提交的commit上的。有时候，如果忘了打标签怎么办呢？方法是找到历史提交的commit id，然后打上就可以了

（1）.先用命令查看每次提交commit id

```bash
git log --oneline  # 将会显示每次提交的commit id
```


（2）.比方说要对create b.txt这次提交打标签，它对应的commit id是9ac9296，敲入命令


```bash
git tag v0.9 9ac9296
```

**注意**，标签不是按时间顺序列出，而是按字母（字典序）排序的。查看标签信息可以用以下命令：

（3）。可以用命令git tag查看所有标签：
```bash
$ git tag
v0.9
v1.0
```

其他筛选方式：

```bash
git tag -l "v1.*"         # 按通配符筛选
git tag -n                # 列出标签的同时显示说明文字
git tag --sort=-creatordate   # 按创建时间倒序（想按时间看就用这个）
```

（4）.可以用git show <tagname>查看标签信息


```
git show v1.0
```

**删除标签**

如果标签打错了，也可以删除
```
$ git tag -d  标签名称
```
因为创建的标签都只存储在本地，不会自动推送到远程。所以，打错的标签可以在本地安全删除。

　　默认情况下，git push并不会把标签传送到远端服务器上，只有通过显式命令才能推送标签到远端仓库
```
$ git push origin <tagname>
```
或者，一次性推送全部尚未推送到远程的本地标签
```
$ git push origin --tags
```
如果标签已经推送到远程，要删除远程标签就麻烦一点，先从本地删除
```
$ git tag -d  标签名称
```

然后，从远程删除。删除命令也是push，但是格式如下

```
git push origin :refs/tags/<tagname>
```

> **原文这里写的是 `git push origin 标签名称`，这是错的**——实测 `git push origin v1.0` 是**推送**这个标签，不是删除。正确的两种写法（都实测验证过）：
> ```bash
> git push origin :refs/tags/v1.0     # 老写法：推一个空引用过去，等于删除
> git push origin --delete v1.0       # 新写法，语义更清楚
> ```
> 另外，标签和分支在远程是**同名空间**（`refs/tags/` 和 `refs/heads/` 分开），所以 `git push origin v1.0` 推的是 tag；想推同名分支要写全 `git push origin v1.0:refs/heads/v1.0`。


最后一个问题，如何查看发送到远程的标签呢？

点击Github项目中的release即可看到。

# 10.忽略特殊文件

有些时候，你必须把某些文件放到Git工作目录中，但又不能提交它们，比如保存了数据库密码的配置文件啦，等等，这个时候，你急需要一个办法把不想提交的东西不上传到仓库。好在Git考虑到了大家的感受，这个问题解决起来也很简单，在Git工作区的根目录下创建一个特殊的.gitignore文件，然后把要忽略的文件名填进去，Git就会自动忽略这些文件。

**创建.gitignore文件**



创建一个文件，文件名就叫做 `.gitignore`（**前面一个点，后面没有点**）。原文说「前后都要有一个点，保存之后系统会自动重命名」，这个说法不对——`.gitignore.` 只是一个普通文件名，Git 不会认它。用 git bash 的话：`touch .gitignore`（注意 `touch` 后面要有空格，原文写成了 `git bush` / `touch.gitignore`）。

`.gitignore` 本身要提交进仓库，这样团队成员拉下来就自动生效。除了根目录，子目录里也可以放 `.gitignore`，作用范围是它所在的那个目录。

**gitignore 的语法**

以问号 `?` 通配单个字符

以星号 `*` 通配多个字符（不含 `/`）

以斜杠 `/` 开头表示**从 .gitignore 所在目录算起的绝对路径**

以斜杠 `/` 结尾表示**只匹配目录**，不匹配文件

以方括号 `[]` 包括单个字符的匹配列表（如 `[abc]`、`[0-9]`）

以叹号 `!` 表示**不忽略**匹配到的文件或目录

`**` 匹配任意层级目录，如 `a/**/b` 能匹配 `a/b`、`a/x/b`、`a/x/y/b`

以 `#` 开头的行是注释；空行会被忽略

**匹配顺序（原文这里说反了，已修正）**

Git 是**从上往下**逐行匹配的，**但后面的规则优先级更高**——也就是「最后一条匹配到的规则生效」。

原文写的是「如果前面的规则匹配的范围更大，则后面的规则将不会生效」，实测结果相反：

```bash
# 顺序 A：先忽略所有 .log，再排除 keep.log
*.log
!keep.log
# 结果：keep.log 会被跟踪（后面覆盖前面）

# 顺序 B：反过来写
!keep.log
*.log
# 结果：keep.log 被忽略（后面覆盖前面）
```

所以想让某个文件「不被忽略」，那条 `!` 规则必须写在对应的忽略规则**后面**。

**实例**

（1）规则： fd1/*
　　说明：忽略目录 fd1 下的全部内容；注意，不管是根目录下的 /fd1/ 目录，还是某个子目录 /child/fd1/ 目录，都会被忽略；


（2）规则：/fd1/*
　　说明：忽略根目录下的 /fd1/ 目录的全部内容；


（3）规则：
    /*
    !.gitignore
    !/fw/bin/
    !/fw/sf/
    
 说明：忽略全部内容，但是不忽略 .gitignore 文件、根目录下的 /fw/bin/ 和 /fw/sf/ 目录；


**几个最容易踩的坑（都实测过）**

1. **`.gitignore` 对「已经跟踪」的文件无效**。文件一旦被 `git add` 过，写进 `.gitignore` 也照样会显示改动。要先取消跟踪：
   ```bash
   git rm --cached <file>      # 目录加 -r
   git commit -m "untrack <file>"
   ```
2. **忽略规则只影响「未跟踪文件」**，`git add` 一个已被忽略的文件会被拒绝，要用 `git add -f <file>` 强制添加。
3. **想检查某文件为什么被忽略**：
   ```bash
   git check-ignore -v <file>     # 会告诉你是哪一行的哪条规则命中的
   git status --ignored           # 列出被忽略的文件
   ```
4. **全局忽略**（比如所有仓库都不想提交的 `.DS_Store`、`Thumbs.db`）：
   ```bash
   git config --global core.excludesfile ~/.gitignore_global
   ```
5. **目录整体被忽略后，里面的文件就再也「排除」不回来了**。想忽略 `build/` 目录但保留 `build/.gitkeep`，必须写成：
   ```
   build/*
   !build/.gitkeep
   ```
   而不是 `build/` + `!build/.gitkeep`（后者无效，因为目录整体已被排除，Git 不会往里看）。
6. 常用的一份前端 `.gitignore` 骨架：
   ```
   node_modules/
   dist/
   build/
   .env
   .env.local
   *.log
   .DS_Store
   Thumbs.db
   .idea/
   .vscode/
   coverage/
   ```
7. GitHub 官方提供了各语言的模板：https://github.com/github/gitignore ，可以直接抄。
8. **提交了密码/密钥怎么办**：`.gitignore` 救不了已经提交的历史。正确做法是先去平台把密钥吊销重置，再用 `git filter-repo`（推荐）或 BFG Repo-Cleaner 重写历史，然后强推。详见后文「常见事故处理」。

# 11. 三种「撤销」方式对比（面试高频）

Git 里「撤销」有三条完全不同的路，选错就丢代码：

| 场景 | 用什么 | 会不会改写历史 | 会不会丢工作区内容 |
|---|---|---|---|
| 改了文件，还没 `add` | `git checkout -- <file>` / `git restore <file>` | 否 | **会丢**（不可恢复） |
| `add` 了，还没 `commit`，想取消暂存 | `git reset HEAD <file>` / `git restore --staged <file>` | 否 | 不丢（回到工作区） |
| `commit` 了，想改说明或补文件 | `git commit --amend` | 是（改最后一条） | 不丢 |
| `commit` 了，想整个撤掉，但保留改动 | `git reset --soft HEAD~1` | 是 | 不丢（回到暂存区） |
| `commit` 了，想撤掉并保留在工作区 | `git reset HEAD~1`（默认 mixed） | 是 | 不丢（回到工作区） |
| `commit` 了，想彻底当没发生过 | `git reset --hard HEAD~1` | 是 | **会丢** |
| 已经 `push` 到公共分支，想安全撤销 | `git revert <commit>` | 否（新增一条反向提交） | 不丢 |
| 已经 `push` 到自己的分支，团队允许改历史 | `git reset --hard <commit>` + `git push -f` | 是 | 会丢 |

核心口诀：

* **`reset` 是「把指针往回拨」**——改写历史，适合本地没推出去的提交。
* **`revert` 是「再提交一次把改动反着做」**——不改历史，适合已推送的公共分支。
* **`checkout` / `restore` 是「还原文件内容」**——不涉及提交历史。

> `git revert` 实测输出：
> ```bash
> $ git revert --no-edit HEAD
> [main 7d95909] Revert "c2"
>  1 file changed, 1 insertion(+), 1 deletion(-)
> $ git log --oneline
> 7d95909 Revert "c2"
> 212c41e c2
> 5fb334a c1
> ```
> 常见变体：`git revert --no-commit <commit>`（只改工作区/暂存区，不自动提交，方便一次 revert 多个）；`git revert HEAD~3..HEAD`（revert 一个区间）。

# 12. git reset 的三种模式

`git reset` 后面跟的 `--soft` / `--mixed` / `--hard` 决定**指针、暂存区、工作区**分别动不动。三者实测结果：

假设当前有 c1、c2 两次提交，现在 `git reset xxx HEAD~1`：

```bash
# --soft：只移动 HEAD/分支指针。暂存区和工作区原样不动
$ git reset --soft HEAD~1
$ git status -s
M  a.txt          # 改动还在暂存区（前两列第一列有 M），直接 commit 即可

# --mixed（默认，可省略）：移动指针 + 重置暂存区。工作区不动
$ git reset HEAD~1
Unstaged changes after reset:
M	a.txt
$ git status -s
 M a.txt          # 改动退回到工作区，还没 add

# --hard：指针、暂存区、工作区全部重置。改动直接消失
$ git reset --hard HEAD~1
HEAD is now at 1e5355d c1
$ git status -s
                  # 干净，什么都没了
```

记忆方式：**soft 最温柔，hard 最暴力**。危险等级：`--soft` < `--mixed` < `--hard`。

补充：

```bash
git reset --hard                # 不带参数：把暂存区+工作区重置到 HEAD（丢弃所有未提交改动）
git reset <file>                # 只把某个文件从暂存区撤出（等价 git restore --staged <file>）
git reset --keep <commit>       # 移动指针但保留工作区里与目标不冲突的本地改动
```

> `--hard` 丢掉的**未提交**改动是找不回来的（reflog 只记录 HEAD/分支移动，不记录工作区文件内容）。所以 `--hard` 之前先 `git stash` 或 `git diff` 确认。

# 13. reflog：找回「消失」的提交

`git log` 只显示**当前可达**的提交；一旦 `reset --hard` / `rebase` / 强推，从分支上就看不到了，但对象其实还在。`git reflog` 记录的是**HEAD 和各分支每一次移动的历史**，是误操作后的救命稻草。

```bash
git reflog                  # HEAD 的移动历史（默认）
git reflog show <branch>    # 某个分支的移动历史
git reflog --date=iso       # 带完整时间
```

`reflog` 里的 `HEAD@{n}` 写法：

```bash
HEAD@{0}    # HEAD 最近一次所在位置
HEAD@{1}    # 上一次
HEAD@{3}    # 三次之前
HEAD@{yesterday}          # 按时间
master@{2.days.ago}
```

典型事故恢复流程：

```bash
# 事故 1：reset --hard 之后发现回退错了
git reflog                      # 找到误操作前的 commit id
git reset --hard <那个commit id>
# 或者
git reset --hard 'HEAD@{1}'

# 事故 2：git reset --hard 把还没提交的改动也清了 —— git 救不了工作区内容，只能靠 IDE 本地历史/编辑器缓存

# 事故 3：误删了分支
git reflog                      # 找到该分支最后一次提交
git branch <分支名> <commit id>  # 用这个 commit 重新建一个分支

# 事故 4：rebase 之后发现搞错了
git reflog                      # 找到 rebase 之前的 HEAD
git reset --hard 'HEAD@{5}'
```

注意事项：

* reflog 是**本地**的，不会推送，也不会被别人看到。
* reflog 有过期时间（默认 90 天，可通过 `gc.reflogExpire` 配置），`git gc` 会清理过期条目。别拖太久。
* 找回之后如果需要保留，最好立刻 `git branch <新分支名>` 把这个 commit 钉住，否则后续 gc 可能真把它清掉。

# 14. git stash：临时存一下工作现场

场景：正在改一个功能，突然要切分支修 bug，但当前改动还没写完不想提交（或者切分支会被冲突挡住）。`git stash` 就是把工作区 + 暂存区的改动「存起来」，让工作区回到干净状态。

```bash
git stash                     # 把改动存起来，工作区变干净
git stash push -m "登录页半成品"   # 带说明，推荐
git stash list                # 看存了哪些
git stash show -p 'stash@{0}' # 看某个 stash 的具体内容（-p = patch）
git stash pop                 # 取回最近一个并从列表里删掉
git stash apply 'stash@{1}'   # 取回指定一个，但保留在列表里
git stash drop 'stash@{0}'    # 丢弃某个 stash
git stash clear               # 清空所有 stash（慎用）
git stash branch <新分支名>    # 用某个 stash 的内容直接开一个新分支（最稳的恢复方式）
```

实测输出参考：

```bash
$ git stash push -m "wip1"
Saved working directory and index state On main: wip1
$ git stash list
stash@{0}: On main: wip1
$ git stash show -p 'stash@{0}'
diff --git a/a.txt b/a.txt
...
$ git stash pop
Dropped refs/stash@{0} (d57071bfbfc6842c6137f67a62c1694f53ff40e0)
```

几个坑：

* **`git stash` 默认不包含未跟踪文件**。要连新建的文件一起存，加 `-u`（`--include-untracked`），要连被忽略的文件也一起，加 `-a`。
  ```bash
  git stash -u
  ```
* **stash 是栈**，`stash@{0}` 是最近一次，`stash@{1}` 更早。注意在 PowerShell / zsh 里 `stash@{0}` 要加引号。
* **`git stash pop` 可能冲突**，冲突时 stash 不会被删（方便你重试），解决冲突后 `git add` + `git stash drop`。
* `git stash` 是本地行为，不会跟着 push 走，换电脑就没了。

# 15. cherry-pick：只摘取某几个提交

场景：dev 分支上有个 bug 修复提交，想把它单独弄到 master 上，但不想把 dev 的其他提交都合并进来。

```bash
git cherry-pick <commit-id>              # 把某个提交的改动复制到当前分支，生成一条新提交
git cherry-pick <id1> <id2> <id3>        # 多个（按顺序）
git cherry-pick <id1>..<id4>             # 一个区间（不含 id1）
git cherry-pick --no-commit <id>         # 只把改动放工作区/暂存区，不自动提交
git cherry-pick --continue               # 解决冲突后继续
git cherry-pick --abort                  # 放弃，回到 cherry-pick 之前
git cherry-pick --skip                   # 跳过当前这条
```

实测：

```bash
$ git switch main
$ git cherry-pick f1
[main e379aec] add b
 1 file changed, 1 insertion(+)
 create mode 100644 b.txt
```

要点：

* cherry-pick 生成的是**新的 commit id**，内容一样但身份不同（作者保留，提交者变成你）。
* 同一个改动如果被 cherry-pick 过，之后再 merge 那条分支时，Git 靠 commit id 识别不了，可能造成「重复改动」或冲突。用 `git cherry-pick -x <id>` 会在提交说明里记下原始 commit id，方便追溯。
* 适合「摘一个补丁」，不适合「长期维护两条分支」，长期还是用 merge / rebase。

# 16. merge 与 rebase 的区别

这是面试必考题。

```bash
# merge：把两个分支的历史合并，会多出一条 merge commit
git switch main
git merge dev

# rebase：把当前分支的提交「摘下来」，重放到目标分支最新位置
git switch dev
git rebase main
```

区别：

| | merge | rebase |
|---|---|---|
| 历史形态 | 保留真实分支结构，有分叉和 merge commit | 变成一条直线，看不出曾经分过叉 |
| commit id | 原有提交 id 不变 | 被重放的提交 **id 全变了**（内容一样） |
| 是否改写历史 | 否 | 是 |
| 冲突处理 | 一次性解决完所有冲突 | 可能要**逐个提交**解决多次（`git rebase --continue`） |
| 已推送分支 | 安全，可以随便 merge | 危险，rebase 后要强推，会影响别人 |
| 适合 | 公共分支、合并已完成的功能 | 整理自己的本地提交、保持历史干净 |

黄金法则：**不要对已经推送到公共分支的提交做 rebase**。别人可能已经基于那些 commit 在开发，你改历史会导致他们的本地分支错乱。

常用命令：

```bash
git rebase main                    # 把当前分支重放到 main 上
git rebase -i HEAD~3               # 交互式整理最近 3 条（合并/改写/删除/调序）
git rebase --continue              # 解决冲突后继续
git rebase --skip                  # 跳过当前这条提交
git rebase --abort                 # 放弃，回到 rebase 之前（实测有效）
git pull --rebase                  # 拉取时用 rebase 整合，避免多余 merge commit
```

实测 rebase 冲突输出：

```bash
$ git switch dev
$ git rebase main
Auto-merging a.txt
CONFLICT (content): Merge conflict in a.txt
error: could not apply a0b641f... dev1
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
```

`git rebase -i` 里各指令含义：

```
pick   <id>   保留这条提交
reword <id>   保留但改说明
squash <id>   合并到上一条，保留两条的说明
fixup  <id>   合并到上一条，丢弃本条说明（最常用，整理碎片提交）
drop   <id>   删掉这条提交
```

# 17. git switch / git restore：把 checkout 拆开

Git 2.23 起把 `git checkout` 一个命令的两个职责拆成了两个（实测本机 git 2.53 都支持）：

```bash
# 切分支 —— 用 switch
git switch <branch>              # 等价 git checkout <branch>
git switch -c <branch>           # 创建并切过去，等价 git checkout -b
git switch -                     # 切回上一个分支（等价 git checkout -）

# 还原文件 —— 用 restore
git restore <file>                        # 丢弃工作区改动，等价 git checkout -- <file>
git restore --staged <file>               # 取消暂存，等价 git reset HEAD <file>
git restore --source=HEAD -- <file>       # 明确从 HEAD 取版本
git restore --source=<commit> <file>      # 把某文件恢复成历史某个版本
git restore --worktree --staged <file>    # 暂存区和工作区都还原
```

为什么要拆：`git checkout` 既能切分支又能还原文件，历史上无数次有人想还原文件却少写了 `--`，结果切到了一个奇怪的地方。新命令语义清晰，不容易手滑。

# 18. 游离 HEAD（detached HEAD）

用 commit id / tag 直接 checkout 的时候，HEAD 不指向任何分支，而是直接指向某个 commit，叫「游离（detached）状态」。

实测输出：

```bash
$ git checkout HEAD~1
Note: switching to 'HEAD~1'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, but you will discard them when you switch away.

$ git status -sb
## HEAD (no branch)
```

在这个状态下做的提交，**切换到别的分支后就会变成「不可达」**，看着像丢了（要靠 reflog 找回）。

正确用法：

```bash
git checkout <commit-id>                # 只是想看看历史代码 → 看完直接 switch 走
git checkout -b <新分支名> <commit-id>   # 想基于历史版本继续改 → 必须建分支
git switch -c <新分支名> <commit-id>     # 新版写法
```

如果已经在游离状态提交了几条才发现，怎么办？

```bash
git switch -c <新分支名>      # 立刻建分支把当前 HEAD 钉住，提交就保住了
```

排查提醒：`git status` 开头显示 `HEAD detached at xxxx` 就是这个状态。

# 19. submodule：子模块

把一个 Git 仓库作为另一个仓库的子目录引入（典型场景：把公共组件库以源码形式引入主项目）。主仓库只记录「子模块的 URL + 某个 commit id」，不存子模块的文件内容。

```bash
git submodule add <url> <path>          # 添加子模块（会在根目录生成 .gitmodules）
git submodule status                    # 查看子模块当前指向的 commit
git submodule update --init             # 拉取并初始化（克隆后必须跑）
git submodule update --init --recursive # 有嵌套子模块时用
git clone --recurse-submodules <url>    # 克隆时一步到位
git submodule deinit <path>             # 取消注册某个子模块
git submodule sync                      # .gitmodules 里的 url 改了之后同步到本地配置
```

实测 `.gitmodules` 生成内容：

```ini
[submodule "lib"]
	path = lib
	url = <子模块仓库地址>
```

```bash
$ git submodule status
 4fb14eb943818cfcb8e2c795ccef9f56141be65c lib (heads/main)
```

要点和坑：

* 子模块在主仓库里是**一个「gitlink」条目**，记录的是 commit id，不是分支。所以别人更新了子模块，你 `git pull` 之后还得 `git submodule update` 才会真的拉到那个版本。
* 子模块默认处于**游离 HEAD**，在里面提交完要记得切分支 + push，否则主仓库记录的 commit id 别人拉不到。
* 现代替代方案：包管理器（npm / pip / Maven）能解决就别用 submodule；真要源码引入再考虑 submodule 或 git subtree。
* 新版本 git 默认禁止 `file://` 协议克隆子模块（安全策略），本地测试时需要 `-c protocol.file.allow=always`，线上正常用 https/ssh 不受影响。

# 20. 常见事故处理速查

**事故 1：提交了不该提交的文件（node_modules、大文件）**

```bash
# 只是最后一次提交里误加进去
git rm -r --cached node_modules
git commit --amend --no-edit
# 已经推送了，且只有自己用这个分支
git push -f origin <branch>
```

**事故 2：密钥泄露到公共仓库**

`.gitignore` 没用，历史里还在。必须：

1. **立刻去平台吊销/重置这个密钥**（这一步最重要，删历史只是补救）。
2. 用 `git filter-repo` 重写历史（`pip install git-filter-repo`）：
   ```bash
   git filter-repo --invert-paths --path <泄露文件路径>
   ```
3. 强推所有分支，并通知所有协作者重新克隆。
4. 注意：GitHub 的 fork / PR 里可能还留着副本，历史重写不能保证彻底清除。

**事故 3：`git reset --hard` 把未提交的改动清了**

Git 救不了工作区内容。只能找：IDE 的 Local History（VS Code 装 Local History 插件、JetBrains 自带）、编辑器的撤销缓存、系统备份。**所以 `--hard` 前先 `git stash`。**

**事故 4：误删分支 / 误 reset / rebase 搞砸**

```bash
git reflog
git branch <分支名> <commit-id>     # 或 git reset --hard 'HEAD@{n}'
```

**事故 5：强推覆盖了远程分支**

```bash
git reflog                       # 在本地找到被覆盖前的 commit id
git reset --hard <commit-id>
git push -f origin <branch>      # 推回去
```

**事故 6：`git pull` 拉出一堆冲突不想管了**

```bash
git merge --abort        # 合并中
git rebase --abort       # rebase 中
git cherry-pick --abort  # cherry-pick 中
```

**事故 7：不小心在 master 上提交了**

```bash
git branch fix-xxx                    # 先把当前状态存成新分支
git reset --hard origin/master        # master 拨回远程状态
git switch fix-xxx                    # 回到新分支继续干
```

**事故 8：commit 说明写错了 / 漏了文件**

```bash
git commit --amend -m "新的说明"       # 改最后一次提交的说明
git add <漏掉的文件>
git commit --amend --no-edit          # 把漏的文件补进最后一次提交
```

> 注意 `--amend` 改的是**最后一条**提交，会生成新的 commit id。已经推送过就要 `git push -f`（公共分支别这么做，改用 `git revert`）。

**事故 9：切分支时工作区有改动被拒绝**

```bash
git stash -u                 # 先存起来
git switch <分支>
git stash pop                # 回来再取
```

# 21. 面试高频问答速记

**Q1：`git fetch` 和 `git pull` 的区别？**
fetch 只下载远程对象和分支信息到 `origin/xxx`，不动当前分支和工作区；pull = fetch + merge（或 rebase）。建议先 fetch 看清再决定怎么合。

**Q2：merge 和 rebase 的区别？**
见第 16 节。一句话：merge 保留真实历史、产生 merge commit；rebase 让历史变直线但会改写 commit id。

**Q3：`reset`、`revert`、`checkout` 有什么区别？**
reset 移动指针（改历史）；revert 新增一条反向提交（不改历史）；checkout/restore 只还原文件内容。

**Q4：`reset` 的 `--soft` / `--mixed` / `--hard` 区别？**
见第 12 节：soft 只动指针；mixed 动指针 + 重置暂存区；hard 连工作区一起重置（会丢改动）。

**Q5：为什么 `git status` 里文件有三种状态？**
工作区 / 暂存区 / 本地仓库三层。`git status -s` 的两列分别对应「暂存区 vs HEAD」和「工作区 vs 暂存区」。

**Q6：分支和 tag 的区别？**
分支是**会移动**的指针（提交时自动前进），tag 是**固定**的指针（打了就不动），用于标记发版点。

**Q7：Git 是怎么存文件的？**
内容寻址：文件内容算 SHA-1（也有 SHA-256 的仓库格式）哈希存成 blob 对象，目录存成 tree，提交存成 commit（指向 tree + 父提交）。相同内容只存一份。

**Q8：什么是 fast-forward（快速合并）？**
被合并的分支是当前分支的「直系后代」时，Git 不用生成 merge commit，直接把指针往前拨即可。`git merge --no-ff <branch>` 可以强制生成 merge commit，保留分支存在过的痕迹。

**Q9：`git add` 到底做了什么？**
把工作区文件的内容写成一个 blob 对象，并把该文件的路径 + 哈希记进 index（暂存区）。所以 `git add` 之后文件再改，暂存区里还是 `add` 那一刻的版本。

**Q10：`.gitignore` 为什么不生效？**
因为文件已经被跟踪了。先 `git rm --cached <file>` 取消跟踪再提交。

**Q11：如何查看某个文件的完整改动历史？**

```bash
git log -p <file>              # 每次提交的具体 diff
git log --follow -p <file>     # 跟着重命名继续追溯
git blame <file>               # 每一行是谁哪次提交改的
```

**Q12：`git rebase -i` 能干什么？**
整理提交历史：合并碎片提交（squash/fixup）、改说明（reword）、删提交（drop）、调顺序。推送前把「fix typo」「再改一下」这类垃圾提交压掉，让 PR 干净。

---

**参考文档**

* 官方文档（最权威）：https://git-scm.com/docs
* Pro Git 中文版（免费）：https://git-scm.com/book/zh/v2
* GitHub Docs：https://docs.github.com/




