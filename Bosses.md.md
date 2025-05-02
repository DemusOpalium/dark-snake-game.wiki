# 🧟‍♂️ Bosses

Two concrete classes inherit from `Boss`:

| Class | Size factor | Health | Attack cadence |
|-------|------------|--------|----------------|
| `Boss`  | 3 + level/2 | 30 + 5 × level | AoE every 5 s, projectile every 3 s |
| `Boss2` | 4 + level/2 | 30 + 5 × level (×1.0‑3.0) | AoE every 6 s, projectile every 4 s |

### Special Attacks
- **GrowingBossAOEZone** (red expanding ring – 4 s)  
- **BossFlameProjectile** (rotated sprite, impact explosion)

### Animation
Specific sprite folders (`Boss001`, `Boss002`, `Boss003`) are loaded frame‑by‑frame at 10 fps.