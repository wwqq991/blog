---
title: Kiro 又发 10,000 积分了！Pro 白嫖 + 避坑 + 接入 Codex 实战指南
date: 2026-12-01 20:45:00
updated: 2026-12-01 20:45:00
categories:
  - 白嫖
  - AI工具
tags:
  - Kiro
  - AWS
  - 白嫖
  - Claude
  - Codex
---

## 0. 前言 & Kiro 简介

没错，Kiro 又开始发额度了——这次直接送 10,000 积分（Pro 套餐一个月才 1,000 积分，相当于直接白给对标 $200/月 Power 档的量）。

给还没用过的朋友简单介绍一下：
Kiro 是 AWS（亚马逊云）推出的 Agentic AI 编程 IDE，基于 VS Code 打造（插件和快捷键基本无缝迁移），也提供 CLI 终端版。它主打「规范驱动开发（Spec-Driven Development）」——写代码前会先帮你把需求、架构设计和任务清单理清楚再动手，相比纯 vibe coding 更适合中大型项目。
不过对很多人来说，最香的点还是它背靠 Amazon Bedrock，内置了 Claude 等一线旗舰模型——这波 10,000 积分基本等于白嫖一大波高质量编程额度。

趁热整理一份实战流程，顺便把我刚踩过的几个坑一并写出来，帮大家少走弯路。

![Kiro 积分活动](https://image.xcfake150.com/file/AgACAgEAAyEGAATgHtSGAAIBL2sOupNMDXODmWsPREMKO87xkL8-AALgDWsbFdl4RGjyh-CBVRkcAQADAgADeAADPQQ.png)

## 1. 注册与订阅

入口：<https://app.kiro.dev/signin>  
支持 GitHub 或 Google 账号登录。

- **避坑**：如果用 Google 登录时弹出如图报错，不是 IP 的问题，直接换浏览器「无痕模式」登录就能解决。

![Google 登录报错提示](https://image.xcfake150.com/file/AgACAgEAAyEGAATgHtSGAAIBMGsOwN23Dq7gQZWj7rWifwK7x82wAALiDWsbFdl4RLjBPpF3F_DUAQADAgADeAADPQQ.png)

登进去后直接去订阅就行（顺带一提，不知道为啥我账号里还自带余额 😂 可能是因为我以前白嫖过 Pro+）。

![订阅页面](https://image.xcfake150.com/file/AgACAgEAAyEGAATgHtSGAAIBMWsOwOveNCADzTrDJ_j3-oqPY78bAALjDWsbFdl4RGrnMkzW1OgjAQADAgADeAADPQQ.png)

官方套餐一览：
- **Free**：免费，50 积分/月
- **Pro**：20 美元/月，1,000 积分/月（新用户可免费试用 1 个月）
- **Pro+**：40 美元/月，2,000 积分/月
- **Pro Max**：100 美元/月，5,000 积分/月
- **Power**：200 美元/月，10,000 积分/月

## 2. 支付（几乎零门槛）

Kiro 的支付门槛非常低，对国内用户相当友好：
- **支付页面打不开**：关掉梯子再刷新一下就行。
- **绑卡与账单**：甚至支持银联 + 中国账单地址，信息如实填写就能过。
- **实测可用**：我的新号用兴业寰宇人生一把过，招行万事达绑定在老号上也正常付款了，不过群里有反馈三张卡全拒付的，具体看卡行风控。

## 3. 到手额度

月度积分 + 升级奖励 + 这次白给的额度，算下来差不多有 **11,500 积分**，有效期持续到 **2027-01-31**，真可以放开随便蹬了。

> 注：目前不确定「新用户免费试用 Pro」能不能领到这波奖励积分，但就算没领到，免费白嫖一个月 Kiro Pro 也不亏。

## 4. 反代接入 Codex 等工具

如果不习惯 Kiro 自家 IDE，更喜欢在 Codex 这类顺手的 Agent 里干活，可以用这个开源项目：  
<https://github.com/yetone/magpie>

步骤很简单：
1. 下载安装后，点开插件搜索「kiro」并安装。

![Magpie 搜索 Kiro 插件](https://image.xcfake150.com/file/AgACAgEAAyEGAATgHtSGAAIBMmsOwPnrG983BDgtOD26153DEIUHAALkDWsbFdl4RJd9PQbsCZy-AQADAgADeAADPQQ.png)

2. 登录账号并开启网关，就能在各种 Agent 里直接调用 Kiro 额度了。

![开启网关调用 Kiro 额度](https://image.xcfake150.com/file/AgACAgEAAyEGAATgHtSGAAIBM2sOwQZTt2pul_N8QV8LHKpsCjYMAALlDWsbFdl4RGHwUZ0OzP6sAQADAgADeAADPQQ.png)

同时支持 Claude Code、Claude Desktop、Antigravity、OpenCode、Cherry Studio。

至于有没有风控风险：我之前白嫖 Kiro Pro+ 时就是直接接入 Codex 用的，一路下来没发现任何问题（按需使用即可，仅供参考）。

## 5. 最后提醒

如果不打算长期用 Kiro，白嫖完一定记得**取消自动续费**，别到期被反薅了。

随时欢迎进群交流：[https://t.me/+bSGdo4DJsG85Njcx](https://t.me/+bSGdo4DJsG85Njcx)
