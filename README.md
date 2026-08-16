# 🚇 Metro Dash — Endless Runner

A production-quality 2D endless runner built with **HTML5 Canvas**, **CSS3**, and **Vanilla JavaScript**. No frameworks, no external assets — everything is procedurally generated.

## 🎮 How to Play

Open `index.html` in any modern browser. No build step required.

### Controls

| Action | Desktop | Mobile |
|--------|---------|--------|
| Move Left | `A` / `←` | Swipe Left |
| Move Right | `D` / `→` | Swipe Right |
| Jump | `Space` / `↑` / `W` | Swipe Up / Tap |
| Roll | `S` / `↓` | Swipe Down |
| Pause | `Escape` / `P` | ⏸ button |

## ✨ Features

### Gameplay
- **3-lane running** with smooth lane transitions
- **Progressive difficulty**: speed increases every 30 seconds
- **5 obstacle types**: barrier, roadblock, cone, low bar, train, broken track
- **Combo system**: collect coins in a row for bonus score
- **Inspector enemy**: chases you after 30 seconds
- **3 lives** with invincibility frames after each hit

### Power-ups (5 types)
| Power-up | Effect | Duration |
|----------|--------|----------|
| 🧲 Magnet | Attracts all nearby coins | 8s |
| ×2 Double Coins | All coins worth 2× | 10s |
| 🛡 Shield | Block one obstacle hit | 6s |
| ⚡ Speed Boost | Run 60% faster | 5s |
| 🚀 Jetpack | Fly over all obstacles | 7s |

### Environments (5 themes)
- 🏙 City — Neon skyline with cyan glow
- 🌲 Forest — Dark woods with fireflies
- 🏜 Desert — Sandy dunes under starry sky
- ❄ Snow — Aurora borealis with falling snow
- 🌆 Cyberpunk — Neon rain and purple grid

### Characters (5 heroes)
| Hero | Price | Special |
|------|-------|---------|
| Runner Rex | Free | Balanced starter |
| Blaze Nova | 🪙500 | Speed specialist |
| Shadow Rift | 🪙800 | Jump specialist |
| Frost Byte | 🪙1000 | Shield specialist |
| Neon Surge | 🪙1500 | Speed master |

### Progression
- **XP & Level system** — earn XP every run
- **Rank system**: Bronze → Silver → Gold → Diamond → Master → Legend
- **Daily & Weekly missions** with coin rewards
- **Achievement system**
- **Global leaderboard** (local)
- **Statistics** tracking all-time metrics

### Audio
- Procedural **Web Audio API** music (no files needed)
- Unique sounds for: coins, jump, roll, hit, powerup, shield, combos
- Fully adjustable volume and mute controls

## 📁 Project Structure

```
project/
├── index.html          # Entry point
├── css/
│   ├── style.css       # Main styles & design system
│   └── responsive.css  # Mobile/tablet/desktop breakpoints
├── js/
│   ├── storage.js      # LocalStorage save system
│   ├── sound.js        # Web Audio procedural engine
│   ├── animation.js    # Particle system & character drawing
│   ├── controls.js     # Keyboard + touch + swipe input
│   ├── map.js          # 5-theme procedural map generator
│   ├── coins.js        # Coin spawning & collection
│   ├── powerups.js     # 5 power-up types
│   ├── obstacle.js     # 6 obstacle types with collision
│   ├── enemy.js        # Inspector enemy AI
│   ├── player.js       # Player physics & state machine
│   ├── ui.js           # All UI screens & HUD
│   └── game.js         # Main loop & orchestration
└── assets/             # (empty — all assets are procedural)
```

## 🔧 Technical Details

- **60 FPS** game loop with delta-time physics
- **Particle system** with object pooling (max 300 particles)
- **Procedural audio** via Web Audio API oscillators
- **Procedural graphics** — all characters and environments drawn with Canvas2D API
- **Touch gestures** with swipe detection (min 40px threshold)
- **Safe area** support for notched iPhones
- **LocalStorage** persistence for all progress

## 📱 Supported Platforms

- ✅ Desktop (Chrome, Firefox, Edge, Safari)
- ✅ Android (Chrome, Firefox)
- ✅ iPhone / iPad (Safari, Chrome)
- ✅ Tablet landscape & portrait

## 🎨 Design System

Built with CSS custom properties:
- Font: Orbitron (game), Rajdhani (UI), Inter (body)
- Color: Cyan `#00f5ff` accent on dark `#0a0a1a` background
- Glassmorphism panels with backdrop-filter blur
- Smooth micro-animations on all interactive elements
