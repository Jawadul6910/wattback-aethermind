# WattBack — Round 1 Technical & Business Proposal

**Competition:** Aethermind 2026 · Track 2.5: Industry and Enterprise Automation · UN SDG Target 7.3  
**Team:** Gigawatt · [REPLACE: Member 1] · [REPLACE: Member 2] · [REPLACE: Member 3] · [REPLACE: Member 4]  
**Repository:** `github.com/Jawadul6910/wattback-aethermind` (Created Dec 4, 2026 · MIT License)  
**Version:** Round 1 Submission, December 2026

> **Scope & Compliance Notice.** This repository contains **documentation and static frontend mockups only** prior to the December 11, 2026 (12:00 PM) build start. No functional tariff calculation code, database schemas, API connections, or live AI models are included in Round 1. Every figure below carries an explicit evidence status: **Verified** (confirmed from primary sources or arithmetic verification), **Secondary** (unofficial summary, cross-checked against BERC June 2026 orders), or **Synthetic Demo** (explicitly labeled synthetic test fixture in `docs/synthetic_industrial_bill_DEMO.pdf`).

---

## 1. Executive Summary

WattBack screens a factory’s monthly electricity bills and backup generator fuel logs to flag **possibly avoidable costs in taka, backed by line-by-line bill evidence**. AI extracts bilingual (Bangla/English) text from uploaded documents and detects unusual consumption patterns, while fixed, version-dated tariff formulas calculate every taka figure. Every finding is labeled *"possibly avoidable"*—never *"certified saving"*—until confirmed by a factory electrical engineer or SREDA-accredited energy auditor.

WattBack is **not** a statutory energy audit, requires **zero hardware installation**, and never asks for utility account passwords.

| Dimension | Round 1 Scope & Choice |
| --- | --- |
| **Primary User** | Factory accounts or maintenance manager |
| **Economic Payer** | Factory owner / managing director |
| **MVP Target** | Single tariff category per factory (`LT-C1` Small Industry or `11 kV MT-3` Medium Industry), up to 12 months of bills, and 1 generator fuel log |
| **Out of Scope** | Physical IoT sensors, machine control, solar EPC design, gas pipeline metering |
| **Pricing Hypothesis** | Free initial bill screening, followed by a monthly SaaS subscription **or** 20% of verified first-year savings + auditor referral fees |
| **SDG Alignment** | UN SDG Target 7.3 (energy efficiency), tracked via **kWh per unit of output** |

---

## 2. The Problem & Demonstration Bill Evidence

**Macro Tariff Shock (June 2026).** Effective from the June 2026 billing cycle, the Bangladesh Energy Regulatory Commission (BERC) raised retail electricity tariffs across the board by a weighted average of **16.68%** (raising the average retail rate from Tk 9.11 to Tk 10.63/kWh), alongside wholesale (+19.85%) and transmission (+23.96%) adjustments (**Verified:** BERC June 2026 Retail Tariff Notification; Financial Express; IDLC Research). Higher unit rates amplify every billing error, peak-hour penalty, and low power-factor surcharge.

**High Backup Generation Cost.** Frequent grid interruptions force SMEs onto captive backup generators. Captive natural gas generation costs roughly **Tk 10.75/kWh** (at Tk 40/m³ and 40% efficiency; **Verified:** IEEFA), while High-Speed Diesel (HSD) backup generation costs **3 to 4 times more per kWh** than grid electricity—making generator fuel-efficiency drift (kWh per litre) a major hidden cost.

**Why Bills Are the Right Wedge.** Every factory already holds monthly utility bills on file. Screening bills requires zero capital expenditure (CAPEX), zero factory downtime, and zero hardware maintenance.

**Round 1 Synthetic Demonstration Bill (`docs/synthetic_industrial_bill_DEMO.pdf`).** Because customer utility bills contain sensitive account identifiers and require written owner permission before public distribution, our Round 1 prototype and repository use an explicitly labeled synthetic knitwear factory test bill (`DEMO-BILL-2611-000001`, *Padma Knit Composites Ltd. (Demonstration)*, October 2026 billing cycle, `11 kV` medium-voltage supply) whose internal arithmetic is 100% verified:
* **Connection & Demand:** `1,000 kW / 1,000 kVA` Sanctioned Load · `812 kVA` Recorded/Billable Maximum Demand (`BDT 227,360.00` at illustrative `BDT 280/kVA`).
* **Energy & Reactive Registers:** `69,550 kWh` Peak (`30.2%` @ `BDT 14.20/kWh` = `BDT 987,610.00`) + `160,600 kWh` Off-Peak (`69.8%` @ `BDT 10.80/kWh` = `BDT 1,734,480.00`) = `230,150 kWh` total active energy (`BDT 2,722,090.00`) and `124,235 kVARh` reactive energy.
* **Derived Power Factor & Penalty:** `PF = 230,150 / √(230,150² + 124,235²) = 0.880` lagging. On the synthetic bill's illustrative test schedule (`0.90` threshold, flat `2.00%` adjustment), this incurs **BDT 54,441.80/month** (**BDT 6,53,301.60/year** before 5% VAT), bringing the total payable bill to **BDT 3,154,611.39**.

