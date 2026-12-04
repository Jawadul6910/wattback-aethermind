# WattBack — Round 1 Technical & Business Proposal

**Competition:** Aethermind 2026 · Track 2.5: Industry and Enterprise Automation · UN SDG Target 7.3  
**Team:** [Gigawattz] · [REPLACE: Member 1] · [REPLACE: Member 2] · [REPLACE: Member 3] · [REPLACE: Member 4]  
**Repository:** `github.com/Jawadul6910/wattback-aethermind` (Created Dec 4, 2026 · MIT License)  
**Version:** Round 1 Submission, December 2026

> **Scope & Compliance Notice.** This repository contains **documentation and static frontend mockups only** prior to the December 11, 2026 (12:00 PM) build start. No functional tariff calculation code, database schemas, API connections, or live AI models are included in Round 1. Every figure below carries an explicit evidence status: **Verified** (confirmed from primary sources or printed utility bills), **Secondary** (unofficial summary, cross-checked against BERC June 2026 orders), or **Unverified** (hypothesis to be tested in Round 2).

---

## 1. Executive Summary

WattBack screens a factory’s monthly electricity bills and backup generator fuel logs to flag **possibly avoidable costs in taka, backed by line-by-line bill evidence**. AI extracts bilingual (Bangla/English) text from uploaded documents and detects unusual consumption patterns, while fixed, version-dated BERC tariff formulas calculate every taka figure. Every finding is labeled *"possibly avoidable"*—never *"certified saving"*—until confirmed by a factory electrical engineer or SREDA-accredited energy auditor.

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

## 2. The Problem & Real-World Bill Evidence

**Macro Tariff Shock (June 2026).** Effective from the June 2026 billing cycle, the Bangladesh Energy Regulatory Commission (BERC) raised retail electricity tariffs across the board by a weighted average of **16.68%** (raising the average retail rate from Tk 9.11 to Tk 10.63/kWh), alongside wholesale (+19.85%) and transmission (+23.96%) adjustments (**Verified:** BERC June 2026 Retail Tariff Notification; Financial Express; IDLC Research). Higher unit rates amplify every billing error, peak-hour penalty, and low power-factor surcharge.

**High Backup Generation Cost.** Frequent grid interruptions force SMEs onto captive backup generators. Captive natural gas generation costs roughly **Tk 10.75/kWh** (at Tk 40/m³ and 40% efficiency; **Verified:** IEEFA), while High-Speed Diesel (HSD) backup generation costs **3 to 4 times more per kWh** than grid electricity—making generator fuel-efficiency drift (kWh per litre) a major hidden cost.

**Why Bills Are the Right Wedge.** Every factory already holds monthly utility bills on file. Screening bills requires zero capital expenditure (CAPEX), zero factory downtime, and zero hardware maintenance.

