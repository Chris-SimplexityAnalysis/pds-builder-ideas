# Critical Review — PDS Builder Ideas Repository

* **Reviewed:** 13 December 2026
* **Scope:** Every file in the repo at `main` (`094b4ac`): `README.md`, `rfcs/0000-template.md`, `rfcs/0001-initial-architecture.md`, `funding_strategy_roadmap.md`, `assets/Where does a TLO fit with Data Dictionaries.pdf`, `assets/README.md`, and the two `.github` templates.
* **Status of this document:** Working paper for discussion. It is deliberately uncommitted (excluded via `.git/info/exclude`). It is critical by design, so it dwells on weaknesses and does not try to be balanced in tone. Section 1 lists what is good.

---

## How to read this

* **Evidence base:** There is no code, no wireframes, no sample dictionary, no user research and no budget in the repo. This is an idea-stage repo, so most of what follows is a critique of claims and plans, not implementations.
* **Verification:** I checked the `IES-Org` GitHub organisation directly (findings in §3.2). I did not verify external facts about ETIM, Uniclass, bSDD, the EU/UK regulations, MIH or grant programmes. Statements marked `[verify]` come from my background knowledge and need checking before anyone relies on them.
* **IDs:** Findings are tagged `T#` (technical), `B#` (business model), `P#` (project/process). Open questions are `Q#` (§7). Severity is **High** / **Med** / **Low**.

---

## 0. Executive summary

**The idea.** A zero-login, browser-only tool where a small manufacturer enters product data once against a canonical model (an `ont-ies`-derived top-level ontology plus a reference data library) and gets compliant output for many dictionaries/regulations (DoPC, ETIM, Uniclass/COBie, IFC, PDT Norge, custom). The UX is modelled on Pathbuilder 2e. The funding model is: open standard → grants and sponsorships → consortium dues, paid dictionary packs, vendor conformance badges and optional at-cost DPP hosting.

**Overall view.** The problem is real and well chosen, and the repo is unusually honest about its risks. But the project currently bundles four separate, individually hard bets, and the repo treats them as one:

1. **A semantic bet:** One canonical model can faithfully represent the union of very different dictionaries (classification systems, property dictionaries, exchange formats, regulatory declarations).
2. **A product bet:** Small manufacturers will hand-key product data into a free web tool, one product at a time.
3. **An adoption bet:** Buyers/vendors/regulators will accept a new `.pds.jsonld` output in a world that already has ETIM, GS1, bSDD/IFC and MIH.
4. **A funding bet:** A free tool can be sustained by grants plus trade-body and vendor payments, with a legal entity that does not yet exist.

The largest single risk is not technical. It is the unresolved relationship with MIH. The one diagram in the repo presents the canonical template, the TLO and the portal as MIH's. The README and funding doc present this as an independent open standard where MIH is a "complementary" partner. Until that is settled, nobody can say who the customer, owner, funder or governing body is.

### Top 8 findings

| # | Finding | Sev |
| :--- | :--- | :--- |
| **B1** | Ownership, positioning and relationship to MIH are contradictory across the repo | **High** |
| **T1** | "Dictionaries" are treated as one category but are at least four different things; the pack abstraction will not fit them | **High** |
| **T2** | Central claim "enter once, export many" ignores context (test method, conditions, declared/class/NPD values) that is exactly what a 4D ontology would need and a simple slot UI hides | **High** |
| **T3** | Choice of IES (`ont-ies`) as the base is justified by alignment, not by fit; current IES does not match the terms cited and its modelling style is a poor match for property-value data | **High** |
| **B2** | The funding plan has no costs, team or timeline; the revenue streams are small, uncertain, or in conflict with "neutral/free/no login" | **High** |
| **B3** | Several funding and licensing claims are wrong or overstated (100% grant eligibility, permissive licences "protect against capture", OGL for non-government) | **High** |
| **T4** | Dictionary licensing, versioning and "automatic" ingestion are the real cost centre and are treated as a pipeline script | **High** |
| **T5** | Manual single-product entry with `localStorage` does not match how manufacturers hold data (ranges, variants, spreadsheets, PDFs, test reports) | **High** |

---

## 1. What is good (so it is not lost)

* **Real pain, sensible wedge.** Multi-standard data duplication is a genuine, widely felt problem in construction and electrical products. Targeting small manufacturers who lack a PIM is a defensible gap.
* **Honest risk sections.** RFC 0001 names the hardest UX problem (hiding ontology complexity) and asks the right governance question about IES extension. The "Alternatives Considered" section is real, not a straw-man.
* **Local-first, no-login v1.** Cuts compliance, hosting and security scope sharply. It is a good fit for a trust-sensitive audience.
* **Demonstrator-first sequencing.** "One vertical slice, click-through demo, then LOIs" is the right order and is in both the RFC and the funding plan.
* **Separation of structure, meaning and presentation** (`TLO` / `crosswalk+SHACL` / `UI`) is conceptually clean, and using SHACL for requirement packs is a legitimate, standards-based idea.
* **Explicit out-of-scope list** (no auth, no multi-tenant cloud, not a certifying body).
* **Lightweight RFC process** with templates is a reasonable start for a collaborative standard.

---

## 2. Positioning and coherence

### B1. Who owns this? The repo contradicts itself — High

* The PDF (`assets/…TLO fit with Data Dictionaries.pdf`) is headed MIH. It shows an "MIH Portal", "MIH's Canonical Template", "MIH preferred term", and the green note "MIH proposal to 'Fill the tank'". The canonical hub in the diagram is MIH's.
* The README and RFC describe a utility-first, zero-login, vendor-neutral builder. They reuse the "Fill the Tank" phrase (RFC §Dictionary Ingestion) without attributing it.
* The funding doc positions the tool as a complementary "SME Onboarding Utility" to MIH, and simultaneously as an independent not-for-profit open standard.

