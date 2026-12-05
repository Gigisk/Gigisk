<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=160&section=header&text=Giorgi%20Tchintcharauli&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Trading%20Systems%20%7C%20Computer%20Vision%20%7C%20Full-Stack&descSize=16&descAlignY=60"/>
</p>

<p align="center">
  <a href="https://gigisk.github.io/"><img src="https://img.shields.io/badge/Portfolio%20%26%20live%20demos-2343D1?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://gigisk.github.io/assets/Giorgi_Tchintcharauli_Resume.pdf"><img src="https://img.shields.io/badge/Resume%20(PDF)-334155?style=flat-square&logo=readthedocs&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/giorgi-tchintcharauli-0933b2299/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:gigitchintcharauli15@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Brooklyn%2C%20NY-1a365d?style=flat-square&logo=googlemaps&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20to%20Work-22c55e?style=flat-square" />
</p>

---

## 👋 About Me

I'm Giorgi, a software engineer in Brooklyn and co-founder of **Edge Capital Research LLC**. I build systems that run
on their own and check them against real data: a live futures trading stack, a computer-vision pipeline for UFC
fights, and an automated short-form video studio. I take each one from the data to the models, the backend, the
interface and the server it runs on.

I design each system, write the tests, and build with AI coding agents (Claude Code, Codex). Nothing counts as done
until it matches a reference: production against research, models against data they never saw, stats against
official numbers.