*(Note: Collecting a real, permitted SME factory bill and conducting a live factory owner interview is scheduled as our first Round 2 milestone once the December 11 build phase opens.)*

---

## 3. Target Customer, Payer & Market Gap

| Stakeholder | Role | Motivation |
| --- | --- | --- |
| **Accounts / Maintenance Manager** | Day-to-day user | Receives monthly utility bills and answers to ownership for overhead spikes |
| **Factory Owner** | Economic buyer | Captures direct net-profit recovery from eliminated utility penalties |
| **Electrical Engineer / Certified Auditor** | Technical verifier | Confirms findings on-site and executes fixes (e.g., APFC capacitor bank installation) |
| **Auditor Firms & Industry Associations** | Distribution channel | Referral partners receiving pre-qualified SME leads |

**The SME Audit Gap.** Under Bangladesh’s energy conservation framework, SREDA mandates accredited energy audits for ~150–200 large **"Designated Consumer"** corporations across RMG, textiles, jute, and cement (**Verified:** Business Post; SREDA). Thousands of Small and Medium Enterprises (knitwear, cold storage, rice/flour mills, plastics, packaging, light engineering) sit below that mandatory threshold, lack in-house energy engineers, and cannot afford expensive IoT hardware—leaving avoidable BERC penalties undetected.

---

## 4. The Solution

**Core Value Proposition:** Upload up to 12 months of electricity bills and generator fuel logs, confirm the extracted figures side-by-side against the bill image, and receive an auditable report of possibly avoidable costs in taka with exact rule citations.

**Six MVP Checks**
1. **Bill Arithmetic & PF Derivation Verification:** Recomputes active/reactive energy totals, Power Factor (`kW / √(kW² + kVAR²)`), demand charges, surcharges, and 5% VAT.
2. **Power Factor (PF) Surcharge Check:** Calculates exact taka losses whenever average PF drops below the active tariff threshold (`0.95` under BERC rules; `0.90` on the `MV-IND-DEMO` test profile).
3. **Time-of-Use (ToU) Peak Exposure:** Quantifies peak-hour (`5:00 PM–11:00 PM`) unit share (`30.2%` on the demo bill) and peak/off-peak price spread.
4. **Sanctioned Load vs. Maximum Demand Gap:** Compares recorded peak demand (`812 kVA`) against sanctioned capacity (`1,000 kVA`) to flag overage penalties or under-utilization.
5. **Energy Intensity Anomaly (`kWh / unit of output`):** Flags unexplained jumps in electricity per unit produced.
6. **Generator Fuel Drift (`kWh / litre`):** Flags declining backup generator efficiency across monthly diesel/gas logs.

---

## 5. Tariff & Regulatory Basis (BERC Schedule vs. Demo Fixture)

Rates reflect Bangladesh’s retail tariff framework (updated June 2026 via BERC Retail Tariff Notifications dated `03/06/2026` and `04/06/2026`). Every rule is version-stamped inside WattBack so the system clearly distinguishes illustrative test schedules from codified BERC orders.

