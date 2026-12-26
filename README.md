# Rick and Morty: Galactic War

A fast-paced 2D arcade space shooter built with vanilla **HTML5 Canvas**, **Web Audio API**, and packaged as a standalone desktop application using **Electron**. Playable in any modern browser (desktop and mobile) or as a native Linux app.

## Gameplay Demo

[![Gameplay Demo](./assets/gameplay_preview.gif)](./assets/videos/gameplay_demo.mp4)

*Click the preview above to view or download the full HD gameplay video with audio.*

## Features

- **6 Progressive Waves:** 5 enemy classes with distinct movement and firing patterns.
- **Mini-Boss Invasions:** Every 3rd wave spawns a 2x-scale Mini-Boss with a dedicated HP bar and guaranteed power-up drop.
- **3-Phase Final Boss:** Wave 6 features the **Galactic Destroyer** with aimed spreads, rotating spiral rings, and a critical barrage below 30% HP.
- **Power-Ups:**
  - `W` Weapon Upgrade: Single shot (Lv.1) -> 3-way spread (Lv.2) -> 5-way spread (Lv.3).
  - `S` Energy Shield: Absorbs up to 3 incoming hits.
  - `B` Screen Bomb: Clears all hostile bullets and damages/wipes enemies.
  - Heart Pickup: Restores hull integrity (up to 5 lives).
- **Reactive Co-Pilot HUD:** 6 live emotional states reacting to combos, damage, and boss fights.
- **Procedural Audio Engine:** Real-time synthesized BGM and SFX via Web Audio API with zero external sound files.
- **Desktop & Mobile Support:** Keyboard controls plus touch drag (60px finger clearance) and fire button.

## Controls

| Action | Desktop | Mobile |
| :--- | :--- | :--- |
| Move Ship | `WASD` or `Arrow Keys` | Drag on screen |
| Fire | `Space` | Hold `FIRE` button |
| Pause / Resume | `P` or `Esc` | Tap `PAUSE` |

## Installation & Running

### Desktop App (Electron)

Requires Node.js (v18+) and npm:

```bash
git clone https://github.com/saleh-ros/rick-and-morty-galactic-war.git
cd rick-and-morty-galactic-war
npm install
npm start
```

### Browser (No Build Needed)

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Build Linux Executable

```bash
npm run build:linux
```

> **Linux Sandbox Note:** If running the packaged binary on Ubuntu 24.04 shows a `chrome-sandbox` permission error, launch it with `--no-sandbox`.

## License

MIT License - see [LICENSE](LICENSE).
