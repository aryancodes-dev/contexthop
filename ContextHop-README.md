<div align="center">

# 🐸✨ ContextHop ✨🐸

### *Carry an AI chat to any other model — without starting over.*

![ContextHop](https://img.shields.io/badge/ContextHop-v0.1.0-4ADE80?style=for-the-badge)
![PyPI](https://img.shields.io/badge/PyPI-v0.1.0-3775A9?style=for-the-badge&logo=pypi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![No API Key](https://img.shields.io/badge/No_API_Key-✅-4ADE80?style=for-the-badge)
![No Server](https://img.shields.io/badge/No_Server-✅-4ADE80?style=for-the-badge)
![100% Local](https://img.shields.io/badge/100%25_Local-Free-4ADE80?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**Hit your limit on Claude? Continue the same work on ChatGPT, Gemini, or any other model — without explaining everything from the beginning.**

[![PyPI](https://img.shields.io/badge/📦_PyPI-contexthop-3775A9?style=for-the-badge)](https://pypi.org/project/contexthop/)
[![GitHub](https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&logo=github)](https://github.com/aryancodes-dev/contexthop)
[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge)](https://aryancodes-dev.github.io/)

</div>

---

## 📑 Table of Contents

- [✨ What is ContextHop?](#-what-is-contexthop)
- [😤 The Problem](#-the-problem)
- [🚀 Two Ways to Use It](#-two-ways-to-use-it)
- [📦 Installation](#-installation)
- [💡 How It Works](#-how-it-works)
- [📊 Why Not Just Copy-Paste?](#-why-not-just-copy-paste-the-whole-chat)
- [🧪 Try the Example](#-try-the-example)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🔒 Privacy](#-privacy)
- [🤝 Contributing](#-contributing)
- [💜 Credits](#-credits)

---

## ✨ What is ContextHop?

<div align="center">

| 🔄 | 📄 | 🧠 | 🔒 |
|:---:|:---:|:---:|:---:|
| **Hop Models** | **Portable HANDOFF** | **Keeps Context** | **100% Private** |

</div>

**ContextHop turns a finished (or interrupted) AI conversation into one portable `HANDOFF.md` file:**

> A starter prompt for the new model + a clean, structured copy of your context.
> **Paste it, and the new model picks up where the old one stopped.** 🚀

```
Claude (limit hit 😤)  →  ContextHop  →  HANDOFF.md  →  ChatGPT / Gemini ✨
     "You've reached        "Goal, decisions,
      your limit."           code, what failed,
                            next step — all here."
```

> **No API key. No account. No server. 100% local and free.** 💚

---

## 😤 The Problem

You spend an hour building something with one AI. Then:

> *"You've reached your limit."* 😤

You open another model and waste **20 minutes re-explaining** the goal, the decisions, the code, and what already failed.

**Your context should travel with you, not stay locked inside one app.** 🔓

---

## 🚀 Two Ways to Use It

### 🪄 Way 1 — The Magic Prompt *(zero install, works on mobile)*

| Step | What to do |
|:---:|---|
| **1** | Before your limit runs out, open [`prompts/magic_handoff_prompt.md`](prompts/magic_handoff_prompt.md) |
| **2** | Paste it as your **last message** on the old model |
| **3** | The old model writes its **own handoff summary** |
| **4** | Paste that summary into the **new model** |
| **5** | ✅ Done — the new model continues your work |

> 📱 **No install. No computer needed. Works on your phone.**

### 🐍 Way 2 — The Python Tool

```bash
# Clone the repo
git clone https://github.com/aryancodes-dev/contexthop.git
cd contexthop

# Run it on your exported chat
python context_hop.py your_chat.txt

# ✅ Creates HANDOFF.md — fill the 3 [EDIT ME] lines, then paste / upload
```

Works with transcripts exported or copied from **ChatGPT, Claude, Gemini, DeepSeek and Perplexity** (lines starting with `User:` / `Claude:` / etc.).

---

## 📦 Installation

<div align="center">

| Method | Command |
|:---|:---|
| 📦 **PyPI** | `pip install contexthop` |
| 🐙 **GitHub** | `git clone https://github.com/aryancodes-dev/contexthop.git` |
| 📱 **Mobile** | No install — use the **Magic Prompt** (Way 1) |

</div>

**Requirements:** Python 3.8+ • No dependencies • No API key • No internet needed

---

## 💡 How It Works

```
┌─────────────────┐      ┌──────────────┐      ┌──────────────────┐
│  Your old chat  │ ───▶ │  ContextHop  │ ───▶ │   HANDOFF.md     │
│  (export / copy)│      │  (local, free)│      │  Goal + decisions│
└─────────────────┘      └──────────────┘      │  + code + next   │
                                                │  step            │
                                                └──────────────────┘
                                                        │
                                                        ▼
                                                ┌──────────────────┐
                                                │  New model picks │
                                                │  up EXACTLY where│
                                                │  the old one left│
                                                │  off ✨           │
                                                └──────────────────┘
```

**What goes into `HANDOFF.md`:**

| Section | What's inside |
|:---|:---|
| 🎯 **Goal** | What you were building |
| ✅ **Decisions** | What was already decided (and why) |
| 💻 **Code** | The code so far, clean and structured |
| ❌ **What failed** | What was tried and didn't work — so the new model doesn't repeat it |
| ➡️ **Next step** | Exactly what to do next |

---

## 📊 Why Not Just Copy-Paste the Whole Chat?

<div align="center">

| | 📋 Full Copy-Paste | 🐸 ContextHop Handoff |
|:---|:---|:---|
| **Tokens on new model** | 20,000+ 😱 | **~500–1,500** (Magic Prompt) ✨ |
| **New model understands state** | Has to dig through the whole chat | **Goal / decisions / next step up top** ✅ |
| **What failed** | Buried somewhere in the chat | **Listed clearly** ❌ |
| **Cost / time** | Slow, expensive, confusing | **Fast, free, clear** 🚀 |

</div>

---

## 🧪 Try the Example

```bash
python context_hop.py examples/sample_chat.txt
```

Open the generated `HANDOFF.md` — that's exactly what you paste into your next model. ✨

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:---:|:---|
| 🐍 **Language** | Python 3.8+ (zero dependencies) |
| 📄 **Output** | Markdown (`HANDOFF.md`) — readable anywhere |
| 🪄 **Magic Prompt** | Plain Markdown — works in any model, on any device |
| 🔒 **Privacy** | 100% local — your chat never leaves your computer |
| 📦 **Distribution** | PyPI + GitHub |

</div>

---

## 📁 Project Structure

```
🐸 contexthop/
│
├── 🐍 context_hop.py            # The Python tool — chat → HANDOFF.md
├── 📂 prompts/
│   └── 🪄 magic_handoff_prompt.md   # The Magic Prompt (zero install)
├── 📂 examples/
│   └── 🧪 sample_chat.txt       # Try it: python context_hop.py examples/sample_chat.txt
├── 📜 LICENSE                   # MIT License
└── 📖 README.md                 # You are here ✨
```

---

## 🔒 Privacy

- 🔑 **No API key** — nothing to sign up for
- 🖥️ **No server** — nothing is uploaded anywhere
- 🏠 **100% local** — your chat stays on your computer
- 💰 **100% free** — forever

---

## 🤝 Contributing

Found a model format ContextHop doesn't parse yet? A better handoff template?

> Open an issue or a pull request — **real improvements only, no fake features.** 🐸

---

## 💜 Credits

<div align="center">

### Built with 💜 by

## **[Aryan Kumar Shah](https://github.com/aryancodes-dev)**
### *Aspiring Software Developer*

[![GitHub](https://img.shields.io/badge/GitHub-aryancodes--dev-181717?style=for-the-badge&logo=github)](https://github.com/aryancodes-dev)
[![PyPI](https://img.shields.io/badge/PyPI-contexthop-3775A9?style=for-the-badge&logo=pypi)](https://pypi.org/project/contexthop/)
[![Portfolio](https://img.shields.io/badge/Portfolio-aryancodes--dev.github.io-0B1220?style=for-the-badge)](https://aryancodes-dev.github.io/)

📧 **Email:** arynkmrshh@gmail.com

---

🐸 *Your context should travel with you.* ✨

**⭐ If ContextHop saved you 20 minutes, star this repo! ⭐**

</div>
