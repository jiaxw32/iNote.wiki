## 获取指定目录的上一级目录

```bash
dir=/Users/jiaxw/Workspace
parentdir="$(dirname "$dir")"
```

## 获取当前目录的上一级目录

```bash
parentdir=$(dirname `pwd`)
```

## 参考资料

[Getting the parent of a directory in Bash](https://stackoverflow.com/questions/8426058/getting-the-parent-of-a-directory-in-bash)