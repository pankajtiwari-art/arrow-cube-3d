# Arrow Cube

A minimalist 3D ink-on-paper puzzle game where you peel folded ribbon strips off a cube one pull at a time.

**Created by Pankaj Tiwari**
https://pankajtiwari-art.github.io/arrow-cube-3d/

---

## Features

- **Single Self-Contained `index.html`**: All game modules (geometry, peel engine, level generator, campaign/daily/endless levels, procedural Web Audio synthesizer, touch/mouse input, Three.js r180 renderer, theme engine, bilingual UI, and statistics) live inside a single `<script type="module">` tag with zero local module or CORS issues.
- **200 Campaign Levels + Modes**:
  - **Campaign**: 200 handcrafted progression stages from gentle introductions to single-thread chain puzzles.
  - **Non-Stop Layers**: Unlocks at Level 13 with **5 hearts**, silky-smooth **ASMR rotation & shape-morph layer transitions**, **live mid-layer rotation morph on Legendary & Mythic shapes**, **zero mid-run popups** until all 5 hearts run out, and **Best Layer** high score tracking.
  - **Impossible Mode**: Strictly isolated rank-5 challenge shapes with a **2-minute (`2:00`) timer** — **2-layer** levels deduct **`-1s`** on Layer 1 wrong taps and **`-2s`** on Layer 2 wrong taps; **3-layer** levels feature 3 layered arrows, freeze light / red freeze dots, and **`-1s`** wrong-tap penalties.
  - **Random Cube**: Play a freshly generated seeded puzzle anytime.
  - **Daily Challenge**: One shared daily cube with streak tracking.
- **Rainbow Rotating Hint**: Tapping **HINT** smoothly rotates the 3D block to face a movable arrow, turns that arrow into a flowing **rainbow spectrum**, and leaves **minimal, ultra-fine realistic scratches** with a subtle iridescent glint on its vacated empty cells (visible in both live gameplay and win/loss preview replays).
- **Daily Streak Fire Badge**: Prominent animated flame badge on the Title Screen tracking consecutive days played with ember spark effects.
- **Theme Picker & Custom Palettes** (in **Settings**):
  - 5 curated ink-and-paper presets (**Classic Paper**, **Matcha**, **Sakura**, **Blueprint**, **Midnight**).
  - 4 live color pickers (**Paper**, **Ink**, **Primary**, **Accent**) to design and save your own cube ribbon palette with instant 3D preview.
- **Statistics & Achievements** (saved locally via `localStorage`):
  - Tracks **Total Cubes Peeled**, **Clean Peel Stamps**, **Time Played**, **Strips Peeled**, **Campaign Progress**, **Best Layer (Non-Stop)**, and **Best Daily Streak**.
  - **Unlockable Achievements** with progress bars, ink-stamp badges, and unlock toast notifications.
  - Inline two-tap **Reset Stats** control.
- **Procedural 3D Visuals & Audio**:
  - Ink-on-paper cube shader/texture with grid lines, edge shading, rim outline, contact shadow, and folded ribbon arrows.
  - Procedural Web Audio foley (slide, thunk, plink combo scale, undo blip, rainbow hint chime, ASMR morph sweep, reveal chord, fanfare, click) with a dedicated **Volume Slider** (`0–100%`) in **Settings**.
- **Undo Last Peel**: Revert the last peeled ribbon strip directly from the active gameplay HUD (`UNDO` / `WAPAS`) or with `Ctrl+Z` / `Cmd+Z`.
- **Bilingual UI (English & Delhi Street Hinglish)**: Switch between English (`EN`) and playful Delhi street **Hinglish** (`CHAL BHAI`, `AAJ KA PANGA`, `HISAB & BHAUKAAL`) at any time.
- **Offline Progress Persistence**: Saves unlocked levels, Clean Peel stamps, Best Layer, active theme/custom palette, SFX volume, daily play streak, settings, statistics, and achievements in `localStorage` under `arrowcube.save`.

---

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Pull a strip | Click a strip | Tap a strip |
| Undo last peel | Click `UNDO` or press `Ctrl+Z` / `Cmd+Z` | Tap `UNDO` |
| Rotate shape | Click & drag anywhere | Drag with one finger |
| Zoom | Mouse wheel | Pinch with two fingers |
| Start from title | Click `PLAY` or press `Enter` / `Space` | Tap `PLAY` |
| Rainbow Hint | Click `HINT` | Tap `HINT` |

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
