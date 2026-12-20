# G0891: Isotope Planimeter

Educational 2D Canvas game about tracing exact areas in cyclotron containment rings.

## Levels
- **Luminous Calibration:** enclose exactly 12 square units.
- **Quantum Containment:** enclose 18 square units while avoiding moving decay trails and monitoring thermal expansion/contraction.

## Controls
Click/tap grid intersections to place vertices. Click the first vertex or choose **Close Trace** to calculate the polygon area. Undo removes the latest vertex; Restart resets the level.

## Technology
Vanilla HTML, CSS and JavaScript with HTML5 Canvas 2D. Layered gradients, glow, particle trails and thermal scaling create a 3D-inspired look; this is not a WebGL 3D game.

## Deployment
Set repository Settings → Pages → Source to GitHub Actions. The included workflow publishes the root folder.