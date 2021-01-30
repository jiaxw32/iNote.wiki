## iOS

### ObjC

1. 谈谈你对 KVO 的理解？<sup>[3]<sup>
2. runloop内部实现逻辑？<sup>[8]<sup>
3. 请说明并比较以下关键词：__weak，__block<sup>[10]<sup>
4. 请说明并比较以下关键词：atomatic, nonatomic<sup>[10]<sup>
5. 以scheduledTimerWithTimeInterval的方式触发的timer，在滑动页面上的列表时，timer会暂停，为什么？该如何解决？<sup>[10]<sup>

### Swift

1. 类（class）和结构体（struct）有什么区别？<sup>[10]<sup>

### 内存管理

1. 让你设计一种机制检测UIViewController的内存泄漏，你会怎么做？<sup>[1]<sup>
2. 什么是 ARC? (ARC 是为了解决什么问题而诞生的?)<sup>[2]<sup>
3. 关键字 assign 与 weak, \__block 与 \__weak 的区别<sup>[2]<sup>
4. `weak` 实现原理<sup>[3]<sup>
5. 请说明并比较以下关键词：strong, weak, assign, copy<sup>[10]<sup>
6. 什么情况下会出现循环引用？举例说明 <sup>[10]<sup>

### 多线程与锁

1. 谈下Objective C都有哪些锁机制，你一般用哪个？<sup>[1]<sup>
2. iOS下如何实现指定线程数目的线程池？<sup>[1]<sup>
3. 使用 nonatomic 一定是线程安全的吗？<sup>[2]<sup>
4. GCD 里面有哪几种 Queue? 背后的线程模型是什么样的?<sup>[2]<sup>
5. Core Data 或者 sqlite 的读写是分线程的吗? 死锁如何解决?<sup>[2]<sup>
6. 你理解的多线程？<sup>[8]<sup>
7. GCD执行原理？<sup>[9]<sup>

### Runtime 运行时

1. 如何使用runtime hook一个class的某个方法，又如何hook某个instance的方法？<sup>[1]<sup>
2. +load 与 initialize 方法有什么作用？<sup>[2]<sup>
3. 为什么其他语言里叫函数调用, Objective-C 中是给对象发送消息 (谈下对 runtime 的理解)<sup>[2]<sup>
4. 什么是 Method Swizzling?<sup>[2]<sup>
5. 谈谈你对 Runtime 消息转发机制的理解<sup>[3]<sup>
6. runtime如何通过selector找到对应的IMP地址？<sup>[8]<sup>

### Foundation 与 UIKit 框架

1. UIView 和 CALayer 有什么关系?<sup>[2]<sup>
2. loadView 的作用是什么?<sup>[2]<sup>
3. viewWillLayoutSubviews 的作用是什么?<sup>[2]<sup>

### CoreGraphics 框架

1. 如何高性能的给 UIImageView 加个圆角?<sup>[2]<sup>
2. 使用 drawRect: 有什么影响?<sup>[2]<sup>

### 数据持久化

1. 如何自己高效实现NSUserDefault?<sup>[1]<sup>
2. 穷举iOS下所有的本地持久化方案。<sup>[1]<sup>

### App 生命周期

1. main()之前的过程有哪些？<sup>[3]<sup>

### App 安全加固

1. 怎么防止别人动态在你程序生成代码？<sup>[8]<sup>

### App 性能优化

1. 优化你是从哪几方面着手？<sup>[8]<sup>

### 其他

1. NSString如何计算字符的个数？<sup>[1]<sup>
2. 介绍下iOS设备获取唯一设备号的历史变迁。<sup>[1]<sup>

## 计算机基础

1. 介绍下内存的几大区域？<sup>[8]<sup>

## 网络

### HTTP

1. 如何用HTTP实现长连接？<sup>[1]<sup>
2. HTTP2.0针对同一个域名的多个请求，会建立多少个tcp连接？<sup>[1]<sup>
3. 聊下HTTP post的body体使用form-urlencoded和multipart/form-data的区别。<sup>[1]<sup>
4. [POST 和 GET 请求有什么区别?](https://www.zhihu.com/question/31640769?rf=37401322)
5. [在浏览器输入“google.com”后都发生了什么？](https://weibo.com/ttarticle/p/show?id=2309404344379484577227)
6. HTTP和HTTPS的区别?
7. [前端经典面试题: 从输入URL到页面加载发生了什么？](https://segmentfault.com/a/1190000006879700)

### TCP 与 UDP

1. 解释下tcp的慢启动特性。<sup>[1]<sup>

### 其他

1. 项目中网络层如何做安全处理？<sup>[3]<sup>

## 数据库

1. 数据库建表的时候索引有什么用？<sup>[1]<sup>

## 开源库设计与原理

1. SDWebImage 里面给 UIImageView 加载图片的逻辑是什么样的?<sup>[2]<sup>
2. YYAsyncLayer如何异步绘制？<sup>[8]<sup>

## 设计模式、编程思想、架构

1. 函数式编程当中的 first-class function是什么意思呢？<sup>[1]<sup>
2. 如何设计一个简单的图片内存缓存器?<sup>[2]<sup>
3. 假如 `Controller` 太臃肿，如何优化？<sup>[3]<sup>
4. 你是如何组件化解耦的？<sup>[8]<sup>

## 数据结构与算法

1. 什么是 Binary search tree, 它的时间复杂度是多少?<sup>[2]<sup>

## 参考资料

1. [一份"有点难"的iOS面试题](https://zhuanlan.zhihu.com/p/22834934)
2. [关于一些 iOS 面试问题的解答](https://draveness.me/guan-yu-xie-ios-wen-ti-de-jie-da/)
3. [2018-iOS面试题](https://www.jianshu.com/p/7ba3d0eb4908)
4. [阿里、字节：一套高效的iOS面试题](https://juejin.cn/post/6844904064937902094)
5. [阿里、字节 一套高效的iOS面试题解答](https://github.com/colourful987/bytedance-alibaba-interview)
6. [iOS Interviews DevNotes](https://github.com/DevDragonLi/iOSInterviewsAndDevNotes)
7. [面试题：在浏览器输入“google.com”后都发生了什么？](https://weibo.com/ttarticle/p/show?id=2309404344379484577227)
8. [iOS面试题：阿里-P6一面-参考思路](https://www.jianshu.com/p/de1418dc031a)
9. [《招聘一个靠谱的 iOS》—参考答案](https://github.com/ChenYilong/iOSInterviewQuestions)
10. [工程师必看的 20 道 iOS 面试题](https://xiaozhuanlan.com/topic/3908156472)