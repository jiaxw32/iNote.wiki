
## 博客及视频资料

* [编译器 - ObjC 中国](https://objccn.io/issue-6-2/)
* [深入剖析 iOS 编译 Clang LLVM - 戴铭](https://git.io/Ji89Q)
* [LLVM框架/LLVM编译流程/Clang前端/LLVM IR/LLVM应用与实践 - 李明杰](https://ke.qq.com/course/322016)
* [一步步掌握 LLVM](https://www.zhihu.com/column/c_1250484713606819840)
* [The Architecture of Open Source Applications - Chris Lattner](http://www.aosabook.org/en/llvm.html)
* [编译自己的LLVM和Clang](https://juejin.cn/post/7000886413168214052)
* [如何让 Xcode 使用自定义 Clang 及其插件](https://juejin.cn/post/6888792591702654990)
* [HOW TO LEARN COMPILERS: LLVM EDITION](https://lowlevelbits.org/how-to-learn-compilers-llvm-edition/)

## 官方文档

* [The LLVM Compiler Infrastructure](https://llvm.org/)
* [Getting Started with the LLVM System](https://llvm.org/docs/GettingStarted.html)
* [Getting Started: Building and Running Clang](https://clang.llvm.org/get_started.html)

## 源码

* [llvm-project 源码](https://github.com/llvm/llvm-project/tree/main)
* [Apple llvm-project](https://github.com/apple/llvm-project)

## IR

文档链接 | 简要说明
-----|----
[LLVM IR入门指南](https://github.com/Evian-Zhang/llvm-ir-tutorial) | 
[Mapping High Level Constructs to LLVM IR](https://mapping-high-level-constructs-to-llvm-ir.readthedocs.io/en/latest/README.html) | A guide that explains how high level programming language constructs are mapped to the LLVM intermediate language.
[2019 EuroLLVM Developers’ Meeting: LLVM IR Tutorial](https://www.youtube.com/watch?v=m8G_S5LwlTo) | LLVM IR Tutorial - Phis, GEPs and other things, oh my! - Vince Bridgers (Intel Corporation), Felipe de 

## Pass

文档链接 | 简要说明
-----|----
[Writing an LLVM Pass](https://llvm.org/docs/WritingAnLLVMPass.html) | LLVM 官方文档
[Writing an LLVM New PM Pass](https://llvm.org/docs/WritingAnLLVMNewPMPass.html) | LLVM 官方文档
[Using the New Pass Manager](https://llvm.org/docs/NewPassManager.html) | LLVM 官方文档
[Writing an LLVM Pass using the (kind of) new PassManager](https://github.com/alexjung/Writing-an-LLVM-Pass-using-the-new-PassManager) |
[llvm-tutor](https://github.com/banach-space/llvm-tutor) | A collection of out-of-tree LLVM passes for teaching and learning, Example LLVM passes - based on LLVM 13
[mac上使用Xcode编写LLVM的简单pass](https://juejin.cn/post/6932005930603118605) | 介绍了如何使用 `Xcode` 编写及测试 `pass`
[在Xcode中使用自定义LLVM Pass](https://juejin.cn/post/7006213698272362510) | 基于 `LLVM 13` 实现，详细介绍了 `Legacy pass` 和 `New pass` 实现及测试，值得参考。
[LLVM - Pass 实现 C函数 插桩](https://juejin.cn/post/6844903960818499598) |
[llvm-pass-tutorial](https://github.com/abenkhadra/llvm-pass-tutorial) |
[llvm-pass-skeleton](https://github.com/sampsyo/llvm-pass-skeleton) |
[LLVM 系列2：编译、加载单独的Pass](https://www.leadroyal.cn/p/647/) |

## 其它

文档链接 | 简要说明
-----|----
[LLVM命令行选项的处理](https://maskray.me/blog/2020-10-03-llvm-command-line-processing) |