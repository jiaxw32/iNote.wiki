## 仓库配置

* 查看远程仓库地址

```shell
git remote -v
```

* 查看 git 配置信息

```shell
git config --list
```

* 查看全局配置信息

```shell
git config --global --list
```

* 查看本地配置信息

```shell
git config --local --list
```

* 编辑配置信息

```shell
git config -e
```

* 修改当前仓库用户名

```shell
git config user.name "jiaxw32"
```

* 修改当前仓库邮箱

```shell
git config user.email "jiaxw32@gmail.com"
```

## 克隆

* 基于特定 `tag` 克隆

```shell
# swift-5.5.1-RELEASE 为 tag 名
git clone -b swift-5.5.1-RELEASE git@github.com:apple/llvm-project.git
```

## 分支管理

* 查看本地分支

```shell
git branch
```

* 查看远程分支

```shell
git branch -r
```

* 删除分支

```shell
git branch -d <branch_name>
```

## 日志查看

* 显示所有提交

```shell
git log
```

* 显示合并提交

```shell
git log --merges
```

* 显示当前分支的最近几次提交

```shell
git reflog
```

* 显示指定作者、指定日期提交

```shell
# 显示指定作者提交
git log --author=jiaxw

# 显示指定日期提交
git log --author=jiaxw --since=2020-04-01

# 导出提交日志
git log --author=jiaxw --since=2020-04-01 --reverse > ~/log.txt

```

## 代码储存(stash)

当您想记录工作目录和索引的当前状态，但又想回到一个干净的工作目录时，请使用 `git stash`。该命令会将你的本地修改保存起来，并将工作目录恢复到与 `HEAD` 提交一致的状态。

> Use git stash when you want to record the current state of the working directory and the index, but want to go back to a clean working directory. The command saves your local modifications away and reverts the working directory to match the HEAD commit.

```bash
# 存储当前目录状态
git stash
# 查看存储列表
git stash list
# 从暂存列表中删除一个单一的暂存状态，并将其应用到当前工作树状态之上。
git stash pop
# 查看 git stash 帮助文档
git stash --help
```

## 代码合并

使用 `rebase` 来合并，提交纪录不会显示自动生成的 `commit merge`，分支更简洁。执行 `git pull --rebase` 时，本地目录不能存在修改状态的文件。

```bash
# 通过 `rebase` 而不是 `merge` 来合并更改。
git pull --rebase
```

## 提交回退

* 本地回退

```shell
# 使用 git reflog 查看 commit
git reset --hard <commit>
```

* 远程回退

```shell
1. 查看提交记录: git reflog
2. 重置本地提交：git reset --hard <commit>
3. 远程推送：git push -f
```

## github 同步 fork 分支

```shell
# 1. Check out the branch you wish to merge to. Usually, you will merge into the default branch.
$ git checkout master

# 2. Pull the desired branch from the upstream repository. This method will retain the commit history without modification.
$ git pull https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git BRANCH_NAME

# 3. If there are conflicts, resolve them.

# 4. Commit the merge.

# 5. Push the merge to your GitHub repository.
$ git push origin master
```

## 其他

* 统计仓库作者提交纪录

```shell
git shortlog -sn

# 排除 merge 提交
git shortlog -sn --no-merges
```

## 参考资料

* [常用 Git 命令清单](http://www.ruanyifeng.com/blog/2015/12/git-cheat-sheet.html)
* [Learn git in Y minutes](https://learnxinyminutes.com/docs/git/)
* [廖雪峰 git 教程](https://www.liaoxuefeng.com/wiki/896043488029600)
* [git pull --rebase的正确使用](https://juejin.cn/post/6844903895160881166)