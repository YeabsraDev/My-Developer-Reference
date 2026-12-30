# 💡 Open-Source Project Ideas

A personal collection of open-source project ideas to build, practice new skills, and solve real-world problems.

---

## 🟡 Full-Stack & Media Tools

### 1. Amharic AI Video Auto-Caption & Editor
* **Problem it solves:** Most popular video editors lack accurate, free, or easy-to-use auto-captioning for Amharic, forcing content creators to manually type subtitles or rely on paid workarounds.
* **Target Platform:** Web Application & Mobile/Desktop App
* **Tech Stack:** React, Node.js, Speech-to-Text AI (e.g., OpenAI Whisper), FFmpeg
* **Core Features:**
  * **Video Upload:** Upload local video files easily through a clean web interface.
  * **Amharic-First Auto-Captioning:** Automatically transcribe speech into accurate Amharic captions (with support for English and other languages).
  * **SRT Export:** One-click download of generated subtitles in `.srt` format for external use.
  * **Caption Styling & Customization:** Rich library of caption templates, fonts, colors, animations, and positioning styles.
  * **Built-in Video Editor:** Basic timeline editing tools to trim clips, adjust timing, and burn styled captions directly into the final exported video.
* **Status:** `Idea` *(Planned after completing Full-Stack React)*

---

## 🟢 Educational Software & Kids' Games

### 2. Modern Interactive Kids' Learning Suite (GCompris & Sebran Alternative)
![Status](https://shields.io) ![Stack](https://shields.io)

* **Repository:** *Planned — Separate Repository (`YeabsraDev/kids-learning-suite`)*
* **Overview:** A modern, colorful, offline-capable educational game suite for children (ages 2–10) inspired by classic suites like **GCompris** and **Sebran's ABC**, upgraded with smooth animations, modern UI/UX, voice feedback, and multilingual support (including Amharic and English).

#### 🎯 Why Build This?
Classic open-source educational suites like GCompris and Sebran are packed with great learning concepts, but their interfaces feel dated and rigid to modern kids. This project reimagines early-childhood computer learning with joyful graphics, instant audio/visual rewards, and zero-install access across browsers, desktops, and tablets.

#### ✨ Key Features
- **Core Learning Mini-Games:**
  - **Alphabet & Phonics:** Interactive letter recognition, word building, and clear voice pronunciation (Amharic Fidel & English ABCs).
  - **Math & Logic:** Visual counting, addition/subtraction puzzles, memory cards, and pattern matching.
  - **Computer Basics:** Fun mouse-clicking, drag-and-drop, and keyboard typing games for young beginners.
- **Kid-First Modern UX:** Large touch/click targets, friendly characters, gentle sound effects, and celebratory animations instead of harsh "wrong answer" buzzers.
- **Offline-First & Lightweight:** Works completely offline once loaded, running smoothly even on older school PCs and laptops.
- **Parent/Teacher Dashboard:** Simple local progress tracking and difficulty toggles without complicated logins.

#### 🏗️ How It Works (Architecture)
1. **UI & Game Shell (React):** Manages the main menu, age/difficulty filters, character rewards, and local progress storage (`localStorage` / IndexedDB).
2. **Interactive Mini-Games (HTML5 Canvas / Framer Motion):** Powers smooth, responsive drag-and-drop puzzles, animations, and particle effects at 60 FPS without heavy system lag.
3. **Audio Engine (Web Audio API):** Plays crisp voice pronunciations, background music toggles, and instant sound effects with zero network delay.
4. **Cross-Platform Packaging (PWA / Electron):** Runs directly in any web browser or packages cleanly into an offline desktop installer for Windows/Linux classrooms.

#### 🗺️ Build Roadmap
- [ ] **Phase 1 (Core Engine & 3 Games):** Main kid-friendly hub UI + Alphabet Matching, Counting Puzzle, and Memory Cards with sound effects.
- [ ] **Phase 2 (Localization & Rewards):** Add Amharic alphabet/audio support, star/badge reward system, and keyboard typing mini-games.
- [ ] **Phase 3 (Offline Desktop App):** Package as an offline Progressive Web App (PWA) and lightweight Windows/Linux desktop app.

---