These can't all be true at once. Possible realities:

* **(a)** This is an MIH-sponsored or MIH-adjacent build;
* **(b)** It is an independent project that borrows MIH's concept;
* **(c)** It is a pitch to MIH.

Each has very different implications for IP, governance, funding eligibility, who the "customer" is, and whether the canonical model is "ours" or "theirs". It also affects whether it's appropriate to publish MIH's diagram and "Fill the tank" proposal in a public repo.

### P1. Terminology is inconsistent across documents — Med

* The PDF uses IRM ("processes represented through IRM (automated)"), MIH Portal, Reference Product Data Types, and treats "Regulatory requirements" as a box separate from data dictionaries. None of these appear in the README/RFC. The RFC puts DoPC inside the dictionary set, so regulation and dictionary are conflated in the RFC but separated in the diagram.
* The RFC says "Data Dictionary", "dictionary pack", "sourcebook", "template", "crosswalk", "view" for overlapping things. There is no glossary.
* README: "TLO", "RDL", "IRM" (PDF only), "DPP", "DoPC", "PDS" are never expanded in one place. "PDS" collides with other uses (e.g. the NASA Planetary Data System, "PDS" in other industries) — a minor searchability issue.

### P2. The diagram and RFC disagree on the level of the model — Med

The diagram's "Canonical mapping (on the dictionary level)" is a term-level thesaurus: EU term, MIH preferred term, MIH alternative term, Uniclass term, ETIM term → one concept. That is a SKOS crosswalk. The RFC upgrades this to a 4D ontology (`ont-ies` states, measures, assessments). The RFC never explains why a SKOS crosswalk plus typed property definitions (value type, unit, applicable class, conditions) is insufficient for v1. See **T2/T3** and **Q1**.

---

## 3. Technical review

### T1. "Data Dictionary" is not one kind of thing — High

The RFC puts these in one bucket ("Pluggable Data Dictionaries"). As I understand them `[verify each]` they are materially different:

| Item | What it actually is | Implication for a "pack" |
| :--- | :--- | :--- |
| **DoPC / EN harmonised standards** | A legal declaration (EU CPR 2024/3110 `[verify]`; in GB, the retained UK CPR 2013 / UKCA regime `[verify]`) with prescribed content, per-product-family performance characteristics, declared as value, class or NPD (No Performance Determined), tied to an AVCP system, notified-body certificates and intended use | A rule set and a legally constrained document layout and a signature/attestation. Not a property list. |
| **ETIM** | A classification (classes `EC…`) with features (`EF…`) and value lists, plus exchange formats (e.g. BMEcat/ETIM XML/JSON) | The deliverable is data for a wholesaler's import, not a "sheet". The RFC's "ETIM sheet" output profile is incoherent. |
| **Uniclass** | A classification (the `Pr_xx_xx` codes classify product types); not a property dictionary | The RFC lists Uniclass `Pr_xx_xx` as if it were a property code scheme. Properties live elsewhere (NBS / COBie / data templates). |
| **COBie** | A spreadsheet-based asset information exchange format | An output schema, not a vocabulary. |
| **BIM/IFC (+ bSDD)** | IFC property sets plus buildingSMART Data Dictionary (bSDD), which already hosts and cross-maps many dictionaries | Both a competitor to this project's hub and a source for it. |
| **PDT Norge** | Norwegian product data templates | Closest to what the RFC means by a dictionary. |
| **Custom buyer dictionaries** | Anything | Unbounded. |

**Consequences:** The pack format, the importers, the "requirement slot" and the output profiles will need to distinguish classification, property template, exchange format, regulatory declaration. Collapsing them risks a design that fits PDT Norge neatly and nothing else. The Phase 1 slice of "DoPC + ETIM + Uniclass" is arguably the three least alike items on the list.

### T2. "Enter once, export many" is harder than the RFC admits — High

* **Context is part of the value.** Thermal conductivity declared per EN 13162, per a different standard, at different conditioning/thickness/temperature, as declared vs measured, as a class vs a numeric value, are different facts. The RFC says the 4D TLO "explicitly disambiguates" them. But disambiguation needs the user to supply the context. The UX goal ("zero ontology friction", simple red/green slots) is in direct tension with the technical justification for the ontology. Either the UI collects measurement context (not simple) or it doesn't (then the canonical layer can't actually disambiguate).
* **Not 1:1.** ETIM features are bound to ETIM classes; dictionaries differ in granularity (one property in A is three in B, or a free-text note), value lists and unit conventions. The RFC's own alternatives section acknowledges "partial overlap" but the design only models equivalence (SKOS `exactMatch`-style). Where are `closeMatch`, `broader`, lossy and many-to-many mappings, and what does the user see when a mapping is lossy?
* **Direction.** Mappings are one-directional by nature: dictionary → canonical is feasible; canonical → dictionary value (e.g. numeric to enumerated bins) may need rules and cannot always be done.
* **NPD / not-applicable / unknown / not-required-by-this-market.** Regulated declarations rely heavily on these. A red/green slot UI needs at least four states, not two.
* **Conditional requirements** ("conditional properties appear automatically") means evaluated rules across unions of shapes. Merging N SHACL shapes into one deduplicated slot list is non-trivial: conflicting cardinalities, differing units/ranges, differing thresholds, and "required by A, forbidden/irrelevant for B".
* **No round-trip/acceptance test.** Nothing defines how "correct" is measured. Suggested: take real manufacturer data already published in ETIM and as a DoP, ingest one, generate the other, diff against ground truth.

