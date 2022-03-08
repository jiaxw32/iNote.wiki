## 内存管理及指针操作

工具 | 简要说明 | 发布时间 | 语言
-----|----|----|----
[Unsafe Swift: A road to Memory](https://medium.com/swlh/unsafe-swift-a-road-to-memory-15e7d7e701f9) |  | 2020-05-13 | en
[Swift's Pointy Bits: Unsafe Swift & Pointer Types](https://academy.realm.io/posts/nate-cook-tryswift-tokyo-unsafe-swift-and-pointer-types/) | 演讲文字版，详细介绍了 Swift 中 8 大指针类型，如何使用指针与 C 函数交互，以及指针使用注意事项  | 2017-03-30 | en
[try! Swift Tokyo 2017 - Swift's Pointy Bits: Unsafe Swift & Pointer Types](https://youtu.be/zFEpNtAZi9o) | 演讲视频 | 2017-03-30 | en
[Unsafe Swift: Using Pointers and Interacting With C](https://www.raywenderlich.com/7181017-unsafe-swift-using-pointers-and-interacting-with-c) | raywenderlich 上的一遍课程，详细讲解了 Swift 中指针的使用，值得推荐 | 2020-02-03 | en
[memorydumper2](https://github.com/mikeash/memorydumper2) | Mike Ash 实现的一个分析内存的工具 | | 源码
[Exploring Swift Memory Layout](https://academy.realm.io/posts/goto-mike-ash-exploring-swift-memory-layout/) | Mike Ash 探索 Swift 内存布局的演讲，文字版 | 2016-12-05 | en
[Exploring Swift Memory Layout • Mike Ash • GOTO 2016](https://youtu.be/ERYNyrfXjlg) | Mike Ash 探索 Swift 内存布局的演讲视频 | 2016-11-03 | en
[Exploring Swift Memory Layout](https://www.mikeash.com/pyblog/friday-qa-2014-07-18-exploring-swift-memory-layout.html) | Mike Ash 探索 Swift 内存布局的一篇博客 | 2014-07-18 | en
[Memory layout in Swift](https://theswiftdev.com/memory-layout-in-swift/) | | | en

## Swift 方法调度

工具 | 简要说明 | 发布时间 | 语言
-----|----|----|----
[Method Dispatch in Swift](https://www.rightpoint.com/rplabs/switch-method-dispatch-table)| 详细阐述 Swift 中方法调度的一篇好文，原文图挂了，可以参考下文 | 2016-12-06 | en
[Swift Method Dispatch](https://www.cnblogs.com/wwoo/p/swift-pai-fa-de-ji-zhong-fang-shi.html)| 上文的一遍总结笔记 | 2020-11-05 | zh
[Method dispatch in Swift](https://trinhngocthuyen.github.io/posts/tech/method-dispatch-in-swift/) | 另外一遍阐述 Swift 中方法调度的文章，基于 SIL 做了分析，配有示例，值得学习 | 2017-09-25 | en
[Static vs Dynamic Dispatch in Swift: A decisive choice](https://medium.com/@bakshioye/static-vs-dynamic-dispatch-in-swift-a-decisive-choice-cece1e872d) | 内容基本上是对上篇文章的整理总结，略作参考 | 2019-06-24 | en
[@objc and dynamic](https://swiftunboxed.com/interop/objc-dynamic/) | @objc 与 dynamic 语法分析 | 2017-12-05 | en
[Increasing Performance by Reducing Dynamic Dispatch](https://developer.apple.com/swift/blog/?id=27) | 介绍如何使用 finial、private 关键字，以及控制访问级别，减少函数动态调用，以提升性能的一篇博文 | 2015-04-09 | en

## 基础语法及实现原理

工具 | 简要说明 | 发布时间 | 语言
-----|----|----|----
[How Do I Declare a Closure in Swift?](https://fuckingclosuresyntax.com/) | swift 闭包语法 |
[一文看破Swift枚举本质](https://mp.weixin.qq.com/s/Gx7L_Ev0DV19mLYMnH-R1Q) | 搜狐技术团队分析 Swift 枚举实现原理的一篇文章 | 2020-08-06 | zh

## Swift 类型元数据

工具 | 简要说明 | 发布时间 | 语言
-----|----|----|----
[Swift 5 Type Metadata 详解](https://juejin.cn/post/6844903783449755655) | swift 类型元数据演变及解析 | 2019-02-26 | zh
[The Swift Runtime: Class Metadata](https://belkadan.com/blog/2020/09/Swift-Runtime-Class-Metadata/) |  Swift 类的元数据结构详解 | 2020-09-29 | en
[Swift metadata](https://knight.sc/reverse%20engineering/2019/07/17/swift-metadata.html) | 从 macho 角度解析 swift 元数据 | 2019-07-17 | en
[Swift ABI Type Metadata](https://github.com/apple/swift/blob/main/docs/ABI/TypeMetadata.rst) | swift Type Metadata 官方文档 | | en

## 编译技术

工具 | 简要说明
-----|----
[Swift Intermediate Language (SIL)](https://github.com/apple/swift/blob/main/docs/SIL.rst)| Swift 中间语言 SIL 官方文档

## 其他

工具 | 简要说明
-----|----
