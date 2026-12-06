# Kinetic Typography — XYZ Trajectory Field

An interactive HTML5 Canvas kinetic typography simulation where `x`, `y`, and `z` nodes and their particle streams are rendered entirely on a monospace punctuation grid (`!@#^&*()-=_+{};:"’<>,./\|xyz`).

## Features

- **Grid-Aligned Typography**: Background punctuation, `x`/`y`/`z` anchor nodes, and directional stream heads (`>`, `<`, `^`, `|`, `/`, `\`) with glowing wakes all render on a unified monospace grid.
- **Interactive Force-Field Nodes**:
  - **`x` (Emitter)**: Fires kinetic character streams toward `y` attractors while experiencing slight emission recoil and wrapping vertically if pushed off the top or bottom edge.
  - **`y` (Attractor)**: Pulls incoming streams inward with gravitational acceleration and absorbs them on contact.
  - **`z` (Deflector)**: Bounces incoming streams away with tangential scatter while recoiling slightly from each impact.
- **Natural Anchor Evolution** *(toggleable)*:
  - `x` gradually loses emission rate until it stops and becomes `y`.
  - `y` grows stronger over time and as it absorbs streams until reaching critical mass and evolving into `z`.
  - `z` weakens from particle impacts and time until it splits into `x` and `y` separating with a fast-decaying velocity.
- **HUD Controls**:
  - **Anchor Tool**: `CYCLE`, `ADD X`, `ADD Y`, `ADD Z` (click to place or cycle `x → y → z → remove`; drag to reposition).
  - **Phosphor Ink**: `WHITE #FFF` or `CRT GREEN`.
  - **Physics & Visual Sliders**: `EMISSION RATE`, `Y GRAVITY`, `Z DEFLECTION`, `TRAIL LENGTH`, `UPDATE SPEED` (`0.0X`–`3.0X`), and `RASTER INTENSITY`.
  - **Auto-Populate & Reset**: `POPULATE COUNT` slider (`3`–`24`), `AUTO POPULATE`, `EVOLUTION: ON/OFF`, `RESET XYZ`, and `CLEAR ALL`.
  - Press **`H`** to toggle the HUD overlay.

## Usage

No build step or dependencies required—open `kinetic_typography_force_field.html` directly in any modern browser:

```bash
open kinetic_typography_force_field.html
```

## Project Structure

- `kinetic_typography_force_field.html` — Self-contained HTML, CSS, and Canvas simulation.
