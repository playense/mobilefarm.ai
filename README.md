<p align="center">
  <img src="docs/images/mobilefarm-ai-icon.png" width="96" height="96" alt="MobileFarm AI app icon">
</p>

<h1 align="center">MobileFarm AI</h1>

<p align="center">
  <b>Control and automate many real iPhones, iPads and Android phones from one Mac, with an AI agent that operates them for you.</b>
</p>

<p align="center">
  <a href="https://github.com/playense/mobilefarm.ai/releases/latest/download/MobileFarmAI-mac.dmg"><b>⬇ Download for Mac</b></a>
  ·
  <a href="https://www.mobilefarm.ai/">Website</a>
  ·
  <a href="https://github.com/playense/mobilefarm.ai/releases">All releases</a>
  ·
  <a href="CHANGELOG.md">What's new</a>
  ·
  <a href="https://www.mobilefarm.ai/#pricing">Pricing</a>
</p>

<p align="center">
  <a href="https://github.com/playense/mobilefarm.ai/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/playense/mobilefarm.ai?label=version&color=2f6fed"></a>
  <img alt="macOS 12 or later" src="https://img.shields.io/badge/macOS-12%2B-111">
  <img alt="Apple silicon and Intel" src="https://img.shields.io/badge/Apple%20silicon%20%2B%20Intel-universal-111">
  <a href="https://github.com/playense/mobilefarm.ai/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/playense/mobilefarm.ai/total?color=16a36a"></a>
</p>

![MobileFarm AI dashboard on a Mac: 16 iPhones and Android phones streaming live, with the AI agent running on three of them](docs/images/mobilefarm-ai-dashboard-16-phones.jpg)

<p align="center"><sub>16 iPhones and Android phones on two Macs, live. The AI agent is working on three of them.</sub></p>

## What is MobileFarm AI?

MobileFarm AI is a Mac app for running a **phone farm** or **real-device test lab**. Plug in as many iPhones, iPads and Android phones as your Mac and USB hubs can take, and every screen streams live to one window. Control one phone with your mouse and keyboard, or tap, type and swipe on all of them at once.

A built-in **AI agent** reads each screen and taps through apps from plain-language instructions, on demand or on a schedule. Teams use it for **mobile QA and app testing**, **device labs** and **app research**.

This repository hosts the **official downloads and release notes**. The source code is private.

## Download

| | |
|---|---|
| **Latest version** | [Download MobileFarmAI-mac.dmg](https://github.com/playense/mobilefarm.ai/releases/latest/download/MobileFarmAI-mac.dmg) |
| **Requirements** | macOS 12 Monterey or later, Apple silicon or Intel (one universal app) |
| **Signed** | Developer ID signed and notarized by Apple |
| **Updates** | The app shows an **Update** button as soon as a new version is out |

Each [release](https://github.com/playense/mobilefarm.ai/releases) lists its version number, what's new, and the SHA-256 checksum of the download.

### Install

1. Open `MobileFarmAI-mac.dmg` and drag **MobileFarm AI** into **Applications**.
2. Open the app and sign in with Google or your email.
3. Plug in your phones:
   - **Android** (any brand): turn on USB debugging. Connect over USB or Wi-Fi. No root needed.
   - **iPhone and iPad**: tap **Trust**, turn on Developer Mode, and sign once with your own Apple developer account (the app walks you through it).

## Features

- **Unlimited phones.** No per-phone fee on any plan.
- **Live screens.** Every phone streams to the Mac in real time. Open one large and control it with mouse and keyboard.
- **Batch control.** Tap, type, swipe or open a link once, and every selected phone does the same. On Android you can also install APKs and push files to every phone.
- **AI agent.** The built-in agents (MF and MF Pro) operate apps from plain-language instructions. You can also use your own API key (Claude, ChatGPT, Gemini, Grok, OpenRouter, Ollama) or an AI command-line tool on your Mac (Claude Code, Codex, Gemini CLI, Grok Build, Cursor CLI).
- **Scheduling.** Tasks run daily, weekly, every few hours or after each build, and report back.
- **QA automation.** Tests written in plain words run on every phone at the same time, with screenshots of failures. Real devices, not emulators.
- **App research.** The agent explores apps (onboarding, pricing, checkout) and writes up findings.
- **Bots.** Long-running agents with their own phones, instructions, routines and memory.
- **MCP server.** Claude, ChatGPT, Cursor and other MCP apps can list phones, take screenshots, tap, type and open apps. Local address `http://127.0.0.1:8288/mcp`, or `https://api.mobilefarm.ai/mcp` from anywhere on the Cloud plan. Sign-in uses OAuth.
- **Remote access.** Use the phones plugged into one Mac from your other Macs (Cloud plan).
- **Teams.** Workspaces with Owner, Admin and Operator roles. Operators can be limited to chosen phones.
- **Vault.** The agent follows your rules and never sees your passwords.

## Pricing

| Plan | Price | What you get |
|---|---|---|
| **Lifetime** | $29 once | Unlimited Macs and phones, each used at its own Mac |
| **Cloud** | $9/month or $86.40/year | Everything in Lifetime, plus remote access (1 remote Mac and 5 remote phones included) |
| **Agent / Agent Pro** | $12 or $30/month | More AI agent usage. Every plan includes a free allowance, and your own API key has no limit from us |

Full details are at [mobilefarm.ai/#pricing](https://www.mobilefarm.ai/#pricing).

## FAQ

**Does MobileFarm AI work with iPhones and Android phones at the same time?**
Yes. iPhones, iPads and Android phones from any brand can all be connected to the same Mac and controlled side by side.

**Do I need to root or jailbreak the phones?**
No. Android uses USB debugging, and iPhones use Developer Mode with your own Apple developer signing.

**How many phones can I connect?**
As many as your Mac and USB hubs can handle. There is no per-phone fee.

**Is there a Windows version?**
Not yet. Windows is coming soon.

**Which AI models can drive the phones?**
The built-in MF and MF Pro agents, your own API key for Claude, ChatGPT, Gemini, Grok, OpenRouter or Ollama, or an AI CLI installed on your Mac.

**Is it emulators or real devices?**
Real devices only. The app streams and controls the actual phones plugged into your Mac.

**What is it not for?**
Fake engagement, spam, fake reviews and mass account creation are against the [terms](https://www.mobilefarm.ai/terms/).

## Guides

- [How to Build a Phone Test Lab on Your Mac](https://www.mobilefarm.ai/phone-test-lab-on-mac/)
- [What an AI Agent Can Do on Real Phones](https://www.mobilefarm.ai/what-an-ai-agent-can-do-on-real-phones/)
- [How to Connect iPhones, iPads and Android Phones to Your Mac](https://www.mobilefarm.ai/connect-iphone-android-phones-to-mac/)

## Support

- Website: [mobilefarm.ai](https://www.mobilefarm.ai/)
- Email: support@mobilefarm.ai
- Bugs and feature requests: [open an issue](https://github.com/playense/mobilefarm.ai/issues)
- For AI assistants: [mobilefarm.ai/llms.txt](https://www.mobilefarm.ai/llms.txt)

---

<sub>MobileFarm AI is made by Playense. iPhone and iPad are trademarks of Apple Inc. Android is a trademark of Google LLC. Claude, ChatGPT, Gemini, Grok and Cursor are trademarks of their respective owners.</sub>