**👉 [Watch the 45-second overview](https://gigisk.github.io/#reel) and [try the interactive demos](https://gigisk.github.io/#demos)**: a replay of a real trading session,
a drawdown simulator, a signal router and a rule-mining noise test, all running in the browser.

📍 Brooklyn, NY · 💼 Open to software engineering, ML / computer vision and trading-tech roles

---

## 🧾 Receipts

| | |
|---|---|
| **4.9 cm** | median 3D joint error on fight footage the models never saw, down from 6.2 cm |
| **90%** | fighter-rounds where measured control time lands within 20 s of official UFC stats (208 rounds) |
| **24/7** | my futures trading platform has run on my own Ubuntu server since August 2026 |
| **900 / 900** | simulated years where the execution app's plan engine matches the research simulator exactly |
| **$0.00** | daily gap between the app's trade ledger and the broker's own records |
| **4,500+** | automated tests across these four projects |

---

## 🚀 What I'm Building

### 🔹 [Fighter Analyzer](https://github.com/Gigisk/fighter-analyzer): Computer Vision for UFC Broadcasts
<a href="https://github.com/Gigisk/fighter-analyzer"><img src="https://raw.githubusercontent.com/Gigisk/fighter-analyzer/main/assets/fighter-analyzer-demo.gif" width="600" alt="Fighter Analyzer demo: skeletons read off one TV camera, the same fighters rebuilt in 3D, then the camera moved around them"/></a>

A 12-stage pipeline that turns a single-camera UFC broadcast into tracked fighters, 2D and 3D pose, cage and
camera geometry, floor positions and fight events.
- Fine-tuned **six models**; median 3D joint error cut from 6.2 to **4.9 cm** on unseen sequences
- Keeps fighter identity through clinches and ground work: **99.1%** in testing
- Control time within 20 s of official UFCStats on **90% of 208 fighter-rounds** (r = 0.985)
- Strike counts within 15% of the official count on **83.3%** of rounds in 5 sealed exam fights · **2,900+ tests**

`Python` · `PyTorch` · `ONNX Runtime / TensorRT` · `OpenCV` · `SAM 3` · `DINOv3` · `RTMPose` · `three.js`

[Demo video, 3D renders, results & architecture →](https://github.com/Gigisk/fighter-analyzer)

### 🔹 [TradeTrack](https://github.com/Gigisk/tradetrack): Multi-Account Execution, Rules Engine & Journal
<a href="https://github.com/Gigisk/tradetrack"><img src="https://raw.githubusercontent.com/Gigisk/tradetrack/main/assets/tradetrack-demo.gif" width="600" alt="TradeTrack on made-up demo data: eight accounts, the live signals feed and which accounts took each signal, with money amounts blurred"/></a>

Full-stack app that routes one signal to many funded futures accounts as real broker orders, copies trades, turns
TradingView alerts into bracket orders, and keeps a journal reconciled with the broker.
- Rules engine for funded-account programs: trailing drawdowns, daily loss limits, consistency rules, payouts, news blackouts
- Reads the position fresh from the broker before every order; no answer, no order
- Plan engine matches the research simulator on **900 of 900** simulated years · fill ledger reconciled **to the cent** · **371 tests**

`Node.js` · `Express` · `MongoDB` · `React` · `Socket.io` · `SignalR` · `Docker` · `OAuth`

[Demo video, screens & architecture →](https://github.com/Gigisk/tradetrack) · [Product page with live demos →](https://gigisk.github.io/tradetrack-landing/)

### 🔹 [Order-Flow Trading Platform](https://github.com/Gigisk/futures-trading-platform): Live CME Futures Data, Key Levels & Research
<a href="https://github.com/Gigisk/futures-trading-platform"><img src="https://raw.githubusercontent.com/Gigisk/futures-trading-platform/main/assets/platform-demo.gif" width="600" alt="The live trading platform: NQ and ES charts with key levels across timeframes"/></a>

Live platform for NQ, ES, YM and gold, running **24/7 on my own Ubuntu server since August 2026**.
- A collector writes every trade into 1-minute bars, large-trade, footprint and depth tables (**66 GB** collected)
- A key-level engine marks where buyers or sellers defended, drawn on a custom canvas chart; **3,000+** live levels logged with full audit trails
- Live signals match the research backtest trade for trade (**598 of 598**)
- Research with pre-registered hypotheses, permutation tests, Holm / Westfall-Young correction and out-of-sample splits

`Python` · `FastAPI` · `React` · `Canvas` · `SQLite` · `pandas` · `WebSocket` · `Linux / systemd`

[Demo video, live chart, examples & architecture →](https://github.com/Gigisk/futures-trading-platform)

### 🔹 [Clipper](https://github.com/Gigisk/clipper): Automated Short-Form Video Studio
<a href="https://github.com/Gigisk/clipper"><img src="https://raw.githubusercontent.com/Gigisk/clipper/main/assets/clipper-demo.gif" width="600" alt="Clipper demo: finished vertical Shorts the studio made, from animated lessons to narrated history edits"/></a>

Self-hosted studio that turns long videos into vertical shorts and makes original narrated Shorts: GPU
speech-to-text, LLM clip selection with failover across providers, one FFmpeg pass per clip (face-aware framing,
word-timed captions, music levelled under the voice), and a review queue. **2,700+ automated tests.**

`Python` · `FastAPI` · `FFmpeg` · `faster-whisper` · `OpenCV` · `LLM APIs`

[Demo video, example videos & studio screens →](https://github.com/Gigisk/clipper)

**Open source: [snoopcheck](https://github.com/Gigisk/snoopcheck)**, a small Python library that tests whether the best of many backtest rules
is just luck (a family-wise permutation test with a split-half check, NumPy only, with tests).

**Also in progress: CS Stats**, a CS2 coaching app that reads match demos into a player profile with skill metrics,
compares you with pros at the same map spot, and has CS2 film your highlights as in-game clips.

> 🔒 Source code for these projects is private (the trading projects are company IP). Happy to walk through
> the code on a call.

<sub>Earlier projects: [Simple MERN Store](https://github.com/Gigisk/simple-mern-store) · [Hotel Management (C++)](https://github.com/Gigisk/Hotel-Management) · [Snowball Dodge (C++ game)](https://github.com/Gigisk/Dodge-Snowball)</sub>

---

## 🛠 Tech Stack

#### Languages
[![](https://skillicons.dev/icons?i=py,js,cpp,bash)](https://skillicons.dev)

#### ML, Computer Vision & Video
[![](https://skillicons.dev/icons?i=pytorch,opencv,ffmpeg,threejs,unreal)](https://skillicons.dev)

#### Backend & Frontend
[![](https://skillicons.dev/icons?i=fastapi,nodejs,express,react,vite,tailwind)](https://skillicons.dev)

#### Databases & Infrastructure
[![](https://skillicons.dev/icons?i=mongodb,sqlite,docker,linux,nginx,git,github)](https://skillicons.dev)

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Gigisk&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="160"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gigisk&layout=compact&theme=tokyonight&hide_border=true" height="160"/>
</p>

---

## 🎯 Outside of Code

Weightlifting · martial arts · cars · gaming. Things that keep me sharp away from the keyboard.

---

## 📬 Get in Touch

- 🌐 **Portfolio**: [gigisk.github.io](https://gigisk.github.io/)
- 📄 **Resume**: [PDF](https://gigisk.github.io/assets/Giorgi_Tchintcharauli_Resume.pdf)
- 📧 **Email**: [gigitchintcharauli15@gmail.com](mailto:gigitchintcharauli15@gmail.com)
- 💼 **LinkedIn**: [linkedin.com/in/giorgi-tchintcharauli](https://www.linkedin.com/in/giorgi-tchintcharauli-0933b2299/)
- 🎮 **Discord**: [gigi17](https://discord.com/users/794364129149583370)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=80&section=footer"/>
</p>
