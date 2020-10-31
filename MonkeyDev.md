## 动态库签名问题

报错信息

```shell
error: An empty identity is not valid when signing a binary for the product type 'Dynamic Library'. (in target 'WXTweak' from project 'WXTweak')
```

解决方案

```shell
在Xcode中该target的build settings 中添加"CODE_SIGNING_ALLOWED=NO", 问题解决.
```

## MonkeyDev 命令行工具编译报错问题

* 报错信息

```text
unable to resolve product type 'com.apple.product-type.tool' for platform 'iphoneos'
```

* 解决方案

打开 `project.pbxproj`，查找 `com.apple.product-type.tool`，替换 为`com.apple.product-type.application`


## 参考