**Empirical Reference Bill Proof (Anonymized).** To validate our extraction fields and penalty math for Round 1, we audited a genuine anonymized **11 kV Medium-Tension (`MT2`) DESCO bill** (October 2024 billing cycle, redacted image stored locally for demo slides and static UI preview—excluded from public code commits to protect consumer privacy):
* **Connection & Load:** `132 kW` Sanctioned Load vs. `32 kW` Recorded Maximum Demand (`24.2%` capacity utilization).
* **Consumption Split:** `5,400 kWh` Off-Peak + `1,800 kWh` Peak (`25.0%` consumed during the 5:00 PM–11:00 PM peak window).
* **Confirmed Power Factor Penalty:** Recorded average Power Factor of **`0.88`** (below BERC's `0.95` minimum), triggering a **`5.25%` surcharge** (`7 steps × 0.75%`) = **BDT 4,347.95/month** printed directly on the bill, alongside **BDT 11,880.00/month** in Demand Charges (`BDT 9,000/month` attributable to unused sanctioned capacity).

*(Note: While this Round 1 reference specimen is an `11 kV` commercial complex bill (`MT2`), its meter structure, `0.95` PF threshold, `5:00 PM–11:00 PM` peak window, and surcharge formula are identical to `11 kV` SME industrial connections (`MT-3`). Collecting a permitted SME factory bill (`LT-C1` or `MT-3`) and live owner interview is scheduled as our first Round 2 milestone.)*

---

## 3. Target Customer, Payer & Market Gap

| Stakeholder | Role | Motivation |
| --- | --- | --- |
| **Accounts / Maintenance Manager** | Day-to-day user | Receives monthly utility bills and answers to ownership for overhead spikes |
| **Factory Owner** | Economic buyer | Captures direct net-profit recovery from eliminated utility penalties |
| **Electrical Engineer / Certified Auditor** | Technical verifier | Confirms findings on-site and executes fixes (e.g., APFC capacitor bank installation) |
| **Auditor Firms & Industry Associations** | Distribution channel | Referral partners receiving pre-qualified SME leads |

**The SME Audit Gap.** Under Bangladesh’s energy conservation framework, SREDA mandates accredited energy audits for ~150–200 large **"Designated Consumer"** corporations across RMG, textiles, jute, and cement (**Verified:** Business Post; SREDA). Thousands of Small and Medium Enterprises (cold storage, rice/flour mills, plastics, packaging, light engineering) sit below that mandatory threshold, lack in-house energy engineers, and cannot afford expensive IoT hardware—leaving avoidable BERC penalties undetected.

---

## 4. The Solution

**Core Value Proposition:** Upload up to 12 months of electricity bills and generator fuel logs, confirm the extracted figures side-by-side against the bill image, and receive an auditable report of possibly avoidable costs in taka with exact rule citations.

**Six MVP Checks**
1. **Bill Arithmetic Verification:** Cross-checks unit totals, demand charges, surcharges, and 5% VAT.
2. **Power Factor (PF) Surcharge Check:** Calculates exact taka losses whenever average PF drops below `0.95`.
3. **Time-of-Use (ToU) Peak Exposure:** Quantifies peak-hour (`5:00 PM–11:00 PM`) unit share and cost spread.
4. **Sanctioned Load vs. Maximum Demand Gap:** Flags severe under-utilization (such as `32 kW` drawn vs. `132 kW` sanctioned) for tariff-realignment review.
5. **Energy Intensity Anomaly (`kWh / unit of output`):** Flags unexplained jumps in electricity per unit produced.
6. **Generator Fuel Drift (`kWh / litre`):** Flags declining backup generator efficiency across monthly diesel/gas logs.

---

## 5. Tariff & Regulatory Basis (BERC Schedule)

Rates reflect Bangladesh’s retail tariff framework (updated June 2026 via BERC Retail Tariff Notifications dated `03/06/2026` and `04/06/2026`). Every rule is version-stamped inside WattBack so the system never outputs a taka figure for an unverified rule.

| Rule / Parameter | Value | Status | Reference Basis |
| --- | --- | --- | --- |
| **June 2026 Retail Revision** | Average +16.68% retail hike (effective June 2026 cycle) | **Verified** | BERC Notification (June 2026); Financial Express |
| **Peak vs. Off-Peak Window** | Peak: `5:00 PM – 11:00 PM` · Off-Peak: `11:00 PM – 5:00 PM` | **Verified** | BERC Retail Terms & Conditions (`03/06/2026`) |
| **LT-C1 (Small Industry, 400V)** | Peak: `Tk 15.27/kWh` · Off-Peak: `Tk 11.45/kWh` · Demand: `Tk 48/kVA` | **Secondary** | BERC June 2026 Retail Schedule (`ebill.info.bd`) |
| **MT-3 / HT-3 (11 kV / 33 kV Industry)** | Reported 33 kV avg `Tk 12.75/kWh`; ToU Peak/Off-Peak split; Demand `Tk 84–90/kVA` | **Secondary** | Energy Bangla; BERC June 2026 Schedule |
| **Power Factor Minimum & Penalty** | Loads > 20 kW: minimum `0.95` PF; `0.75%` surcharge on energy charge per `0.01` drop below `0.95` | **Verified** | BERC Terms & Conditions; verified on DESCO bill (`0.88` PF = `5.25%`) |
| **Low-PF Disconnection Trigger** | Average PF below `0.70` for 3 consecutive months (7 days’ notice) | **Secondary** | Bangladesh Electricity Distribution Code |
| **Statutory VAT** | `5%` on net energy, demand, and surcharge subtotal | **Verified** | BERC Schedule & DESCO Bill (`4,953 / 99,046 = 5.00%`) |

---

## 6. Worked Examples (Verified Reference Bill & SME Scale)

**Example A — Actual Reference Bill (`11 kV` DESCO `MT2`, `0.88` PF):**  
On net energy charges of `BDT 82,818.00` (`5,400 kWh` off-peak + `1,800 kWh` peak), a `0.88` Power Factor represents a `0.07` deficit (`7 steps × 0.75% = 5.25%`), yielding a confirmed surcharge of **BDT 4,347.95/month** (**BDT 52,175.40/year** before VAT). Under June 2026 `11 kV` rates (`Tk 12.54` off-peak / `Tk 17.41` peak), the exact same consumption costs `BDT 99,054.00` in energy charges and **BDT 5,200.34/month** (**BDT 62,404.02/year**) in PF penalties alone.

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
[4. Version-Dated BERC Tariff Rule Selection]
                        │
                        ▼
[5. Deterministic Math Engine (Zero LLM Math)] ───► [6. Evidence Report & Auditor Referral]
