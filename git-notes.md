# Git 与 GitHub 个人实战学习笔记

> 这份笔记整理了个人开发最核心的 Git 工作流、核心原理、命令速查（每行均附带注释）以及实战踩坑记录，方便写项目时随时翻看。

---

## 一、核心模型：Git 的 4 个区域

```text
工作区 (写代码的地方)  ── git add ──▶  暂存区 (待提交购物车)  ── git commit ──▶  本地仓库 (历史档案柜)  ── git push ──▶  GitHub (云端备份)
```

- **工作区（Working Directory）**：电脑上肉眼看到的普通文件夹，平时改文件都在这里。
- **暂存区（Staging Area）**：像“购物车”，用来挑选本次要一起存档的文件，避免把成品和半成品草稿混在同一次存档里。
- **本地仓库（Local Repository，隐藏的 `.git` 文件夹）**：存在电脑里的历史档案柜，每次 `commit` 都会生成一个带唯一编号（如 `2f5138e`）的永久快照。
- **远程仓库（GitHub）**：云端备份柜，方便多台电脑同步或防止本地文件丢失。

> **重要原理**：工作区和暂存区是**所有分支共用**的。在 `git commit` 之前切换分支，未提交的文件会跟着你一起带到目标分支；只有正式 `commit` 后，改动才真正归属当前分支。

---

## 二、命令速查表（按使用场景分类）

### 1. 新项目第一次连上 GitHub（每个项目只需做 1 次）

**为什么做这些步骤**：让 Git 开始管理这个文件夹、统一主分支名称、绑定云端仓库地址并记住配对关系。

```powershell
# 把当前普通文件夹初始化成 Git 仓库（会自动生成隐藏的 .git 文件夹来记录历史）
git init

# 把本地默认主分支强制重命名为 main（与 GitHub 现代默认主分支名保持一致）
git branch -M main

# 给本地仓库添加 GitHub 远程仓库地址，并起个简称叫 origin（务必选 SSH 地址 git@github.com:...）
git remote add origin git@github.com:你的用户名/仓库名.git

# 首次把本地 main 分支推送到远程 origin
# -u = 记住“本地 main 对应 远程 origin/main”的绑定关系，以后直接敲 git push 就够了
git push -u origin main
```

---

### 2. 每天写代码的日常循环（推 & 拉）

**记住方向**：
- **`push`（推）**：本地电脑 ──▶ GitHub
- **`pull`（拉）**：GitHub ──▶ 本地电脑

```powershell
# 体检命令：随时查看哪些文件未追踪（Untracked）、已修改（modified）或已在暂存区（staged）
git status

# 对比差异：提交前看一眼具体改了哪几行（+ 号表示新增，- 号表示删除）
git diff

# 把当前目录里“所有”改动过的文件一次性放进暂存区（点号 . 表示全部，也可换成单个文件名）
git add .

# 把暂存区里的改动正式拍照存档到本地仓库
# -m = message，引号里写清楚本次改了什么，方便以后查历史
git commit -m "写清楚这次改了什么"

# 把本地新存档“推”到 GitHub（因为首次用了 -u，以后直接敲 git push 即可）
git push

# 把 GitHub 上比本地更新的存档“拉”回本地并合并（换电脑或在网页改过文件时使用）
git pull

# 查看历史提交记录（--oneline 表示每条记录压缩成一行显示）
git log --oneline
```

---

### 3. 开分支做实验 & 合并

**为什么用分支**：把主线（`main`）保护起来。想试新功能或大改时，开一条“平行宇宙”试验分支随便折腾；成功了合并回 `main`，失败了直接删掉，`main` 毫发无损。

```powershell
# 新建一条试验分支并立刻切换过去（-c = create）
git switch -c 分支名

# 查看所有分支（前面带 * 号的是当前所在的分支）
git branch

# 切换回主分支 main（切分支前记得先 commit 当前改动，否则会被带回 main）
git switch main

# 站在 main 上，把指定分支的改动合并进当前分支（口诀：merge 谁，就是把谁吸进当前分支）
git merge 分支名

# 先把合并后的最新 main 推送到 GitHub，让远程也同步
git push

# 安全删除已经合并完成的临时分支（-d 会检查是否安全，不会删掉已合并进 main 的代码）
git branch -d 分支名

# 强制删除分支（仅用于试验写废、确定不打算合并、直接扔掉的分支，注意是大写 -D）
git branch -D 分支名
```

#### 合并原理与冲突解决（三方对比）
Git 合并时会同时对比 **共同祖先（Base）**、**当前分支** 和 **待合入分支**：
- 只有一边改了，或两边改的是**不同文件 / 同一文件的不同行** → **自动合并，不冲突**。
- 两边把**同一个文件的同一行**改成了不一样的内容 → **触发合并冲突（`CONFLICT`）**，Git 会在文件里插入如下标记让你人工决定：

```text
<<<<<<< HEAD          ← 你当前所在分支的内容
version from main
=======               ← 分隔线
Version from branch-a
>>>>>>> branch-a      ← 要合并进来的分支的内容
```

**解决冲突 3 步走**：
1. 打开冲突文件，删掉 `<<<<<<<`、`=======`、`>>>>>>>` 这三行标记，只留下你最终想要的内容；
2. 运行 `git add 冲突文件名`（告诉 Git 冲突已修好）；
3. 运行 `git commit -m "resolve merge conflict"` 完成合并存档。

---

### 4. 改乱了 / 提交错了怎么吃“后悔药”

后悔药取决于**错误改动目前走到了哪个区域**：

```powershell
# 场景 1：还在工作区（改乱了，还没 git add）
# 一键把文件还原成上次 commit 时的干净样子（注意：未提交的乱改会被直接丢弃）
git restore 文件名

# 场景 2：已经进了暂存区（手快 add 错了，还没 git commit）
# --staged 表示只把文件从暂存区移回工作区，放心：你写的内容依然保留，不会丢
git restore --staged 文件名

# 场景 3：已经 commit 甚至已经 push 上 GitHub 了（最安全、最推荐）
# 生成一条“反向抵消”的新提交，把指定提交精准撤掉，不撕毁原有历史
# HEAD = 最近一次提交（如果要撤更早的提交，把 HEAD 换成那次提交的 7 位编号）
# --no-edit = 直接采用 Git 默认撤销说明，不弹出编辑器
git revert HEAD --no-edit
```

> **关于 `git reset --hard`**：它会直接撕毁历史记录，**一旦已经 `git push` 上 GitHub 就不要乱用**；日常反悔优先用 `git revert`。

---

## 三、实战踩坑与环境经验备忘

1. **SSH 22 端口被拦截（`Connection refused`）**
   - 本地网络拦截 22 端口时，在 `$HOME\.ssh\config` 中配置让 `github.com` 自动改走 `ssh.github.com` 的 **443 端口**，即可永久免密走 SSH 通道。
2. **Git 命令行参数规则**
   - 单个字母参数用**一条横线**（如 `-m`、`-c`、`-u`、`-d`）；
   - 完整单词参数用**两条横线**（如 `--oneline`、`--all`、`--staged`、`--no-edit`）。
3. **新建 GitHub 仓库准备关联本地已有项目时**
   - 在 GitHub 网页新建仓库时**不要勾选** `Add a README file`、`.gitignore`、`license`，保持纯空仓库再推，避免两边初始历史冲突。
4. **`git branch -d` 提示未合并到 `origin/main`**
   - 是小写 `-d` 的安全保护机制：先执行 `git push` 让远程 `origin/main` 同步，再执行 `git branch -d 分支名` 即可顺利删除。
