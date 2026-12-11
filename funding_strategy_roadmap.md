# Funding & Sustainability Strategy — Open Product Data Standard

This document outlines our proposed approach to funding initial development, aligning with public and industry initiatives, and sustaining the **Product Data Sheet (PDS) Builder** as a vendor-neutral, industry-backed open standard.

---

## 1. Strategic Positioning: Why an Open Standard?

Small manufacturers and trade bodies are cautious of commercial software lock-in. By structuring this project as an **open-source reference utility and open semantic standard** (grounded in `IES-Org/ont-ies`), we unlock two major advantages:

1. **Maximum Industry Trust:** Manufacturers can enter product data once and export to any regulatory or industry dictionary (DoPC, ETIM, Uniclass, BIM/IFC) for free, knowing the schemas and code remain permanently open.
2. **Higher Public Grant Eligibility:** Registering as a neutral, not-for-profit legal entity (such as a UK Company Limited by Guarantee or Community Interest Company) unlocks up to **100% of eligible research project costs** under UKRI/Innovate UK funding rules, and allows trade associations to co-fund development without procurement conflicts.

---

## 2. How to Align With Funders & Key Initiatives

Funders look for **interoperable supply-chain infrastructure** and **SME readiness** ahead of 2027/2028 EU Digital Product Passport (DPP) and UK Building Safety Act ("Golden Thread") mandates.

### A. Industry Ecosystem Alignment
* **Manufacturers' Information Hub (MIH):** Position this tool as a complementary **"SME Onboarding Utility."** Larger manufacturers already have enterprise PIM systems to connect to exchange gateways; micro and small manufacturers do not. Our zero-login builder gives small suppliers a simple way to author clean, TLO-aligned data.
* **UK Department for Business and Trade (`IES-Org/ont-ies`):** Maintain strict alignment with `ies-core` and open licensing (MIT for software; OGL-UK-3.0 / CC-BY-4.0 for schemas and documentation) so our work serves as a clean, reusable manufacturing/product extension to the UK's Information Exchange Standard.
* **Trade Associations:** Partner directly with sector trade bodies (e.g., insulation, doors/windows, electrical enclosures) who need practical, low-cost tools to help their small manufacturing members meet regulatory compliance.

### B. Target Early-Stage Funding Streams (0–18 Months)
* **Innovate UK / UKRI Collaborative R&D:** Target *Made Smarter Innovation*, *Manufacturing Digitalisation*, and *Smart Grants* calls focused on trusted supply-chain data exchange and SME digital adoption.
* **Digital Catapult (Digital Twin Accelerators):** Apply for challenge-led adoption grants (£75k–£100k range) as a **pre-formed pair**—pairing our technical team directly with a participating SME manufacturer or trade association acting as the real-world pilot site.
* **Fixed-Scope "Dictionary Pack" Sponsorships:** Offer trade associations a clear, fixed-price deliverable (e.g., £15k–£30k) to map and publish their sector's harmonized EN/DoPC, ETIM, and Uniclass requirements as a free, open-source Dictionary Pack for all their members.

---

## 3. Long-Term Sustainability Models (Keeping the Core Tool Free)

Once initial grants and founding sponsorships fund the Phase 1 engine, ongoing maintenance and Reference Data Library (RDL) expansion can be resourced without paywalling the single-product builder:

| Resourcing Model | Who Contributes | What Stays Free vs. What Is Funded |
| :--- | :--- | :--- |
| **1. Consortium Membership** | Trade bodies, tier-1 contractors, large manufacturers | Small manufacturers use the builder free; members pay annual dues to sit on the Steering Group and prioritize the roadmap. |
| **2. Funded Dictionary Onboarding** | Sector bodies, regulators, supply-chain buyers | Anyone can build a custom dictionary pack using our open spec, or pay the core team a flat fee to author, QA, and maintain official packs. |
| **3. Software Conformance Badging** | Commercial PIM/ERP vendors & distributors | Vendors pay an annual test-suite certification fee to verify their platforms accurately import/export compliant `.pds.jsonld` files. |
| **4. Optional At-Cost DPP Hosting** | Manufacturers needing live 10-year QR endpoints | Local browser builds and PDF/JSON-LD downloads remain free forever; optional managed URI hosting covers long-term EU DPP link persistence at cost. |

---

## 4. Immediate Way Ahead (Next 4 Steps)

1. **Establish Open Governance Signals in GitHub:** Adopt clear open-source licensing (MIT + CC-BY-4.0/OGL) so early contributors and prospective sponsors know the standard is protected against private capture.
2. **Build One Vertical Demonstrator Slice:** Model **one** concrete product category end-to-end (e.g., thermal insulation mapped across DoPC, ETIM, and Uniclass) so funders can click through a working 5-minute demo rather than a slide deck.
3. **Secure Pilot Letters of Intent (LOIs):** Use the demonstrator to gather 2–3 Letters of Intent from SME manufacturers and 1 trade body confirming they will pilot the tool on real SKU data.
4. **Submit Co-Funded Grant / Sponsorship Proposals:** Pair those LOIs with `ont-ies` / MIH alignment to approach trade association boards and apply for Innovate UK / Digital Catapult funding calls.