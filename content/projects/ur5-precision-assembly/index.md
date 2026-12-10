---
title: "UR5 Vision- & Force-Guided Precision Screw Assembly & Open-Source Tutorial"
date: 2026-01-15
summary: "Closed-loop visual screw-hole localization paired with a custom 6-axis force-controlled screwing end-effector on UR5, accompanied by an independent Bilibili engineering tutorial."
tags:
  - UR5
  - Force Control
  - Precision Assembly
  - End-Effector Design
links:
  - type: video
    url: https://www.bilibili.com/video/BV1RzxNzHEH2
featured: true
---

### Overview

This project combines **visual screw-hole pose guidance** with a **self-designed 6-axis force-controlled screwing end-effector** on a **UR5 collaborative robot** to achieve compliant, jam-free automated screw insertion and fastening. In addition to hardware and control development, I independently produced a full-workflow UR5 hands-on tutorial video on Bilibili ([BV1RzxNzHEH2](https://www.bilibili.com/video/BV1RzxNzHEH2)).

---

### Custom Force-Controlled Screwing End-Effector

1. **6-Axis Force/Torque Sensor**: Continuously monitors 3-axis forces and 3-axis torques for compliant hole-search and anti-jamming insertion.
2. **Anti-Stall Micro Servo**: Metal-shaft micro anti-stall mechanism ensuring reliability under high fastening torque.
3. **Constant-Speed Motor + Electromagnetic Module**: Integrated constant-speed drive and electromagnetic attraction for reliable bit torque and screw retention.
4. **Precision Hex Bit**: Magnetically picks up industrial screws, aligns with target holes, and completes automated insertion and tightening.

---

### Real-Robot Demonstration Video

<video controls playsinline preload="metadata" poster="ur5_demo_poster.png" style="width:100%; border-radius:0.5rem; margin:1rem 0;">
  <source src="ur5_screw_assembly.mp4" type="video/mp4">
</video>

---

### Visual Guidance & Mechanical Design

![Screw Hole Visual Detection and Pose Guidance](vision_guidance.png)
*Vision-based screw hole detection and alignment guidance.*

![Custom Force-Controlled End-Effector CAD](end_effector_cad.png)
*Mechanical structure and component breakdown of the custom force-controlled screwing end-effector.*

![Custom End-Effector Hardware Prototype](end_effector_real.jpg)
*Fabricated and integrated end-effector prototype mounted on the UR5 arm.*
