# WattBack — Round 1 Technical & Business Proposal

**Competition:** Aethermind 2026 · Track 2.5: Industry and Enterprise Automation · UN SDG Target 7.3  
**Team:** Gigawatt · Syed Muhtasim Abrar Sahosh · Jawadul Karim Khan · Aritra Roy · Nishat Tasnim Diba  
**Repository:** `github.com/Jawadul6910/wattback-aethermind` (Created Dec 4, 2026 · MIT License)  
**Version:** Round 1 Submission, December 2026

> **Scope & Compliance Notice.** This repository contains **documentation and static frontend mockups only** prior to the December 11, 2026 (12:00 PM) build start. No functional tariff calculation code, database schemas, API connections, or live AI models are included in Round 1. Every figure below carries an explicit evidence status: **Verified** (confirmed from primary sources or arithmetic verification), **Secondary** (unofficial summary, cross-checked against BERC June 2026 orders), or **Synthetic Demo** (explicitly labeled synthetic test fixture).

---

## 1. Executive Summary

WattBack screens a factory’s monthly electricity bills, handwritten generator records, and photos of physical equipment nameplates to show possibly avoidable costs in taka, backed by exact physical evidence. A Multimodal Vision AI reads the messy, unstructured documents and spots unusual physical and behavioral patterns; fixed, explainable formulas calculate the money and ROI. Every finding is labeled *"possibly avoidable"*—never *"certified saving"*—until confirmed by a factory electrical engineer or SREDA-accredited energy auditor.

WattBack is **not** a statutory energy audit, requires **zero hardware installation**, and never asks for utility account passwords.

| Dimension | Round 1 Scope & Choice |
| --- | --- |
| **Primary User** | Factory accounts or maintenance manager |
| **Economic Payer** | Factory owner / managing director |
| **MVP Target** | Single tariff category per factory, up to 12 months of bills, generator fuel logs, and sample motor nameplates |
| **Out of Scope** | Physical IoT sensors, machine control, solar EPC design, gas pipeline metering |
| **Pricing Hypothesis** | Free initial bill screening, followed by a monthly SaaS subscription **or** 20% of verified first-year savings + auditor referral fees |
| **SDG Alignment** | UN SDG Target 7.3 (energy efficiency), tracked via **kWh per unit of output** |

---

## 2. The Problem & The Evidence

**Macro Tariff Shock (June 2026).** Effective from the June 2026 billing cycle, the Bangladesh Energy Regulatory Commission (BERC) raised retail electricity tariffs across the board by a weighted average of **16.68%** (raising the average retail rate from Tk 9.11 to Tk 10.63/kWh) (**Verified:** BERC June 2026 Retail Tariff Notification; Financial Express). Higher unit rates amplify every billing error, peak-hour penalty, and low power-factor surcharge.

**The Physical Disconnect.** Factories run on aging machinery (e.g., IE1/IE2 motors) and human operations (handwritten shift logs). Connecting physical equipment degradation or operational trips to financial penalties currently requires expensive on-site audits or IoT sensor networks. 

**Why Photos and Documents Are the Right Wedge.** Bills, logbooks, and motor nameplates are physical data every factory already has. Screening this data requires zero capital expenditure (CAPEX), zero factory downtime, and zero hardware maintenance. A first screening can be done in minutes using only a smartphone camera.

**The SME Audit Gap.** Large factories can afford certified audits and sensor systems. Small and medium factories (SMEs) usually cannot, so a billing penalty or aging motor waste goes unnoticed. 

---

## 3. Target Customer, Payer & Market Gap

| Stakeholder | Role | Motivation |
| --- | --- | --- |
| **Accounts / Maintenance Manager** | Day-to-day user | Uploads photos/files; answers to ownership for overhead spikes |
| **Factory Owner** | Economic buyer | Captures direct net-profit recovery from eliminated utility penalties |
| **Electrical Engineer / Certified Auditor** | Technical verifier | Confirms diagnostic anomalies before executing CAPEX action (e.g., motor upgrade) |
| **Auditor Firms & Industry Associations** | Distribution channel | Referral partners receiving pre-qualified SME leads |

