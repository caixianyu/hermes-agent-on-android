<div align="center">

# Hermes Agent on Android

**Run Hermes Agent on your Android phone in one tap — no root, no Termux setup, no command line.**

<a href="https://play.google.com/store/apps/details?id=com.hermes.installer&amp;referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Drepo"><img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" width="220"></a>

English | [简体中文](README.zh-CN.md)

</div>

> [!NOTE]
> **Unofficial app.** It is not affiliated with, endorsed by or sponsored by Nous Research. Hermes Agent is a project of Nous Research. On Google Play, this app is listed as **Goofy Tiger for Hermes Agent**.

One APK sets up [Hermes Agent](https://hermes-agent.nousresearch.com/docs) on your phone. It installs Ubuntu in an isolated proot sandbox, deploys the agent and starts it for you. You get a web dashboard and terminal chat inside the app, and you can connect WhatsApp, Telegram, WeChat, Feishu (Lark) or WeCom just by scanning a code. No root, no cloud VM, no SSH tunnel, no command line.

<table align="center">
  <tr>
    <td align="center" valign="top"><img src="docs/images/install-en.jpg" alt="Install screen: Your AI assistant, set up in one tap, with an Install button" width="240"><br><sub>1. Tap <b>Install</b></sub></td>
    <td align="center" valign="top"><img src="docs/images/installing-en.jpg" alt="Installing screen: download components, set up the runtime, set up the free model" width="240"><br><sub>2. Wait about 5 minutes</sub></td>
    <td align="center" valign="top"><img src="docs/images/ready-screen-en.jpg" alt="Ready screen: your AI assistant is running on this phone, with an Agent chat button" width="240"><br><sub>3. Tap <b>Agent chat</b></sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/images/connect-chat-apps-en.jpg" alt="Connect your chat apps screen: WhatsApp, Telegram, WeChat, Feishu and WeCom" width="240"><br><sub>4. Pick a chat app</sub></td>
    <td align="center" valign="top"><img src="docs/images/scan-whatsapp-en.jpg" alt="WhatsApp screen with a QR code to scan (blurred in this picture)" width="240"><br><sub>5. Scan the code</sub></td>
    <td align="center" valign="top"><img src="docs/images/dashboard-en.jpg" alt="Web dashboard menu: chat, sessions, files, models, logs, cron, skills, plugins, MCP, channels, webhooks and pairing" width="240"><br><sub>6. Manage it in the dashboard</sub></td>
  </tr>
</table>

## Why use it

- **No root, no Termux setup, no command line.** Ubuntu runs in a proot sandbox inside the app's private storage, so your phone's system stays untouched.
- **One-tap setup.** Tap **Install** and the app downloads the Ubuntu image, deploys Hermes Agent, restores a working config and starts the gateway. It is usually done within 5 minutes, and you can switch to another app while it runs.
- **A real agent, not a chat wrapper.** You get a full Ubuntu environment with terminal chat (TUI), tools, skills, sessions and memory.
- **Web dashboard on port 9119.** Manage chat, sessions, files, models, logs, scheduled jobs (cron), skills, plugins and MCP from the phone's browser, or from a computer on the same network.
- **Chat where you already are.** Connect WhatsApp, Telegram, WeChat, Feishu (Lark) or WeCom right from the app by scanning a code. For Feishu and WeCom, the app creates the bot for you, with no manual app setup.
- **Stays running.** A foreground service, wake lock and watchdog keep the gateway alive in the background.
- **Free model included.** A free model is already set up, with no sign-up and no API key to paste. You can also bring your own API (any OpenAI-compatible provider) or a local Ollama.
- **Made for everyone.** 14 languages, on-screen guidance, and separate international and China editions.

## Install

1. **Get the app.** Install it from [Google Play](https://play.google.com/store/apps/details?id=com.hermes.installer&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Drepo). Prefer a direct APK? Download it from [Releases](../../releases) (it is also listed on APKPure and Uptodown) and allow installation from unknown sources first.
2. **Open the app and tap Install.** Setup is usually done within 5 minutes, and you can switch to another app while it runs. It downloads about 410–470 MB, so Wi-Fi is a good idea.
3. **Open the chat.** When the home screen says **Ready**, tap **Agent chat**. You are signed in automatically.
4. **Optional: connect a chat app.** Tap **Connect your chat apps**, pick WhatsApp, Telegram, WeChat, Feishu or WeCom, and scan the code.

### What happens during setup

1. **Download components.** The app downloads the Ubuntu rootfs and the Hermes backup package.
2. **Set up the runtime and the free model.** It deploys Hermes Agent and restores the preset config and skills.
3. **Start up.** It starts `hermes gateway` and `hermes dashboard` and verifies the license. When the home screen says **Ready**, open the dashboard or the in-app chat and start talking. No shell is needed.

## Requirements

- Android 8.0+ (API 26), arm64-v8a
- About 3 GB of free storage (setup downloads about 410–470 MB; the installed environment uses about 1.8–2.9 GB)
- An internet connection for the first download, the license check and model calls

## Pricing

- **Free to use.** New users get a **3-day free trial**. After the trial, the international edition keeps working, with ads.
- **Go ad-free.** Upgrade to **Pro** on Google Play, or watch a short ad to go ad-free for 2 hours.
- **China edition.** ¥10/month at [hanhanhu.cn](http://hanhanhu.cn) (Alipay / WeChat Pay). Payment returns an activation code to enter in the app.
- **Your own model (optional).** The built-in free model needs no key. To use your own provider, see the [free API key guide](https://hanhanhu.cn/free-api.html).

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
<summary><b>How do I connect WhatsApp, Telegram, WeChat, Feishu or WeCom?</b></summary>

Tap **Connect your chat apps** on the home screen, pick a platform and scan:

- **WhatsApp:** open WhatsApp, go to Settings → Linked devices → Link a device, then scan the QR code. It refreshes about every 20 seconds.
- **Telegram:** tap **Open in Telegram** on the same phone, or scan the QR code from another device.
- **WeChat:** scan to sign in to your personal WeChat (the QR code can be saved to your Gallery). You can also send `/weixin-login` in the chat.
- **Feishu (Lark) and WeCom:** scan to create a bot. It is configured automatically, with no manual app setup.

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

<sub>Hermes Agent is a project of Nous Research. Android, WhatsApp, Telegram, WeChat, WeCom, Feishu and Lark are trademarks of their respective owners and are named here only to describe compatibility.</sub>
