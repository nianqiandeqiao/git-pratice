

# 流程

工作区 (写代码)  ── git add ──▶  暂存区 (挑出要存的)  ── git commit ──▶  本地仓库 (存档)  ── git push ──▶  GitHub (云端备份)





















## 常用命令

#### 1. 每个新项目**只需要做一次**的初始化命令

## 1. 把普通文件夹变成 Git 仓库（生成隐藏的 .git 档案柜，Git 才开始管这个目录）
git init

## 2. 把本地默认分支改名为 main（和 GitHub 现代默认主分支名称保持一致）
git branch -M main

## 3. 绑定远程仓库地址（把 GitHub 的 SSH 地址存进本地通讯录，起个外号叫 origin）
git remote add origin git@github.com:你的用户名/仓库名.git

## 4. 首次推送并记住关联关系（-u 表示记住“本地 main 对应 远程 origin/main”，以后只需敲 git push）

git push -u origin main

#### 2. 以后**每天高频使用**的日常命令

## 体检命令：随时看工作区和暂存区现在是什么状态（哪些文件未追踪、已修改、已暂存）
git status

## 把指定文件放进暂存区（准备本次存档）
git add 文件名

## 把暂存区里的改动正式拍照存档到本地仓库（-m 后面写本次改动的说明）
git commit -m "写清楚这次改了什么"

## 查看历史存档记录（--oneline 表示每条记录压缩成一行显示）
git log --oneline

## 把本地新存档推送到 GitHub（因为首次用了 -u，以后直接敲这俩词就行）
git push





Day 1:learning git push and pull
Test git in vs code 