我们使用符号断点可以在运行时断住 知道函数名但没法定位到具体文件的情况(framework)


这里介绍一下配合符号断点看入参的技巧。如果你通过符号断到汇编里面的时候(通常是framework)看不到源码，对于调试来几乎抓瞎。
可以了解一下对应CPU架构指令集的方法入参访问指令：

## 真机CPU - arm架构下
```
arm (before prolog)
$r0 ➡ arg0 (self)
$r1 ➡ arg1 (_cmd)
$r2 ➡ arg2
$r3 ➡ arg3
*($sp) ➡ arg4
*($sp+4) ➡ arg5
*($sp+8) ➡ arg6
```

## 模拟器CPU - x86架构下
```
x86_64
$rdi ➡ arg0 (self)
$rsi ➡ arg1 (_cmd)
$rdx ➡ arg2
$rcx ➡ arg3
$r8 ➡ arg4
$r9 ➡ arg5
```



参考：

* http://www.clarkcox.com/blog/2009/02/04/inspecting-obj-c-parameters-in-gdb/


