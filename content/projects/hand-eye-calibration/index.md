---
title: "High-Precision 4-Stage Hand-Eye Calibration Framework (C++ / Python)"
date: 2025-12-01
summary: "Unified eye-in-hand and eye-to-hand calibration framework using Andreff's Kronecker-product joint AX=XB solver, subpixel RANSAC-PnP, SO(3) Rodrigues mapping, and 3D back-projection verification."
tags:
  - Hand-Eye Calibration
  - Computer Vision
  - C++
  - Python
  - Industrial Robotics
featured: false
---

### Overview

Accurate hand-eye calibration is the geometric foundation of industrial vision-guided manipulation. This project implements a unified **C++ / Python 4-stage joint calibration framework** supporting both **Eye-in-Hand** and **Eye-to-Hand** configurations, delivering industrial-grade calibration accuracy verified by closed-loop 3D back-projection.

---

### 4-Stage Calibration Pipeline

1. **Stage 1 — Synchronized Multi-Source Data Acquisition**: Synchronously captures multi-view RealSense checkerboard images (11×8 inner corners) paired with native 6-DoF UR robot end-effector rotation-vector poses while archiving factory camera intrinsics.
2. **Stage 2 — Dual-Branch High-Precision Pose Estimation**: Combines subpixel corner refinement, Zhang's camera calibration, and RANSAC-PnP outlier rejection on the vision branch with exact Rodrigues mapping to SO(3) on the kinematics branch to completely avoid gimbal lock.
3. **Stage 3 — Joint Hand-Eye Equation Solver (`AX = XB`)**: Solves rotation **R** and translation **t** simultaneously via **Andreff's linear Kronecker-product formulation**, eliminating error cascading inherent in conventional two-step separable solvers.
4. **Stage 4 — Closed-Loop 3D Verification & Export**: Back-projects the stationary calibration board origin into the robot base frame across all frames, quantifies XYZ standard deviation for acceptance testing, and exports the final `4×4` rigid transformation matrix `X` along with a verification report.

---

### Engineering Implementation

![C++ and Python Hand-Eye Calibration Codebase](codebase_overview.png)
*Modular C++ / Python engineering repository supporting both Eye-in-Hand and Eye-to-Hand calibration workflows.*
