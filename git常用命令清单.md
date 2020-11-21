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