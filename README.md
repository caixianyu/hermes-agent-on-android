<div align="center">

# Hermes Agent on Android

**Run Hermes Agent on your Android phone in one tap — no root, no Termux setup, no command line.**

<a href="https://play.google.com/store/apps/details?id=com.hermes.installer&amp;referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Drepo"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" width="220"></a>

English | [简体中文](README.zh-CN.md)

</div>

> [!NOTE]
> **Unofficial app.** It is not affiliated with, endorsed by or sponsored by Nous Research. Hermes Agent is a project of Nous Research. On Google Play, this app is listed as **Goofy Tiger for Hermes Agent**.

One APK sets up [Hermes Agent](https://hermes-agent.nousresearch.com/docs) on your phone. It installs Ubuntu in an isolated proot sandbox, deploys the agent and starts it for you. You get a web dashboard, terminal chat inside the app, and you can talk to your agent from WhatsApp, Telegram, WeChat or Feishu (Lark). No root, no cloud VM, no SSH tunnel, no command line.

<p align="center">
  <img src="docs/images/ready-screen-en.jpg" alt="App home screen: Ready, your AI assistant is running on this phone, with an Agent chat button" width="260">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/images/connect-chat-apps-en.jpg" alt="Connect your chat apps screen: link WhatsApp, Telegram, WeChat or Feishu" width="260">
</p>

## Why use it

- **No root, no Termux setup, no command line.** Ubuntu runs in a proot sandbox inside the app's private storage, so your phone's system stays untouched.
- **One-tap setup.** The app downloads the Ubuntu image, deploys Hermes Agent, restores a working config and starts the gateway for you.
- **A real agent, not a chat wrapper.** You get a full Ubuntu environment with terminal chat (TUI), tools, skills, sessions and memory.
- **Web dashboard on port 9119.** Manage config, models and conversations from the phone's browser, or from a computer on the same network.
- **Chat where you already are.** Link WhatsApp, Telegram, WeChat or Feishu (Lark) right from the app. Discord and Slack can be set up from the console. `/weixin-login` links WeChat in one command.
- **Stays running.** A foreground service, wake lock and watchdog keep the gateway alive in the background.
- **Model included.** A default model is built in, so you can start without entering an API key (at no cost in the international edition). Switch to any OpenAI-compatible provider whenever you like.
- **Made for everyone.** 14 languages, on-screen guidance, and separate international and China editions.

## Install

1. **Get the app.** Install it from [Google Play](https://play.google.com/store/apps/details?id=com.hermes.installer&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Drepo). Prefer a direct APK? Download it from [Releases](../../releases) (it is also listed on APKPure and Uptodown) and allow installation from unknown sources first.
2. **Open the app and follow the on-screen steps.** The first setup downloads about 410–470 MB, so Wi-Fi is a good idea.
3. **Open the chat.** When the home screen says **Ready**, tap **Agent chat**. You are signed in automatically.
4. **Optional: connect a chat app.** Tap **Connect your chat apps** to talk to your agent from WhatsApp, Telegram, WeChat or Feishu.

### What happens during setup

1. The app downloads the Ubuntu rootfs and the Hermes backup package.
2. It deploys Hermes Agent, restores the preset config and skills, and starts `hermes gateway` and `hermes dashboard`.
3. Open the dashboard or the in-app chat and start talking. No shell is needed.

## Requirements

- Android 8.0+ (API 26), arm64-v8a
- About 3 GB of free storage (setup downloads about 410–470 MB; the installed environment uses about 1.8–2.9 GB)
- An internet connection for the first download, the license check and model calls

## Pricing

- **Free to use.** New users get a **3-day free trial**. After the trial, the international edition keeps working, with ads.
- **Go ad-free.** Upgrade to **Pro** on Google Play, or watch a short rewarded ad to unlock ad-free time.
- **China edition.** ¥10/month at [hanhanhu.cn](http://hanhanhu.cn) (Alipay / WeChat Pay). Payment returns an activation code to enter in the app.
- **Your own model (optional).** The built-in model needs no key. To use your own provider, see the [free API key guide](https://hanhanhu.cn/free-api.html).

## FAQ

<details>
<summary><b>Do I need root, Termux or the command line?</b></summary>

No. The app brings its own Ubuntu environment (proot) and sets everything up for you. If you would rather do it by hand, the official [Termux guide](https://hermes-agent.nousresearch.com/docs/getting-started/termux) covers the manual route.

</details>

<details>
<summary><b>Which phones are supported?</b></summary>

Android 8.0 or later (API 26) with an arm64-v8a CPU, and about 3 GB of free storage.

</details>

<details>
<summary><b>How do I open the dashboard and log in?</b></summary>

The home screen shows the dashboard address (`http://127.0.0.1:9119/login` in the phone's own browser) together with the default username and password. Tapping **Agent chat** signs you in automatically. The dashboard can also be opened from a computer on the same network, so only do that on networks you trust.

</details>

<details>
<summary><b>How do I link WhatsApp, Telegram, WeChat or Feishu?</b></summary>

Tap **Connect your chat apps** on the home screen and pick a platform:

- **WhatsApp:** link a device by scanning the QR code (it refreshes about every 20 seconds).
- **Telegram:** open Telegram on the same phone, or scan from another device.
- **WeChat:** scan to sign in to your personal WeChat (the QR code can be saved to your Gallery). In chat, `/weixin-login` links WeChat in one command.
- **Feishu (Lark):** scan to create a bot. It is configured automatically, with no manual app setup.

</details>

<details>
<summary><b>The agent stops answering when my screen is locked</b></summary>

Android may suspend background apps when the screen is locked. Allow background activity for the app in your phone's battery settings. The app already runs a foreground service, a wake lock and a watchdog to stay alive.

</details>

<details>
<summary><b>Where does my data go?</b></summary>

Hermes Agent runs on your phone. Requests to the AI model go to the model provider: the built-in default or the one you configure. See the [privacy policy](https://www.chmake.com/privacy.html) and the Data safety section on the Google Play page.

</details>

<details>
<summary><b>Is this the official Hermes Agent app?</b></summary>

No. It is an independent app built on the open-source Hermes Agent, and it is not affiliated with, endorsed by or sponsored by Nous Research. For Hermes Agent itself, see the [official documentation](https://hermes-agent.nousresearch.com/docs).

</details>

## Support

- **Report a bug or ask a question:** [open an issue](../../issues/new/choose). Please include your phone model, Android version, app version and edition (international or China), and leave out API keys and personal data.
- **Official site:** [chmake.com](https://www.chmake.com) for news, docs and support.
- **Privacy policy:** [chmake.com/privacy.html](https://www.chmake.com/privacy.html)

---

<sub>Hermes Agent is a project of Nous Research. Android, WhatsApp, Telegram, WeChat, Feishu, Lark, Discord and Slack are trademarks of their respective owners and are named here only to describe compatibility.</sub>
