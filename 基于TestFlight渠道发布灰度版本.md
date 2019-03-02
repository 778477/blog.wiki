# iOS使用TestFlight做外部灰度

## 背景
正式发版前，先小规模灰度是业界普遍做法。重要版本更新往往需要多灰度几轮以提前在beta阶段发现bug，避免出现重大bug上线的尴尬境遇。

以往iOS灰度渠道的选择不多，基本投放到了越狱渠道。随着近几年iOS系统版本的更新(越狱门槛提高)越狱设备变的越来越少。如果投放的灰度设备少，基数小，那么灰度验证功能这件事就显得不那么靠谱了。毕竟一些躲过了开发和测试们的bug藏在冷僻的交互路径和条件分支里，这需要大量的活跃用户交互来群策群力。

另外，因为越狱设备的运行环境和原生环境不尽相同。往往也会带一些干扰，比如三方越狱模块共存引起的bug。

所以，期望是基于原生的系统进行可控的beta发布。


## TestFlight

```
TestFlight makes it easy to invite users to test your apps and collect valuable feedback before releasing your apps on the App Store. You can invite up to 10,000 testers using just their email address or by sharing a public link.
```

开发者在上架提交应用的同时，可以给该版本新建一个内测计划。 在`iOS8`的`TestFlight Public Link`支持下，邀请外部用户升级体验`灰度版本`变得方便很多。 内测计划允许最多邀请10000位用户对同一个灰度版本进行内测。

更新下载好的beta版本，在icon下有一个小黄点标识

不过，这个方案的前提是被灰度到的用户设备上安装了`TestFlight`。 不然，需要引导用户先下载`TestFlight`。


[Automate your workflow with the App Store Connect API](https://developer.apple.com/app-store-connect/api/)




## 企业证书 内网发布


这个方案，取决于你的公司有足够多的员工。这样，你可以使用企业证书做`beta版本`的签名。在应用中识别是否是内网用户进行灰度发布。

而且，企业证书没有`TestFlight`的10000名额限制。理论上是可以支持无限安装。



## 其他

>  [Download TestFlight on the App Store](https://itunes.apple.com/us/app/testflight/id899247664?mt=8)