### T3. Choice and fit of `IES-Org/ont-ies` — High

I checked `IES-Org` on GitHub (13 Dec 2026). Observations:

* **Custodianship:** README says the Department for Business and Trade is custodian of the repo, on behalf of a cross-government group (Dstl, MOD, Met Police, FCDO, Home Office, HMRC). The funding doc's "UK Department for Business and Trade (`IES-Org/ont-ies`)" bullet reads as though DBT is a funder/partner of this project. It is the standard's custodian. Don't imply endorsement.
* **Terms in the RFC don't match current IES.** The RFC cites `ies:Entity`, `ies:State`, `ies:Measure`, `ies:MeasureValue`, `ies:UnitOfMeasure`, `ies:Identifier`, `ies:NamingScheme`, `ies:Document`, `ies:Assess`. In the current `ies-core` / `ies-top` Turtle I found `Measure`, `Identifier`, `NamingScheme`, `Assessment`/`Assessor`, document-related classes (`IndividualDocument` etc.), and a `hasQuantity` property, but no `MeasureValue`, no `UnitOfMeasure`, no `Product` class. Units are handled via QUDT in `ies-env-building`. Namespaces are `purl.org/ies/{top,core}/v0/ont/`, not a single `ies:`. The RFC was probably written from memory of IES4. It needs re-grounding against the current spec.
* **`ies-env-building` isn't a product ontology.** It is about domestic buildings/households (EPC-style data, roofing, flooring, number of storeys). The RFC proposes aligning with it for products. That is a stretch.
* **Modelling style clashes with property–value forms.** IES's own guide says it prefers "class instances instead of properties" for intrinsic characteristics (e.g. a state of the hair being an instance of `RedThings` rather than `hasHairColour`). ETIM/IFC/PDT data is property-value. Every canonical property would need a pattern translation to a 4D state/class-membership form and back. This is feasible but is a large design cost not mentioned.
* **Maturity/volatility.** The repo says it replaced the archived `dstl/IES4` in March 2025; the org is active (commits through Dec 2026). The domain extensions are young. Extending an actively evolving government ontology from outside means tracking breaking changes and following `ies-governance` processes for new modules. Is that governance process compatible with a small third-party project's needs?
* **Licensing:** README says MIT (code) and OGL-UK-3.0 (docs). GitHub's licence detection returns `"NOASSERTION"` for these repos. The effective licence is therefore stated in the README but not machine-detectable. Check before relying on it for downstream licence compatibility.
* **Why IES at all?** The justification in the repo is alignment (UK gov, funder appeal, 4D rigor). There is no comparison against alternatives that already model products and quantities: `schema.org` Product/QuantitativeValue, GS1 Web Vocabulary, ECLASS/ETIM's own RDF, bSDD, ifcOWL/BOT, QUDT-based property models, or UN Transparency Protocol's JSON-LD vocabularies. If funders matter, say that; if it's a technical choice, show the comparison.

### T4. Dictionary licensing, versioning and "automatic" ingestion — High

* **Licences.** The funding doc commits to CC-BY-4.0/OGL for schemas. But dictionary content is owned by others, with their own terms `[verify each]`: ETIM (ETIM International), Uniclass (NBS), ECLASS (commercial), bSDD dictionaries (varied per dictionary), PDT Norge, EN standards (copyright CEN/BSI; the text of EN standards and clause-level requirements are not open content). Packaging "all common industry templates" into an openly licensed registry may not be permitted, or may need agreements. "Fill the tank … can be added to TLO automatically" assumes that it is.
* **Versioning.** ETIM, Uniclass, IFC/bSDD and EN standards all revise on their own cycles. Each mapping is pinned to a version of each side. N×N becomes N×1 per version. Mapping rot is the steady-state cost. The RFC has no versioning model for dictionary packs, RDL concepts, or saved `.pds.jsonld` files (what happens when ETIM 10 replaces 9 under a saved build?).
* **"Automatically".** Importing the structure of a dictionary is automatable. Mapping its meaning to canonical concepts is not, apart from assisted/LLM-suggested matching with human review. The RFC lists mapping only in Phase 2 as an "interactive crosswalk helper" for users. Who maps the built-in packs, with what QA? That's the bulk of the effort and it's the thing the funding model sells for £15–30k per pack.
* **Languages.** ETIM and PDT Norge are multilingual. i18n of labels/units/number formats is not mentioned.
* **Units.** Unit handling (QUDT/UCUM), conversion, precision/rounding, and locale decimal separators are unmentioned but are a classic source of dictionary mismatches.

### T5. Product bet: one product, hand-entered, in `localStorage` — High

* **Data shape.** Manufacturers sell ranges with variants (thickness, size, finish), hundreds to thousands of SKUs. Entering them one at a time through a single-screen UI won't be accepted, and Phase 3 (catalogues + cloud) is where the pain is. Bulk CSV/Excel import, variant tables and copy-from-previous-product need to be in the earliest scope, not the last.
* **Where the data lives.** Existing data is in spreadsheets, PDFs and test reports. Competitor/adjacent tooling will ingest existing PDF data sheets with LLM-based extraction. A manual-entry tool needs to explain why it is better than "upload your PDF/XLS, review extracted values". This is arguably the biggest product-strategy question. See **Q10**.
* **Evidence.** Regulated declarations rely on supporting evidence: test reports, notified body certificates, factory production control. There's no concept of attaching, versioning or referencing evidence. `localStorage` (≈5 MB, per-origin, easily cleared) can't store attachments; IndexedDB or File System Access would be needed, with real data-loss risk and no recovery.
* **Collaboration.** Product data is authored by multiple roles (technical author, product engineer, compliance, marketing). A browser-local file means emailing `.pds.json` files around. No review/approval, audit trail, authorship or signature. For compliance documents that is a major gap.
* **Provenance.** `.pds.jsonld` that merely asserts values is unverifiable. For buyers to trust it there must be a signed claim, evidence link and issuer identity, which is also what DPP-style schemes (e.g. verifiable credentials in UNTP) do. That collides with "no login/no identity" in v1.

