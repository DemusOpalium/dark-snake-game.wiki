# 🎮 Game Logic

`modules/game.py` weighs in at ~3000 LOC and orchestrates every subsystem.

## State Machine
```mermaid
stateDiagram
    INTRO --> GAME : Start
    GAME --> PAUSE : P key
    GAME --> BOSS_FIGHT : level_up()
    GAME --> GAME_OVER : lives <= 0
    PAUSE --> GAME
    GAME_OVER --> INTRO
    GAME --> SETTINGS
    GAME --> CONTROLS
```

### Main Loop
```python
while True:
    game.handle_events()  # input routing
    if game.game_state in (GAME, BOSS_FIGHT):
        game.update()     # physics, AI, timers
    game.draw()           # layer‑correct rendering
    clock.tick(FPS)
```

### Collision Layers
1. **Grid Background** – tile or procedural.  
2. **AoE Effects** – circles, animated zones.  
3. **Dynamic Entities** – snake(s), enemies, projectiles, boss.  
4. **UI Overlays** – HUD, containers, AdminPanel.  

> The order is enforced in `draw_game()` to avoid visual artefacts reported on 30 April 2025.

### Auto‑Shoot Algorithm
When `effects['projectile_shoot']` is active:
1. Find closest enemy within map.
2. Calculate angle & apply `PROJECTILE_SPEED_FACTOR`.
3. Spawn main projectile + *n* extra with random deviation (`extra_auto_shots`).

---

See also **Enemies.md** and **Bosses.md** for AI details.