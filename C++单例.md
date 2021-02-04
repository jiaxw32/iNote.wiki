## C++11 单例实现

C++11 单例的实现方式，这种方式能够惰性执行，正确销毁，并且保证线程安全。

```c++
class S
{
    public:
        static S& getInstance()
        {
            static S    instance; // Guaranteed to be destroyed.
                                  // Instantiated on first use.
            return instance;
        }
    private:
        S() {}                    // Constructor? (the {} brackets) are needed here.

        // C++ 03
        // ========
        // Don't forget to declare these two. You want to make sure they
        // are inaccessible(especially from outside), otherwise, you may accidentally get copies of
        // your singleton appearing.
        S(S const&);              // Don't Implement
        void operator=(S const&); // Don't implement

        // C++ 11
        // =======
        // We can use the better technique of deleting the methods
        // we don't want.
    public:
        S(S const&)               = delete;
        void operator=(S const&)  = delete;

        // Note: Scott Meyers mentions in his Effective Modern
        //       C++ book, that deleted functions should generally
        //       be public as it results in better error messages
        //       due to the compilers behavior to check accessibility
        //       before deleted status
};
```

## 侯捷 C++ 课程

![image](https://raw.githubusercontent.com/jiaxw32/iNote/master/images/cpp/singletion.jpg)

## 参考资料

* [C++ Singleton design pattern](https://stackoverflow.com/questions/1008019/c-singleton-design-pattern)
* [C++ 单例模式](https://zhuanlan.zhihu.com/p/37469260)
