
## 结论

直接说结论：

    1. 用户前台主动退出应用程序会 走 `exit`
    2. 用户后台主动退出应用程序会 走 `kill`


结论1 可以使用符号断点`exit`，然后模拟用户前台退出应用(双击home键，然后划掉应用)

主要堆栈信息为

```
 frame #0: 0x00000001126dbcb5 libsystem_c.dylib`exit
    frame #1: 0x000000010f0c9e00 UIKit`-[UIApplication _terminateWithStatus:] + 276
    frame #2: 0x000000010f4855c1 UIKit`__98-[__UICanvasLifecycleMonitor_Compatability deactivateEventsOnly:withContext:forceExit:completion:]_block_invoke.271 + 316
    frame #3: 0x000000010f0ce4b3 UIKit`_runAfterCACommitDeferredBlocks + 318
    frame #4: 0x000000010f0bd71e UIKit`_cleanUpAfterCAFlushAndRunDeferredBlocks + 388
    frame #5: 0x000000010f0ebea5 UIKit`_afterCACommitHandler + 137
    frame #6: 0x000000010ebe8607 
```

可以看到调用栈顶是`exit`函数


接着系统内部会开始执行`__cxa_finalize_ranges`

类似的有`LSB(Linux Standard Base) Core Specification __cxa_finalize`实现
该函数用意：
> __cxa_finalize -- call destructors of global (or local static) C++ objects and exit functions registered with atexit

在应用程序进程正常退出的时候，释放掉全局/静态 `C++对象` 并且执行通过`atexit`注册的`exit`方法



## 影响

上面说到了应用程序正常退出会走`exit`，用户都主动退出程序了这个Crash还需要解吗？

> 如果进程正常退出，最终都会执行exit函数。exit函数内部会调用atexit函数注册的所有回调，以便有时间进行一些资源的回收工作。而如果我们的应用出现了异常而导致进程结束则并不会激发进程结束回调函数的调用，系统异常出现时会产生中断，操作系统会接管异常，并对异常进行分析，最后将分析的结果再交给用户进程，并执行用户进程的std::terminate方法来终止进程。std::terminate方法内部会调用通过NSSetUncaughtExceptionHandler函数注册的未处理异常回调函数，来给我们机会处理产生崩溃的异常，处理完成最后再结束进程。

这些在`exit`时期产生的`Crash`仍然是会被 `Crash Reporter`采集到的。所以数据指标上`Crash率`也是会有体现。即使是用户正常退出也需要注意。



## 参阅

[baselib---cxa_finalize](http://refspecs.linuxbase.org/LSB_3.2.0/LSB-Core-generic/LSB-Core-generic/baselib---cxa_finalize.html)


[React Native 一处诡异 crash: RCTFont SIGABRT](https://blog.yeatse.com/2017/09/29/react-native-crash-rctfont-sigabrt/)


[深入结构iOS的全局对象和初始化函数](https://juejin.im/entry/5b15f1fd6fb9a01e75462e0a)
