---
title: 一篇讲全手机号与codex等ai接码验证 含申请教程与解决方案
date: 2026-07-03 05:00:00
updated: 2026-07-03 05:10:00
categories:
  - 白嫖
  - 教程
tags:
  - 手机号
  - 接码
  - codex
  - eSIM
  - giffgaff
---

# 1. 前言

关于 codex 注册要接码的热度一直没下来过，毕竟很多人此前都没准备过海外的手机号。考虑到我之前的那一篇博客很久没更新已经有些过时了，所以重新发一篇来炒冷饭。

注：本文内所有链接基本都有 aff，不愿意用可以删掉。

需要准备的内容：

1. 支付方式，很多平台需要海外支付方式
2. 支持 esim 的手机或者小白卡之类的东西
3. 一定的动手能力和耐心
4. 最好搞个安卓备用机以防万一，因为有些东西在安卓机上更好操作

# 2. 办一张卡

这是最直接的办法，也是我最推荐的办法，因为一个正经的海外手机号不仅能过 codex 验证，还能过很多平台的验证。这里就详细总结下我用过或者深入了解过的平台。

# 3. codsim

爱沙尼亚号码（+372）。号码普遍是 4 美元，算上最低话费一年差不多是 6 美元，价格很低了。我验证 codex、tg、Claude（A/又给我封号了）都成功了。

访问 [https://codsim.cc/?reference=623547269](https://codsim.cc/?reference=623547269) 注册账号，点击购买 esim，目的地选择带号码 esim，挑一个 3.8 美元的（如果你不需要靓号的话），点击购买，充值话费那一栏往左划一点，最低充值 3 美元。

也就是需要 6.8 美元就能使用一年了，下面也有写入实体卡发货，但是我不太建议，毕竟自己买一张小白卡才 20r，在平台上要 5u。保号就是一年充一点话费。

# 4. lyca

美国运营商的实体手机号，可以白嫖到手，但是月租很高，只适合月抛。价格是首月 5 美元，之后 13 美元。不建议长期续费使用，但是可以注册 topcashback（[https://www.topcashback.com/ref/xczs](https://www.topcashback.com/ref/xczs)）。

5 美元拿到手机号，同时还会反 32 美元给你，可以转 PayPal 或者 wise 美元账户。注册了 topcashback 后搜索 lyca 就能看见了，选那个 5 美元的。返现时间比较长，我大概 3 周才审核通过，转 wise 差不多是一个工作日。不建议长期使用，就当薅羊毛了。

# 5. giffgaff

也是热度相当高的卡了，零月租理论最高保号 25 年（后续会说最低成本保号）。开卡需要 10 英镑，且必须是原生支持 esim 才可以安装。

不过别急，早就开发出解决办法了，这也是为什么我说准备个安卓备用机。跟着步骤一点点来：

- 安装元萝卜：[Katana-Official/SPatch-Update releases](https://github.com/Katana-Official/SPatch-Update/releases)
- 在元萝卜内安装特定版本的 giffgaff：[giffgaff 19.12.0 (nodpi) (Android 7.0+) APK - APKMirror](https://www.apkmirror.com/apk/giffgaff-limited/giffgaff/giffgaff-19-12-0-release/)
- 在元萝卜内安装 HookEuicc 进行伪装：[Unicorn369/HookEuicc — 伪装支持 eSIM，获取 eSIM 激活码](https://github.com/Unicorn369/HookEuicc)。记得打开最上面的条目。
- 在元萝卜安装一个浏览器（注册 giffgaff 时需要跳转浏览器），比如 Via 等轻量化浏览器：[Via 浏览器 APK 直链](https://res.viayoo.com/v1/via-release-cn.apk)

按流程进行申请。选择计划的时候划到最下面，选择"我不需要计划"。地址就用英国地址生成器：[英国地址生成器](https://www.fakeaddressgenerator.com/World/uk_address_generator)

最后点击安装 eSIM。由于是伪装出来的，所以不会真的安装，而是会弹出一段安装信息。复制这段信息或者点击下面的选项随便发送到什么软件里就能看见完整信息了，再手动导入即可。

保号：180 天产生一次余额变动。可以发短信保号，也可以来 [https://dennischancs.github.io/gg-keeper/](https://dennischancs.github.io/gg-keeper/) 消耗一点点流量保号。

# 6. 1psim

T-Mobile 线路，100 分钟通话，100 条短信，100MB 流量。年付 30 美元，顶级线路，折合一个月 2.5 美元。

注意，只有年付和半年付才能实现每月 2.5 美元。保号记得续订就行。对于美国手机号来说，这个价格可以说是相当优惠了，毕竟美国号都不便宜。

# 7. saily

极其便宜，一年大概 12 美元。实体手机号码（在此检测 [phonevalidator](https://www.phonevalidator.com/)）。

唯一的缺点就是要实名验证，刚开始可以 sfz 验证，现在根据反馈只能护照验证。首次使用的时候反应很慢，需要耐心等一会，默认没流量和发送短信，也就是纯接码。除了收短信都要自己单独买。

在 Play 商店或 App Store 下载 saily，注册账号。点击底部「抵用金」部分，输入优惠码 `LISTRA8375`。返回主页，「探索电话号码」，获取电话号码。目的地点击跳过。支付 0.6 美元并实名，即可使用。好像涨价了...要 1.9，各位试了来评论区反馈下吧。

使用我的优惠码会有 2 美元余额。

# 8. esim.gg

理论永久保号，网站就是 [esim.gg](https://esim.gg/)，价格最低 4.39 欧元，按照官方规则，每年连接一次基站就算保号了。

但是这是个一人公司，有跑路的风险，而且我也没买过，所以谨慎购买。

# 9. bananaesim

这个不是接码的，是个纯流量卡。10g 高速流量 + 512kbps 的无限低速流量，售价 50 港币。说实话没啥用，也就防失联的同时刷个推。

# 10. 接码平台

这里不推荐接码平台了，毕竟确实不稳定。

# 11. 尾声

实在解决不了的也可以来找我，不管是手机号申请有问题，还是想接码，都可以，价格也便宜，codex 15r 解决，一个月内都能再次接码。不过还是那句话，尽量自己申请，接码还是不稳定。

最后放个 tg 群链接，主页也有：[https://t.me/+bSGdo4DJsG85Njcx](https://t.me/+bSGdo4DJsG85Njcx)