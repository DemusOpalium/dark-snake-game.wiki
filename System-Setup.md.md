# 🛠️ System Setup

## Requirements
```bash
python 3.11+
pip install pygame
```
Optional (for dev quality‑of‑life):
```bash
pip install watchdog black isort
```

## Folder Overview
```text
dark-snake-game/
├─ modules/           # All gameplay modules
├─ assets/
│  ├─ graphics/       # Images & tiles
│  ├─ sounds/         # SFX & music
│  └─ levels/         # Saved JSON maps
├─ config.py          # Central game constants
└─ main.py            # Entry point
```

## Boot Sequence
1. `main.py` initialises Pygame, audio, fonts and a minimal window.  
2. A `Game` instance from `modules/game.py` is created and `run()` starts the main loop.  
3. Global constants (e.g. `WINDOW_WIDTH`, `GRID_SIZE`) come from **config.py** and scale the entire UI.  
4. Graphics are loaded once via **modules/graphics.py**. Missing assets fall back to 32×32 transparencies and warn in the console.

### Runtime Parameters
| Constant | Description |
|----------|-------------|
| `VIEW_SCALE` | Global UI scale (1 = classic, 2 = 4K). |
| `FPS` | Frame cap, affects projectile cooldowns. |
| `PROJECTILE_SPEED_FACTOR` | Multiplier applied to **all** projectile vectors. |
| `AUTO_SHOOT_INTERVAL` | Seconds between automatic shots when the effect is active. |