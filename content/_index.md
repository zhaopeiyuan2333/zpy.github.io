---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2026-12-10
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: View Full CV & Experience
        url: experience/
      headings:
        about: 'About Me'
        education: 'Education'
        interests: 'Research Interests'
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: markdown
    content:
      title: '🤖 Research Focus'
      subtitle: 'From Frontier VLA Algorithms & Sim-to-Real Transfer to Real-World Industrial Manipulation'
      text: |-
        I am a Master's candidate in Control Engineering at **Beijing Information Science and Technology University (BISTU)**, jointly trained at the **State Key Laboratory of Intelligent Technology and Systems, Tsinghua University** under the supervision of **Prof. Fuchun Sun**.

        My research centers on **Embodied AI**, **Multimodal Vision-Language-Action (VLA) real-robot systems**, **6-DoF industrial grasping**, and **Sim-to-Real dexterous manipulation**. I have built end-to-end robotics pipelines spanning VLA fine-tuning and inference optimization (π0, π0.5, ACT, SmolVLA, GR00T, Kai0), parallel RL in Isaac Sim / MuJoCo, and full-stack hardware deployment across 10+ collaborative arms, dexterous hands, and mobile manipulators.

        I am actively seeking Ph.D. opportunities in Embodied AI and Robotics. Feel free to reach out via email at [zhaopeiyuan1129@163.com](mailto:zhaopeiyuan1129@163.com).
    design:
      columns: '1'

  - block: collection
    id: projects
    content:
      title: Selected Projects & Real-Robot Demos
      text: Click any project card below to view detailed technical architecture, experimental metrics, and real-robot demonstration videos.
      count: 10
      filters:
        folders:
          - projects
    design:
      view: article-grid
      fill_image: false
      columns: 2
      show_date: false
      show_read_time: false

  - block: collection
    id: papers
    content:
      title: Selected Publications
      text: ''
      filters:
        folders:
          - publications
    design:
      view: citation

  - block: markdown
    id: research-plan
    content:
      title: '🔬 Future Research Plan'
      subtitle: 'Toward Safe, Precise, and Cognitively Capable Industrial Embodied AI'
      text: |-
        To address the three core challenges of **Safety**, **Precision**, and **Cognition** in complex industrial manipulation, my doctoral research plan advances three tightly coupled directions:

        1. **Industrial End-Effector Safety & Collision Protection (π0.5 Action Constraints)**  
           *Challenge:* High-speed, close-proximity end-to-end VLA execution in unstructured industrial cells faces collision risks and safety-boundary violations.  
           *Approach:* Design a real-time geometric and kinematic safety verification layer on top of π0.5 action chunk outputs to enforce collision-free, dynamically feasible trajectories on real robots.

        2. **VLA Adaptation for Industrial Precision Assembly (SmolVLA Perception & Action)**  
           *Challenge:* Lightweight VLA models struggle with fine-grained visual perception and cross-task generalization in sub-millimeter micro-assembly.  
           *Approach:* Tailor the SmolVLA architecture with process-aware fine-grained multimodal encoders and precision action heads while preserving real-time inference rates.

        3. **Robotic Skill Cognition & Long-Horizon Task Reasoning (JEV Pipeline Enhancement)**  
           *Challenge:* End-to-end visuomotor policies lack causal reasoning and structured task decomposition for complex multi-step industrial workflows.  
           *Approach:* Enhance the JEV reasoning pipeline for semantic skill understanding, sub-task decomposition, and causal verification, closing the loop between high-level cognitive planning and low-level VLA execution.
    design:
      columns: '1'
---
