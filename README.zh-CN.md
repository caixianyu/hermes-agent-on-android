<div align="center">

# Hermes Agent on Android

**在安卓手机上一键运行 Hermes Agent —— 无需 root、无需 Termux、无需敲命令。**

<a href="https://play.google.com/store/apps/details?id=com.hermes.installer&amp;referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Drepo"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" width="220"></a>

[English](README.md) | 简体中文

</div>

> [!NOTE]
> **非官方应用。** 与 Nous Research 无隶属、背书或赞助关系。Hermes Agent 是 Nous Research 的项目。应用在 Google Play 上的名称是 **Goofy Tiger for Hermes Agent**。

一个 APK 就能在手机上装好 [Hermes Agent](https://hermes-agent.nousresearch.com/docs)：在独立的 proot 沙箱里安装 Ubuntu，部署并替你启动 Agent。你会得到 Web 控制台和 App 内终端对话，也可以在微信、飞书、Telegram、WhatsApp 里直接和 Agent 聊天。无需 root，无需云服务器，无需 SSH 隧道，不敲一行命令。

<p align="center">
  <img src="docs/images/ready-screen-zh.jpg" alt="应用首页：已就绪，你的 AI 助手已经在手机上运行，下方有 Agent对话 按钮" width="260">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/images/connect-chat-apps-zh.jpg" alt="连接你的聊天软件页面：绑定 WhatsApp、Telegram、微信或飞书" width="260">
</p>

## 为什么选它

- **无需 root，无需 Termux，无需命令行。** Ubuntu 跑在 App 私有目录的 proot 沙箱里，不改动手机系统。
- **一键安装。** 自动下载 Ubuntu 镜像、部署 Hermes Agent、恢复预设配置并启动网关，全程跟着提示点即可。
- **真 Agent，不是聊天壳。** 完整的 Ubuntu 环境，带 TUI 终端对话、工具、技能、会话与记忆。
- **9119 端口的 Web 控制台。** 在手机浏览器或同一局域网的电脑上管理配置、模型和对话。
- **在你常用的 App 里聊天。** 在 App 里直接绑定微信、飞书、Telegram、WhatsApp；Discord、Slack 可以在控制台里配置。微信用 `/weixin-login` 一条命令绑定。
- **后台常驻。** 前台服务 + WakeLock + 看门狗，让网关在后台持续运行。
- **内置模型。** 预置默认模型，不用自己申请 API Key 就能开始；也可以换成任意 OpenAI 兼容接口。
- **为普通人设计。** 14 种语言、全程引导，分国内版和国际版。

## 安装

1. **获取 App。** 到 [Releases](../../releases) 下载最新 APK；国际版也可以在 [Google Play](https://play.google.com/store/apps/details?id=com.hermes.installer&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Drepo) 安装。直接安装 APK 时，需要先允许「安装未知来源应用」。
2. **打开 App，按提示完成安装。** 首次安装需要下载约 410–470 MB，建议连接 Wi-Fi。
3. **点「Agent对话」。** 首页显示「已就绪」后，点 **Agent对话**，会自动登录。
4. **可选：绑定聊天软件。** 点 **连接你的聊天软件**，就能在微信、飞书、Telegram、WhatsApp 里和 Agent 对话。

### 安装过程中发生了什么

1. App 自动下载 Ubuntu rootfs 与 Hermes 备份包。
2. 部署 Hermes Agent，恢复预设配置与技能，并启动 `hermes gateway` 和 `hermes dashboard`。
3. 打开 Web 控制台或内置对话即可使用，不需要任何终端操作。

## 运行环境

- Android 8.0 及以上（API 26），arm64-v8a
- 约 3 GB 可用存储（安装需下载约 410–470 MB，装好后占用约 1.8–2.9 GB）
- 联网：首次下载、授权校验和模型调用都需要网络

## 价格与解锁

- **试用。** 新用户享 **3 天免费试用**。
- **国内版。** [hanhanhu.cn](http://hanhanhu.cn) ¥10/月，支持微信 / 支付宝，付款后获得激活码，在 App 内填写即可。
- **国际版。** 试用结束后可继续免费使用（带广告）。在 Google Play 升级 **Pro** 可去广告，也可以看一段激励广告解锁一段免广告时间。
- **自己的模型（可选）。** 内置模型不需要 Key；想用自己的服务商，看[免费 API Key 申请指引](https://hanhanhu.cn/free-api.html)。

## 常见问题

<details>
<summary><b>需要 root、Termux 或者命令行吗？</b></summary>

不需要。App 自带 Ubuntu 环境（proot），所有步骤自动完成。如果你想自己动手装，可以看官方的 [Termux 指南](https://hermes-agent.nousresearch.com/docs/getting-started/termux)。

</details>

<details>
<summary><b>哪些手机能用？</b></summary>

Android 8.0 及以上（API 26）、CPU 为 arm64-v8a，并且有约 3 GB 可用存储。

</details>

<details>
<summary><b>怎么打开 Web 控制台并登录？</b></summary>

App 首页会显示控制台地址（在手机自己的浏览器里打开 `http://127.0.0.1:9119/login`），以及默认用户名和密码。点 **Agent对话** 会自动登录。同一局域网的电脑也能打开这个控制台，所以只在可信的网络里这样用。

</details>

<details>
<summary><b>怎么绑定微信、WhatsApp、Telegram、飞书？</b></summary>

在首页点 **连接你的聊天软件**，选择平台：

- **WhatsApp：** 扫码关联设备（二维码约每 20 秒刷新一次）。
- **Telegram：** 在本机点一下即可跳转绑定，或者用其它设备扫码。
- **微信：** 扫码登录个人微信（二维码可以保存到相册识别）。在聊天里发 `/weixin-login`，一条命令就能绑定微信。
- **飞书：** 扫码创建机器人，自动配置，不用手动建应用。

</details>

<details>
<summary><b>锁屏后 Agent 不回复了</b></summary>

Android 可能会在锁屏后暂停后台应用。请在手机的电池设置里，允许这个 App 在后台运行。App 本身已经用前台服务、WakeLock 和看门狗来保持常驻。

</details>

<details>
<summary><b>我的数据会去哪里？</b></summary>

Hermes Agent 运行在你的手机上；对 AI 模型的请求会发给模型服务商，也就是内置的默认服务商或你自己配置的那个。详见[隐私政策](https://www.chmake.com/privacy.html)和 Google Play 页面里的「数据安全」部分。

</details>

<details>
<summary><b>这是 Hermes Agent 的官方应用吗？</b></summary>

不是。它是基于开源项目 Hermes Agent 构建的独立应用，与 Nous Research 无隶属、背书或赞助关系。想了解 Hermes Agent 本身，请看[官方文档](https://hermes-agent.nousresearch.com/docs)。

</details>

## 支持与反馈

- **报告问题或提问：** [提交 Issue](../../issues/new/choose)。请写明手机型号、Android 版本、App 版本和版本类型（国际版或国内版），并且不要贴 API Key 和个人信息。
- **官网：** [chmake.com](https://www.chmake.com)，有最新动态、文档与支持。
- **隐私政策：** [chmake.com/privacy.html](https://www.chmake.com/privacy.html)

---

<sub>Hermes Agent 是 Nous Research 的项目。Android、WhatsApp、Telegram、微信、飞书、Lark、Discord 和 Slack 是各自所有者的商标，在这里仅用于说明兼容性。</sub>