### T6. UX analogy — Med

* Pathbuilder works because the rule system is closed, finite, curated, with the game's authority behind it, and "invalid" means a bad character, not a regulatory breach. Here the rules are many, contradictory, jurisdiction-dependent, and "green" implies compliance.
* **False assurance.** README says it will "generate compliant Product Data Sheets" while "acting as a legal certifying body" is out of scope. A green tick next to a DoPC-shaped PDF will be read as "compliant". Wording, disclaimers and what "green" means (data complete vs. value acceptable vs. legally valid) need to be specified.
* **Slot explosion.** Toggling several dictionaries yields a union of slots (potentially hundreds). Progressive disclosure, grouping, filters, "who needs this" ordering are not designed. Many values are not known by the person typing (need test lab data).
* **Personas are conflated.** "Small manufacturers, product engineers, technical authors" have different jobs; no persona or task flow is defined.
* **Accessibility/UI density.** "High-density, flat utility interface" with colour-coded red/green status needs a WCAG approach (not colour alone) — particularly if public-sector/trade-body funders are involved.

### T7. Stack and architecture — Med/Low

* Next.js for a client-only, no-backend app is more framework than needed (static export would do; Vite + a lightweight framework would be simpler). It makes sense only if a backend/SSR for Phase 3 is planned. State the reason.
* **Browser RDF/SHACL.** `rdf-validate-shacl` (on `rdf-ext`/`clownface`) is workable but heavy; it supports SHACL Core, not SHACL-SPARQL/advanced features. The RFC mentions "pass/fail thresholds" and "conditional rules", which usually need SPARQL-based constraints or custom code. Bundle size, performance with large packs (ETIM has thousands of classes and features) and web-worker offloading should be tested early. Consider whether a plain JSON schema + custom rule engine is enough for the UI path and SHACL is used only for export/validation at the edge.
* **SHACL → forms.** Deriving a usable form (ordering, grouping, help text, unit pickers, i18n, conditional display) from SHACL shapes is a known weak spot; typically you end up annotating shapes with UI metadata, which is a second schema to maintain.
* **JSON-LD safety.** Importing user JSON-LD/Turtle with remote `@context` makes the client fetch arbitrary URLs (privacy/SSRF-like leakage, availability, tampering). Plan: ship contexts bundled; disable remote context loading; sanitise any imported label/HTML rendered in the preview/PDF.
* **PDF output.** Client-side PDF is OK for human sheets but: **(a)** layout fidelity for legally structured documents (DoPC) is a design problem, not a library choice; **(b)** 10-year retention implies PDF/A, and accessibility implies tagged PDF/UA; **(c)** fonts/languages. None mentioned.
* **Formats.** Three formats (`.pds.json`, `.pds.jsonld`, Turtle) are named inconsistently across README ("PDF, JSON-LD, or Turtle/CSV") and RFC (".pds.json", ".pds.jsonld"). Choose one canonical interchange and publish a schema.
* Offline/PWA, browser support, telemetry, error reporting, test strategy, CI and release process are unspecified.

### T8. Standards landscape / "yet another standard" — High

The project positions itself above ETIM, IFC/bSDD, Uniclass, GS1 and national templates. It is plausible that it becomes the `(n+1)`th standard (the familiar "now there are 15 standards" problem). In particular bSDD already cross-maps dictionaries and has an API and community. GS1 GDSN is the incumbent for retail/trade product data in many sectors. CEN/CENELEC JTC 24 and the EU work on DPP data carriers/identifiers, and UNTP (UN Transparency Protocol), define the DPP-adjacent specs `[verify]`. The repo has no landscape analysis and no statement of what it reuses vs replaces. Without that, funders and technical reviewers will ask "why not bSDD?" on first contact.

### T9. Missing technical foundations — Med

No acceptance criteria for Phase 1; no non-functional requirements (size, performance, offline, browsers, languages); no test strategy (dictionary packs need golden-file tests); no security/privacy statement (even local-first has import and XSS considerations); no versioning/migration policy for packs and saved files; no data-model examples (not a single sample `.pds.jsonld` or pack in the repo); no wireframe (the `assets/README` promises wireframes, none exist); no description of the "Canonical Product Type" taxonomy (how are archetypes defined, by whom?).

---

## 4. Business-model review

### B2. The funding plan has no numbers — High

There is no budget, team, runway, milestone-cost mapping or pricing rationale. Back-of-envelope (my assumptions, to be replaced with real ones):

* A minimal credible team (ontology/data modeller, front-end engineer, part-time domain/standards lead) ≈ 2.5 FTE × ~£75k loaded ≈ £190k/yr, before legal entity costs, insurance (PI/cyber), hosting, accounting, travel and any standards-body licences.
* Dictionary packs at £15–30k (mid £22.5k): ~8–9 packs per year just to cover that core team, with each pack also needing ongoing maintenance after delivery. A fixed-price one-off fee with an open-ended "maintain" obligation is a loss-maker over time.
* Consortium dues at, say, £5k/yr: ~38 paying members to cover the same. No evidence that trade bodies or tier-1s would pay for steering-group seats on a tool without adoption.
* Digital Catapult £75–100k `[verify the programme and amounts exist and are open]` funds roughly 5–6 months of that team, once.

