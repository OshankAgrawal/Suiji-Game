# Suiji – Go Institute × AI Analysis

Suiji is a modern browser-based Go (Baduk) game that combines an elegant Japanese-inspired interface with an AI opponent, live territory estimation, move analysis, and post-game replay.

The project is built entirely using HTML, CSS, and JavaScript without requiring any backend or external game engine.

---

## Features

### Interactive Go Board
- 9×9 Go board
- Click-to-place stones
- Legal move validation
- Stone capture mechanics
- Ko rule implementation
- Suicide move prevention

### AI Opponent
- Three difficulty levels
  - Beginner Dan
  - Mid Dan
  - High Dan
- Strategic move selection
- Move intention analysis
- Different playing styles based on difficulty

### Game Information
- Move counter
- Game timer
- Komi support (6.5)
- Area scoring
- Capture counter
- Current player indicator

### Live Analysis
- Territory estimation
- Influence heatmap
- Live score prediction
- Winning margin estimation

### Move Analysis
- AI interpretation of every move
- Capture explanation
- Attack and defense reasoning
- Opening and territorial strategy descriptions

### Game Controls
- New Game
- Pass
- Resign
- Post-game replay
- Move navigation slider

### User Experience
- Wooden Go board rendering
- Animated stones
- Sound effects
- Responsive layout
- Traditional Japanese-inspired design
- Canvas-based rendering

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- HTML5 Canvas API
- Tailwind CSS
- Google Fonts
- Font Awesome

---

## Project Structure

```
Suiji/
│
├── index.html        # Complete application
├── README.md
```

---

## How to Run

### Method 1 (Recommended)

Open the project using VS Code.

Install the Live Server extension.

Right-click on `index.html`

Select:

```
Open with Live Server
```

The application will start at

```
http://127.0.0.1:5500/
```

---

### Method 2

Simply open

```
index.html
```

inside any modern browser.

---

## Gameplay

1. Black plays first.
2. Click any intersection to place a stone.
3. White is controlled by the AI.
4. Stones with no liberties are captured.
5. The game ends after:
   - Two consecutive passes
   - A resignation
6. Territory is calculated automatically.
7. Review the completed game using the replay controls.

---

## AI Levels

| Level | Description |
|--------|-------------|
| Beginner Dan | Plays simple moves with higher randomness |
| Mid Dan | Uses balanced positional strategy |
| High Dan | Uses deeper evaluation and stronger tactical play |

---

## Implemented Rules

- Area Scoring
- Komi (6.5)
- Stone Capture
- Liberties
- Group Detection
- Ko Rule
- Suicide Prevention
- Pass
- Resignation

---

## UI Components

- Header with rank selector
- Game information panel
- Move history
- Interactive Go board
- AI status
- Territory estimation
- AI move explanation
- Replay timeline
- Game over dialog

---

## Future Improvements

- 19×19 board support
- SGF import/export
- Online multiplayer
- Undo functionality
- Opening database
- Monte Carlo Tree Search AI
- Neural network evaluation
- Dark mode
- Mobile gestures
- User accounts
- Match history
- AI hints
- Move recommendations

---

## Browser Support

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Brave
- Opera

---

## Screenshots

Add screenshots of the application here.

Example:

```
<img src="screenshots/home.png" width="700">
```

---

## License

This project is intended for educational and demonstration purposes.

---

## Author

**Oshank Agrawal**

B.Tech – Artificial Intelligence & Data Science
