# Arrow Cube

A minimalist 3D ink-on-paper puzzle game where you peel folded ribbon strips off a cube one pull at a time.

**Created by Pankaj Tiwari**

---

## Features

- **Single Self-Contained `index.html`**: All game modules (geometry, peel engine, level generator, campaign/daily/endless levels, procedural Web Audio synthesizer, touch/mouse input, Three.js r180 renderer, bilingual UI, and statistics) live inside a single `<script type="module">` tag with zero local module or CORS issues.
- **200 Campaign Levels + Modes**:
  - **Campaign**: 200 handcrafted progression stages from gentle introductions to single-thread chain puzzles.
  - **Endless Mode**: Unlocks at Level 13 with scaling complexity.
  - **Random Cube**: Play a freshly generated seeded puzzle anytime.
  - **Daily Challenge**: One shared daily cube with streak tracking.
- **Statistics & Achievements** (saved locally via `localStorage`):
  - Tracks **Total Cubes Peeled**, **Clean Peel Stamps**, **Time Played**, **Strips Peeled**, **Campaign Progress**, and **Best Daily Streak**.
  - **10 Unlockable Achievements** with progress bars, ink-stamp badges, and unlock toast notifications.
  - Inline two-tap **Reset Stats** control.
- **Procedural 3D Visuals & Audio**:
  - Ink-on-paper cube shader/texture with grid lines, edge shading, rim outline, contact shadow, and folded ribbon arrows.
  - Procedural Web Audio foley (slide, thunk, plink combo scale, reveal chord, fanfare, click).
- **Bilingual UI**: Switch between English (`EN`) and Simplified Chinese (`中文`) at any time.
- **Offline Progress Persistence**: Saves unlocked levels, Clean Peel stamps, settings, statistics, and achievements in `localStorage` under `arrowcube.save`.

---

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Pull a strip | Click a strip | Tap a strip |
| Rotate cube | Click & drag anywhere | Drag with one finger |
| Zoom | Mouse wheel | Pinch with two fingers |
| Start from title | Click `PLAY` or press `Enter` / `Space` | Tap `PLAY` |
| Hint | Click `HINT` | Tap `HINT` |

---

## How to Run

Open `index.html` directly in any modern mobile or desktop browser (requires internet access once to load Three.js r180 from jsDelivr CDN), or serve it via Vite:

```bash
npm install
npm run dev
```

For a production build:

```bash
npm run build
```

---

## Credits

Created by **Pankaj Tiwari**.
