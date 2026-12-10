---
title: "Autonomous Office Printer Manipulation (2nd World Humanoid Robot Games)"
date: 2026-05-01
summary: "End-to-end π0.5 manipulation pipeline on a self-developed wheeled dual-arm semi-humanoid robot with vacuum suction end-effector, achieving 90%+ success on 5-stage office printer tasks."
tags:
  - Humanoid Robot
  - π0.5
  - VLA
  - ROS
  - Long-Horizon Manipulation
featured: true
---

### Overview

Developed for the **2nd World Humanoid Robot Games (Office Scenario Track)**, this project tackles autonomous, long-horizon office printer manipulation using a self-developed wheeled dual-arm semi-humanoid robot equipped with a lifting column, dual manipulators, and a custom vacuum suction end-effector.

By building a complete closed-loop pipeline covering ROS robot control, Xbox teleoperation data collection, π0.5 policy training, post-training optimization, and real-robot rollout, the system achieves **90%+ end-to-end task success rate** across five sequential stages:

> **Stage 1: Paper Detection** (visual edge localization) → **Stage 2: Target Approach** (dual-arm pre-grasp pose) → **Stage 3: Vacuum Suction** (negative-pressure single-sheet pickup) → **Stage 4: Paper Transfer** (collision-free smooth transport) → **Stage 5: Precision Placement** (slot alignment & release)

---

### Key Technical Contributions

- **Custom Vacuum Suction Integration**: Addressed the difficulty of grasping single thin sheets of paper with rigid grippers by integrating a negative-pressure vacuum suction end-effector controlled jointly within the policy action space.
- **ROS Control & Teleoperation Framework**: Encapsulated ROS interfaces for the mobile chassis, dual arms, and pneumatic end-effector, and built an Xbox-controller teleoperation pipeline with synchronized robot state, multi-view visual observation, and action trajectory recording.
- **Post-Training Optimization & Error Mitigation**: Conducted systematic failure-trajectory analysis, data augmentation, and iterative policy refinement to resolve paper grasp drift, placement inaccuracy, and cumulative long-horizon errors, pushing real-robot reliability above **90%**.
