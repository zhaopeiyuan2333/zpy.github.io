---
title: "SimToolReal Cross-Embodiment Adaptation (AR5 Arm + O30 Dexterous Hand)"
date: 2026-02-01
summary: "Cross-embodiment reproduction of SimToolReal on an AR5 arm + O30 dexterous hand: raised collision-free IK reachability from 48.7% to 92.8% and achieved emergent in-hand rotation at 40k RL steps."
tags:
  - Sim-to-Real
  - Dexterous Manipulation
  - Reinforcement Learning
  - Isaac Sim
links:
  - type: code
    url: https://github.com/mqpnqp/simtoolreal_AR5_O30
featured: true
---

### Overview

This project reproduces **SimToolReal** and adapts it cross-embodiment to an **AR5 robotic arm + O30 five-finger dexterous hand** for large-scale parallel reinforcement learning of dexterous tool manipulation, laying the algorithmic foundation for Sim-to-Real transfer onto a physical **RealMan arm + L10 dexterous hand** platform.

- **Open-Source Code (v1.0)**: [github.com/mqpnqp/simtoolreal_AR5_O30](https://github.com/mqpnqp/simtoolreal_AR5_O30)

---

### Key Technical Breakthroughs

1. **Asset Migration & Dynamics Alignment**: Preserved the original paper's reward formulation to avoid reward-shaping drift while carefully aligning URDF/USD dynamics, joint physical limits, and actuation parameters for AR5 + O30.
2. **Workspace Reconstruction (48.7% → 92.8% IK Reachability)**: Systematically optimized the initial wrist orientation and reconstructed target sampling box bounds, raising collision-free IK reachability from **48.7%** (initial baseline) → **38.3%** (naive box shrink) → **92.8%** (wrist + workspace co-optimization), dramatically improving RL exploration efficiency.
3. **Adaptive Tolerance Curriculum**: Implemented an automatic tolerance tightening schedule starting at `7.5 cm` and shrinking by `0.9×` whenever per-GPU episode success reaches `≥ 3.0` goals.

---

### RL Policy Evolution (Video Demos)

#### Early Training (10k steps): Basic Grasp Formation
The policy learns initial tool grasping, though finger posture remains suboptimal (e.g., lifted pinky finger).

<video controls playsinline preload="metadata" poster="sim_10k_poster.png" style="width:100%; border-radius:0.5rem; margin:1rem 0;">
  <source src="simtoolreal_10k_steps.mp4" type="video/mp4">
</video>

#### Converged Policy (40k steps): Emergent In-Hand Rotation
Smooth five-finger coordination with clear **in-hand dexterous rotation** visible in the upper-right view.

<video controls playsinline preload="metadata" poster="sim_40k_poster.png" style="width:100%; border-radius:0.5rem; margin:1rem 0;">
  <source src="simtoolreal_40k_inhand_rotation.mp4" type="video/mp4">
</video>

---

### Sim-to-Real Target Hardware

![RealMan Arm + L10 Dexterous Hand Hardware Platform](realman_l10_hardware.jpg)
*Target physical validation platform (RealMan robotic arm + L10 dexterous hand) for dynamics domain randomization and cross-embodiment action retargeting.*