So the "long-term sustainability" is a hope, not a model. At minimum show scenarios (e.g. grant-only for 18 months, then X packs + Y members) and a minimum-viable-run-rate.

### B3. Specific claims that look wrong or overstated — High

1. **"Registering as a not-for-profit … unlocks up to 100% of eligible research project costs under UKRI/Innovate UK funding rules."** As I understand it `[verify]`, funding rates depend on organisation type and the subsidy-control position. 100% typically applies to research organisations for non-economic activity, not to any CLG/CIC. A not-for-profit selling packs, badges, certification and hosting is conducting economic activity, so it would likely fall under the business rates (percentage depends on size). The core idea of tying legal form to grant intensity is shaky.
2. **"Adopt clear open-source licensing (MIT + CC-BY/OGL) … so the standard is protected against private capture."** Permissive licences do the opposite: anyone can fork, extend and close. Protection comes from governance, trademarks (name/badge), conformance programmes, and potentially copyleft (AGPL/CC-BY-SA). This should be restated or the strategy changed.
3. **OGL-UK-3.0 is designed for public-sector information providers.** A private/third-sector body can technically apply it, but it's an odd fit; CC-BY-4.0 is simpler. The doc offers "OGL-UK-3.0 / CC-BY-4.0" as if interchangeable. Pick one for the schemas and say why.
4. **No `LICENSE` file exists in the repo.** Step 1 of "Immediate Way Ahead" is to adopt licensing; today the repo is "all rights reserved" by default, which blocks contribution and undermines the trust claim. This is a five-minute fix with outsized signal.
5. **"Ahead of 2027/2028 EU DPP and UK Building Safety Act ('Golden Thread') mandates."** Mixes different jurisdictions and different scope `[verify]`: the EU DPP for construction products arrives via the revised CPR/ESPR delegated acts on their own schedule (likely later than 2027/28 for most products); the Golden Thread applies in England to higher-risk buildings and concerns building information, not product data sheets directly; and GB manufacturers selling only into GB aren't bound by the EU DPP. The urgency narrative needs a precise, sourced regulatory timeline per market.
6. **"UK Department for Business and Trade (`IES-Org/ont-ies`)"** is presented as a funder/partner in §2A. It's the custodian of a public standard. No evidence of engagement. Don't imply it.
7. **Programme names** (Made Smarter Innovation, Manufacturing Digitalisation, Smart Grants, Digital Catapult Digital Twin Accelerators with £75–100k) need to be verified as currently open (Innovate UK portfolio changes frequently, and some of these have closed or been rebranded) `[verify]`.

### B4. Who pays and why — the value chain is unexamined — High

* **User ≠ payer ≠ beneficiary.** Users (small manufacturers) pay nothing. Payers (trade bodies, vendors, funders) get value only if manufacturers use it and buyers accept the output. There is no evidence of demand from either side.
* **Pull is missing.** The plan relies on regulatory push. The business case that matters is pull from buyers (merchants, specifiers, contractors, main-contractor information managers, MIH) who must say "send us your data in this form". Who is asking small manufacturers for this today, and in what format?
* **Counterfactual.** What do manufacturers do now (spreadsheets, consultants, trade-body templates, NBS Source/BIM object platforms, wholesaler portals)? What do they spend? What is "good enough"? The repo gives no baseline.
* **Segment sizing.** No estimate of the number of target manufacturers, categories, or willingness to pay. LOIs from "2–3 SMEs and 1 trade body" are non-binding, easy to give, and weak evidence of demand. They are not a substitute for paid pilots or buyer-side commitments.
* **Zero-login is a business-model choice, not just a UX choice.** It means no relationship, no analytics, no way to tell funders how many manufacturers use it, no path to upsell, no identity for conformance or hosting. Anonymous usage metrics, opt-in accounts or at least privacy-preserving counters need a decision.

### B5. Revenue streams in the funding doc — critique one by one — Med/High

| Stream | Concern |
| :--- | :--- |
| **1. Consortium membership** | Pay-to-prioritise governance conflicts with "vendor-neutral". Dues buy influence over a model that is supposed to be a neutral public good. Needs rules: voting, conflict-of-interest, how smaller members and public-interest voices are protected. Tier-1s will want something concrete in return. |
| **2. Funded dictionary onboarding** | The same body sells packs and QAs and maintains and governs the canonical model. Sponsor-funded sector packs will bias the canonical RDL toward the paying sector. One-off fees vs perpetual maintenance (see **B2**). Also depends on rights to redistribute the underlying dictionaries (**T4**). |
| **3. Software conformance badging** | Classic chicken-and-egg: vendors only pay to certify against a format that buyers demand; buyers only demand once vendors support it. Building and maintaining a test suite is expensive; the market already has ETIM/BMEcat/GS1 certification schemes. Needs a named launch vendor. |
| **4. At-cost DPP hosting (10-year QR endpoints)** | A 10-year persistence promise from a young not-for-profit is a long-tail liability: insolvency means dead links on printed product labels. Needs escrow/endowment/succession, SLAs, insurance, and likely a custodian or independent backup (ESPR contemplates independent backup of DPP data `[verify]`). It also contradicts the stated v1 scope (no auth, no multi-tenant cloud). "At cost" means no margin to fund the long-term obligation. |
| **Not listed** | Training, consulting, paid-for hosted/team edition, API/usage-based pricing, data-quality services, sponsorship by dictionary owners (ETIM/NBS/MIH). Maybe better fits than the above. |

