# 🌌 AoE Effects & Explosions

The `aoe_zones.py` module centralises all radial effects.

| Zone | Effect | Image | Color |
|------|--------|-------|-------|
| `DamageZone` | −HP over time | FireAOE1.png | (255,0,0,128) |
| `HealZone`   | +HP over time | HolyAOE1.png | (0,255,0,128) |
| `DebuffZone` | Slow                 | DarkAOE1.png | (0,0,255,128) |
| `FollowZone` | Aura, follows entity | MagicAOE1.png | (255,0,255,128) |
| `BackgroundEffectZone` | Full‑screen visual | Backround0021.png | alpha 255 |

Explosions use **fire_explosion.py** with 9 frames and a default `frame_delay=4` (≈12 fps).