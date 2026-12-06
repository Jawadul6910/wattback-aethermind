# ⚡ WattBack: Multimodal Factory Energy Intelligence
**Team Gigawatt** | **Aethermind 2026** | **Category 2.5: Industry & Enterprise Automation** | **UN SDG Target 7.3**

![Status: Round 1 Static Prototype](https://img.shields.io/badge/Status-Round_1_Static_Prototype-059669?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Track: Industry 4.0](https://img.shields.io/badge/Track-Industry_4.0-D97706?style=flat-square)

> **⚠️ Aethermind Round 1 Compliance Notice:** This repository currently contains the **Round 1 Static Prototype** and documentation. As per rules, no working backend calculations, database connections, or live API model calls are included prior to the December 11 build phase. 

## 1. Project Overview
WattBack is a zero-hardware digital AI energy auditor for Small and Medium Enterprises (SMEs) in Bangladesh. Mid-sized factories lose lakhs of taka to hidden electrical waste, but cannot afford expensive IoT smart-sensor networks or $500/day human auditors.

WattBack solves this by leveraging the messy, physical records factories already keep. Our architecture is built on three pillars to maximize Track 2.5 and SDG 7.3 impact:
*   **Multimodal AI Ingestion:** Extracts data from printed utility bills, photos of rusty machine nameplates (e.g., 45kW IE1 motors), and handwritten operator logbooks (e.g., "PFI tripped").
*   **Deterministic Logic Engine:** To prevent AI hallucinations, the AI never calculates money. Extracted JSON data is fed into a fixed Python engine that applies BERC June 2026 tariff rules to calculate exact equipment upgrade ROIs and power-factor penalties.
*   **SDG 7.3 Integrity:** We track true *Energy Intensity (kWh per unit of output)*, proving whether a factory physically saved energy or just shifted loads to cheaper off-peak hours.

## 2. Tech Stack
**Current Phase (Round 1: Nov 25 - Dec 5)**
*   **Frontend UI/UX:** HTML5, Tailwind CSS, JavaScript (Vanilla).
*   **Design Language:** Liquid Glass / Modernized Frutiger Aero (CSS-based frosted glass, multimodal workflow visualization).
*   **Documentation:** Markdown (see `docs/proposal.md` for the full business case and BERC tariff evidence).

**Round 2 Backend Sprint (Dec 11 - Dec 20)**
*   **Backend Framework:** Python (FastAPI) / Node.js.
*   **AI Vision Layer:** Multimodal extraction via Vision APIs (outputting strict structured JSON).
*   **Math Engine:** Python (`scipy` / standard math libraries) for deterministic BERC tariff logic and cross-document correlation.

## 3. Prototype Instructions
You do not need to install any dependencies, `npm` packages, or backend servers to evaluate the Round 1 prototype. 

1. Clone the repository:
   ```bash
   git clone https://github.com/Jawadul6910/wattback-aethermind.git
   cd wattback-aethermind
   ```
2. Open `index.html` directly in any modern browser to interact with the Round 1 static prototype.

---

## 4. Round 1 Deliverables

| Deliverable | Platform | Access Link |
| :--- | :--- | :--- |
| **Live Static Prototype** | GitHub Pages / Vercel | [Launch Interactive Demo](https://wattback-aethermind.vercel.app/) |
| **3-Minute Video Pitch** | YouTube | [Watch Pitch Video](https://youtu.be/n1N3pauza4k?feature=shared) |
| **Lean Canvas & Pitch Deck** | Google Drive (PDF) | [View Pitch Deck](https://drive.google.com/file/d/1JYe7GsEgR6arMaMCYJZOJvTEqNAwvqH-/view?fbclid=IwY2xjawWBK8pleHRuA2FlbQIxMQBwZG9mAXNydGMGYXBwX2lkDDM1MDY4NTUzMTcyOAABH3F5fgWDmHRevGOWH2jVu_Vzxz6CC8FqbqdMhZ9LI-XyvgSM_nOA7px_ToO__aem_sFYx93mUXnSm9Ne7AaBUIw) |

---

## 5. AI Tool Disclosure

In compliance with the **Aethermind 2026 Official Rulebook (Section 7.2)**, all AI tools used in preparing the Round 1 submission are disclosed below.

| Tool | Scope | Purpose |
| :--- | :--- | :--- |
| `<e.g., Gemini / Claude / ChatGPT>` | Code & Documentation | Assisted with frontend UI prototyping, bilingual (`EN` / `বাংলা`) copy refinement, and documentation formatting. 

