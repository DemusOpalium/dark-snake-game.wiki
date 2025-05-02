# 🗺️ Level Editor

Press **F2** in‑game to toggle the editor overlay.

| Hotspot | Function |
|---------|----------|
| Toolbar (left) | Save, Load, Sim Start/Stop, Fill, Undo/Redo |
| Favorites Row  | Quick‑access tiles (R‑click to add) |
| Tile Palette   | Scroll wheel to move, click to select |
| Map Canvas     | LMB drag to paint, RMB drag to erase |

Saved maps write to **assets/levels/custom_level.json**  
The game auto‑loads this map on `start_game()`.

### Technical Notes
- Tiles load from `assets/graphics/tiles/*.png`, automatically scaled to `GRID_SIZE`.  
- **ZOOM** factor (0.72) ensures the map fits beneath the palette on 1080p.