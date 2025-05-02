# 🖱️ UI Elements

`modules/ui.py` offers reusable components:

- **`Button`** – image‑backed or colored rectangle, hover effect, border radius 8  
- **`Slider`** – horizontal drag, live value callback  
- **`CheckBox`** – binary toggle  
- **`Dropdown`** – click‑to‑expand list

All widgets share `check_hover()` and `handle_event()` for Pygame routing.