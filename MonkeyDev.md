## 动态库签名问题

报错信息

```shell
error: An empty identity is not valid when signing a binary for the product type 'Dynamic Library'. (in target 'WXTweak' from project 'WXTweak')
```

解决方案

```shell
在Xcode中该target的build settings 中添加"CODE_SIGNING_ALLOWED=NO", 问题解决.
```

## 参考
