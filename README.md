# 🎲 VivanX Ludo

**VivanX Ludo** is a lightweight, single-file 3-in-1 board game web application built with HTML5, Tailwind CSS, and Vanilla JavaScript. Designed for mobile and desktop viewports, it features a 3-second animated splash screen, three distinct game modes, and support for 2 to 4 players (Human or CPU Bot).

---

## ✨ Features

* **3-Second Animated Startup Screen**: Launches with a full-screen animated **VivanX Ludo** emblem and loading progress bar before entering the main menu.
* **Three Game Modes**:
  1. **Classic 4-Colour Ludo**: Traditional 15×15 board with Red, Green, Yellow, and Blue bases, star safe zones, bonus rolls on `6` or captures, colored home stretches, and center goal triangles.
  2. **Snakes & Ladders**: 1–100 numbered grid with custom curved SVG snakes and ladders, step-by-step piece animations, and exact-roll finish rules.
  3. **Ludo + Snake Hybrid**: Classic 4-Colour Ludo enhanced with snakes and ladders along the outer track to boost tokens forward or slide them back mid-match.
* **Flexible Player Configurations (2, 3, or 4 Players)**:
  * **2-Player Mode**: Automatically sets **Player 1** as Human and **Player 2** as a smart CPU Bot.
  * **3 & 4-Player Modes**: Defaults all active player slots to **Human** for local Pass & Play, with an optional toggle on every player card to switch any slot to **CPU Bot**.
* **Responsive Full-Screen Layout**: Uses a dynamic `100dvh` viewport layout so the game board, player cards, and 3D dice controls fill mobile and desktop screens without empty margins.
* **Built-In Web Audio Sound Effects**: Synthesized dice roll, step, capture, ladder boost, snake slide, and victory fanfare audio with a one-tap mute toggle (no external audio files required).

---

## 📁 Project Structure

```text
vivanx-ludo/
├── index.html      # Complete single-file application (HTML, CSS, SVG board, and JS game engine)
└── README.md       # Project documentation
