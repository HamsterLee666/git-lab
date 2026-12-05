---
title: Git 零基础教学流程
date: 2026-12-05
tags:
  - git
  - 教程
  - 环境配置
---

# Git 零基础教学流程

> 从「命令不存在」到「成功推送到 GitHub」的完整路径。  
> 每一步都有：目标 → 操作 → 验证 → 常见问题。  
> 环境：Windows 10/11 · Git 2.56.x

## 目录

- [第 0 步：检查环境](#第-0-步检查环境)
- [第 1 步：安装 Git](#第-1-步安装-git)
- [第 2 步：验证安装](#第-2-步验证安装)
- [第 3 步：配置身份与默认值](#第-3-步配置身份与默认值)
- [第 4 步：配置 SSH 密钥](#第-4-步配置-ssh-密钥)
- [第 5 步：创建仓库与首次提交](#第-5-步创建仓库与首次提交)
- [第 6 步：查看历史与对比](#第-6-步查看历史与对比)
- [第 7 步：撤销与回退](#第-7-步撤销与回退)
- [第 8 步：分支与合并](#第-8-步分支与合并)
- [第 9 步：远程协作](#第-9-步远程协作)
- [第 10 步：完整实战演练](#第-10-步完整实战演练)
- [排错手册](#排错手册)
- [附录：命令速查](#附录命令速查)

---

## 第 0 步：检查环境

**目标**：确认机器上到底有没有 Git，避免在错误的前提上折腾。

**操作**：打开任意终端（cmd / PowerShell / Git Bash），执行：

```bash
git --version
```

**三种结果，对应三条路：**

| 输出                             | 含义             | 下一步        |
| ------------------------------ | -------------- | ---------- |
| `git version 2.56.1.windows.1` | 已正确安装          | 跳到第 3 步    |
| `'git' 不是内部或外部命令`              | 没装，或装了但没进 PATH | 第 1 步      |
| 报错但你能在别处用 git                  | PATH 配置有问题     | 第 1 步重装最省事 |

**为什么会出现「明明装了却说找不到」**

有一种隐蔽情况：某些软件（IDE、开发工具包）会自带一份便携版 Git，只在自己内部可用，没有注册到系统 PATH。这时你在工具内部能跑 `git`，在自己的终端里却报「不是内部或外部命令」。

判断方法——查 PATH 里有没有 Git 目录：

```powershell
[Environment]::GetEnvironmentVariable("Path","Machine") -split ';' | Where-Object { $_ -match 'Git' }
```

有输出才是真的装好了。没输出就是没装。

---

## 第 1 步：安装 Git

### 方式一：命令行安装（推荐，最省事）

以**管理员身份**打开 PowerShell（开始菜单搜索 PowerShell → 右键 → 以管理员身份运行），执行：

```powershell
winget install --id Git.Git -e --source winget
```

参数说明：

- `--id Git.Git -e` —— 精确匹配官方包，避免装到同名的其他软件
- `--source winget` —— 只用 winget 源，跳过会弹协议确认的 msstore 源

**验证**：看到 `已成功安装` 即可。

**注意**：这条命令需要管理员权限。如果提示「安装程序将请求以管理员身份运行」然后失败（退出代码 1），说明 UAC 授权没通过，改用方式二。

### 方式二：图形安装包（能看到每一步）

下载：\*\*<https://git-scm.com/download/win\*\*（会自动下载最新的> 64 位安装包）

双击运行，一路 Next 即可，但下面 **3 个选项必须停下来确认**，它们直接决定后面好不好用：

| 向导页面                                         | 选什么                                                          | 为什么                                                                |
| -------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------ |
| **Select Destination Location**              | 默认 `C:\Program Files\Git` 即可                                 | 想装到其他盘就改，但**不要**装到已有项目的目录里                                         |
| **Adjusting your PATH environment**          | `Git from the command line and also from 3rd-party software` | **最关键**。选它才会把 git 写进系统 PATH，这是「命令不存在」的根源。这是默认项，别改成 "Git Bash only" |
| **Adjusting the name of the initial branch** | `Override the default branch name` → 填 `main`                | 新仓库默认叫 main，跟 GitHub 一致                                            |
| **Configuring the line ending conversions**  | `Checkout Windows-style, commit Unix-style line endings`     | 相当于 `core.autocrlf=true`，避免 Windows 换行符污染整个仓库                      |

其余页面保持默认：

- 默认编辑器 —— 装了 VS Code 就选它，否则选 Nano
- SSH 客户端 —— `Use bundled OpenSSH`
- HTTPS 传输后端 —— `Use the OpenSSL library`
- 终端模拟器 —— `Use MinTTY`
- 默认 git pull 行为 —— `Default (fast-forward or merge)`
- 凭证助手 —— `Git Credential Manager`
- 额外选项 —— 默认即可，实验性选项全部不勾

---

## 第 2 步：验证安装

**目标**：确认 git 命令在系统层面可用。

**操作**：

1. **关闭所有终端窗口，重新打开**（这一步不做，PATH 不生效，会继续报同样的错）
2. 执行：

```bash
git --version
where git
```

**验证标准**：

- `git --version` 输出 `git version 2.56.x`
- `where git` 只输出**一行** `C:\Program Files\Git\cmd\git.exe`

如果 `where git` 输出多行，说明装了多份 Git，PATH 里有冲突，需要清理掉旧的那条。

---

## 第 3 步：配置身份与默认值

### 3.1 先理解配置的三个层级

| 层级         | 作用范围      | 存放位置                        |
| ---------- | --------- | --------------------------- |
| `--system` | 整台机器所有用户  | Git 安装目录下                   |
| `--global` | 当前用户的所有仓库 | `C:\Users\<用户名>\.gitconfig` |
| `--local`  | 仅当前仓库     | 仓库内 `.git/config`           |

优先级：`local > global > system`。日常几乎只改 `--global`，某个仓库需要特殊身份时才用 `--local` 覆盖。

查看所有配置及其来源：

```bash
git config --list --show-origin
```

### 3.2 必配项：身份

```bash
git config --global user.name  "你的名字"
git config --global user.email "你的邮箱"
```

**为什么必须配**：每次提交都会把这两项永久写进历史。没配 Git 会拒绝提交；配错了整条历史都是错的，要修正就得重写历史。

建议邮箱用 GitHub / Gitee 账号绑定的邮箱，提交才能和账号正确关联。

### 3.3 推荐项：一次配好，长期省事

```bash
# 新仓库默认分支叫 main
git config --global init.defaultBranch main

# Windows 换行处理：检出转 CRLF，提交转回 LF
git config --global core.autocrlf true

# 输出带颜色
git config --global color.ui auto

# pull 时用 merge 而不是 rebase（新手阶段更安全）
git config --global pull.rebase false

# 别名：少敲很多字
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all"
```

`core.autocrlf` 在 Windows 上很关键。不配的话，Windows 的 CRLF 和 Linux/macOS 的 LF 会让整个文件显示成「全改了」，一提交就是几千行无意义改动。

### 3.4 验证

```bash
git config --global --list
```

应该看到 `user.name`、`user.email` 以及刚才设的所有项。

> **提示**：如果输出里每个值末尾多了奇怪的字符，不要慌，先用 `cat ~/.gitconfig` 看文件真实内容，多半是终端渲染残留，文件本身是干净的。

---

## 第 4 步：配置 SSH 密钥

**目标**：推送代码时免密认证。GitHub 早已不支持密码推送，必须用 SSH 密钥或 Personal Access Token，SSH 更省事。

### 4.1 检查是否已有密钥

```bash
ls ~/.ssh/*.pub
```

有输出说明已有密钥，可以跳过生成直接使用；没输出就往下走。

### 4.2 生成密钥

```bash
ssh-keygen -t ed25519 -C "你的邮箱"
```

连按三次回车（默认路径、空密码）。或者一条命令免交互完成：

```bash
ssh-keygen -t ed25519 -C "你的邮箱" -f ~/.ssh/id_ed25519 -N ""
```

参数含义：

- `-t ed25519` —— 密钥算法，比 RSA 更短更安全，现代首选
- `-C` —— 注释，一般填邮箱，方便在 GitHub 上辨认
- `-f` —— 保存路径
- `-N ""` —— 空密码，避免每次推送都要输入

### 4.3 查看公钥

```bash
cat ~/.ssh/id_ed25519.pub
```

输出一行，形如：

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFmumGUnItpFez9/ju+1BT/UoKiT... 你的邮箱
```

上面这行是**随机生成的示例**，不是任何一把真实密钥。`ssh-ed25519` 之后的字符每人都不一样，末尾的 `你的邮箱` 就是生成时 `-C` 填的备注。

### 4.4 添加到 GitHub

1. 打开 **<https://github.com/settings/keys>**
2. 点 **New SSH key**
3. **Title** 填设备名（如 `Hamster-PC`），方便以后区分多台机器
4. **Key type** 选 `Authentication Key`
5. **Key** 粘贴上面那一整行
6. 点 **Add SSH key**，可能需要输入 GitHub 密码确认

### 4.5 验证连通

```bash
ssh -T git@github.com
```

看到 `Hi 你的用户名! You've successfully authenticated` 就成功了。

提示 `does not provide shell access` 是正常的，不影响使用。

### 4.6 关于密钥的三个常识

- **公钥是固定的**：只要私钥文件不重新生成，公钥永远不变，加一次长期有效
- **公钥可以公开**：它不是密码，发给谁都没关系
- **私钥必须保密**：`id_ed25519`（没有 `.pub` 后缀）泄露等于别人能冒充你推送

多台设备各自生成一个密钥，都加到同一个账号，用 Title 区分。哪台丢了就单独删掉对应的公钥。

---

## 第 5 步：创建仓库与首次提交

### 5.1 仓库就是那个 `.git` 目录

执行 `git init` 后，文件夹里会多出一个隐藏的 `.git` 目录，**所有版本历史、分支、配置都在里面**。工作区的文件本身没有任何特殊标记。

- 删掉 `.git` → 文件都还在，但历史全没了
- 复制整个文件夹（含 `.git`）给别人 → 对方拿到完整历史

**所以移动仓库 = 移动 `.git`。** 如果仓库是空的，`mv 旧路径/.git 新路径/` 就够了；如果里面已有文件，要移动整个目录。

### 5.2 初始化

```bash
mkdir /f/GIT && cd /f/GIT
git init
```

看到 `Initialized empty Git repository in ...` 即成功。默认分支应该是 `main`（取决于第 3 步的配置）。

### 5.3 文件的四种状态

`git status` 存在的全部意义就是告诉你每个文件在哪一态：

| 状态        | 含义               | 颜色  |
| --------- | ---------------- | --- |
| untracked | 新文件，Git 还没开始管    | 红   |
| modified  | 跟踪过的文件被改了，没进暂存区  | 红   |
| staged    | 改动已进暂存区，等着提交     | 绿   |
| committed | 已进历史，工作区与它一致（干净） | 无提示 |

### 5.4 走完第一次提交

```bash
echo "# 我的 Git 练习" > README.md

git status                # README.md 显示 untracked
git add README.md
git status                # 变成 Changes to be committed
git commit -m "docs: 添加 README"
git lg                    # 看到提交历史
```

`git lg` 的输出形如：

```
* a1b2c3d (HEAD -> main) docs: 添加 README
```

读法：`HEAD -> main` 表示「HEAD 指向 main，main 指向这次提交」。

### 5.5 `git add` 的四种写法

| 命令            | 含义                      |
| ------------- | ----------------------- |
| `git add 文件名` | 只加指定文件                  |
| `git add .`   | 当前目录及子目录的所有改动（**不含删除**） |
| `git add -A`  | 全部改动，**包含**删除           |
| `git add -u`  | 只处理已跟踪文件的修改和删除，不管新文件    |

`add .` 不处理删除这一点经常坑人：删了文件后 `add .`，`git status` 里它还是「已删除但未暂存」。

### 5.6 提交说明怎么写

结构：一行标题（50 字符内，动词开头）+ 空行 + 正文说「为什么」。

```
feat: 添加用户登录功能

原先登录逻辑散落在三个文件里，重复且难维护。
统一抽到 auth 模块，方便后续接入第三方登录。
```

避免：`update`、`fix bug`、`修改`、`提交` —— 这类说明等于没写。

常见前缀：`feat`（新功能）、`fix`（修 bug）、`docs`（文档）、`refactor`（重构）、`chore`（杂活）。

### 5.7 `.gitignore`

在仓库根目录建 `.gitignore`：

```
node_modules/
dist/
*.log
.env
.DS_Store
```

**坑**：已被提交过的文件，再加进 `.gitignore` 是无效的（Git 只忽略未跟踪文件）。要先把它们从索引里摘掉：

```bash
git rm --cached 文件名
git commit -m "chore: 停止跟踪 xxx"
```

---

## 第 6 步：查看历史与对比

### 6.1 `git log` 的几种看法

```bash
git log                        # 完整信息：哈希、作者、日期、说明
git log --oneline              # 一行一条
git lg                         # 带分支图的精简历史（别名）
git log -3                     # 只看最近 3 条
git log --stat                 # 附上改了哪些文件、几行
git log -p                     # 附上完整代码差异
git log --author="名字"         # 按人筛选
git log -- README.md           # 只看这个文件的历史
```

### 6.2 `git diff` 的三层对比

| 命令                  | 比较的是       | 用来看什么          |
| ------------------- | ---------- | -------------- |
| `git diff`          | 工作区 ↔ 暂存区  | 改了但还没 add 的内容  |
| `git diff --staged` | 暂存区 ↔ 上次提交 | 已经 add、即将提交的内容 |
| `git diff HEAD`     | 工作区 ↔ 上次提交 | 所有未提交的改动       |

记忆法：**不带参数比「还没 add 的」，`--staged` 比「已经 add 的」。**

> **重要判断**：如果 `git diff --staged` 有输出，说明你 add 了但还没 commit，暂存区压着东西。提交后这条命令应该完全无输出。

### 6.3 `git show`

```bash
git show                     # 最近一次提交的完整差异
git show HEAD~1              # 上一次
git show abc1234             # 指定哈希
git show HEAD:README.md      # 看某次提交里这个文件的内容（不切分支）
```

### 6.4 `HEAD~1` 与 `HEAD^`

- `HEAD~1` = 往回数 1 代（父提交），`HEAD~3` = 往回数 3 代
- `HEAD^` 等同 `HEAD~1`
- `HEAD^2` = **合并提交**的第二个父提交

单个父提交时 `~1` 和 `^` 等价，只有合并提交才有区别。日常用 `~N` 即可。

---

## 第 7 步：撤销与回退

**核心思路**：先判断「改动停在哪一步」，再选命令。

### 7.1 决策表

| 改动停在哪            | 想干什么   | 命令                                           |
| ---------------- | ------ | -------------------------------------------- |
| 改了文件，没 add       | 丢弃改动   | `git restore 文件` ⚠️                          |
| add 了，没 commit   | 从暂存区撤出 | `git restore --staged 文件`                    |
| commit 了，说明写错    | 改说明    | `git commit --amend -m "新说明"`                |
| commit 了，忘了加文件   | 补进上次提交 | `git add 文件 && git commit --amend --no-edit` |
| commit 了，想撤销保留代码 | 软回退    | `git reset --soft HEAD~1`                    |
| commit 了，想彻底抹掉   | 硬回退    | `git reset --hard HEAD~1` ⚠️                 |
| 已经 push 了        | 安全撤销   | `git revert 哈希`                              |

### 7.2 `restore`：最常用的两条

```bash
git restore README.md            # 丢弃工作区修改，回到上次提交（不可恢复）
git restore --staged README.md   # 只从暂存区撤出，改动还在工作区
```

第二条特别有用：`git add .` 之后发现多加了文件，用它撤出来，内容一点不丢。

### 7.3 `reset` 三种模式

| 模式            | HEAD 指向 | 暂存区 | 工作区 |
| ------------- | ------- | --- | --- |
| `--soft`      | 回退      | 保留  | 保留  |
| `--mixed`（默认） | 回退      | 回退  | 保留  |
| `--hard`      | 回退      | 回退  | 回退  |

一句话记法：**soft 只挪指针，mixed 连暂存区一起清，hard 连工作区一起清。**

- `--soft` 最安全：提交没了，代码一行不少，还在暂存区
- `--hard` 是唯一会真正删掉工作成果的，执行前先 `git status` 确认

### 7.4 `--amend`：改最后一次提交

```bash
git commit --amend -m "修正后的说明"     # 改说明
git add 忘记的文件 && git commit --amend --no-edit   # 补文件
```

它不新增提交，而是**替换最后一个**——哈希会变。已推送的提交不要 amend。

### 7.5 `revert`：已推送时的正确做法

`reset` 改写历史，`revert` 追加历史（生成一个反向提交抵消之前的改动）。

```bash
git revert HEAD          # 撤销最近一次提交
git revert abc1234       # 撤销指定提交
```

只要提交已 push 到共享分支，**必须用 revert**。别人已经拉过那段历史，你 reset 掉会造成冲突。

### 7.6 `reflog`：保命命令

```bash
git reflog
```

记录 **HEAD 的每一次移动**——提交、切分支、reset、merge 全记着。默认保留 90 天。

```
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
d4e5f6a HEAD@{1}: commit: docs: 补充 README    ← 被删掉的那个
```

找回：

```bash
git reset --hard d4e5f6a
```

**边界**：`reset --hard` 删掉的**提交**能捞回来，但**从没提交过的改动**救不了——Git 从来没记录过它们。

---

## 第 8 步：分支与合并

### 8.1 分支是一条会移动的指针

`main` 就是 `refs/heads/main` 里的一行哈希。新建分支 = 新建这样一个文件，写入同一个哈希，所以瞬间完成。

创建分支时，新分支和 `main` 指向**同一个提交**。之后在新分支上提交，只有新分支的指针往前走。


### 8.2 基本操作

```bash
git branch                  # 列出本地分支，* 标记当前
git branch -a               # 含远程分支
git switch -c feature       # 创建并切换（推荐）
git switch main             # 切回 main
git branch -d feature       # 删除已合并分支
git branch -D feature       # 强制删除
```

`git switch` 是 Git 2.23 引入的，专门管切分支。老教程的 `git checkout` 职责太杂（切分支、还原文件、切提交都干），新版拆成了 `switch` 和 `restore`。

### 8.3 合并的两种情况

`git merge` 的方向容易搞反：**把指定分支合并进「你当前所在的分支」**。

```bash
git switch main          # 先切到接收方
git merge feature        # 把 feature 合进来
```

**情况一：fast-forward（快进）**  
`main` 从分叉后没动过 → Git 只把 `main` 指针往前挪到 `feature` 的最新提交，不产生新提交，历史是一条直线。

**情况二：三方合并**  
`main` 上也有了新提交 → 两条线真正分叉。Git 比较 `main` 最新、`feature` 最新、共同祖先三个版本，自动生成**合并提交**（有两个父提交）。

### 8.4 冲突：Git 不敢替你决定

**只在两个分支改了同一文件的同一区域时发生。** 改不同文件、或同一文件的不同位置，Git 都能自动合并。

冲突时文件里会出现：

```
<<<<<<< HEAD
你本地的版本
=======
远程来的版本
>>>>>>> feature
```

**解决四步：**

1. 打开文件，改成你最终想要的样子
2. **删掉三行标记**（`<<<<<<<`、`=======`、`>>>>>>>`）—— 新手最常忘
3. `git add 文件名`
4. `git commit`

放弃合并回到之前：

```bash
git merge --abort
```

### 8.5 分支练习

```bash
git switch -c feature
echo "功能分支的内容" > feature.txt
git add feature.txt
git commit -m "feat: 添加功能文件"

git switch main
ls                          # feature.txt 不见了 —— 它只存在于 feature 分支

git merge feature
ls                          # 回来了

git branch -d feature
```

第 3 步是最有冲击力的：**切分支时工作区文件会跟着变**，因为每个分支指向不同的快照。

---

## 第 9 步：远程协作

### 9.1 `remote` 只是 URL 的别名

```bash
git remote add origin https://github.com/用户名/仓库.git
git remote -v                    # 查看
git remote set-url origin 新地址  # 修改
```

`origin` 是约定俗成的名字，不是关键字。

### 9.2 本地有两个 `main`

- `main` —— 你真正在编辑、提交的本地分支
- `origin/main` —— 「上次和远程通信时，远程的 main 长什么样」的**本地缓存**

`origin/main` 不会自动更新。`fetch` 和 `pull` 的区别全在这里：

```
远程仓库 --fetch--> origin/main --merge--> main
远程仓库 ---------- pull = fetch + merge ----------> main
```

### 9.3 `fetch` vs `pull`

```bash
git fetch                 # 只更新 origin/main，你的 main 一动不动（安全）
git pull                  # fetch + merge，直接改你的 main
```

`fetch` 后可以先看清楚别人改了什么：

```bash
git log main..origin/main        # 远程有、本地没有的提交
git diff main origin/main        # 具体差异
```

**建议**：不确定时先 `fetch`，看清再 `merge`。

### 9.4 推送到远程

**先在 GitHub 网页创建仓库**（<https://github.com/new），\*\*不要勾选> README / .gitignore / license\*\*，保持空仓库。勾了会产生一个无关提交，push 直接被拒。

然后：

```bash
cd /f/GIT
git remote add origin git@github.com:用户名/仓库名.git
git push -u origin main
```

`-u`（`--set-upstream`）只做一次，让本地分支记住对应远程的哪个分支。之后 `git push` / `git pull` 不用带参数。

### 9.5 push 被拒绝

```
! [rejected]  main -> main (fetch first)
```

原因：远程有你本地没有的提交，Git 不让覆盖别人的工作。

```bash
git pull            # 先拉下来合并
git push            # 再推
```

如果是因为建仓库时勾了 README 导致两条无关历史：

```bash
git pull --rebase origin main
git push -u origin main
```

### 9.6 Pull Request 是什么

PR（GitLab 叫 Merge Request）**不是 Git 的功能，是平台的功能**。Git 本身只有 push 和 merge。

流程：

1. 从 `main` 开分支 `feature-x`，在上面提交
2. `git push -u origin feature-x`
3. 在 GitHub 网页点 "Compare & pull request"
4. 同事 review、讨论、提意见
5. 通过后点 "Merge"，平台替你在服务器上执行 `git merge`
6. 本地 `git switch main && git pull` 拉下结果

本质：**把「合并」从本地搬到网页上，加上评审和记录。**

### 9.7 三个常见故障

| 报错                                 | 原因          | 处理                       |
| ---------------------------------- | ----------- | ------------------------ |
| `rejected (fetch first)`           | 远程有新提交      | `git pull` 后再 push       |
| `no upstream branch`               | 新分支没建立跟踪    | `git push -u origin 分支名` |
| `You are in 'detached HEAD' state` | 切到了某个提交而非分支 | `git switch main` 回去     |

`detached HEAD` 补充：`git checkout 哈希` 会让 HEAD 直接指向提交而非分支。这时可以看代码、可以提交，但**那些提交不属于任何分支**，切走就找不到（除非记住哈希或查 reflog）。只想看历史代码用 `git show 哈希:文件名` 更安全。

---

## 第 10 步：完整实战演练

### 10.1 从零到推送

```bash
# 建仓库
mkdir /f/GIT && cd /f/GIT
git init

# 第一次提交
echo "# 我的 Git 练习" > README.md
git add README.md
git commit -m "docs: 添加 README"

# 第二次提交
echo "第二行内容" >> README.md
git add README.md
git commit -m "docs: 补充第二行"

# 看历史
git lg

# 关联远程并推送（先在 GitHub 建空仓库）
git remote add origin git@github.com:用户名/仓库名.git
git push -u origin main
```

### 10.2 冲突实战

**第 1 步**：在 GitHub 网页编辑 `README.md`，把第一行改成 `# 我在网页上改的`，提交。

**第 2 步**：本地改同一行并提交：

```bash
cd /f/GIT
sed -i '1s/.*/# 我在本地改的/' README.md
git add README.md
git commit -m "docs: 本地修改标题"
```

**第 3 步**：拉取，冲突出现：

```bash
git pull
# CONFLICT (content): Merge conflict in README.md
```

**第 4 步**：查看并解决：

```bash
git status          # both modified: README.md
cat README.md       # 看到 <<<<<<< 标记
```

用编辑器改成最终想要的样子，删掉三行标记。

**第 5 步**：完成合并：

```bash
git add README.md
git commit -m "merge: 解决 README 标题冲突"
git push
git lg              # 看到分叉再汇合的图形
```

**这次练习的三个收获**：

1. 冲突只发生在「同一文件的同一区域」
2. `<<<<<<<` 标记必须删干净，忘了删会被提交进仓库
3. 冲突不可怕，它只是 Git 在说「这一步需要你判断」

---

## 排错手册

| 现象                                        | 真实原因                       | 处理                                                                                     |
| ----------------------------------------- | -------------------------- | -------------------------------------------------------------------------------------- |
| `'git' 不是内部或外部命令`                         | 没装，或装了没进 PATH（可能是工具自带的便携版） | 重装 Git for Windows，PATH 选 "Git from the command line and also from 3rd-party software" |
| `bash: $'\302\203git': command not found` | 复制粘贴混入不可见控制字符（U+0083）      | `Ctrl+U` 清空当前行手动重敲；用 `od -c` 查隐藏字符                                                     |
| 提示符出现 `(GIT_DIR!)`                        | 在 `.git` 目录里执行命令           | `cd` 出 `.git`，工作永远在仓库根目录做                                                              |
| `Repository not found`                    | 仓库还没在 GitHub 上创建，或名字不对     | 先在网页建空仓库，再推本地                                                                          |
| remote 地址含中文/占位符                          | 复制了模板没改                    | `git remote set-url origin 正确地址`                                                       |
| `git diff --staged` 有输出                   | add 了但还没 commit            | 补 `git commit`                                                                         |
| `LF will be replaced by CRLF`             | `core.autocrlf=true` 的正常提示 | 忽略，仓库里存的永远是 LF                                                                         |
| `nothing to commit, working tree clean`   | 没有新改动，或已经提交过               | 正常状态，用 `git lg` 确认历史                                                                   |
| `rejected (fetch first)`                  | 远程有新提交                     | `git pull` 后再 push                                                                     |
| `fatal: not a git repository`             | 当前目录不是仓库                   | `cd` 到仓库根目录，或 `git init`                                                               |

---

## 附录：命令速查

### 配置

```bash
git config --global user.name "名字"
git config --global user.email "邮箱"
git config --list --show-origin
```

### 日常

```bash
git status
git add .
git add -A
git commit -m "说明"
git commit -am "说明"      # 已跟踪文件的修改，跳过 add
```

### 查看

```bash
git log --oneline
git lg
git diff
git diff --staged
git show
git show HEAD:文件
```

### 撤销

```bash
git restore 文件
git restore --staged 文件
git commit --amend -m "新说明"
git reset --soft HEAD~1
git reset --hard HEAD~1
git revert 哈希
git reflog
```

### 分支

```bash
git branch
git switch -c 分支名
git switch 分支名
git merge 分支名
git branch -d 分支名
```

### 远程

```bash
git remote -v
git remote add origin 地址
git remote set-url origin 地址
git fetch
git pull
git push
git push -u origin 分支名
```

---

remark：先把文件放进 本地仓库后 → 再 git add → 再 commit → 再push

*教学进度：第 0–9 步完成。进阶内容（rebase、stash、tag、cherry-pick）建议在真实项目中遇到场景时再学。*
