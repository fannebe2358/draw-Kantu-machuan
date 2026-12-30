# Kantu Drawing with Turtle Graphics

**Author:** Machuan (fannebe2358)  
**Course:** Python Course Design  
**Project:** Kantu Drawing  
**File:** `Draw_kantu_machuan.py`

## Description
A Python graphics program that uses the built-in `turtle` module to draw a cartoon face ("Kantu") with a signature label. The code is structured using helper functions for moving the pen, drawing colored circles, and drawing thick lines.

## Features
- **Screen Setup**: Creates a 600x600 canvas window titled "Kantu Drawing - Machuan".
- **Modular Functions**:
  - `my_goto(x, y)` — moves the turtle without drawing a line.
  - `circle_at(x, y, r, color)` — draws a filled circle at a specific coordinate.
  - `thick_line(points, width, color)` — draws multi-point thick lines with an outline effect.
  - `draw_face()` — draws head, eyes, eyebrows, nose, smile, ears, and hair.
- **Signature Label**: Writes "Machuan" at the bottom of the drawing.

## Requirements
- Python 3.x installed (`turtle` is part of the standard library).
- A graphical display environment.

## How to Run
```bash
python Draw_kantu_machuan.py
