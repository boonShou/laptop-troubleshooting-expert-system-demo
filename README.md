# Laptop Troubleshooting Expert System — Live Demo & Showcase

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-00C7B7?style=for-the-badge&logo=vercel&logoColor=white)](https://laptop-troubleshooting-kbs.vercel.app)
[![Engine](https://img.shields.io/badge/Inference%20Engine-CLIPS%20(clipspy)-0F766E?style=for-the-badge)](https://laptop-troubleshooting-kbs.vercel.app/knowledge-base)
[![Framework](https://img.shields.io/badge/Web%20App-Flask%20%2B%20Python-1E293B?style=for-the-badge&logo=flask&logoColor=white)](https://laptop-troubleshooting-kbs.vercel.app)

> **Try the Live Application:** **[https://laptop-troubleshooting-kbs.vercel.app](https://laptop-troubleshooting-kbs.vercel.app)**

> **Note:** This repository is a **public showcase & live demo portal** created for portfolio viewing. The full application source code and CLIPS knowledge base files are maintained in a private repository.

---

## Overview

The **Laptop Troubleshooting Expert System** is a Knowledge-Based System (KBS) built for **BAXI2213 Knowledge Based System** at **Universiti Teknikal Malaysia Melaka (UTeM)**.

It diagnoses laptop hardware and Windows software issues using a genuine **CLIPS (`clipspy`) forward-chaining rule engine** — not hardcoded `if/else` trees and not an external LLM API. Every follow-up question, derived symptom, conflict check, urgent safety escalation, and diagnostic conclusion is inferred transparently inside an isolated CLIPS environment per evaluation.

---

## Live Preview

### Home & Category Selection
![Home Page Preview](assets/home-preview.png)

### Adaptive Diagnosis Result & Explainable Reasoning
![Diagnosis Result Preview](assets/result-preview.png)

---

## Key Capabilities

- **True Forward-Chaining Inference (CLIPS):** Executes rule firing with salience layers, pattern matching, named variables, wildcards, logical operators, and multi-step symptom derivation.
- **Adaptive One-Question-at-a-Time Flow:** Dynamically selects only the relevant next diagnostic question based on asserted facts, with safe Back/Edit branch invalidation.
- **Safety-First Hazard Escalation:** Immediately detects critical physical hazards (smoke, burning smell, electrical sparks, swollen battery, cracked leaking LCD, liquid spills) and prioritizes urgent safety guidance.
- **Honest Uncertainty & Conflict Handling:** Properly handles *"Not Sure"* (`unknown`) answers without treating them as `"no"`, detects conflicting symptom patterns, and surfaces co-occurring causes.
- **Transparent Rule Trace & Knowledge Base Explorer:** Users can inspect fired CLIPS rules, working-memory facts, deftemplates, and deffacts directly inside the web interface.

---

## Knowledge Base Summary

| Metric | Count |
| :--- | ---: |
| **Supported Troubleshooting Categories** | **12** |
| **Domain Diagnostic Rules** | **54** |
| **Evidence-Handling Fallback Rules** | **2** |
| **Adaptive Question-Routing Rules** | **53** |
| **Symptom Derivation / Conflict / Synthesis Rules** | **24** |
| **Total CLIPS `defrule` Constructs** | **133** |
| **User-Defined `deftemplate` Schemas** | **11** |
| **Interactive Diagnostic Questions** | **52** |

---

## Supported Troubleshooting Categories

| # | Category | Focus Area |
| :-: | :--- | :--- |
| 1 | **Power Failure** | Dead laptop, power rail faults, blinking LEDs, adapter & hard reset checks |
| 2 | **Black Screen / Display** | Backlight failure, external monitor checks, GPU/panel isolation |
| 3 | **Battery & Charging** | Not charging, rapid drain, battery wear, swollen battery hazard |
| 4 | **Overheating & Fan** | Thermal throttling, fan failure, blocked vents, grinding bearings |
| 5 | **Slow Performance** | Disk bottleneck, high memory/CPU usage, startup overload, thermal lag |
| 6 | **Wi-Fi & Network** | Adapter failure, DNS/router isolation, driver & Airplane mode issues |
| 7 | **Audio & Sound** | Output device mismatch, driver/service faults, hardware speaker/jack issues |
| 8 | **Keyboard & Touchpad** | Unresponsive keys, stuck keys, disabled touchpad, driver vs hardware faults |
| 9 | **Windows Startup** | Boot loops, Automatic Repair, missing boot device, OS corruption |
| 10 | **Unexpected Shutdown** | Thermal trip, power loss, unstable power delivery, sudden restarts |
| 11 | **Application Crashes** | Specific app vs system-wide crashes, memory/GPU driver instability |
| 12 | **Blue Screen (BSOD)** | Stop codes, driver conflicts, RAM/storage hardware faults |

---

## High-Level Architecture

```mermaid
flowchart LR
    U["User Browser"] --> F["Flask Web Interface"]
    F --> V["Allowlist Validation & Session State"]
    V --> C["Isolated CLIPS Environment"]
    C --> R["133 Forward-Chaining Rules & Salience Layers"]
    R --> T["Diagnostic Conclusion & Firing Trace"]
    T --> U
```

---

## Tech Stack

- **Inference Engine:** CLIPS (`clipspy`)
- **Backend:** Python + Flask
- **Frontend:** Responsive HTML5, CSS3, Vanilla JS, Custom Local SVG Graphics
- **Deployment:** Vercel Serverless Python Runtime

---

## Authors

Computer Science (Artificial Intelligence) Students — Universiti Teknikal Malaysia Melaka (UTeM)

- **BOON SHOUNG A/L KOK HOE** — [@boonShou](https://github.com/boonShou)
- **KHOR SOON KEAT** — [@soonkeat4762-star](https://github.com/soonkeat4762-star)
