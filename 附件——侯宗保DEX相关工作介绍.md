
## 一、DEX产品整体简介

在路印工作期间，我作为路印产品负责人和前端开发负责人，对DEX做了很多产品和前端技术层面的思考和探索，并先后完成了多个版本的DEX。

#### 网页版DEX -- Circulr DEX

- 在线地址：<a target="_blank" href="https://circulr.loopring.io">https://circulr.loopring.io</a>
- 在线地址：[https://circulr.loopring.io](https://circulr.loopring.io){:target="_blank"}
- 开源地址：暂未开源
- 侯宗保贡献率（56%贡献率，729次提交） [查看代码贡献截图](http://assets.suligefw.gov.cn/updex-contributors.png)
- 侯宗保贡献：前端架构，核心功能实现，组件封装，性能优化，UI设计，交互设计

#### 嵌入版DEX -- H5DEX

- 可以快速嵌入第三方钱包APP的 DEX
- 在线地址：[https://blogs.loopring.org/loopring-imtokendex/](https://blogs.loopring.org/loopring-imtokendex/) （需要imToken中体验）
- 开源地址：[https://github.com/Loopring/h5dex](https://github.com/Loopring/h5dex)
- 侯宗保贡献率（48%左右，227次提交）[https://github.com/Loopring/h5dex/graphs/contributors](https://github.com/Loopring/h5dex/graphs/contributors)
- 侯宗保贡献：UI设计，交互设计，前端架构，核心功能实现，组件封装，性能优化

#### 网页版Wallet -- Loopr Wallet & DEX

- 产品简介：路印最早期的网页钱包+DEX，目前已基本废弃。
- 在线地址：[https://circulr.loopring.io](https://circulr.loopring.io)
- 开源地址：[https://github.com/Loopring/loopr](https://github.com/Loopring/loopr)
- 侯宗保贡献率（57%左右，670次提交）[https://github.com/Loopring/loopr/graphs/contributors](https://github.com/Loopring/loopr/graphs/contributors)
- 侯宗保贡献：前端技术架构，核心功能实现，通过组件和服务封装，设计优化和交互互优化

#### 其他版本 DEX

- Native DEX: iOS / Android ( 基于 React Native，个人正在实现中 )
- Desktop DEX: Mac / Windows ( 基于 Electron，个人正在实现中 )

## 二、Circulr DEX 详细介绍

Circulr DEX 是一个不触碰托管用户私钥的以太坊网页去中心化交易所。用户只需要通过第三方钱包就能完成所有的交易操作，极大的降低了交易门槛，简化了交易流程。他的特点如下：

- 支持多个第三方钱包进行交易：
    - imToken (目前用户量最大的 APP 钱包？)
    - MetaMask（浏览器钱包）
    - Ledger (硬件钱包)
    - UP Wallet (路印官方APP钱包)
- 支持通过第三方APP钱包扫码交易
    - 扫码登录
    - 扫码下单
    - 扫码授权等等
- 支持智能合约作为中介的市场撮合交易
- 支持无中介的P2P点对点私密交易（适用于朋友之间的私密交易）
- 支持主题切换：低调灰，简洁白，魅力紫，经典蓝四个主题风格供用户一键切换；
- 支持布局切换：经典4列，经典3列大图，经典3列小图三个交易布局界面用户一键切换；
- 支持多语言切换，开发者模式等等个性化设置

[Circulr 在线体验地址](https://circulr.loopring.io)


## 三、嵌入版DEX 详细介绍

H5DEX 是路印开发的可嵌入的去中心化交易所。首先,H5DEX实现了 让户交易体验正在接近支付宝和微信支付一样的交易体验，另一方面，H5DEX可以帮助第三方生态合作伙伴简单快速地拥有去中心化交易的功能。大家可以通过两个简短的视频体验一下：

- [扫码登录演示视频 Scan_For_Login.mp4 ](http://phe22sql2.bkt.clouddn.com/scan_for_login.mp4)
- [扫码下单演示视频 Scan_for_Place_Order](http://phe22sql2.bkt.clouddn.com/scan_for_place_order.mp4)
- [在线体验教程](https://blogs.loopring.org/loopring-imtokendex/)
