---
title: "3C Electronics Autonomous Dexterous Assembly System (Xiaomi Joint Fund)"
date: 2026-04-01
summary: "Multi-station autonomous smartphone assembly cell powered by 4 Han's E05 arms, ROS2 distributed scheduling, HRIF SDK abstraction, and RealSense + YOLO/ONNX vision."
tags:
  - 3C Manufacturing
  - Multi-Robot Systems
  - ROS2
  - Vision-Guided Assembly
  - Industrial Robotics
featured: true
---

### Overview

Funded by the **Beijing Natural Science Foundation – Xiaomi Innovation Joint Fund**, this project delivers a high-tact, sub-millimeter autonomous dexterous assembly system for 3C smartphone manufacturing lines. The multi-station workcell integrates **4 Han's Robot E05 collaborative arms**, **Intel RealSense RGB-D cameras**, **custom vacuum/gripper/pusher end-effectors**, and a **PLC/conveyor subsystem**.

The system automates four critical smartphone assembly stations in coordinated cycle time:
1. **Smartphone Loading & Unloading**: High-tact grasping and fixture transfer.
2. **FPC Flexible Ribbon Cable Snapping**: Delicate compliant alignment and snap-fit insertion of thin flexible cables.
3. **Front Camera Module Installation**: Sub-millimeter three-point visual alignment and optical module seating.
4. **SIM Card Tray Insertion**: Two-stage localization and motorized linear push-in with seating verification.

---

### Key Technical Contributions

- **ROS2 Multi-Node Station Scheduling**: Designed a distributed ROS2 orchestration architecture with a central supervisor and custom service interfaces tracking station states (Loading, FPC, Front Camera, SIM) and workpiece flow across all four arms.
- **Unified Han's E05 HRIF SDK Wrapper**: Abstracted waypoint motion, single-axis jogging, digital I/O, custom end-effector control, and coordinate frame transformations into a unified control layer across all 4 manipulators.
- **RealSense + YOLO/ONNX Vision Pipeline**: Implemented RGB-D alignment, depth filtering, NMS candidate selection, and hand-eye extrinsic transformation to close the visual servoing loop for fine-grained 3C assembly.

---

### Workcell & Station Views

![3C Assembly Station View 2](station_2.jpg)

![3C Assembly Station View 3](station_3.jpg)
