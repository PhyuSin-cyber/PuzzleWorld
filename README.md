# PuzzleWorld

An interactive browser-based jigsaw puzzle game built with HTML5, CSS3, and Vanilla JavaScript. Choose from three difficulty levels, customize audio and visual preferences, and track your puzzle progress right in the browser.

**Live Demo:** [Play PuzzleWorld](https://phyusin-cyber.github.io/PuzzleWorld/)

## Features

### Gameplay & Difficulty Modes
- **Three Jigsaw Difficulty Levels:**
  - **Easy** (`easy.html`) — 3×3 grid (9 pieces)
  - **Medium** (`medium.html`) — 4×4 grid (16 pieces)
  - **Hard** (`hard.html`) — 6×6 grid (36 pieces)
- **Board & Piece Tray Layout:** Dedicated `#board` and `#tray` gameplay area for placing pieces to complete each puzzle
- **In-Game Controls & Overlays:**
  - Live **Timer** and **Move Counter**
  - **Hint System** (3 hints per game)
  - **Pause / Resume Overlay** displaying current elapsed time and move count
  - **New Game** reset button

### Settings & Customization (`settings.html`)
- **HUD Toggles:** Show or hide the **Timer** and **Move Counter** during gameplay
- **Sound Effects:** Toggle snap/completion sound effects with a volume slider (`0–100%`, default `70%`) and live preview while adjusting
- **Background Music:** Toggle relaxing LoFi background music with an independent volume slider (`0–100%`, default `40%`)
- **Theme Switcher:** Choose between **Original** (light) and **Dark** themes, persisted in `localStorage` (`puzzleworld_settings`) with real-time updates and cross-tab sync via `settingsChanged` and `storage` events
- **Save & Reset:** Dedicated **Save Settings** and **Reset to Default** buttons with confirmation feedback

### Statistics Tracking (`statistics.html`)
- **Difficulty Tabs:** Switch between **Easy (3×3)**, **Medium (4×4)**, and **Hard (6×6)** stats
- **Overview Metrics:** Tracks **Games Played**, **Best Time**, and **Average Moves**
- **Recent Games Table:** Logs Date & Time, Difficulty, Time, and Moves
- **Data Management:** Clear stats for the currently selected difficulty or clear all statistics with a confirmation modal

### UI & Navigation
- **Responsive Design:** Mobile-friendly navigation using a pure-CSS hamburger menu toggle and dropdown menu (`viewport-fit=cover` supported)
- **Additional Pages:** Includes **How to Play**, **About**, **Privacy Policy**, and **Terms of Service** pages

## Project Structure

```text
PuzzleWorld/
├── assets/
│   └── background-dark.png    # Dark theme background image
├── css/
│   ├── style.css              # Shared global styles & themes
│   ├── index.css              # Home page styles
│   ├── easy.css               # Easy mode styles
│   ├── medium.css             # Medium mode styles
│   ├── hard.css               # Hard mode styles
│   ├── settings.css           # Settings page styles
│   └── statistics.css         # Statistics page styles
├── js/
│   ├── settings.js            # Settings & theme management
│   ├── easy.js                # Easy (3x3) game logic
│   ├── medium.js              # Medium (4x4) game logic
│   ├── hard.js                # Hard (6x6) game logic
│   └── statistics.js          # Statistics rendering & management
├── index.html                 # Home page
├── easy.html                  # Easy puzzle (3x3)
├── medium.html                # Medium puzzle (4x4)
├── hard.html                  # Hard puzzle (6x6)
├── howtoplay.html             # How to play instructions
├── settings.html              # Game settings
├── statistics.html            # Player statistics
├── about.html                 # About page
├── privacy.html               # Privacy policy
└── terms.html                 # Terms of service
```

## Tech Stack

- **HTML5** (semantic layout & inline SVG favicon)
- **CSS3** (responsive layouts, themes, pure-CSS mobile menu & dropdown)
- **Vanilla JavaScript** (game state, timers, hints, custom events, cross-tab sync)
- **Browser `localStorage` API** (persistent user preferences & statistics)

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/PhyuSin-cyber/PuzzleWorld.git](https://github.com/PhyuSin-cyber/PuzzleWorld.git)
   ```
2. Open the project folder and launch `index.html` in a web browser (or run it with **Live Server** in VS Code).

## Author

**Phyu Sin Theint**  
[Portfolio](https://phyusin-cyber.github.io) · [GitHub](https://github.com/PhyuSin-cyber) · [LinkedIn](https://linkedin.com/in/phyusintheint) · [Email](mailto:phyusin5002@gmail.com)
