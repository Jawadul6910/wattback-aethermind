[[# ⚡ WattBack: Multimodal Factory Energy Intelligence
**Team Gigawatt** | **Aethermind 2026** | **Category 2.5: Industry & Enterprise Automation** | **UN SDG Target 7.3**

![Status: Round 1 Static Prototype](https://img.shields.io/badge/Status-Round_1_Static_Prototype-059669?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Track: Industry 4.0](https://img.shields.io/badge/Track-Industry_4.0-D97706?style=flat-square)

WattBack is a zero-hardware digital AI energy auditor that stops factories from bleeding money on hidden electricity waste. 

Mid-sized factories (SMEs) cannot afford expensive IoT smart-sensor networks or $500/day human auditors to track their power efficiency. WattBack solves this by using the messy, fragmented records factories already keep. By feeding our multimodal AI pipeline a photo of a utility bill, a picture of a rusty machine nameplate, and a worker's handwritten diary, the system acts as a digital detective—instantly finding the root causes of electrical waste and calculating the exact Return on Investment (ROI) for equipment upgrades.

### ⚠️ Aethermind Round 1 Compliance Notice
> **This repository currently contains the Round 1 Static Prototype.** 
> As per Aethermind 2026 rules, no working backend calculations, database connections, or live API model calls are included in this commit prior to the December 11 build phase. The `index.html` file demonstrates the complete UX, workflow, and data architecture using static sample data.

---

## 🧠 Core Architecture: How It Works

We operate on a strict design principle: **AI reads the messy physical world, hardcoded formulas do the financial math, and humans confirm the findings.**

### 1. Multimodal Ingestion (The Eyes)
Instead of relying on clean digital data, WattBack ingests the physical reality of the factory floor:
*   **Utility Bills (PDF/Photos):** Extracts peak/off-peak usage, power factor penalties, and BERC tariff rates.
*   **Equipment Nameplates (Photos):** Extracts kW ratings, efficiency classes (e.g., IE1), and manufacturing years from dirty, rusted metal tags on motors and compressors.
*   **Operator Logbooks (Photos):** Uses Vision/NLP to transcribe messy, handwritten maintenance diaries (e.g., "PFI Tripped at 2 PM").

### 2. Deterministic Logic Engine (The Guardrails)
To prevent AI hallucinations, the AI never calculates money. The extracted JSON data is passed to a strict, hardcoded Python logic engine that applies **BERC June 2026 Tariff Rules**. 
*   **Nameplate-to-ROI:** Calculates exactly how many months it will take for a new IE3 motor to pay for itself based on the extracted specs of the old motor and the factory's specific off-peak tariff.
*   **Logbook Detective:** Correlates the date of a power factor penalty on the bill with the exact date a worker scribbled a capacitor fault in their logbook.

### 3. Human-in-the-Loop Triage
Factory managers do not want to click "Approve" 50 times. High-confidence data is auto-accepted. Humans are only required to review low-confidence extractions or flagged anomalies before the system generates a verified **Auditor Referral Brief**.

---

## 🌍 UN SDG Target 7.3 Impact
A lower electricity bill does not always mean a factory became more efficient. If a factory shifts its heavy machinery to "off-peak" night hours, their bill goes down, but they used the exact same amount of energy. 

WattBack explicitly tracks **Energy Intensity (kWh per unit of output)**. By cross-referencing utility consumption with factory production output, our tracking dashboard separates financial tariff shifts from genuine, physical energy efficiency improvements, ensuring honest reporting for SDG 7.3.

---

## 🛠️ Tech Stack & Dec 11-20 Build Plan

**Current Phase (Round 1: Nov 25 - Dec 5)**
*   **Frontend UI/UX:** HTML5, Tailwind CSS, JavaScript (Vanilla), Lucide Icons.
*   **Design Language:** Liquid Glass / Modernized Frutiger Aero (CSS-based frosted glass, multimodal workflow visualization).

**Round 2 Backend Sprint (Dec 11 - Dec 20)**
*   **Backend Framework:** Python (FastAPI) / Node.js
*   **AI Vision Layer:** OpenAI `gpt-4o` or Anthropic `claude-3.5-sonnet` (Vision APIs utilizing strict Structured JSON Output).
*   **Math Engine:** Python `scipy` and standard deterministic math libraries for BERC tariff logic and ROI computation.

---

## 🚀 Running the Prototype

You do not need to install any dependencies, `npm` packages, or backend servers to evaluate the Round 1 prototype. 

1. Clone the repository:
   ```bash
   git clone [https://github.com/Jawadul6910/wattback-aethermind.git](https://github.com/Jawadul6910/wattback-aethermind.git)
](https://wattback-aethermind.vercel.app/)](https://wattback-aethermind.vercel.app/)
