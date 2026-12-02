# Git 常用命令速记

> 配合 Cders-thinking 仓库学习过程整理。

## 配置

```bash
git config --global user.name "cders"
git config --global user.email "kongqiang02@gmail.com"
git config --global --list          # 查看所有配置
```

## 日常提交流程

```bash
git status              # 查看工作区状态
git add <文件>          # 把指定文件加入暂存区
git add .               # 把全部改动加入暂存区
git commit -m "说明"    # 提交到本地仓库
git log --oneline       # 查看提交历史
```

## 分支操作

```bash
git branch              # 查看本地分支
git switch -c 分支名    # 创建并切换到新分支（新版命令）
git switch main         # 切回 main
git merge 分支名        # 合并分支
git branch -d 分支名    # 删除已合并的分支
```

## 远端操作

```bash
git remote -v                     # 查看远端地址
git remote add origin <地址>      # 添加远端
git push -u origin main           # 首次推送并绑定
git push                          # 之后的推送
git pull                          # 拉取远端更新
```

## 三层结构

工作区（改文件） → `git add` → 暂存区 → `git commit` → 版本库 → `git push` → GitHub