iOS 唯一设备标识符

## 背景

唯一设备标识符是老生常谈的问题，它也是软件厂商计算常用指标的基石。

> 产品矩阵多个`App`，不同的用户账号体系，用户数据如何关联打通？

> 为什么我可以在`抖音`看见我的`手机淘宝`的搜索记录

1. 硬件厂商系统API提供，官方保证
2. 软件服务商，各自采集各项指标聚合生成udid，存在线上设备重叠问题


## UDID
> Unique Device Identifier

这个是真正意义上，我们千方百计想得到的。但`Apple`在iOS5之后就不再提供这个接口。

原因是基于用户隐私考虑。担心软件服务商依赖这个收集用户数据。然而软件服务端采集用户数据，做商业分析和用户画像。和苹果公司是相违背的

这里的争议是商业逻辑上的争议：

服务商采集足够多的用户数据，更加了解用户喜好，有利于做个性化推荐。

Apple 认为这个行为违背了用户隐私。



## UUID
> Universally Unique Identifier

> Create a new autoreleased NSUUID with RFC 4122 version 4 random bytes

从`rfc 4122`协议文档可知， 版本4的实现方式是随机数版本


> Algorithms for Creating a UUID from Truly Random or
 Pseudo-Random Numbers
The version 4 UUID is meant for generating UUIDs from truly-random or
 pseudo-random numbers.

The algorithm is as follows:

1. Set the two most significant bits (bits 6 and 7) of the
 clock_seq_hi_and_reserved to zero and one, respectively.
 
2. Set the four most significant bits (bits 12 through 15) of the
 time_hi_and_version field to the 4-bit version number from
 Section 4.1.3.

3. Set all the other bits to randomly (or pseudo-randomly) chosen
 values.

不同App之间获得的`UIDevice.identifierForVendor`是不同的。重点在于`Vendor`，这个相对一个App而言可以唯一标识一台设备。但依赖这个多个App之间的数据互通是不行的。



## AFID
是`UUID`的一种具体业务标识，为广告商提供设备追踪使用的。

> Unlike the identifierForVendor property of the UIDevice, the same value is returned to all vendors. This identifier may change—for example, if the user erases the device—so you should not cache it.


> In iOS 10.0 and later, the value of advertisingIdentifier is all zeroes when the user has limited ad tracking.
If the value is nil, wait and get the value again later. This happens, for example, after the device has been restarted but before the user has unlocked the device.

依赖这个使用上比`UIDevice.identifierForVendor` 更可靠。不同`UIDevice.identifierForVendor`, 各个App获取到的`advertisingIdentifier`是 `same value`。除非用户重置设备数据，这会导致`advertisingIdentifier`重新生成。

另外，在`iOS10`允许用户限定广告跟踪。这个直接到了`advertisingIdentifier`的可用性。


## MAC Address

> In iOS 7 and later, if you ask for the MAC address of an iOS device, the system returns the value 02:00:00:00:00:00. If you need to identify the device, use the identifierForVendor property of UIDevice instead. (Apps that need an identifier for their own advertising purposes should consider using the advertisingIdentifier property of ASIdentifierManager instead.)


## DCDevice

这是`iOS 11`推出的一个新`framework`。

[](https://codeburst.io/unique-identifier-for-the-ios-devices-590bb778290d)




## 解决方案

以上，除了官方的`udid`。其他方式要么官方禁止，要么用户操作(设备恢复出厂设置，格式化等)会影响id的唯一性。

这里的方案设计上唯一性如果媲美厂商官方API，够得上是专利技术了。

现状就是， 最理想的`udid` 官方API被废弃，`IMEI`，`MAC address`等其他硬件相关的设备唯一标识符都被Apple禁止🚫访问获取

> UUID is the best way to go as of now. But that would be unique for each vendor. You are not assured that it will be unique each time you get the UUID string. Best bet is to store the UUID string to phone’s Keychain and retrieve it when needed, with a catch. When you factory-reset your phone, the keychain items would be erased. This limitation should be kept in mind.

目前主流做法是，在新用户设备上运行的第一个App来生成`UUID`并存储在`keyChain`上。 苹果允许同一个`access-group`下的`App`可以访问同`keyChain`的数据。这算是沙盒下的唯一合法渠道了。 

 * 唯一需要注意的是，需要用户恢复出厂设置，`keyChain`上存储会被系统干掉。如果业务可以接受的话，那么这个方案足够


真正的`UDID`，不管用户卸载安装App多少次，或者用户反复格式化，回复出厂设置。每次获取的时候应该始终保持一致且唯一，类似生产流水线上的设备"钢印"


## 黑产对抗

每年都会有大厂撒币来拉新。

> 产品次日留存稳定有 50%。为啥我活动拉新花了5个亿当天就有3000千万新用户领取了新人红包，第二天只有不到100个新用户回访了？

警惕！那些当天来领新人红包的设备，是真正现实世界中的手机吗？

用户体验决定了产品上限，用户安全决定了产品下限


## 其他

 > A UUID is 128 bits long, and can guarantee
 uniqueness across space and time.

 如果相对程序而言，当下时空可以给宇宙任何事物派发一个不冲突的key值。`God like`
 

 * [欧盟 通用数据保护条例](https://zh.wikipedia.org/wiki/%E6%AD%90%E7%9B%9F%E4%B8%80%E8%88%AC%E8%B3%87%E6%96%99%E4%BF%9D%E8%AD%B7%E8%A6%8F%E7%AF%84)

 * [rfc 4122](https://tools.ietf.org/pdf/rfc4122.pdf)


## 疑问

你想过个人数据隐私问题吗？