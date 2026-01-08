# 🌌 VectorField Sim

> **A Universal 3D Simulation Template for Linear Algebra, Geometry & Meta-Math Learning**

VectorField Sim is not a math tutorial.  
It is a **living geometric universe** where mathematical ideas control space itself.

This project exists to answer one question:

> ❝Why does linear algebra exist?❞

**Answer:**  
Because space, motion, graphics, AI, and reality itself are built from vectors and transformations.

---

## ✨ Core Philosophy

- ❌ No formula-first learning
- ❌ No static diagrams
- ✅ Visual intuition first
- ✅ Geometry → Motion → Meaning
- ✅ Math as a **space-controlling language**

This template is designed to be reused for:
- Linear algebra experiments
- Geometry intuition
- AI & ML visual explanations
- Physics simulations
- Meta-math learning experiences

---

## 🧠 What You Can Build With This

- Living coordinate systems
- Interactive vectors
- Matrix-based space deformation
- Basis & perspective simulations
- Projection & dimensional collapse
- Eigenvector & stability intuition
- Time-based transformations
- AI / PCA / embedding visualizations

---

## 🛠 Tech Stack

| Layer | Tool |
|-----|-----|
| Build Tool | Vite |
| UI Framework | React |
| 3D Engine | React Three Fiber (Three.js) |
| Helpers | @react-three/drei |
| Animation | GSAP |
| State | Zustand |
| Math (optional) | gl-matrix |

---

## 📁 Project Structure

```txt
src/
├─ app/                 # App-level wiring
│  ├─ App.jsx
│  ├─ CanvasRoot.jsx    # Main R3F canvas
│  └─ Router.jsx       # Experiment switcher
│
├─ core/                # Engine (rarely changes)
│  ├─ scene/            # Grid, axes, lights
│  ├─ camera/           # Camera controllers
│  ├─ controls/         # Orbit / input controls
│  ├─ animation/        # GSAP timelines
│  ├─ math/             # Pure math logic (no rendering)
│  └─ store/            # Global simulation state
│
├─ experiments/         # Plug-in experiments
│  ├─ vector-basics/
│  ├─ matrix-space/
│  └─ projections/
│
├─ ui/                  # Control panels & HUD
├─ meta/                # Narration / learning layer
├─ styles/
└─ main.jsx
