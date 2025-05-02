# 🗂️ Assets Structure

```
assets/graphics/
├─ bosses/
│  ├─ Boss001/  # Demus animation (49 frames)
│  ├─ Boss002/  # Ring animation (15 frames)
│  ├─ Boss003/  # Fin animation (15 frames)
│  └─ ...static boss PNGs
├─ projectiles/
│  ├─ FlameProjectile1.png
│  └─ bolbu_projectile.png
├─ AOEEffekte/
│  ├─ FireAOE1.png ...
│  └─ Backround0021.png
├─ tiles/
│  ├─ bone_*  (40×40 px)
│  ├─ flowers_*  (40×40 px)
│  └─ galactic_* (40×40 px)
└─ Devpanel/
   ├─ Backrounddev.png
   ├─ emoji1.png ...
   └─ titelbild.png
```

### Naming Conventions
- **Snake heads** → `SnakeHead<Name>G20.png`  
- **Body segments** → `SnakeBody<Name>.png`  
- **Portal** sprites end in `G40.png` to denote 40×40 grid fit.  

Missing images are substituted by a 32×32 transparent surface and logged.