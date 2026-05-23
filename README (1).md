# 👾 WORD BLITZ

> **Hackathon Project — HackFest 2025**
> A retro-arcade word unscramble game built in pure HTML/CSS/JS — no dependencies, no build step.

![Word Blitz](https://img.shields.io/badge/WORD_BLITZ-Retro_Arcade-00ff66?style=for-the-badge&logo=data:image/svg+xml;base64,&logoColor=black)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 🎮 Live Demo

**[▶ Play WORD BLITZ Now](https://your-username.github.io/wordblitz)**

---

## 📌 About

**WORD BLITZ** is a fast-paced word unscramble game with a CRT retro-arcade aesthetic. Unscramble 10 words against the clock, earn time bonuses, and manage your 3 lives.

Built as a browser-based game that runs instantly — no installs, no accounts, just click and play.

---

## 🕹️ How to Play

1. A scrambled word appears on screen
2. **Click letters** in the correct order to spell the answer
3. Hit **CHECK** to submit (or press `Enter`)
4. **Correct** = points + time bonus
5. **Skip** = costs 1 life, reveals the answer
6. **Time Out** = costs 1 life, moves to next word
7. Lose all 3 lives = Game Over
8. Solve all 10 = You Win!

### Scoring
| Action | Points |
|---|---|
| Correct answer | 100 pts base |
| Time bonus | +10 pts per second remaining |
| Perfect game (10/10) | ★★★ rating |

---

## ✨ Features

- 🎰 **20 word vocabulary** across 10 categories (Tech, Science, Fantasy, Space, Math…)
- ⏱️ **Live countdown timer** with danger-mode color shift
- 💚 **CRT scanline effect** with authentic phosphor glow
- ⌨️ **Keyboard support** — Enter to submit, Escape to clear
- 📊 **Post-game summary** — see every word you got right/wrong
- ⭐ **Star rating** — 3 stars for 9+ correct words
- 🔀 **Randomized word pool** — different each game
- 🛡️ **Zero dependencies** — one HTML file, works offline

---

## 🎨 Design

The game uses a **CRT phosphor terminal** aesthetic:

- `Press Start 2P` — pixel-perfect arcade font
- `Share Tech Mono` — clean monospace for hints
- Animated scanlines via CSS `repeating-linear-gradient`
- Neon green (`#00ff66`) on near-black (`#020408`)
- CRT vignette + flicker animation
- Marquee ticker at the bottom

---

## 🛠️ Tech Stack

- **HTML5** — single file structure
- **CSS3** — animations, grid, custom properties, CRT effects
- **Vanilla JS** — game logic, state management, DOM manipulation
- **Google Fonts** — Press Start 2P + Share Tech Mono
- **Zero npm** — no build step required

---

## 📁 Project Structure

```
wordblitz/
├── index.html    # Complete game (HTML + CSS + JS)
└── README.md     # This file
```

---

## ⚡ Quick Start

```bash
# Clone and open — that's it!
git clone https://github.com/your-username/wordblitz.git
cd wordblitz
open index.html
```

Or serve locally:
```bash
python3 -m http.server 8080
# Visit: http://localhost:8080
```

---

## 🏆 Hackathon Submission

- **Event**: HackFest 2025
- **Category**: Fun / Game / Entertainment
- **Team**: [Your Name / Team Name]
- **Track**: Browser Games
- **Built in**: 24 hours

### Why this stands out
- Instant playability — zero friction to start
- Nostalgic aesthetic that's visually distinctive
- Fully offline capable
- Keyboard + mouse controls
- Replayable with random word selection each game

---

## 🗺️ Roadmap

- [ ] Local high score leaderboard (localStorage)
- [ ] Difficulty levels (Easy / Normal / Hard timers)
- [ ] Sound effects (Web Audio API bleeps)
- [ ] Multiplayer mode (WebSockets)
- [ ] Word category selector
- [ ] Mobile swipe support

---

## 📄 License

MIT License — free to use, fork, and build upon.

---

## 👤 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- Twitter: [@yourhandle](https://twitter.com/yourhandle)

---

<p align="center">
  <code>INSERT COIN TO CONTINUE</code><br><br>
  Built with ☕ at HackFest 2025
</p>
