# ThermoSim 3D — Interactive Physics & Thermal Simulation Sandbox

A lightweight, browser-based 3D simulation studio powered by **React**, **Three.js**, **FastAPI**, and **PyTorch (PINNs)**. It lets users explore heat-transfer physics and thermal gradients on basic 3D geometries without requiring desktop CAD/FEA suites.

## Planned Architecture
- **Frontend (`frontend/`):** React + Vite + `@react-three/fiber` / `@react-three/drei` for interactive 3D viewport, camera orbit controls, and real-time thermal heatmap shaders.
- **Backend (`backend/`):** FastAPI REST API serving mesh geometry and temperature field predictions.
- **Physics Engine (`backend/pinn/`):** PyTorch Physics-Informed Neural Network (PINN) solving the 3D heat equation across configurable geometries and boundary conditions.

## Core Milestones
- [ ] Initialize React + Three.js 3D viewport with selectable primitives (plate, fin, cylinder)
- [ ] Build parametric mesh generator & boundary condition controls
- [ ] Implement FastAPI server with `/health`, `/mesh`, and `/simulate` endpoints
- [ ] Train baseline PyTorch PINN model for real-time temperature field inference
- [ ] Render live thermal heatmap color gradients & telemetry panel