**Market size.** Under Bangladesh’s energy conservation framework, SREDA mandates accredited energy audits for ~150–200 large **"Designated Consumer"** corporations (**Verified:** Business Post; SREDA). WattBack targets the much larger pool of Small and Medium Enterprises (SMEs) outside that group who lack in-house auditors. Industry’s share of grid electricity is approx. 34% to 45% (World Bank; IEEJ).

---

## 4. The Solution

**Core Value Proposition:** Upload up to 12 months of electricity bills, equipment nameplate photos, and handwritten generator logs; review what the Vision AI extracted, and get an automated root-cause and ROI report of possibly avoidable costs, each with physical evidence.

**Five MVP Checks**
1. **Bill Arithmetic & PF Verification:** Recomputes active/reactive energy totals, Power Factor, and 5% VAT.
2. **Logbook Detective (Root-Cause NLP):** Correlates the date of a low power factor penalty on the bill with handwritten maintenance trips in the logbook (e.g., "Capacitor relay tripped").
3. **Nameplate-to-ROI Engine:** Calculates whether replacing an aging motor (scanned via nameplate) with a modern IE3 equivalent yields a viable payback period based on extracted kW and BERC off-peak tariffs.
4. **Time-of-Use (ToU) Peak Exposure:** Quantifies peak-hour unit share and peak/off-peak price spread to identify load-shifting opportunities.
5. **Energy Intensity Anomaly (SDG 7.3):** Flags unexplained jumps in electricity per unit produced (`kWh / unit of output`).

---

## 5. Tariff & Regulatory Basis

Rates reflect Bangladesh’s retail tariff framework (updated June 2026 via BERC Retail Tariff Notifications dated `03/06/2026` and `04/06/2026`). Every rule is version-stamped inside WattBack.

| Rule / Parameter | Value | Status | Reference Basis |
| --- | --- | --- | --- |
| **June 2026 Retail Revision** | Average +16.68% retail hike | **Verified** | BERC Notification (June 2026); Financial Express |
| **Peak vs. Off-Peak Window** | Peak: `5:00 PM – 11:00 PM` · Off-Peak: `11:00 PM – 5:00 PM` | **Verified** | BERC Retail Terms & Conditions (`03/06/2026`) |
| **MT-3 / HT-3 (11/33 kV Industry)** | Reported 33 kV avg `Tk 12.75/kWh`; Peak `Tk 15.93` / Off-peak `Tk 11.47` | **Secondary** | Energy Bangla; BERC June 2026 Schedule (`ebill.info.bd`) |
| **BERC Power Factor Rule** | Minimum `0.95` PF; `0.75%` surcharge on energy charge per `0.01` drop below `0.95` | **Verified** | BERC Retail Tariff Terms & Conditions |
| **Statutory VAT** | `5%` on subtotal (net energy, demand, surcharge, and meter rent) | **Verified** | BERC Schedule |

---

## 6. Worked Examples (Illustrative Only)

**Example A — Logbook Root-Cause (PF Surcharge):**  
At power factor 0.90, the drop below 0.95 is five steps of 0.01. Five steps × 0.75% = 3.75%. On an energy charge of ৳10 lakh, the surcharge is **৳37,500/month**. WattBack AI reads the operator's handwritten logbook for the same month, finds *"Capacitor relay tripped on 14th,"* and correlates the physical event directly to the financial penalty.

**Example B — Nameplate-to-ROI Engine:**  
The user photographs a motor nameplate (45 kW, built 2008). Deterministic physics formulas calculate that upgrading this age-derated IE1 motor to an IE3 equivalent saves 2.44 kW per hour. Across 540 off-peak hours (11pm-5pm) at ৳12.75/kWh, the factory avoids **৳17,167/month**. Payback on a ৳3.5 lakh motor is **20.4 months**.

**Example C — Business Model Viability:**  
20% of Example A's ৳37,500 monthly penalty recovery is **৳7,500/month**. This proves the recurring monthly SaaS fee or shared-savings option is highly viable for SMEs.

---

## 7. Competitive Landscape

