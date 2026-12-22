# ⚙️ AGENT
### Your own assistant, on your own computer

A real-time voice AI for Windows that can hear, see, speak and control your computer. It runs on your machine, keeps what it learns there, and works with Gemini Live out of the box or fully local models.

🌐 **Website:** https://agentzg.github.io/agent-ai/
⬇️ **Download:** https://github.com/agentzg/agent-ai/releases

---

## ✨ Overview

AGENT is a desktop assistant you talk to like a person. It answers out loud, remembers you across conversations, operates your PC, and can be extended with plugins.

## 🚀 Capabilities

### Core Features

| Feature | Description |
|---|---|
| 🎙️ **Voice, Naturally** | Speak normally, interrupt mid-answer, wake it with a phrase — no keyboard needed |
| 🖥️ **Controls Your PC** | Opens apps, manages files and windows, volume, screenshots, typing, WiFi and settings — each action read back from the system |
| 💡 **Smart Home** | Lights and plugs through Home Assistant, a Hue bridge, LIFX or Govee: “make the desk lamp warm white” |
| 📱 **Phone Remote** | Chat, speak and upload from your phone on the same Wi-Fi — or from anywhere over Tailscale HTTPS; installs to the home screen |
| 🧩 **28 Plugins** | Radio, streams, games, weather, Excel, documents, quizzes, Planet Watch, Holo Desk, smart home… plus Plugin Forge to build your own |
| 🧠 **Remembers You** | Long-term memory and conversation history, stored on your PC, yours to inspect and clear |
| 🔒 **Private by Default** | No account, no AGENT cloud; only what you send to the model you chose leaves the machine |
| 🗣️ **Any Engine** | Gemini Live out of the box, or Ollama / LM Studio / Whisper / Piper — fully local if you want |
| 👤 **Face ID & PIN** | Unlock with your face or a PIN; only a salted hash is ever stored |
| 🔄 **Signed Updates** | Every update is verified against the publisher key before it touches your install, and keeps your settings, memory and license |
| 🌍 **Speaks Your Language** | The interface and the assistant follow the user's language, and each provider and voice names its own |

## 🆕 What's New in 1.0.5

- **Installed builds behave like the dev app**: Planet Watch, the video summarizer, the file tools, the HUD avatar, wake word and task agents all load.
- **Signed updates with a WHAT'S NEW card** — version and notes after every update.
- **Startup update check** — a small banner offers a new release in one click.
- **The startup animation always plays in full**, and shows the real version.
- **Voice previews** — a LISTEN button in ENGINE & PROVIDERS and CUSTOMISE ASSISTANT.
- **Smart home** — Home Assistant, Philips Hue, LIFX and Govee in one plugin.
- **Easier plugins** — search, a helper line for each, and a gear straight to settings.
- **Phone remote** — a new mobile UI, installable to the home screen, remembers paired phones, and works anywhere over Tailscale HTTPS.
- **Cloud pairing TEST & SYNC fixed.**

## 📦 Install

1. Download the latest `AGENT-Setup-*.exe` from Releases.
2. Run it — no administrator prompt.
3. Enter your Gemini API key (free tier at aistudio.google.com) or pick a local model.
4. Updates come through the app: ACCOUNT & UPDATES → CHECK FOR UPDATES.

Windows may warn because the app is not code-signed yet: **More info → Run anyway**.

**Needs:** Windows 10 / 11 (64-bit), a microphone and speakers, ~1 GB. No Python, no admin rights.

## 🔒 Privacy

No AGENT account, no AGENT cloud. Memory, history and settings live in your Windows user folder. Only what you send to the model you chose leaves the PC.
