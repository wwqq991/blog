---
title: Gemini / Antigravity 与 ChatGPT / Codex 部署和常见问题指北
date: 2026-12-13 17:00:00
updated: 2026-12-13 17:45:00
categories:
  - AI工具
tags:
  - ChatGPT
  - Codex
  - Gemini
  - Antigravity
  - 新手教程
---
## 0. 前言

本指南主要面向**新手用户**，手把手介绍 **ChatGPT（含 Codex）** 与 **Gemini（含 Antigravity）** 在国内环境下的账号准备、安装部署、基础使用以及常见问题排查。

本文尽量少讲晦涩的技术概念，按「能顺利注册、能稳定连上、遇到报错知道怎么查」的思路编写，方便零基础读者照着一步步操作。

### 适用环境
- **电脑端**：以 **Windows** 电脑为主，涵盖网页端、桌面客户端，以及 Codex、Antigravity 等本地编程工具的安装与网络配置。
- **手机端**：涵盖 **iOS（iPhone / iPad）** 与 **安卓（Android）** 手机的官方客户端获取与使用。

### 涉及工具简介

本文围绕目前最常用的两套 AI 生态展开，两套工具各有侧重，推荐按需搭配使用：

1. **OpenAI 生态：ChatGPT & Codex**
   - **ChatGPT**（网页 / Windows 客户端 / 手机 App）：综合能力均衡的对话式 AI，适合日常问答、资料检索、翻译润色、写作辅助、代码学习等各类常见场景。
   - **Codex**（CLI / IDE 插件 / 桌面端）：OpenAI 推出的 AI 编程助手，可以直接读取和修改你电脑本地的项目代码、排查报错并执行命令，省去在网页和编辑器之间反复复制粘贴的麻烦。

2. **Google 生态：Gemini & Antigravity**
   - **Gemini**（网页 / 手机 App / Google AI Studio）：Google 推出的多模态 AI 助手，突出优势是**超长上下文窗口**以及出色的图文、PDF 等文件理解能力，适合直接上传长文档、图片或资料进行总结和分析。
   - **Antigravity**（桌面端 AI 编程 IDE）：Google 推出的新一代 Agentic 编程工具，深度集成前沿模型，不仅能补全代码，还能像助手一样拆解任务、直接读写本地文件、执行命令并验证结果，适合辅助开发与处理复杂项目。

> **阅读建议**：如果你之前完全没接触过这些工具，建议按章节顺序从第 1 节开始准备；如果已经注册好账号，只是在安装 Codex / Antigravity 或遇到网络、地区报错，可以直接跳到对应章节或第 4 节的常见问题排查。

## 1. 必备前置条件
### 1.1 Gmail 邮箱（Google 账号）

Gmail 既是邮箱，也是你的 **Google 账号**。它是本指南中最基础的「通行证」：
- **Gemini、Antigravity、Google Play** 等 Google 生态服务必须使用 Google 账号登录；
- **ChatGPT（OpenAI）** 以及大量海外平台也都支持直接用 Google 账号一键登录，且接收验证邮件稳定、不容易被拦截。

#### 一、注册前准备
1. **网络节点**：先确保网络可以正常打开 Google（节点地区建议优先选**美国、日本、新加坡、台湾**等；虽然 Gemini/Antigravity 已开放香港地区，但综合兼容性考虑**仍不建议选香港**）。
2. **浏览器环境**：推荐使用 Chrome 或 Edge 的**无痕/隐私窗口**进行注册，减少旧缓存和 Cookie 带来的风控干扰。
3. **年龄信息**：填写出生日期时，**务必保证年龄大于 18 岁**。未成年 Google 账号会被直接限制使用 Gemini、Antigravity 等 AI 服务。

