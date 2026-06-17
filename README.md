# 7 Wonders — Score Pad

A lightweight web app (single file, no dependencies) that replaces the physical final-scoring notepad for the board game **7 Wonders**.

![Built with vanilla HTML/CSS/JS](https://img.shields.io/badge/stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-c9a227)

## Features

- **Players** — add 2 to 7, each with a colored token.
- **All 7 official scoring categories**, each with its in-game icon and color:
  - ⚔️ Military (accepts negative values)
  - 🪙 Treasury — automatically converts **coins ÷ 3**
  - 🏛️ Wonders · Civilian · Commercial · Guilds
  - ⚙️ Science
- **Science calculator** — enter your symbols (gear / tablet / compass) and it applies the real formula `symbols² + 7×sets`.
- **Live total** that recalculates instantly.
- **Results** — animated top-3 podium with crown, full ranking, and a per-category breakdown.
- **Coin tiebreaker**, following the official rule.
- **Auto-save** to `localStorage` — reload without losing the game.
- Responsive design with a papyrus-and-gold aesthetic, animations, and confetti.

## Usage

No build step or server required. Open `index.html` in any browser:

```bash
# from the project folder
start index.html      # Windows
open index.html       # macOS
```

## Reference rules

- [Scoring — UltraBoardGames](https://www.ultraboardgames.com/7wonders/scoring.php)
- [7 Wonders — Wikipedia](https://en.wikipedia.org/wiki/7_Wonders_(board_game))

---

Unofficial score pad, made by a fan. *7 Wonders* is owned by Repos Production / Asmodee.