### B6. Governance and entity — High

* The proposed legal entity (CLG/CIC) doesn't exist yet; funders need it earlier than the plan assumes (bank account, accounts, insurance, due diligence). Registration, governance docs, board recruitment and a bank account take weeks to months. Is it created before applying for funding, or in the funding plan?
* **Who is "we"?** Author handle suggests a consultancy (Simplexity Analysis). If the same organisation is expected to be "the core team paid a flat fee" for packs, that is a conflict of interest to disclose and govern.
* No governance model for the standard itself. Who accepts changes to the RDL? What is the change process, versioning, deprecation, IPR policy, trademark policy, contributor licence/DCO? The RFC process in the README governs repo changes, not standard governance.
* Relationship to IES governance and MIH governance needs to be explicit (see **B1**, **Q2**).

### B7. Competition and substitution — High

Competing/adjacent (to be assessed, not exhaustively verified) `[verify]`: MIH itself; bSDD + IDS (buildingSMART); ETIM's own tools/ecosystem; GS1 GDSN; NBS Source / NBS data templates; CIBSE and other Product Data Templates; PIM vendors (Akeneo, Salsify, inRiver, plus construction-focused PIMs); BIM-content platforms; consultancies; and LLM-based document-to-structured-data tools, which attack the "manual data entry" assumption directly. The repo has no competitive analysis and no statement of defensible differentiation beyond "free and open".

### B8. Liability and regulatory exposure — Med/High

* Outputs shaped like a DoPC carry legal weight. Even if the tool "isn't a certifying body", a manufacturer may rely on it, and a sponsor/badge increases perceived endorsement. Need disclaimers, T&Cs, indemnity position, PI insurance, and clarity on who is the "manufacturer" under the regulation (it is always the manufacturer, never the tool).
* Hosting and badging create contractual liability, which MIT does not remove.
* Data protection (GDPR/UK GDPR) is low in a purely local app but appears immediately with hosting, cloud sync or analytics.
* EU vs GB vs NI: which markets' regulatory content will be shipped, and who is accountable for keeping each current? A UK-funded tool encoding EU DoPC rules has an exit-and-update risk.

### B9. Sequencing paradox in the "next 4 steps" — Med

Step 2 (build a vertical demonstrator mapping insulation across DoPC, ETIM and Uniclass) is most of RFC Phase 1, which is the unfunded work the grants are supposed to pay for. Who does it, and how long? It must be small enough for volunteers/unfunded time (e.g. ~15–25 properties, a single EN standard, one ETIM class, one Uniclass Pr code) and engineered to show the hard cases (**T2**), not an easy one.

Also: thermal insulation is a flattering choice. It is highly standardised, with a limited, numeric, well-understood property set. Doors/windows (EN 14351-1; many conditional performance characteristics, classes and NPD) or electrical enclosures (ETIM-heavy) would stress the model better. Pick the case that is most likely to break the design, not the one most likely to impress.

---

## 5. Repository and process review

### P3. The process is not applied to itself — Med

* README requires branch → RFC → PR → review → merge. In practice RFC 0001, the funding doc and the README were committed directly to `main` (web-UI commits, 11 Dec 2026) in under 90 minutes, with no PR, no review, and a Draft RFC sitting on the "decision" branch.
* A funding placeholder file was created and deleted (`95b8d7c`, `094b4ac`) — harmless, but shows the web-editor workflow.
* A heavy RFC process (idea issue → RFC → PR → decision) for what looks like a one- or two-person effort with no contributors yet is process ahead of need. The risk is it substitutes for decisions; the benefit is signalling openness to funders. Decide which it is.

### P4. RFC 0001 is a monolith — Med

It bundles semantic architecture, UX, tech stack, dictionary ingestion and phasing into one document, with one set of open questions. It can't be accepted or rejected in parts. Suggest splitting: (1) problem and scope, (2) canonical model & mapping semantics, (3) dictionary pack format, (4) UX, (5) stack, (6) delivery plan. Each can then be reviewed by the right people.

### P5. Hygiene and gaps — Low/Med

* `rfcs/0000-template.md` hard-codes `@Chris-SimplexityAnalysis` as author and `#00` as related issue — a copy-paste hazard.
* RFC 0001 "Related Issue: #1" — can't verify an issue exists (not in repo).
* README's repository layout omits `funding_strategy_roadmap.md`. The funding doc is arguably not an "idea/RFC" and sits oddly in the root of an engineering repo that will be public; consider whether funding/positioning belongs in a separate private or governance repo.
* No `LICENSE`, `CONTRIBUTING`, `CODE_OF_CONDUCT`, `CODEOWNERS`, `SECURITY`, glossary, ADR log, or roadmap file.
* `assets/` holds one PDF, with no editable source (draw.io/Visio/PPT), a filename with spaces, and a text layer containing only labels. The README promises "wireframes, mockups, ontology diagrams, sample dictionary schemas" but there are none. The RFC and README never link to the PDF.
* The Mermaid diagram flows Dictionaries → Crosswalk → TLO and Crosswalk → Engine, with no arrow from the TLO/RDL to the Engine other than via Crosswalk. It does not show the saved product instance data or the export profiles' layout templates. Minor, but this is the central diagram.
* The repo publishes an organisation's (MIH's) diagram. Check permission.
* The funding doc mixes strategy, tactics, claims about third-party programmes and a pitch; it reads as a proposal text, not an internal plan. Assumptions and unknowns are not separated from assertions.
* **Dates:** All content was authored in a ~90-minute window on 11 Dec 2026. That is fine for an idea repo, but the funding doc's framing (specific programmes, amounts, rule claims) is more confident than a first draft warrants.

