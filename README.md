# WattBack — Aethermind 2026
**Team:** Gigawattz · **Track:** Industry and Enterprise Automation (UN SDG Target 7.3)

WattBack is a zero-hardware electricity bill and generator-log screening platform designed to help small and medium-sized factories in Bangladesh uncover hidden energy waste and BERC billing penalties.

### Repository Contents & Round 1 Status (Dec 5, 2026)
Per Aethermind 2026 competition rules, this repository contains **documentation and static frontend mockups only** prior to December 11 at 12:00 PM. **No working calculation code, APIs, or databases** are included yet; functional code commits will begin strictly during the designated December 11–20 build phase.

* [`docs/proposal.md`](docs/proposal.md) — Full Round 1 technical, regulatory, and business proposal
* [`docs/synthetic_industrial_bill_DEMO.pdf`](docs/synthetic_industrial_bill_DEMO.pdf) — Explicitly labeled synthetic 11 kV knitwear factory test bill (`DEMO-BILL-2611-000001`, zero real consumer data) used across Round 1 mockups and walkthroughs

### AI Tool Disclosure & Planned Tech Stack (Dec 11–20)
* **Round 1 AI Usage:** AI assistants (Gemini Pro and workflow agents) were used to structure documentation, draft pitch materials, generate static UI mockups, and synthesize walkthrough media (all AI-generated media is explicitly labeled).
* **Frontend:** React / HTML / Tailwind CSS
* **Backend:** Node.js or Python (deterministic BERC tariff formulas)
* **AI / OCR:** Tesseract.js / Google Cloud Vision API / LLM API (used strictly for bilingual text extraction and plain-language explanations—never for calculating taka figures)
* **Database:** PostgreSQL / Supabase
