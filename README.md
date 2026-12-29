# Midnight Wok — Night Market Arcade

A cozy-frantic street-food arcade game built for **Chroma Awards Season 2 (Game Division — Arcade & Party)**.

Toss the cast-iron wok under glowing night-market lanterns, time your **Wok Hei** flips, serve four illustrated regular customers, and trigger **Rush Hour x2** fever!

## Features
- **Two Game Modes:**
  - **Night Shift (90s Arcade):** Escalating *Evening → Peak Rush → Midnight Fever* waves with Rank **S / A / B / C** grading.
  - **Endless Rush (3 Lives):** Pass-and-play high-score chase until three lanterns go out.
- **Tactile Wok Cooking:** Drop ingredients (`1`–`6`), time **TOSS (`SPACE`)** in the green sweet spot for **Wok Hei (+15%)** — one rescue toss per load, wrong serves cost money, keep dishes from burning, and dump mistakes (`T`).
- **4 Hand-Illustrated Customers:** *Uncle Budi*, *Mika*, *Critic Ren*, and *Kuro the Cat* — each with unique patience, tip bonuses, and quips.
- **Original Synthesized Audio:** Zero external sound files — real-time Web Audio API wok sizzle, ceramic drops, toss whoosh, pentatonic serving chimes, and counter service bell.
- **Self-Contained & Responsive:** Plays smoothly on desktop (keyboard/mouse) and mobile/tablet (touch) with zero external network dependencies.

## Controls
| Action | Desktop | Touch / Mouse |
| --- | --- | --- |
| Add Ingredient | `1` – `6` | Tap ingredient bowls |
| Toss Wok (*Wok Hei!*) | `SPACE` | Tap the wok or **TOSS** button |
| Dump Burnt / Mistake | `T` or `Backspace` | Tap **DUMP** button |
| Serve Seat 1 / 2 / 3 | `Q` / `W` / `E` (2P: P2 `J` / `K` / `L`) | Tap the customer / order ticket |
| Pause | `P` or `ESC` | — (auto-pauses when tab is hidden) |

## Project Structure
```
midnight-wok/
├── index.html      # Complete playable single-file build (embedded optimized art)
├── thumbnail.jpg   # 1280×720 submission thumbnail
├── assets/         # Full-resolution original illustrations
│   ├── bg_night_market.jpg
│   ├── char_budi.png
│   ├── char_mika.png
│   ├── char_ren.png
│   └── char_kuro.png
└── README.md
```

## Deploy to GitHub Pages (Public Embeddable Link)
1. Upload all files in this folder to a new GitHub repository.
2. Go to **Settings → Pages → Source**, choose `main` branch and `/ (root)` folder, then click **Save**.
3. Your live playable URL (`https://<username>.github.io/<repo>/`) will be ready for submission.

## AI Tools & Creative Process Disclosure
- **Visual Art:** Night market alley background and 4 character portraits generated via AI image generation with cohesive gouache storybook direction, then cropped, alpha-trimmed, and WebP/JPEG-optimized for instant web loading.
- **Audio:** 100% original procedural soundscape synthesized live via the Web Audio API (no copyrighted music or external assets).
- **Code & Design:** Human-directed game architecture, balance, UI/UX, and SVG ingredient/wok craftsmanship built collaboratively with an AI coding assistant.