| Alternative | Mechanism | Limitation | WattBack Advantage |
| --- | --- | --- | --- |
| **Aqualink (Sensometer)** | Industrial IoT meter hardware + telemetry | High upfront CAPEX & installation downtime | Zero hardware; screens physical tags via smartphone photos in minutes |
| **SREDA-Accredited Auditors** | On-site engineering energy audits | Focused on ~150–200 large Designated Consumers | Affordable pre-screening wedge; refers verified leads *to* auditors |
| **IFC PaCT Portal** | Resource-efficiency program for RMG | Limited to ~132 enrolled export garment plants | Self-serve for non-RMG SMEs (plastics, cold storage, rice mills) |
| **Manual Excel / Accounts** | Human entry of bottom-line bill totals | Rarely audits PF formulas or operational drift | Instant multimodal verification with rule citations |

---

## 8. Guardrailed System Architecture

**Core Principle:** *AI reads the messy physical world; deterministic formulas do the financial math; humans confirm.*

```text
[1. Upload Bill PDF + Motor Nameplate Photo + Handwritten Logbook Photo]
                                  │
                                  ▼
[2. Multimodal Vision AI Extraction (Extracts kW, Dates, Text, Values)]
                                  │
                                  ▼
[3. Human-in-the-Loop Triage (Auto-accepts high-confidence; flags anomalies)]
                                  │
                                  ▼
[4. Version-Dated Tariff Rule Selection (BERC June 2026)]
                                  │
                                  ▼
[5. Deterministic Math Engine (Zero LLM Math - Computes ROI & Tariffs)]
                                  │
                                  ▼
[6. Evidence Report & Certified Auditor Referral Brief]
```

---

## 9. AI Use and Accuracy Testing

**Where AI is used:**
*   Reading bills, physical equipment nameplates, and handwritten logs (Vision API).
*   Correlating dates and semantic text (e.g., "PFI trip" = power factor drop).
*   Writing the plain-language explanation of findings.

**Where AI is not used:**
*   Any taka figure or physics calculation. Those come from hard-coded deterministic formulas to prevent hallucinations.

**How we test it (Dec 11-20 Build Sprint):**
1.  **Extraction:** Compare Vision AI output against hand-checked logbooks/nameplates field by field.
2.  **Formulas:** Check BERC/ROI rules against hand-calculated cases (reviewed by an electrical engineering team member).
3.  **Failure handling:** Missing/unreadable nameplate values yield "needs review", not an AI guess.

*(Note: Every AI tool, data tool, and outside API used will be declared in the repository README as per competition rules).*

---

## 10. SDG Target 7.3 and Impact Measurement

**Target:** By 2030, double the global rate of improvement in energy efficiency. 
**Indicator we track:** kWh per unit of output.

**Anti-Greenwashing Mechanism:** Moving machinery to off-peak night hours saves money but does not reduce energy consumption. Our impact claim strictly separates tariff-shifting from true physical energy reductions (like upgrading an IE1 motor to an IE3 motor). We report findings in both taka and in `kWh per unit of output`, ensuring honest SDG 7.3 reporting.

---

## 11. Build Workflow and Timeline

**Round 1 - December 3 to 5 (Static Prototype Only)**
*   Create repository, draft deck, build static Vercel prototype. 
*   Record 3-minute video; submit all links before Dec 5, 2:00 PM deadline.

**Build Phase - December 11 (after 12:00 PM) to Dec 20**
*   **Dec 11-13:** Connect Multimodal intake (Vision API) & build Triage UI logic.
*   **Dec 14-16:** Code deterministic BERC & ROI math layer; finalize Evidence Report.
*   **Dec 17-18:** Accuracy & Error testing.
*   **Dec 19-20:** Polish & Rehearsal. Demo fits 8 minutes.

**Demo Day - December 21**
*   10:00-12:30 final integration. 2:00 PM absolute code freeze. Present live.

---

## 12. Rule Compliance Checklist (Round 1)
*   [x] 2-4 current undergraduates (at least one in STEM), each on only one team.
*   [x] No organizer, volunteer, judge or sponsor on the team.
*   [x] Repository created on or after November 25.
*   [x] **Before December 11, 12:00 PM:** Only static frontend and documentation present.
*   [x] No working calculations, database design, API connection or AI model included before Dec 11.
*   [x] Open-source license (MIT) included.
