## 设置正则表达式断点

匹配 `UIImagePickerController` 的所有方法，包括类方法与实例方法，但不括父类方法

```lldb
breakpoint set -r '\[UIImagePickerController .*\]$'
```

正则表达式说明：

1. `\` 为转义字符，用于匹配一些保留的字符，如：`[ ] ( ) { } . * + ? ^ $ \ |`
2. `.` 句号匹配除换行符的任意单个字符
3. `*` 匹配>=0个重复的在`*`号之前的字符
4. `$` 匹配字符串结束

使用 `br list` 查看断点，效果如下图：

<img src="https://raw.githubusercontent.com/jiaxw32/iNote/master/images/lldb/lldb-regex.png" width="100%" height="100%" />

如果要包括父类方法，可以使用条件语句，如下：

```lldb
br s -r '\[UIViewController .*\]$' -c '(BOOL)[(id)$arg1 isKindOfClass:[CustomVC class]]’
```

## 参考资料

* [lldb breakpoint on all methods in class objective c](https://stackoverflow.com/questions/29687504/lldb-breakpoint-on-all-methods-in-class-objective-c/29997148#29997148)
* [如何快速列出App的所有+load方法](https://mp.weixin.qq.com/s/NMPlqU79wNlSTjvap4QVsA)
* [learn-regex](https://github.com/ziishaned/learn-regex)
