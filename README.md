<h1 align="center">
Vision-Language-Model Enabled Robotic Failure Prediction and Proactive Explanations for Failures
</h1>

<p align="center">
<strong>Master's Thesis in Computer Science</strong><br>
Uppsala University | KTH Royal Institute of Technology<br>
Zixuan He · October 2026
</p>

<p align="center">
<img src="https://img.shields.io/badge/Human--Robot_Interaction-blue"/>
<img src="https://img.shields.io/badge/Explainable_AI-blue"/>
<img src="https://img.shields.io/badge/Multimodal_AI-green"/>
<img src="https://img.shields.io/badge/LLM-green"/>
<img src="https://img.shields.io/badge/VLM-green"/>
</p>
<p align="center">
  <a href="https://urn.kb.se/resolve?urn=urn:nbn:se:uu:diva-602535">
    <img src="https://img.shields.io/badge/Thesis-Read_on_DiVA-blue?style=for-the-badge"/>
  </a>
</p>
<p align="center">
  <img src="system-overview.png" width="800" alt="Overall robotic failure handling framework"/>
</p>

<p align="center">
  <em>Overview of the robotic failure handling and explanation framework.</em>
</p>

## Overview

This research investigates how robots can anticipate potential failures, communicate them proactively, and provide context-aware explanations to support human-assisted recovery.

A unified failure communication framework was developed by integrating action-specific failure prediction, VLM-based perception, LLM-based explanation generation, interactive clarification, and visual recovery verification.

The framework was implemented on a ROS-based Baxter robot for collaborative pick, carry, and place tasks.

## Research Questions

- How do proactive and reactive failure communication strategies compare during repeated human-robot interaction?
- How does varying explanation detail compare with consistently detailed explanations in proactive communication?
- How do these explanation strategies compare in reactive communication?

## System Overview

<p align="center">
  <img src="human-robot-collaboration.png" width="800" alt="Human-Robot Collaboration"/>
</p>

<p align="center">
  <em>Proactive and reactive failure communication during collaborative pick, carry, and place tasks.</em>
</p>

The framework consists of six main components:

| Module | Function |
|---|---|
| Failure Prediction | Action-specific assessment of potential failures |
| Failure Detection | VLM-based visual monitoring |
| Explanation Generation | Context-aware LLM-based explanations |
| Interactive Clarification | User intent recognition and follow-up question answering |
| Resolution Verification | VLM-based verification of corrective actions |
| Recovery Management | Closed-loop human-robot interaction |

<p align="center">
  <img src="communication.png" width="800" alt="Failure Communication Framework"/>
</p>

<p align="center">
  <em>Architecture of the interactive failure communication and recovery module.</em>
</p>

## My Contributions

- Designed and implemented VLM-based scene understanding components.
- Developed proactive failure communication components.
- Integrated perception and communication modules into a unified recovery framework.
- Conducted data collection and quantitative analysis.
- Contributed to participant recruitment and user study execution in collaboration with my supervisor.

## User Study

The system was evaluated through a repeated-interaction human-robot collaboration study.

- **24 participants recruited**
- **22 participants included in the final analysis**
- **4 experimental conditions**
- **3 robot action types:** Pick, Carry, and Place

The study compared proactive and reactive communication under fixed-high and varying explanation strategies.

During the user study, a Wizard-of-Oz operator made the final decisions on recovery initiation and completion.

## Technologies & Research Methods

<img src="https://skillicons.dev/icons?i=python,ros,opencv" />

- Large Language Models (LLMs)
- Vision-Language Models (VLMs)
- Multimodal Perception
- Speech Recognition and Language Interaction
- Human-in-the-loop Recovery
- Human-Robot Interaction Studies
- Quantitative and Statistical Analysis

## Thesis & Publication

- **Author:** Zixuan He
- **Supervisor:** Dr. Parag Khanna
- **Degree:** Master's Programme in Computer Science
- **University:** Uppsala University
- **Research conducted at:** KTH Royal Institute of Technology
- **Year:** 2026

A journal manuscript based on this research is in preparation.

## Code Availability

This repository serves as a research project showcase.

The full source code, experimental data, and unpublished research results are not publicly available at this stage.
