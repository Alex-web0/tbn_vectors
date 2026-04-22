# Specs & Repository Description

## Repository

**Name:** tbn_vectors  
**Description:** Interactive Frenet–Serret (TNB) frame visualizer for parametric 3D curves — built for Linear Algebra coursework.  
**Live URL:** https://tan-vectors.web.app  
**Stack:** Vanilla JS · Three.js · KaTeX · Firebase Hosting

---

## Technical Specs

### Architecture

| Concern | Detail |
|---|---|
| Entry point | `index.html` (self-contained, no build step) |
| 3D engine | Three.js r128 via CDN |
| Math rendering | KaTeX 0.16.9 via CDN |
| Hosting | Firebase Hosting (`tan-vectors` site) |
| Deployment | `firebase deploy --only=hosting` |

### Core Modules (inline JS)

| Module | Responsibility |
|---|---|
| `Vec` | 3D vector ops: sub, cross, mag, unit |
| `Diff` | Numerical first & second derivatives (fallback) |
| `frenet()` | Computes T, N, B, κ at parameter `t` |
| `Curves` | Registry of parametric curve definitions |
| Render loop | Three.js scene, orbit camera, POV camera |
| Math panel | KaTeX equation render + live value updates |

### Frenet–Serret Formulas Implemented

```
T = r'(t) / |r'(t)|
B = (r' × r'') / |r' × r''|
N = B × T
κ = |r' × r''| / |r'|³
```

### Supported Curves

- Helix
- Trefoil knot
- (expandable via `Curves` registry)

### Browser Requirements

- Modern browser with WebGL support
- No installation, no dependencies to install

---

## Deployment

```bash
# From project root
firebase deploy --only=hosting
```

Deployed to: **https://tan-vectors.web.app**

---

*Made with ♥ by **Saleh Waleed** — Linear Algebra*
