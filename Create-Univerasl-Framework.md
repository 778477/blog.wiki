

# 目录
 * [Create Universal Framework](https://github.com/778477/blog/wiki/Create-Univerasl-Framework#create-universal-framework)
 * [Create Xcode Framework Project Template](https://github.com/778477/blog/wiki/Create-Univerasl-Framework#create-xcode-framework-template)
 * [TroubleShoot](https://github.com/778477/blog/wiki/Create-Univerasl-Framework#troubleshoot)
 * [Tips](https://github.com/778477/blog/wiki/Create-Univerasl-Framework#tips)
 * [Other](https://github.com/778477/blog/wiki/Create-Univerasl-Framework#other)
 * [Reference](https://github.com/778477/blog/wiki/Create-Univerasl-Framework#reference)



## Create Universal Framework

刚接触这边的项目工程的时候，发现大家都是源码集成的方式。导致第一次全量构建比较费时，写了脚本统计大概是 30分钟左右。


构建静态库，减少编译时间

Xcode 提供了5种Mach-O Type:
 1. Executable
 2. Dynamic Library
 3. Bundle
 4. Static Library
 5. Relocatable Object File


我们主要考虑集成动态库 还是 静态库？

### Dynamice Library
> Dynamic Library - are linked during runtime -- a program with references to a dynamic library will load and link with the library when it starts up (or on demand).

### Static Library
> files are linked at build time. code is copied into the executable. Code in the library that isn't referenced by your program is removed. A program with only static libraries doesn't have any dependencies during runtime.


从链接方式来看，动态库是可以运行时动态链接加载的。而静态库不支持动态链接，必须是在构建过程中被加载到主程序中。

**链接方式不同，也会体现出不同的性能。不同于静态库在构建过程中链接，动态库在运行时被链接打开，是存在性能开销的。**



    问题1. 两种不同打包产物格式会影响包大小吗？



目前`Xcode 9`已经支持`Cocoa Touch Framework`这种原生构建`framework`的方式。我们只需要做少量工作即可支持构建全架构`framework`


思路：提供一个工程模板，内置一个构建全架构`Target` 用于CI构建。



## Create Xcode Framework Template


执行 `sudo find / -name Templates` 查看官方Xcode 提供的`Cocoa Touch Framework.xctemplate`。我们针对官方项目模板做修改


`~/Library/Developer/Xcode/Templates` 

```Shell
/Applications/Xcode.app/Contents/Developer/Platforms/AppleTVOS.platform/Developer/Library/Xcode/Templates
/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/Xcode/Templates
/Applications/Xcode.app/Contents/Developer/Platforms/WatchOS.platform/Developer/Library/Xcode/Templates
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/Library/Instruments/Plug-ins/SceneKitInstrument.instrdst/Contents/Templates
/Applications/Xcode.app/Contents/Developer/Library/Xcode/Templates
/Applications/Xcode.app/Contents/Applications/Instruments.app/Contents/Packages/ActivityMonitor.instrdst/Contents/Templates
/Applications/Xcode.app/Contents/Applications/Instruments.app/Contents/Packages/GPU.instrdst/Contents/Templates
/Applications/Xcode.app/Contents/Applications/Instruments.app/Contents/Packages/Energy.instrdst/Contents/Templates
```


一个巨详细的 模板工程配置项介绍：

https://github.com/NSBoilerplate/Xcode-Project-Templates/wiki/Creating-Xcode-4.x-Project-Templates

https://github.com/NimbusKit/xcodetemplate-spec




**配置 模板工程的过程中，发现了一个远古产品。。这个过程简直是考古**

不过👇下面的工程模板都是几年前的了，一些构建脚本会有不同的问题。现在新设备的发布也添加了不同的CPU架构

https://github.com/jverkoey/iOS-Framework#existing_solutions

https://github.com/kstenerud/iOS-Universal-Framework







## TroubleShoot

### 32-bit targets
```
clang: error: invalid iOS deployment version '-miphoneos-version-min=11.4', iOS 10 is the maximum deployment target for 32-bit targets [-Winvalid-ios-deployment-target]
```
这个是要支持全架构时包含了32位CPU架构，而iOS11.4 已经不支持32位架构了。
修改方式可以考虑在 `TemplatesInfo.plist` 中配置 `IPHONEOS_DEPLOYMENT_TARGET = 8.0`  


### MACH_O_TYPE = Static Library

`MACH_O_TYPE` 虽然模板中申明了使用`Static Library`，但还是不work，需要自己手动切换到 `Static Library`

查看 `Xcode Helper 文档` 中该配置项值应该是 `staticlib` 而不是 `Static Library`。

对应配置 `MACH_O_TYPE = staticlib`



### Not Fat File
构建完成后，如果发现产物不是 `fat file`。 可以检查一下 项目配置中的`ONLY_ACTIVE_ARCH`是否开启。
该配置项作用是 只构建当前环境架构产物。所以会导致在`lipo create`阶段产物少架构。



## Tips

### Xcode Build Variables List

在`target`下新建`run script phase`，执行 `export`命令，打印出当前项目构建的所有环境变量：

```Shell
ACTION="build"
...
BUILD_DIR="/Users/miaoyou.gmy/Library/Developer/Xcode/DerivedData/AFNetworking-cjrusafrgiszdlghwiezbtkzywcn/Build/Products"
BUILD_ROOT="/Users/miaoyou.gmy/Library/Developer/Xcode/DerivedData/AFNetworking-cjrusafrgiszdlghwiezbtkzywcn/Build/Products"
BUILD_STYLE=""
BUILD_VARIANTS="normal"
BUILT_PRODUCTS_DIR="/Users/miaoyou.gmy/Library/Developer/Xcode/DerivedData/AFNetworking-cjrusafrgiszdlghwiezbtkzywcn/Build/Products/Debug-iphonesimulator"
CACHE_ROOT="/var/folders/n5/p3xmpqg106g5wg5vswcfqzvh0000gn/C/com.apple.DeveloperTools/9.4.1-9F2000/Xcode"
CA_DEBUG_TRANSACTIONS="1"
...
arch="x86_64"
variant="normal"
```


## Other

拉源码，pod install 之后，本地构建framework依赖？？？？还有这种操作？？

秘密在于cocoapods提供了`prepare_command` 这个命令时机，可以在本地执行加工命令

https://mp.weixin.qq.com/s/wV68OWGB3fiWc1hJW-o59g


## 方式2 cocoapods-packager

 `--exclude-deps`                                                  
 > Exclude symbols from dependencies.


` --no-mangle `
> Do not mangle symbols of depedendant Pods.

`--spec-sources`   

> The sources to pull dependant pods from (defaults to https://github.com/CocoaPods/Specs.git)

想要制作私有`repo`的`framework`，基本需要使用上面三个命令选项。

这里有一个问题是：基于`pod package --exclude-deps --no-mangle`制作生成的`podspec`没有`dependeny`。运行`pod spec lint`会出现依赖符号找不到的问题。需要额外处理一下，修改生成的`podspec`

如果不加入上面的命令选项，生成的`framework`是可以通过`lint`的。但如果你在工程中有重复引入`dependeny`，是会导致编译失败，提示有重复符号存在。




## Reference

* [Xcode Helper - Build settings reference](https://help.apple.com/xcode/mac/8.0/#/itcaec37c2a6)

* [Framework Programming Guide](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPFrameworks/Frameworks.html#//apple_ref/doc/uid/10000183i)