---

## 6. Suggested reframing (not a decision, a starting point)

1. **Decide the MIH relationship first (`B1`/`Q2`).** Everything else follows.
2. **Shrink the claim.** Instead of "any dictionary or regulation", state a falsifiable v0 claim, e.g. *"For one product family, the same 20 values entered once produce a valid ETIM-style import file and a draft DoP data set, matching published manufacturer data."*
3. **Prove the semantics with the cheapest possible tool.** A spreadsheet or JSON/SKOS crosswalk and a script can test **T2** before building any UI or ontology extension. If the crosswalk can't round-trip real data, a prettier UI won't fix it.
4. **Treat IES as an export/alignment profile, not the internal model**, unless a concrete benefit is shown (**T3**). Keep the internal model simple (typed property, unit, context, applicability), and project into IES where funders/partners need it.
5. **Start from existing data.** Ingest a spreadsheet/PDF datasheet (possibly with assisted extraction) so the user reviews rather than keys everything (**T5**).
6. **Specify a licence and governance minimum now** (`LICENSE` file, trademark/name policy, contribution terms), even before money.
7. **Write the numbers.** A one-page budget and 3 scenarios turns the funding doc from a narrative into a plan (**B2**).
8. **Interview both sides.** 8–10 manufacturer interviews plus 5–6 buyer-side interviews (merchants, specifiers, main-contractor info managers, MIH staff) before committing to a model.

---

## 7. Open questions

Ordered roughly by how much they block progress. "Blocks" says what can't be decided until answered.

### A. Positioning, ownership, governance

* **Q1.** Why a TLO at all for v1? What does the 4D ontology give us over a SKOS crosswalk plus typed property definitions (value type, unit, applicable class, conditions)? What concrete query, validation or export would be impossible without it? *(Blocks: whole semantic architecture.)*
* **Q2.** What is the relationship with MIH? Is this project MIH's, built for MIH, in competition with MIH, or independent? Who owns the "canonical template" and "Fill the tank" concept? Do we have permission to publish MIH's diagram and terminology? What does "IRM" mean in the diagram? *(Blocks: IP, governance, funding strategy.)*
* **Q3.** Who is "we"? Which legal entity, which people, which roles? Does a consultancy (e.g. Simplexity Analysis) expect to be paid for packs/maintenance, and how is that conflict managed in a "neutral" standard?
* **Q4.** Who governs the canonical RDL and the standard? Decision rights, change process, versioning, deprecation, trademark/name, IPR policy, dispute resolution, and how paying members are balanced against public-interest participants.
* **Q5.** What is the relationship with DBT/IES? Is there any engagement with the IES custodians or `ies-governance`? Would a product extension be accepted as an official IES module, or would it be a private profile? What is the process and timeline?
* **Q6.** Which jurisdictions are in scope for v1? GB, NI, EU, or all? Which regulatory regime does "DoPC" mean in each (EU CPR 2024/3110 DoPC vs UK CPR 2013 DoP/UKCA), and who keeps content current?

### B. Semantic and technical design

* **Q7.** What exactly counts as a "dictionary"? Should the pack format distinguish classification, property template, exchange format and regulatory declaration (**T1**)? Which of the listed items are actually property dictionaries?
* **Q8.** How do we represent context? Test method, conditions, standard edition, declared/measured, class vs value, NPD, not-applicable, unknown. What does the user have to enter, and what does the UI hide? What is the minimum context needed for a mapping to be valid?
* **Q9.** How do we handle partial or lossy mappings (one-to-many, many-to-one, class-bound features, binning of numeric values into enumerations) and communicate loss to the user?
* **Q10.** Should we ingest existing data rather than ask users to key it? Spreadsheet, BMEcat/ETIM file, PDF datasheet (LLM-assisted extraction with human review)? How does that change the product and the competitive position?
* **Q11.** How should variants and ranges be modelled (one product vs family vs SKU), and when does bulk import arrive (before or after cloud)?
* **Q12.** How do we deal with evidence? Test reports, certificates, FPC, notified body references; where are attachments stored; how are they referenced in JSON-LD; who can sign or attest?
* **Q13.** Versioning model. How are dictionary versions, RDL concept changes and saved `.pds.jsonld` files versioned and migrated? What happens to a saved build when a pack is upgraded?
* **Q14.** What is the canonical interchange format (`.pds.json` vs `.pds.jsonld` vs Turtle), with what published schema/context, and is there a stable URI scheme for concepts (and who hosts it)?
* **Q15.** Is SHACL Core enough for thresholds and conditional rules, or do we need SHACL-SPARQL/custom rules? Where do UI hints (grouping, order, help) live, and is that a second schema?
* **Q16.** How are units, precision and locale handled (QUDT/UCUM, conversions, decimal separators), and what languages ship in v1?
* **Q17.** Is IES the right base? Compared with `schema.org`, GS1 Web Vocabulary, bSDD/IFC properties, ECLASS/ETIM RDF, QUDT-based models. How do we reconcile the IES "class membership/state" pattern with property-value data, and are the cited `ies:` terms (`MeasureValue`, `UnitOfMeasure`, `Product`) still current? Which IES version is targeted?
* **Q18.** Why Next.js for a client-only v1? What is the Phase 3 backend that justifies it?
* **Q19.** Security and privacy of imports: policy on remote JSON-LD contexts, sanitisation, and what the app does with uploaded dictionaries (no upload to a server?).
* **Q20.** What about accessibility, offline use and browser support targets?

