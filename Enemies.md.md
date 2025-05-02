# 👾 Enemies

## NormalEnemy
Lightweight AI with:
- Random walk + 5 % sprint chance
- Health 1‑3, speed 0.5‑1.5
- Optional 1.5× sprite scaling

## BolbuEnemy
Advanced subclass with projectile artillery and dice events.

| Feature | Cooldown |
|---------|----------|
| Projectile burst (3‑way) | 2.5 s |
| Dice roll (1‑6) | 5 s – triggers sprint, extra shots or nothing |

### Projectile Path
`BolbuProjectile` moves in float‑space grid coordinates,
scaled by `PROJECTILE_SPEED_FACTOR`, and self‑deletes on lifetime expiry.