#### 二、注册步骤与手机号验证避坑
1. 打开 [Google 账号注册页](https://accounts.google.com)，点击「创建账号」→「个人用途」。
2. 依次填写姓名（可填拼音或英文）、出生日期与性别、自定义 Gmail 地址和强密码。
3. **手机号验证环节（新手最容易卡住的地方）**：
   - 注册过程中可能会要求输入手机号接收短信验证码，国内 `+86` 手机号有时会提示 **「此电话号码无法用于进行验证」**。
   - 这通常不是手机号本身的问题，而是**当前网络 IP 被多人共用、触发了 Google 风控**。可以按以下顺序排查：
     1. **更换节点并重试**：换一个更干净的美国/日本/新加坡节点，重新打开无痕窗口尝试。
     2. **临时切换浏览器语言**：将浏览器首选语言临时调整为 `English (United States)` 后再注册。
     3. **换用手机端注册**：在 iOS 或安卓手机上通过官方 **Gmail App** 发起注册，有时比电脑网页端更容易通过验证（部分情况下甚至允许跳过手机号）。

> **提示**：不建议为了省事去买来路不明的廉价成品号（容易被批量封号或被卖家找回）。若确实无法自行注册而使用了成品号，拿到后务必第一时间**修改密码、更换辅助邮箱、开启两步验证**。

#### 三、注册成功后必做的安全设置
新号注册完成后，建议立刻进入 [Google 账号安全设置](https://myaccount.google.com/security) 完成以下两项，能大幅降低后续被风控锁号的风险：
1. **添加辅助邮箱（Recovery Email）**：绑定一个你长期可用的备用邮箱（国内的 QQ / 163 / Outlook 邮箱均可），用于异常登录验证和找回密码。
2. **开启两步验证（2FA）**：推荐绑定验证器 App（如 Google Authenticator、Microsoft Authenticator 等），比纯短信验证更可靠，也不怕以后收不到海外短信。

#### 四、重要提醒：账号「关联地区」
Google 账号有一个隐藏的**国家/地区关联属性**（不是单纯看你当下连的什么节点）：
- 目前 **Gemini 及 Antigravity 已开放香港地区使用，企业用户也已开放中国大陆使用**；但对普通个人用户来说，如果账号归属地被判定为**中国大陆**，打开 Gemini 或 Antigravity 仍可能报错「所在地区不支持」，而香港地区账号在部分新功能开放、订阅服务以及同时兼容其他海外平台时也相对受限。
- **因此依然不建议将账号关联地区设为中国大陆或香港**。注册和前期使用时，尽量保持在**同一个主流支持地区**（如固定美区、日区或新加坡），避免短时间内在多个国家节点之间频繁切换。
- 如果你用的是多年前注册的老账号且遇到地区限制，可以到 [Google 地区关联查询/申请页](https://policies.google.com/country-association-form) 查看当前归属地并提交修改申请（具体排查方法会在第 4 节展开）。

### 1.2 网络环境要求

使用 ChatGPT / Codex 和 Gemini / Antigravity，网络环境是最容易出问题的环节。新手不需要懂复杂的网络协议，只需要掌握下面 **4 个核心概念**，就能避开 80% 以上的报错。

#### 一、支持地区选择（为什么依然不建议用香港/中国大陆）
两家厂商对访问地区的政策有所不同，但实际使用中选对地区能省去很多麻烦：
- **OpenAI（ChatGPT / Codex）**：仍明确不支持**中国大陆、香港、澳门、俄罗斯**等地区，连香港节点会直接报错「所在地区不支持」或无法登录。
- **Google（Gemini / Antigravity）**：**已开放香港地区使用，企业用户也已开放中国大陆使用**；但普通个人用户仍不建议把节点或账号地区长期放在香港或中国大陆（部分功能与订阅仍有差异，且无法同时兼容 ChatGPT / Codex，切来切去反而容易触发风控）。
- **推荐优先选择的国家或地区**：**美国（US）**、**日本（JP）**、**新加坡（SG）**、**台湾（TW）**。
  - 其中**美国节点**功能覆盖最全，新模型和新工具通常最先在美区开放；日、新、台延迟更低，一套节点同时通吃 OpenAI 和 Google 两套生态最省心。

#### 二、IP 纯净度与节点稳定性
同样是美国节点，为什么有的很顺畅，有的却频繁弹人机验证、提示 `Access Denied`、`Something went wrong`，甚至触发账号风控？核心在于 **IP 质量**：
- **共享机房 IP vs 原生/住宅 IP**：被大量用户共用的普通机房 IP，往往已经被 OpenAI 或 Google 标记为高风险，容易出现验证码循环、注册失败、限制登录或被限流降智。
- **保持节点固定**：日常使用尽量固定在 1~2 个稳定节点，**不要在短时间内频繁跨国切换**（例如刚用日本节点登录，几分钟后又切到美国、英国），这种「跨国瞬移」极易触发账号异常风控。
- **IP 自检建议**：后续可在此补充常用的 IP 地区与纯净度检测方法（检查出口国家、IP 类型及风险评分）。

#### 三、系统代理 vs TUN 模式（桌面端与命令行必看）
新手常遇到一个经典问题：**浏览器里网页版能正常打开，但 Codex 命令行或 Antigravity 客户端死活连不上、登录一直转圈**。这通常是因为代理没有覆盖到对应软件：
- **系统代理（System Proxy）**：浏览器和部分常见桌面软件会跟随系统代理，但 **Windows 终端（PowerShell / CMD）、Git、Node.js 以及部分客户端底层请求**默认不会走系统代理，往往需要手动配置环境变量（`HTTP_PROXY` / `HTTPS_PROXY`）。
- **TUN 模式（虚拟网卡模式）**：在系统底层创建虚拟网卡接管整机流量。开启后，无论是浏览器、桌面客户端还是命令行工具都能直接生效，**对新手使用 Codex 和 Antigravity 最省心**。

#### 四、规则模式（Rule）vs 全局模式（Global）
- **规则模式**：国内网站直连、海外网站走代理，日常兼顾网速最方便。但缺点是部分较新的服务域名（如 Antigravity 或 Codex 的部分 API/认证域名）可能还没被分流规则收录，导致个别请求意外直连而报错。
- **全局模式**：所有流量统一走指定节点。
- **排查口诀**：平时可以用「规则模式」；一旦遇到**地区报错、登录卡住、模型加载失败**，第一步先尝试切换为 **「全局模式 + 开启 TUN 模式」**，通常能快速判断是不是分流规则漏网导致的。

### 1.3 进阶：VPS 自建、纯净落地 IP 与分流配置（可选，避免风控）

> 本节为**进阶防风控方案**。如果你只是刚入门体验，可以先跳过本节往后看；如果你已经遇到频繁人机验证、账号降智、甚至被封号，或者打算长期稳定使用付费会员（ChatGPT Plus / Gemini Pro 等），强烈建议了解一下「固定纯净落地 IP」和「客户端分流」。

#### 一、为什么要固定纯净落地 IP？
1. **避免「不可能旅行」风控**：如果上一秒你的 IP 还在香港，下一秒突然跳到洛杉矶，这种物理上不可能实现的跨国位移会被风控模型直接判定为异常或盗号，轻则反复弹出验证，重则直接封号。
2. **避开「万人骑」共享机房 IP**：即便自己买 VPS 搭建了节点，普通 VPS 分配的大多仍是数据中心（机房）IP，部分高风控平台会直接拒绝机房 IP 注册或使用。最稳妥的做法是搭配一个**独享静态住宅 / ISP 落地 IP**，让 AI 平台看到的出口始终是一个固定、干净的本地网络地址。

#### 二、常见落地 IP 方案对比（按预算与折腾程度）
无论选择哪家，**地区均建议优先选美国（US）**，通用性最高：
- **省心高质量（如 miyaIP）**：多为独享静态住宅 / 双 ISP，质量高且欺诈值低，美区可精确到州（如加州、新泽西），支持微信/支付宝付款。**最大优点是自带中转**（限速约 20~28 Mbps），不用自己搭 VPS 也能直接导入使用；缺点是价格偏高（约 $6~$11/月），建议先按 30 天试用。
- **均衡选择（如 cliproxy / nexip）**：cliproxy 兼顾价格与质量，支持支付宝，有限速（约 15 Mbps）；nexip 地区覆盖很全但价格略贵。
- **低价优选（如 Webshare，需按 ASN 筛选）**：价格极低（静态住宅年付约 $8.4，需外币卡），默认直接买偏「抽奖」，但**通过筛选 ASN 可以稳开到优质本土运营商 IP**（如美区重点关注 `AS20115`）；不过单 ISP 居多，部分段位不适合 Claude 或高风控电商，用于 ChatGPT / Gemini 日常需求性价比很高。

> **⚠️ Webshare 避坑提醒（切勿买香港 / 日本）**：虽然 Antigravity 已开放港澳访问，但**千万不要在 Webshare 购买香港或日本 IP**——实测其香港、日本池子基本全是机房 IP（IDC）。Webshare 仅适合购买**美国、韩国、加拿大或欧洲**的本土运营商 IP：
> - 🇺🇸 美国：`AS20115`（Charter Communications，重点推荐）、`AS7015`（Comcast Cable，实测单 ISP）、`AS5650`（Frontier）、`AS11404`（Wave Broadband）
> - 🇰🇷 韩国：`AS4766`（Korea Telecom）｜🇨🇦 加拿大：`AS812`（Rogers）
> - 🇫🇷 法国：`AS5511`（Orange）｜🇩🇪 德国：`AS3320`（Deutsche Telekom）｜🇷🇴 罗马尼亚：`AS8708`（Digi Romania）
> - 其余大部分为广播 IDC / 骨干网 IP（如 NTT、GTT、Level 3 等），选购时注意避开。

<details>
<summary>点击展开：Webshare 当前可选 ASN 速查列表（自行分辨）</summary>

```text
AS812    Rogers Communications Canada    （本土运营商 🇨🇦）
AS1257   Tele2 Swipnet
AS2914   NTT America
AS3257   GTT Communications
AS3320   Deutsche Telekom                （本土运营商 🇩🇪）
AS3356   Level 3 Parent
AS4766   Korea Telecom                   （本土运营商 🇰🇷）
AS4826   Vocus Connect
AS5511   Orange                          （本土运营商 🇫🇷）
AS5650   Frontier Communications         （本土运营商 🇺🇸）
AS6762   Telecom Italia Sparkle
AS7015   Comcast Cable                   （本土运营商 🇺🇸，实测单 ISP）
AS8447   Telekom Austria
AS8708   Digi Romania                    （本土运营商 🇷🇴）
AS8881   1&1 Versatel
AS10753  Level 3 Parent
AS11404  Wave Broadband                  （本土运营商 🇺🇸）
AS12302  Vodafone Romania
AS12741  Netia
AS14080  Telmex Colombia
AS20012  Interworks Networking
AS20115  Charter Communications          （本土运营商 🇺🇸，重点推荐）
AS30781  Free Pro
AS33659  Comcast Cable
AS42689  Glide Student & Residential
AS50056  Vorboss
AS212271 Lumanex
```
</details>

#### 三、落地 IP 的三种常见接入方式
买完落地 IP 后，你会拿到四个信息：**IP 地址、端口、用户名、密码**，接下来有三种用法：
1. **VPS 自建节点 + 面板绑定出站（适合已有 VPS 的用户）**
   - 在自建 VPS 的 `3x-ui` 面板中，先将买到的静态住宅 IP 添加为 `SOCKS/HTTP` 出站；
   - 再到「路由规则」里新建规则，把指定的入站节点绑定到该出站，保存并重启面板即可。这样连上你的自建节点，对外显示的就会是纯净落地 IP，而不是机房 IP。
   - 详细图文步骤可参考作者博客（**需开启代理访问，博客已屏蔽中国大陆 IP**）：[VPS 自建节点教程（基础版）](https://blog.xcfake150.com/2026/06/02/2026-vps-self-hosted-vpn-guide/) 与 [关于 IP 与链式代理](https://blog.xcfake150.com/2026/06/16/2026-ip-chained-proxy/)。
2. **链式代理（无需自建 VPS，配合普通订阅即可）**
   - 由于海外静态住宅 IP 通常无法从内地直连，可以先用普通节点作为「前置代理」出海，再转发到静态落地 IP：
     - **Windows（v2rayN）**：导入原有订阅 → 新建 `SOCKS` 配置并填入落地 IP 信息 → 编辑该 `SOCKS` 配置，在「前置代理」里选择一个延迟低、稳定的出海节点即可。
     - **安卓（NekoBox）**：先手动添加静态 IP 的 `SOCKS/HTTP` 配置 → 再新建「链式代理」，第一跳选出海节点，第二跳选静态落地 IP 保存即可。
     - **iOS（Shadowrocket / 小火箭）**：添加落地 IP 节点（类型选 `Socks5` 或 `HTTP`）→ 点击该节点右侧的 `i` 编辑 → 找到 **「代理通过（Proxy By）」** → 选择一个稳定的出海前置节点保存即可。
3. **服务商自带中转直连（门槛最低）**
   - 如 miyaIP 支持直接走其自带中转，拿到主机、端口、账号、密码后直接填入客户端即可使用，无需额外配置链式代理。

#### 四、日常分流建议（24 小时开启不影响国内软件）

很多人觉得「一开代理国内软件就断网、耗流量、手机发烫」，其实只要配好**分流规则**（国内流量直连、AI 工具走固定纯净美国节点、其他软件按需走指定节点），就可以全天候挂着无感使用。

##### 1. Windows：v2rayN
开源地址：[v2rayN](https://github.com/2dust/v2rayn)
- 在「设置 → 路由设置 → 绕过大陆」中，可以直接通过可视化界面按**域名**或**进程名（`.exe`）**为不同软件指定不同出口节点。

##### 2. 全平台：Karing（Windows / iOS / 安卓）
开源地址：[Karing](https://github.com/KaringX/karing)（各端界面统一，学一次全端通用）
- 支持在「分流规则」中按域名、进程路径等自定义分流（导入订阅时注意禁用自带分流规则，规则按**自上而下**顺序匹配）；
- 支持「自定义自动选择」：如果手上有多个接入同一落地 IP 的中转节点，可以归为一组自动择优；
- 手机端还支持**分应用代理**，只勾选 ChatGPT、Gemini 等需要代理的 App，国内软件全部直连，省电且不卡顿。

##### 3. iOS：Shadowrocket（小火箭）分流教程
需先用美区 Apple ID 在 App Store 购买下载，按以下 4 步配置即可：

1. **开启配置分流模式**：打开底部「首页」→ 将 **「全局路由」** 设为 **「配置」**（选「配置」才会按规则分流；选「代理」等同于全局模式）。
2. **添加远程规则集（`RULE-SET`）**：打开底部 **「配置」** → 点击当前配置文件（如 `default.conf`）→ **「编辑配置」** → **「规则」** → 点右上角 **`+`**，按下面填写并保存：
   - **类型**：选 `RULE-SET`
   - **策略**：选 `PROXY`（走当前选中节点），或直接指定某个固定的纯净美区落地节点
   - **URL**：粘贴规则列表地址（见下方示例）
3. **手动添加单条域名规则（可选）**：只需分流个别域名时，类型选 `DOMAIN-SUFFIX`，填入域名（如 `openai.com`、`chatgpt.com`、`gemini.google.com`）并指定策略即可。
4. **更新生效与优先级**：规则按**自上而下**匹配，自定义规则需放在底部的 `FINAL` 之上；修改远程规则后，回到「配置」页点击当前配置文件选「更新」，再重新开关一次首页连接即可生效。

远程规则集链接示例（来自 `blackmatrix7/ios_rule_script`）：
```text
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/AppleNews/AppleNews.list
```
> **提示**：同一个规则库下也提供了 `OpenAI`、`Gemini`、`Google` 等现成规则列表（把上面链接末尾替换成对应服务目录名即可），可按需分别添加并指定固定出口节点。

### 1.4 手机端应用商店准备（美区 Apple ID / Google Play）

如果你平时只需要在 Windows 电脑上使用，可以跳过本节；如果打算在手机上装官方 **ChatGPT / Gemini App**，按自己手机系统看对应部分即可。

#### 一、iOS 用户：准备美区 Apple ID

国区 App Store 无法搜索和下载 ChatGPT、Gemini 及 Shadowrocket（小火箭）等应用，因此需要一个**美区 Apple ID**。

##### 1. 注册步骤
1. 打开浏览器前往 [iCloud 官网](https://www.icloud.com)，点击创建 Apple 账户。
2. 国家/地区直接选择 **「美国（United States）」**，邮箱填写未注册过 Apple ID 的邮箱（推荐直接用前面注册好的 Gmail 或常用邮箱）。
3. 手机号验证环节**不强制要求美国手机号**，直接使用国内 `+86` 手机号接收验证码即可。

> **⚠️ 重要避坑**：
> - **注册和后续登录美区 Apple ID 时不要开梯子（代理）**，直连网络最稳定，开代理反而极易报错或注册失败。
> - 新注册的美区 ID 首次使用或下载应用时，**大概率会触发账号审核，需要按提示申请并等待约 72 小时**，耐心等审核通过即可正常使用。

##### 2. 正确切换方式（防锁机）
- **iOS 27 系统**：App Store 账号切换入口已移至系统 **「设置」** 内的媒体与购买项目（App Store 账户）中，在该处退出并登录美区 Apple ID 即可。
- **较早版本 iOS**：打开 **App Store** → 点击右上角头像 → 滑到页面最底部点击「退出登录」→ 登录美区 Apple ID。
- 下载完成后可随时切回国区账号，已下载的 App 不受影响。
- **⚠️ 防锁机提醒**：无论哪个系统版本，**切勿在「设置」最顶部的 iCloud 账户处登录他人或共享账号**，仅切换 App Store / 媒体与购买项目账号即可，避免误同步个人数据或被远程锁机。

##### 3. 关于美区内购提醒
- 免费下载 App 不需要绑定支付方式（首次下载提示检查账户时，付款方式选「无 / None」，账单地址随便填一个美国免税州地址即可，如俄勒冈州 Oregon）。
- 如果后续想通过美区 App Store 内购订阅会员，通常需要充值**美区礼品卡（Apple Gift Card）**；但**目前美区礼品卡大面积断货且容易溢价/风控**，有订阅需求建议结合下一节 `1.5` 的其他方式综合考虑。

#### 二、安卓用户：准备 Google Play 商店

ChatGPT 和 Gemini 的官方安卓客户端均首发于 **Google Play 商店**，且登录时通常会校验 Google 基础服务框架（GMS），因此优先推荐通过 Google Play 安装和更新。

##### 1. 开启 Google 基础服务（GMS）
- **小米 / Redmi / OPPO / 一加 / vivo / iQOO / 荣耀等国行机型**：系统大多已预装框架，只需打开手机 **「设置」** → 顶部搜索 **「Google」** 或 **「谷歌基础服务」** → 将开关打开即可。
- **安装 Google Play 商店**：开启基础服务后，可在手机自带应用商店搜索（部分机型支持）或从正规渠道（如 APKMirror）下载安装 **Google Play Store**。
- **华为（HarmonyOS）等无 GMS 机型**：可尝试通过出境易 / GBox 等容器方案运行；由于 ChatGPT / Gemini 客户端对 Google 完整性校验较严，若安装后频繁报错或无法登录，直接使用手机浏览器访问网页版通常更省心。

##### 2. 登录与下载
1. 先在手机上开启代理（推荐美国、日本、新加坡、台湾等节点），再打开 **Google Play 商店**。
2. 使用前面 `1.1` 准备好的 **Google 账号（Gmail）** 登录。
3. 直接搜索下载 **ChatGPT**（开发者：`OpenAI`）和 **Google Gemini**（开发者：`Google LLC`）。

> **防骗提醒**：商店里有很多名字相似的套壳收费软件，下载前务必核对开发者名称是否为 **`OpenAI`** 和 **`Google LLC`**。

### 1.5 订阅与付费准备（按需）

ChatGPT 和 Gemini 均提供免费额度，新手完全可以先零成本注册体验；如果你需要更高的对话额度、最新旗舰模型，或者想深度使用 **Codex** 和 **Antigravity**，再按需开通付费会员即可。

#### 一、核心前提：准备一张 Visa / Mastercard 卡
海外 AI 服务普遍不支持国内普通银联卡直接扣款，需要准备一张 **Visa 或 Mastercard（万事达）借记卡/信用卡**：

- **门槛最低的入门选择：招商银行万事达人民币普卡（借记卡）**
  - 借记卡无需信用卡审批，申请门槛极低（基本属于「点击就送」）。
  - **⚠️ 使用限制**：该卡**不可直接绑定美区 Apple ID** 作为付款方式，但可以**套壳 Google Pay（绑定到 Google 付款资料 / Google Play）** 进行订阅扣款。
- **其他常见卡种**：
  - 国内各大银行发行的 **Visa / Mastercard 外币信用卡**（支持绑 Google Pay，部分可直接用于官网支付）；
  - 海外发行的实体/虚拟外币卡（如部分海外钱包卡、Bybit 卡等，适合在官网直连支付遇拒付时作为备选，需注意合规 KYC 与汇率损耗）。

#### 二、常见订阅方式与对比
1. **Google Play / Google Pay 订阅（推荐）**
   - 将招行万事达借记卡或其他 Visa/Mastercard 绑定到 Google Pay，即可在 Google 生态内订阅 **Gemini（Google One AI 会员）**；
   - **安卓手机**还可以直接在 Google Play 下载的 **ChatGPT App** 内发起内购，直接通过绑定 Google Pay 的银行卡完成付款，成功率高。
2. **官网网页端直接绑卡支付**
   - OpenAI 等官网多采用 Stripe 收单，对 IP 纯净度和发卡行校验较严，国内银行卡在电脑端直付时较容易遇到拒付或无法结账。
   - **实战绕过技巧**：如果 OpenAI 订阅在**电脑浏览器或电脑版 ChatGPT 客户端内提示无法结账**，可以尝试**改用手机浏览器打开官网结账**；安卓用户也可以直接切到上面第 1 种方式，在 ChatGPT App 内通过 Google Pay 绑定的银行卡内购。
3. **iOS 美区 App Store 内购**
   - 无法绑定国内银行卡，通常需要充值美区礼品卡；但**目前美区礼品卡大面积断货**且新号容易风控，暂不建议作为首选。

#### 三、付费避坑提醒
- **远离低价「代充」与「黑卡成品号」**：明显低于官方汇率价的代充大概率使用黑卡或异常退款渠道，极易导致会员被撤销甚至**连带封禁主账号**。
- **及时管理自动续费**：所有订阅默认开启自动续费，如果只打算先体验一个月，开通后记得在对应平台（Google Play 订阅管理 / 官网 Billing 页面）取消自动续订，已付周期内仍可正常使用。

### 1.6 本地开发环境准备（使用 Codex / Antigravity 时需要）

> 如果你只打算在网页或手机 App 上使用 ChatGPT 和 Gemini，可以直接跳过本节，进入第 2 节。如果你打算在 Windows 电脑上使用 **Codex** 或 **Antigravity** 辅助写代码、操作本地项目，建议先花 5 分钟把下面几项基础工具装好。

#### 一、安装 Git
Git 不仅是代码版本管理工具，也是很多 AI 编程工具（包括 Codex 和 Antigravity 的部分功能）的底层依赖，同时会附带好用的 `Git Bash`。
- 前往 [Git 官网（Windows 版）](https://git-scm.com/downloads/win) 下载 64 位安装包，安装过程保持默认选项一路 `Next` 即可。

#### 二、安装 Node.js（LTS 长期支持版）
安装 Codex 命令行版（CLI）以及后续扩展 MCP 工具时，通常需要用到 Node.js 自带的 `npm` 包管理器。
- 前往 [Node.js 官网](https://nodejs.org/) 下载 **LTS（长期支持版）** 安装包，按默认配置安装即可（安装程序会自动将 `node` 和 `npm` 加入系统环境变量）。

#### 三、安装后快速验证
安装完 Git 和 Node.js 后，按下 `Win + R`，输入 `powershell` 回车（或直接打开 Windows 11 自带的「终端」），依次运行下面三条命令检查是否安装成功：

```powershell
git --version
node -v
npm -v
```

只要每条命令都能正常输出版本号（没有提示「无法将 xxx 项识别为 cmdlet」），就说明基础环境已经就绪。

#### 四、终端与编辑器说明（按需）
- **终端工具**：推荐使用 **Windows Terminal（终端）+ PowerShell**（Windows 11 默认自带，Windows 10 可在 Microsoft Store 免费安装），比老旧的黑色 CMD 窗口稳定好用得多。
- **WSL（可选进阶）**：如果平时需要跑 Linux 开发环境，可在管理员身份的 PowerShell 中执行 `wsl --install` 安装 Ubuntu 子系统；新手前期直接用 PowerShell 完全够用，不必强求。
- **代码编辑器**：如果计划使用 **Codex 的 IDE 扩展插件**，可提前安装 [VS Code](https://code.visualstudio.com/)；如果直接使用 **Antigravity** 或 **Codex 桌面端**，它们本身就是独立客户端，无需依赖 VS Code。

## 2. ChatGPT 与 Codex 安装及使用
### 2.1 ChatGPT 注册与使用

#### 一、网页端注册与登录
1. 先确保代理已连接支持地区（推荐**美国、日本、新加坡、台湾**，**不要用香港**）。
2. 浏览器访问 [chatgpt.com](https://chatgpt.com)，点击 **「Sign up / 注册」**。
3. **最推荐的登录方式**：直接点击 **「Continue with Google」**，用 `1.1` 准备好的 Gmail 一键注册登录，省去单独记密码和收验证码的麻烦。
4. 按提示填写昵称和出生日期（需满 18 岁），即可进入主界面开始对话。

#### 二、Windows 桌面客户端安装

##### 1. 常规方式（微软商店）
打开 Windows 自带的 **Microsoft Store（微软商店）**，搜索 **ChatGPT**（认准开发者 `OpenAI`）并点击安装。
- 如果在商店里搜不到或提示「当前区域不可用」，可先进入 Windows **「设置 → 时间和语言 → 语言和区域 → 国家或地区」** 临时改为 **「美国」**，再重启微软商店重试。

##### 2. 微软商店下载失败时的命令行安装法（推荐）
国内环境经常遇到微软商店卡转圈、报错或无法点击安装的情况，可以直接通过 Windows 自带的 `winget` 命令行安装官方版 ChatGPT 桌面端。打开 **PowerShell（终端）**，运行：

```powershell
winget install OpenAI.ChatGPT
```

如果该源拉取较慢，也可以指定微软商店源安装：

```powershell
winget install --id 9PLM9XGG6VKS --source msstore --accept-package-agreements --accept-source-agreements
```

- 如果命令行下载卡住或报错，先确认代理软件已开启 **TUN 模式**；
- 安装完成后可在开始菜单找到 ChatGPT，默认支持随时按 **`Alt + Space`** 呼出快捷提问窗口（可在客户端设置里修改快捷键）。

#### 三、手机端安装与登录（iOS / 安卓）
- **iOS**：通过 `1.4` 准备的美区 Apple ID，在 App Store 搜索并下载 **ChatGPT**（开发者：`OpenAI`）。
- **安卓**：开启代理后，在 **Google Play 商店** 搜索并下载 **ChatGPT**（开发者：`OpenAI`）。
- 启动 App 前请先开启支持地区的代理，使用同一个 Google 账号登录，对话记录会在电脑网页、Windows 客户端与手机 App 之间实时同步。

> **小提示**：桌面端和手机端比网页版更容易受分流规则影响。如果遇到打开后一直转圈、无法登录或提示 `Something went wrong`，优先切到纯净美区节点，并尝试在代理软件中开启 **TUN 模式**。

### 2.2 Codex 安装与配置

Codex 是 OpenAI 推出的 AI 编程智能体，在 Windows 上有 **三种常用形态**，按个人习惯任选其一即可：

#### 一、三种安装方式

##### 1. 桌面端（最省心，适合新手）
新版 **ChatGPT Windows 桌面应用**已经内置了 Codex 编程智能体，直接按 `2.1` 安装好 ChatGPT 桌面端即可使用，无需额外配置命令行环境。

##### 2. Codex CLI（命令行版，最灵活）
如果你已按 `1.6` 装好 Node.js，打开 **PowerShell（终端）** 运行：

```powershell
npm install -g @openai/codex
```

不想装 Node.js 也可以直接用 `winget` 安装官方 CLI：

```powershell
winget install OpenAI.Codex
```

安装完成后运行 `codex --version`，正常输出版本号即表示安装成功。

##### 3. VS Code 扩展插件（IDE 内使用）
打开 VS Code → 点击左侧「扩展（Extensions）」→ 搜索 **Codex**（认准发布者 `OpenAI`）并安装，即可直接在编辑器侧边栏里让 Codex 读写当前工程。

#### 二、账号登录与 OAuth 授权
1. 在任意项目文件夹打开终端，输入 `codex` 回车启动。
2. 首次启动会提示选择登录方式：
   - **Sign in with ChatGPT（推荐）**：直接登录你的 ChatGPT 付费账号（如 Plus / Pro）使用套餐额度，不用单独充值 API；
   - **API Key（备选）**：填入 OpenAI API Key 按量计费。
3. 选择 ChatGPT 登录后会自动拉起浏览器完成 OAuth 授权，页面提示成功并回调本地 `localhost` 后，切回终端即可开始使用。

#### 三、终端网络代理配置（命令行连不上时必看）
Windows 的 PowerShell 默认**不会**自动走系统的 HTTP 代理，如果 `codex` 出现登录超时、无法连接接口，按下面二选一解决：

- **方法 A（推荐新手）**：直接在代理客户端中开启 **TUN 模式**，接管整机及终端流量，无需手动输入代理命令。
- **方法 B（手动配置终端环境变量）**：查看代理软件的本地端口（如 v2rayN 常见为 `10808`/`10809`，Clash/Karing 常见为 `7890`/`7897`，以自己软件设置为准），在 PowerShell 中执行：

```powershell
$env:HTTP_PROXY="http://127.0.0.1:10808"
$env:HTTPS_PROXY="http://127.0.0.1:10808"
```

> **提示**：上面两条命令仅对当前 PowerShell 窗口生效；如果不想每次重开终端都输一遍，可以把 `HTTP_PROXY` 和 `HTTPS_PROXY` 写进 Windows「系统环境变量」，或者直接长期开 TUN 模式。

### 2.3 Codex 基础使用与常用配置

#### 一、启动与日常交互
进入你的代码项目目录并启动 Codex：

```powershell
cd E:\your-project
codex
```

启动后直接用中文或英文描述需求即可（例如「帮我解释一下这个项目的目录结构」「运行测试并修复报错」）。常用内置斜杠命令：
- `/model`：切换模型以及推理思考强度
- `/status`：查看当前登录账号、模型和上下文占用情况
- `/compact`：对话很长时压缩上下文，减少 token 消耗
- `/new`：开启一段全新的对话

#### 二、权限模式与防翻车建议
Codex 不仅会回答问题，还能**直接修改本地文件和执行终端命令**：
- **默认确认模式（推荐新手）**：每次改文件或执行高风险命令前都会弹出提示，等你确认后再动手，安全可控；
- **自动执行模式**：在沙箱内自动修改并验证代码，效率高，但建议仅在已用 Git 托管的项目中开启。

> **防翻车习惯**：在让 Codex 做大范围重构或批量改代码前，先用 `git commit` 保存一个干净的版本，改出问题随时可以一键回滚。

## 3. Gemini 与 Antigravity 安装及使用
### 3.1 Gemini 网页端与 AI Studio

#### 一、Gemini 网页端与手机端使用
1. **网页端访问**：开启支持地区代理（优先**美国、日本、新加坡、台湾**；虽然香港地区已开放，但为保持与 ChatGPT 同套环境，仍建议统一走美/日/新/台），浏览器打开 [gemini.google.com](https://gemini.google.com)，使用 `1.1` 准备好的 Google 账号直接登录即可。
2. **手机端下载**：
   - **iOS**：通过美区 Apple ID 在 App Store 搜索下载 **Google Gemini**（认准开发者 `Google LLC`）。
   - **安卓**：在 **Google Play 商店** 搜索下载 **Google Gemini**（认准开发者 `Google LLC`）；部分安卓机型还可将其设为系统默认语音助手。
3. **日常核心用法**：
   - 支持直接上传长篇 PDF、图片、音视频或代码文件进行总结、翻译与对比分析；
   - 可按需开启深度研究（Deep Research）、联网检索或长文档分析等功能。

> **常见报错提示**：如果打开网页提示「Gemini 目前不支持你所在的国家/地区」，先检查两点：① 当前代理节点是否走了直连或分流漏网（可切全局模式测试）；② 你的 Google 账号「关联地区」是否仍在中国大陆（排查方法见第 4 节）。

#### 二、Google AI Studio 与 API Key 简介（按需进阶）
除了面向大众的 Gemini 网页版，Google 还提供了一个面向开发者和进阶用户的调试平台：**Google AI Studio**（[aistudio.google.com](https://aistudio.google.com)），同样用你的 Google 账号直接登录即可。

- **免费体验最新模型**：AI Studio 通常会第一时间上线最新版本的 Gemini 模型，提供较大的免费测试额度与超长上下文窗口，并允许手动调整系统提示词（System Instructions）、温度（Temperature）等参数。
- **一键获取 Gemini API Key**：点击左侧菜单的 **「Get API key」** 即可免费生成 API 密钥，方便把 Gemini 接入第三方桌面客户端或工具（如 Cherry Studio、沉浸式翻译、Obsidian 插件等）。

> **注意与提醒**：
> - **绑卡验证门槛**：目前使用 Google AI Studio（特别是申请 API Key 或启用完整额度时）通常需要**绑定外币卡进行验证**，流程相对麻烦；纯新手如果不打算折腾 API，直接用 Gemini 网页端和下一节的 Antigravity 即可。
> - **隐私提醒**：免费层级的输入数据可能会被用于模型改进，处理敏感隐私或保密资料时注意提前脱敏。

### 3.2 Antigravity 安装、登录与汉化美化

#### 一、下载与安装
1. 开启支持地区代理后，前往 Antigravity 官网（[antigravity.google](https://antigravity.google)）下载 **Windows** 安装包。
2. 双击安装包按默认选项一路安装完成即可。

#### 二、Google 账号登录与授权回调
1. **先开 TUN 模式（关键）**：首次打开 Antigravity 登录前，强烈建议在代理软件中开启 **TUN 模式**（若规则模式下登录一直转圈，再临时切为「全局模式」）。
2. **提前登录手机 YouTube App**：建议先在**手机上的 YouTube App** 中用同一个 Google 账号登录（后续解锁验证时会用到）。
3. 打开客户端，点击使用 **Google 账号**登录，程序会自动拉起默认浏览器进入 Google 授权页。
4. 在浏览器中选中 `1.1` 准备好的 Google 账号并点击允许，授权成功后浏览器会自动回调本地客户端。
5. **账号要求**：需年满 18 岁；虽然 Antigravity 已开放港澳访问、企业账号开放大陆，但个人用户仍建议使用美/日/新/台节点与对应地区账号，避免触发地区限制。

##### 首次登录失败与活体验证解锁（必看）
绝大多数账号**首次登录 Antigravity 都会提示登录失败**，这是因为该账号尚未完成活体验证以解锁使用权限，按以下流程处理即可：

1. 登录失败后，点击失败页面**左侧的按钮**，会自动跳转到电脑默认浏览器进行验证。
2. **常规快捷验证**：通常可直接通过已登录该账号的**手机 YouTube App** 进行验证，点一下就能过（这也是前面建议提前在手机 App 里登好 YouTube 的原因）。
3. **严格验证情况**：部分账号无法直接跳过，可能会要求**向 Google 发送手机短信**，并按提示**拍摄面部视频完成活体验证**（流程略麻烦，耐心按指引操作即可）。
4. **连续验证两次**：实测**大部分情况需要连续验证两次**才会彻底解锁权限。
5. **重启客户端**：验证通过后，**完全退出 Antigravity**（确保右下角托盘也已彻底关闭），再重新打开并登录，即可正常进入主界面。

#### 三、基础界面与工作区入门
- 登录进入主界面后，点击 **Open Folder** 打开电脑上的某个项目文件夹作为工作区（Workspace）。
- 在对话面板中选择想要使用的模型，直接用**中文**描述你的需求即可（例如「帮我阅读这个目录的代码」「帮我写一个批处理脚本」）。Antigravity 会自主规划步骤、编辑文件并在需要执行命令时向你确认。

#### 四、汉化与界面美化教程
Antigravity 官方目前**没有内置中文界面**（对话支持中文，但菜单和设置均为英文），新手可以按下面两步完成汉化和美化：

##### 1. 界面汉化
1. 打开 Antigravity 左侧的扩展面板（Extensions，快捷键 `Ctrl + Shift + X`）。
2. 搜索并安装 **`Chinese (Simplified) Language Pack`**（简体中文语言包）。
3. 安装完成后点击右下角提示重启客户端，菜单和设置即可切换为中文。

##### 2. 界面美化（推荐：直接丢给 Antigravity 自己装）
社区有专门的界面美化包项目：[RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism)。

新手完全不需要自己手动研究怎么下载和替换配置文件——**直接把链接发给 Antigravity，让它自己动手帮你装就行**。在对话框里直接输入类似下面的指令：

```text
请读取 https://github.com/RMvdesi/obsidian-prism 的安装说明，并帮我自动安装配置这个美化包。
```

按提示确认执行，完成后重启客户端即可看到美化效果。

### 3.3 Antigravity 常用配置与使用技巧

#### 一、网络与分流配置提醒
- **保持出口稳定**：日常使用尽量固定在同一地区的纯净节点（美/日/新/台），避免频繁跨国切换触发二次校验或地区报错。
- **规则分流用户必看**：如果你在 v2rayN 或 Karing 中开启了分流而不是全局模式，建议把 **Antigravity 主程序进程**加入代理分流规则，走你的纯净落地节点，防止登录或调用模型时出现部分流量直连导致的断连。

#### 二、模型切换与高效用法
- **按任务选模型**：日常简单问答、改小段文本或查报错，选轻量快速模型即可，响应快且省额度；遇到复杂代码重构、多文件联调或深度推理任务，再切换为旗舰模型。
- **复杂任务先规划再动手**：需求较复杂时，先让它列出执行步骤（或直接用 `/plan` 斜杠命令），确认方向没问题后再让它批量改文件，能大幅减少返工。
- **长对话及时压缩**：同一个会话聊得很长时，可以使用 `/compact` 压缩上下文，或者直接开新对话，避免上下文过长导致变慢或消耗过多配额。

#### 三、进阶扩展：规则（Rules）、技能（Skills）与 MCP（按需了解）
Antigravity 的强大之处在于高度可定制，新手先了解概念即可，用熟后再逐步探索：
- **规则（Rules）**：写下你希望 AI 始终遵守的固定习惯（如「始终使用中文回复」「注释风格规范」「不要主动执行删除命令」），配置后每次对话自动生效。
- **技能（Skills）**：把特定场景的操作手册或脚本打包成技能（例如处理 Word/PDF/PPT、自动化部署等），需要时 Antigravity 会自动按规范调用。
- **MCP 扩展**：通过 MCP（Model Context Protocol）可以把 Antigravity 连接到外部工具或服务（如云平台、笔记系统、邮箱等），扩展它的操作边界。

#### 四、安全与防翻车习惯
- Antigravity 可以直接修改本地文件和执行终端命令，**遇到删除文件、修改系统配置或执行不熟悉的命令时，务必先看清确认弹窗再点允许**；
- 重要代码或文档在交给 AI 批量修改前，先用 `git commit` 提交一次或手动复制一份备份，改乱了随时可以恢复。

## 4. 常见问题与排查指北（FAQ）

### 4.1 地区与账号类问题

#### Q1：已经开了代理，为什么还提示「所在地区不支持 / Not available in your country」？
按以下顺序排查：
1. **核对当前节点地区**：OpenAI（ChatGPT / Codex）仍不支持中国大陆、香港、澳门；Gemini / Antigravity 虽已开放港澳，但个人账号仍建议统一使用**美国、日本、新加坡或台湾**节点。
2. **排查分流漏网**：把代理软件临时切换为 **「全局模式 + 开启 TUN 模式」** 刷新重试，如果立刻恢复，说明之前的规则分流漏掉了相关域名。
3. **检查 Google 账号「关联地区」**：如果节点没问题但 Gemini / Antigravity 仍报地区限制，可能是你的 Google 老账号归属地仍在中国大陆。可前往 [Google 地区关联查询/申请页](https://policies.google.com/country-association-form) 查看并申请变更，或直接在干净美区节点下新注册一个 Google 账号。

#### Q2：登录一直循环、疯狂弹人机验证，或提示 `Access Denied` / 封号？
- **常见原因**：当前节点是多人共用的低质量机房 IP（欺诈值高），或短时间内频繁跨国切换节点触发了「不可能旅行」风控。
- **解决思路**：
  1. 清理浏览器缓存或换**无痕窗口**重试；
  2. 更换更干净的节点或独享静态住宅落地 IP（见 `1.3`），并固定在 1~2 个地区长期使用；
  3. 远离电商平台上的低价黑卡代充和共享成品号。

#### Q3：Antigravity 首次登录直接报错失败？
- 属于正常的未解锁活体验证现象：点击失败页面**左侧按钮**跳转到默认浏览器验证（提前在手机 YouTube App 登好账号通常点一下就过，部分情况需发短信并拍面部视频），实测大多需要**连续验证两次**，完成后**彻底退出 Antigravity 再重新打开登录**（详见 `3.2`）。

---

### 4.2 网络与客户端连接类问题

#### Q4：浏览器能打开网页，但 Codex 命令行或 Antigravity 客户端连不上？
- **原因**：系统代理通常只接管浏览器，Windows 终端（PowerShell）和部分桌面客户端底层请求不会自动走系统代理。
- **解决**：
  - **最省心**：在代理客户端（如 v2rayN / Karing）中直接开启 **TUN 模式**；
  - **规则分流用户**：将 `Antigravity.exe` 等客户端进程加入代理分流规则；
  - **终端用户**：在 PowerShell 中手动设置 `HTTP_PROXY` 和 `HTTPS_PROXY` 环境变量（见 `2.2`）。

#### Q5：Codex / Antigravity 登录时，浏览器授权后回调 `localhost` 失败或一直转圈？
- **排查 1**：检查代理软件是否把本地地址（`127.0.0.1`、`localhost`）也代理出去了，确保已开启「绕过局域网 / 本地地址」。
- **排查 2**：确认 Windows 防火墙没有拦截客户端监听本地端口，并尝试将 Chrome 或 Edge 设为系统默认浏览器后重新发起登录。

#### Q6：微软商店下载 ChatGPT 一直转圈或提示不可用？
- 直接打开 PowerShell 使用 `winget install OpenAI.ChatGPT` 绕过微软商店界面安装（详见 `2.1`）。

---

### 4.3 使用与配额类问题

#### Q7：提示限流（Rate limit / 429）、配额耗尽，或感觉回答质量下降（降智）？
- **配额与限流**：免费版和付费版均有周期用量限制，频繁上传超大文件或一直使用旗舰推理模型很容易触顶。日常简单任务建议切回轻量模型，长对话及时用 `/compact` 压缩上下文或直接开新对话。
- **疑似降智/频繁报错**：OpenAI 与 Google 会对高风险共享 IP 实施更严格的限流或降级策略，优先尝试更换干净的独享落地 IP 后重新登录。

#### Q8：如何在 Windows 终端快速自检当前出口 IP 和连通性？
打开 PowerShell 运行下面命令，可以立刻确认**终端本身**有没有走上代理以及当前出口国家：

```powershell
# 查看当前终端实际出口 IP 与归属地
curl.exe -s https://ipinfo.io/json

# 测试与 OpenAI / Google 接口的连通性（能返回 HTTP 状态码即网络通畅）
curl.exe -I https://chatgpt.com
curl.exe -I https://gemini.google.com
```

如果 `ipinfo.io` 返回的 `country` 显示为 `CN` 或 `HK`，说明终端还没走上预期的海外代理节点，请回头检查 TUN 模式或终端代理环境变量。

---

## 5. 附录：参考链接、常用命令与名词解释

### 5.1 常用官方与参考链接汇总

| 类别 | 名称 | 链接 | 说明 |
| :--- | :--- | :--- | :--- |
| 账号准备 | Google 账号注册 | [accounts.google.com](https://accounts.google.com) | 必备核心通行证 |
| 账号准备 | Google 地区关联查询 | [country-association-form](https://policies.google.com/country-association-form) | 排查账号归属地 |
| 账号准备 | iCloud 官网 | [icloud.com](https://www.icloud.com) | 直连注册美区 Apple ID |
| OpenAI 生态 | ChatGPT 网页端 | [chatgpt.com](https://chatgpt.com) | 支持 Google 一键登录 |
| Google 生态 | Gemini 网页端 | [gemini.google.com](https://gemini.google.com) | 多模态对话助手 |
| Google 生态 | Google AI Studio | [aistudio.google.com](https://aistudio.google.com) | 模型调试/API（需绑卡验证） |
| Google 生态 | Antigravity 官网 | [antigravity.google](https://antigravity.google) | AI 编程 IDE |
| 美化扩展 | Antigravity 美化包 | [RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism) | 直接发给 Antigravity 自动安装 |
| 分流工具 | v2rayN（Windows） | [2dust/v2rayn](https://github.com/2dust/v2rayn) | Windows 常用代理与分流 |
| 分流工具 | Karing（全平台） | [KaringX/karing](https://github.com/KaringX/karing) | Windows/iOS/安卓统一界面 |
| 进阶教程 | VPS 自建节点教程 | [blog.xcfake150.com](https://blog.xcfake150.com/2026/06/02/2026-vps-self-hosted-vpn-guide/) | **需开代理访问**（屏蔽大陆 IP） |
| 进阶教程 | 关于 IP 与链式代理 | [blog.xcfake150.com](https://blog.xcfake150.com/2026/06/16/2026-ip-chained-proxy/) | **需开代理访问**（屏蔽大陆 IP） |

### 5.2 常用命令速查备忘（Windows PowerShell）

```powershell
# 1. 验证基础开发环境
git --version; node -v; npm -v

# 2. 绕过微软商店安装官方 ChatGPT 桌面端
winget install OpenAI.ChatGPT

# 3. 安装 Codex CLI（二选一）
npm install -g @openai/codex
winget install OpenAI.Codex

# 4. 为当前 PowerShell 窗口临时设置代理（端口按自己代理软件修改）
$env:HTTP_PROXY="http://127.0.0.1:10808"
$env:HTTPS_PROXY="http://127.0.0.1:10808"

# 5. 检查终端当前出口 IP 与地区
curl.exe -s https://ipinfo.io/json
```

### 5.3 新手名词解释（术语速查）

| 名词 | 通俗解释 |
| :--- | :--- |
| **系统代理（System Proxy）** | 在操作系统里登记一个代理地址，浏览器和部分软件会自动走它，但命令行终端和不少桌面客户端默认不认。 |
| **TUN 模式** | 代理软件在系统底层虚拟出一张网卡，把整台电脑（包括终端和各种客户端）的网络流量全部接管，新手最省心。 |
| **规则模式 vs 全局模式** | 规则模式按名单分流（国内直连、海外走代理）；全局模式把所有流量都送进代理节点，适合用来快速排查分流漏网。 |
| **机房 IP（IDC）** | 服务器数据中心分配的 IP，成本低但容易被多人共用，在 AI 平台和海外网站中风控评分较高。 |
| **住宅 IP / ISP（单 ISP / 双 ISP）** | 由当地宽带运营商分配给家庭或宽带用户的 IP，看起来更像真实海外居民上网，风控低；「双 ISP」指路由与注册信息均显示为本土运营商，纯净度更高。 |
| **ASN** | 自治系统编号（如 `AS20115`），相当于网络运营商的「身份证号」，通过查 ASN 可以分辨一个 IP 到底是本土宽带运营商还是机房广播 IP。 |
| **落地 IP / 链式代理** | 先用一个普通出海节点（前置代理）把流量送出国内，再转发到你购买的固定纯净静态 IP（落地 IP）访问目标网站，兼顾速度与防风控。 |
| **不可能旅行** | 账号在极短时间内从地球一端切换到另一端（如 1 分钟前在香港、1 分钟后在洛杉矶），触发平台反盗号风控。 |
| **OAuth 授权** | 点击「用 Google / ChatGPT 登录」后跳转到网页点允许、再自动回调客户端的登录方式，不需要把明文密码交给第三方。 |
| **CLI** | Command Line Interface（命令行界面），指在 PowerShell 等终端窗口里输入文字命令操作的工具形态（如 Codex CLI）。 |
| **GMS** | Google Mobile Services（谷歌移动服务框架），安卓手机运行 Google Play、ChatGPT、Gemini 等官方 App 所依赖的底层服务。 |
| **MCP** | Model Context Protocol，一种让 AI 编程工具（如 Antigravity / Codex）连接外部软件、数据库或网页服务的标准扩展协议。 |
| **Rules / Skills** | 在 AI 编程工具中预先写好的「固定规则」和「场景技能包」，让 AI 自动记住你的偏好和特定工作流，不用每次重复交代。 |