### C. Dictionaries, rights and the registry

* **Q21.** Do we have the right to redistribute each dictionary? ETIM, Uniclass/NBS, bSDD dictionaries, PDT Norge, EN clause content. What are the licence terms, attribution rules and fees? Can a CC-BY-licensed registry include them?
* **Q22.** Who creates and QAs the mappings, to what standard, with what review, and how is accuracy measured? What is the cost per pack and per update?
* **Q23.** What is the maintenance model when upstream dictionaries release new versions (cadence, owner, funding)?
* **Q24.** How does this relate to bSDD (consume, publish to, replace)? Can we use bSDD as the registry instead of building one?
* **Q25.** What is the phase-1 product family, and will we choose the one most likely to break the design (doors/windows, electrical enclosures) rather than the easiest (insulation)? What are the exact properties, dictionaries, versions and standards in the slice?

### D. Product, UX and users

* **Q26.** Who is the primary user (manufacturer owner, technical author, product engineer, compliance manager) and what is their job-to-be-done in a single session? What triggers it (a buyer request, a regulation, a tender)?
* **Q27.** What does "green" mean? Complete, within range, valid per standard, legally compliant? What wording prevents false assurance?
* **Q28.** What do we do with slots the user cannot fill (needs a test lab; not determined; not applicable)?
* **Q29.** How do we avoid slot overload when several dictionaries are active?
* **Q30.** Does the Pathbuilder metaphor survive contact with users? Test with 5 real manufacturers using a paper/Figma prototype before building.
* **Q31.** Collaboration and persistence. How do multiple people work on one product file in v1? Is emailing JSON acceptable? What are our data-loss mitigations for `localStorage`/IndexedDB?
* **Q32.** Which outputs are really valued by recipients: PDF for humans, ETIM/BMEcat file for a wholesaler, JSON-LD for a platform, COBie for a contractor, IFC property sets for BIM? Have recipients said they will accept our files?

### E. Business model, funding and legal

* **Q33.** What is the budget? Team size, cost per phase, minimum viable run-rate, runway under three funding scenarios.
* **Q34.** Which funding programmes are actually open now, with what intensity and eligibility rules, and does a CLG/CIC doing economic activity qualify for anything beyond the standard business rates (**B3-1**)?
* **Q35.** What is the legal-entity timeline, and is it required before the first bid?
* **Q36.** Who will actually pay, in what amounts, for what? Has any trade body, vendor or tier-1 signalled willingness to pay (not just to pilot)? What evidence would change our minds?
* **Q37.** Is a non-binding LOI the right evidence? Would paid pilots or buyer-side commitments (MIH, merchants, contractors) be more convincing to funders?
* **Q38.** What is the regulatory timeline per market, with sources: when does a UK/EU manufacturer need this, for which product groups?
* **Q39.** How do we measure adoption under a zero-login model (opt-in analytics, counters, partner reporting)? What would funders need to see?
* **Q40.** Are hosted DPP endpoints in scope, and if yes, how do we guarantee 10-year persistence (endowment, escrow, custodian, independent backup)? Who carries the liability?
* **Q41.** Conformance badging: is there a named vendor ready to certify? Who builds and maintains the test suite? What is the fee level?
* **Q42.** Liability and insurance: disclaimers, PI/cyber cover, T&Cs, and the position that the manufacturer remains responsible. Who reviews this?
* **Q43.** Licensing choices: which licence for schemas (CC-BY vs OGL vs CC-BY-SA), software (MIT vs AGPL), and name/trademark? How do we protect against closed forks if that matters (**B3-2**)?
* **Q44.** What is the competitive position relative to MIH, bSDD, ETIM, GS1, NBS, PIM vendors and LLM-based extraction tools? What is the one thing we do that they won't?
* **Q45.** Exit and failure modes. If funding doesn't materialise, what is the fallback (donate to MIH/IES/bSDD, archive, community maintenance)? Define it now because it affects licensing and governance choices.

### F. Repo and process

* **Q46.** Is the RFC process meant to be used now or to be signalled, given a single author and no PR review so far? Who reviews, and what's the quorum?
* **Q47.** Should funding/strategy documents live in a public engineering repo? If yes, remove unverified third-party programme claims or mark them clearly as assumptions.
* **Q48.** Should RFC 0001 be split (see **P4**) before it is circulated for review?
* **Q49.** Where is the editable source for the diagram, and are we allowed to publish it? Should it be re-drawn in Mermaid/draw.io with the RFC's terminology?
* **Q50.** Which issue is `#1` and what does it contain?

---

## 8. Suggested next actions (cheap, high-signal)

1. **Add `LICENSE` files** (software and docs) and a short `GOVERNANCE.md` stub, even if provisional.
2. **Write a one-page MIH relationship note** and get it agreed by whoever speaks for MIH.
3. **Create a glossary** and fix the terminology between the PDF, README and RFC.
4. **Build the crosswalk spike** (spreadsheet/JSON, ≤25 properties, one hard product family, three dictionaries, real manufacturer data) and measure round-trip fidelity.
5. **Re-ground the RFC's IES references** against the current `ies-core`/`ies-top` specs; decide whether IES is the internal model or an alignment profile.
6. **Audit dictionary licences** for the Phase 1 slice.
7. **Draft a one-page budget and three scenarios** and verify each named funding programme and rule claim.
8. **Run buyer-side and manufacturer interviews**; record who has said they will pay or require this.
9. **Split RFC 0001** and fix the template hard-coding.
10. **Replace "compliant" wording in README** with precise language about what the tool does and does not assert.
