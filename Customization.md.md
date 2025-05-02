# 🎨 Customisation & Options

Three UI layers handle personalisation:

| Menu | File | Purpose |
|------|------|---------|
| ControlsMenu | `modules/controls.py` | Key map overview |
| OptionsMenu  | `modules/options_menu.py` | Gameplay sliders, audio volume, music selection |
| CustomizationMenu | `modules/customization.py` | Player head/body thumbnails |

### Image Inventory
OptionsMenu dynamically lists images from **assets/graphics/SnakeHeadsbibliothek** and **SnakeBodysBibliothek**.  
Selected thumbnails are stored in `game.settings` and reflected in real time.

### Sliders
- **Speed** – initial snake speed (1‑15).  
- **Difficulty** – enemy spawn multiplier.  
- **Projectile** – global projectile speed factor.  
- **Spawnrate** – enemy spawn chance/frame.  
- **Boss HP** – health multiplier.