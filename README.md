# TNB Vectors — Frenet–Serret Frame Visualizer

An interactive 3D visualizer for the **Tangent (T)**, **Normal (N)**, and **Binormal (B)** vectors of parametric curves, built for a Linear Algebra course.

**Live demo:** https://tan-vectors.web.app

---

## Features

- 3D WebGL scene with free-orbit and POV "ride" camera modes
- 2D side-by-side projection panels (top-down, side, osculating plane)
- Real-time Frenet–Serret frame computed at every point along the curve
- Math panel with rendered KaTeX equations and live numeric values
- Multiple built-in curves (helix, trefoil, etc.)
- Pause / speed controls

## Usage

Open the live site or run locally:

```bash
# No build step needed — it's a single HTML file
open index.html
```

### Controls

| Control | Action |
|---|---|
| **3D / 2D** buttons | Switch views |
| **Curve** buttons | Change parametric curve |
| **free / POV** | Toggle camera mode |
| **walls** | Toggle bounding walls |
| **pause / speed slider** | Animate the rider |
| **math** | Open the math panel |
| Drag (3D) | Orbit / look around |

## Deployment

Hosted on Firebase Hosting. To redeploy:

```bash
firebase deploy --only=hosting
```

URL: https://tan-vectors.web.app

## Stack

- Vanilla HTML / CSS / JS — zero build tooling
- [Three.js r128](https://threejs.org/) — 3D rendering
- [KaTeX 0.16.9](https://katex.org/) — math typesetting
- [Firebase Hosting](https://firebase.google.com/products/hosting) — deployment

## Author

Made with ♥ by **Saleh Waleed**