| Rule / Parameter | Value | Status | Reference Basis |
| --- | --- | --- | --- |
| **June 2026 Retail Revision** | Average +16.68% retail hike (effective June 2026 cycle) | **Verified** | BERC Notification (June 2026); Financial Express |
| **Peak vs. Off-Peak Window** | Peak: `5:00 PM – 11:00 PM` · Off-Peak: `11:00 PM – 5:00 PM` | **Verified** | BERC Retail Terms & Conditions (`03/06/2026`) |
| **LT-C1 (Small Industry, 400V)** | Peak: `Tk 15.27/kWh` · Off-Peak: `Tk 11.45/kWh` · Demand: `Tk 48/kVA` | **Secondary** | BERC June 2026 Retail Schedule (`ebill.info.bd`) |
| **MT-3 / HT-3 (11 kV / 33 kV Industry)** | Reported 33 kV avg `Tk 12.75/kWh`; ToU Peak/Off-Peak split; Demand `Tk 84–90/kVA` | **Secondary** | Energy Bangla; BERC June 2026 Schedule |
| **BERC Power Factor Rule** | Loads > 20 kW: minimum `0.95` PF; `0.75%` surcharge on energy charge per `0.01` drop below `0.95` | **Verified** | BERC Retail Tariff Terms & Conditions |
| **Low-PF Disconnection Trigger** | Average PF below `0.70` for 3 consecutive months (7 days’ notice) | **Secondary** | Bangladesh Electricity Distribution Code |
| **Statutory VAT** | `5%` on subtotal (net energy, demand, surcharge, and meter rent) | **Verified** | BERC Schedule & Verified on Demo Bill (`5.00%`) |
| **Demo Fixture (`MV-IND-DEMO`)** | Peak `Tk 14.20`, Off-Peak `Tk 10.80`, Demand `Tk 280/kVA`, PF `< 0.90` (`2.00%`), Late `2%` | **Synthetic Demo** | `docs/synthetic_industrial_bill_DEMO.pdf` (software test values) |

---

## 6. Worked Examples (Demo Fixture & Live BERC Rule Comparison)

**Example A — Synthetic Knitwear Bill (`DEMO-BILL-2611-000001`, `0.880` PF):**  
* **Under Demo Test Schedule (`MV-IND-DEMO`):** On `BDT 27,22,090.00` of energy charges (`69,550 kWh` peak + `160,600 kWh` off-peak), a `0.880` PF (`< 0.90` threshold) incurs a `2.00%` adjustment = **BDT 54,441.80/month** (**BDT 6,53,301.60/year** before VAT).
* **Under Live BERC `MT-3` Industrial Rules (`0.95` PF threshold):** A `0.880` PF is `0.07` (`7 steps`) below `0.95`, triggering a `7 × 0.75% = 5.25%` surcharge = **BDT 1,42,909.73/month** (**BDT 17,14,916.70/year** before VAT) wasted solely on reactive power.

**Example B — Mid-Sized SME Factory Scale (`BDT 10 Lakh/month` Energy Spend):**  
For an SME factory spending `BDT 10,00,000/month` on electricity at `0.90` PF (`5 steps × 0.75% = 3.75%`), the surcharge drains **BDT 37,500/month (BDT 4,50,000/year)** before VAT. Installing an Automatic Power Factor Correction (APFC) capacitor bank typically pays back within 3–9 months.

---

## 7. Competitive Landscape

| Alternative | Mechanism | Limitation | WattBack Advantage |
| --- | --- | --- | --- |
| **Aqualink (Sensometer)** | Industrial IoT meter hardware + telemetry | High upfront CAPEX & installation downtime | Zero hardware; screens existing bills in minutes |
| **SREDA-Accredited Auditors** | On-site engineering energy audits | Focused on ~150–200 large Designated Consumers | Affordable pre-screening wedge; refers verified leads *to* auditors |
| **IFC PaCT Portal** | Resource-efficiency program for RMG | Limited to ~132 enrolled export garment plants | Self-serve for non-RMG SMEs (plastics, cold storage, rice mills) |
| **EnergyCAP / WatchWire** | Global enterprise utility SaaS | High USD pricing; lacks Bangladesh BERC rules | Built natively for June 2026 BERC slabs & Bangla/English bills |
| **Manual Excel / Accounts** | Human entry of bottom-line bill totals | Rarely audits PF formulas or ToU splits | Instant line-item verification with rule citations |

---

## 8. Guardrailed System Architecture

**Core Principle:** *AI reads and explains; deterministic formulas decide taka; humans confirm.*

```text
[1. Upload Bill PDF/Photo + Generator Log + Output]
                        │
                        ▼
[2. AI OCR Extraction (Bangla & English Fields)]
                        │
                        ▼
[3. Human-in-the-Loop Side-by-Side Verification] ──► (Logs edit rate as live accuracy metric)
                        │
                        ▼
[4. Version-Dated Tariff Rule Selection (BERC / Test Profile)]
                        │
                        ▼
[5. Deterministic Math Engine (Zero LLM Math)] ───► [6. Evidence Report & Auditor Referral]
