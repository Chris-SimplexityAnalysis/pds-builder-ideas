# RFC 0001: Ontology-Backed Product Data Sheet Builder (TLO + Pluggable Data Dictionaries)

- **Status:** Draft
- **Author(s):** @Chris-SimplexityAnalysis
- **Related Issue:** #1

## Summary
Build a zero-login, single-screen web application (modeled on Pathbuilder 2e) that allows manufacturers to enter product data once and generate compliant Product Data Sheets against **any** target Data Dictionary or regulatory standard. Under the hood, all product properties and dictionary templates resolve to a single Top-Level Ontology (TLO) derived from the UK Government's **Information Exchange Standard (`IES-Org/ont-ies`)** and an extensible **Reference Data Library (RDL)**. Users can toggle pre-loaded industry dictionaries (ETIM, Uniclass/COBie, BIM/IFC, PDT Norge, DoPC) or import custom Data Dictionaries to dynamically drive required UI slots and exports.

## Motivation
Manufacturers rarely face just one standard. The same physical product (for example, an insulation board or electrical enclosure) often needs its properties expressed simultaneously for regulatory Declarations of Performance and Conformity (DoPC / EN standards), ETIM (`ECxxxxxx`), Uniclass/NBS/COBie (`Pr_xx_xx`), BIM/IFC, and regional dictionaries like PDT Norge.

Maintaining direct point-to-point mappings between every dictionary creates an N x N maintenance trap. By grounding a Canonical Product Schema in an `ont-ies`-derived TLO and RDL:
1.  **Every dictionary becomes a view over the same model:** Differing labels (e.g., *"Thermal transmittance"* vs. *"U-value"*) resolve to the same underlying TLO measurement concept and RDL identifier.
2.  **Users bring their own Data Dictionaries:** Just as Pathbuilder lets players load Custom Packs, manufacturers or trade bodies can load custom data dictionaries into the builder without changing application code.
3.  **Zero ontology friction for end users:** Manufacturers interact strictly with simple red/green Pathbuilder-style requirement slots while semantic mapping and validation happen invisibly.

## Proposed Architecture & UX Approach

### 1. Semantic Backbone (`ont-ies` TLO + RDL + Canonical Crosswalk)
Rather than inventing bespoke JSON form schemas per standard, the data model separates structure, meaning, and dictionary presentation into three layers:

```mermaid
flowchart TB
    subgraph Dictionaries["Pluggable Data Dictionaries ('Sourcebooks')"]
        DoPC[DoPC / EN Standards]
        ETIM[ETIM]
        Uniclass[Uniclass / NBS / COBie]
        IFC[BIM / IFC & PDT Norge]
        Custom[User-Imported Dictionary]
    end

    subgraph Canonical["Canonical Layer"]
        Crosswalk[SKOS / Crosswalk Mappings & SHACL Shapes]
        RDL[(Reference Data Library - RDL)]
        TLO["TLO Model (Derived from IES-Org/ont-ies)"]
    end

    subgraph App["Pathbuilder-Style Client App"]
        Engine[Slot & Validation Engine]
        UI[3-Zone Builder UX]
        Export["Outputs: PDF Data Sheet | JSON-LD / RDF | CSV"]
    end

    Dictionaries --> Crosswalk
    Crosswalk --> TLO
    TLO <--> RDL
    Crosswalk --> Engine
    Engine <--> UI
    Engine --> Export
```

*   **Top-Level Ontology (`ont-ies` profile):** Reuses core 4D patterns from `IES-Org/ont-ies` (`ies-top` / `ies-core`) so products (`ies:Entity` / product classes), tested states (`ies:State`), physical measurements (`ies:Measure`, `ies:MeasureValue`, `ies:UnitOfMeasure`), classification codes (`ies:Identifier` / `ies:NamingScheme`), and test certificates (`ies:Document` / `ies:Assess`) share one consistent structure.
*   **Reference Data Library (RDL):** Stores canonical concept URIs for product types, measurable properties (e.g., *Core thermal conductivity*, *Reaction to fire*, *Airborne sound insulation*), and standard units.
*   **Canonical Crosswalk & SHACL Shapes:** `ont-ies` already uses **SHACL** for constraint validation. Each Data Dictionary or regulatory standard is packaged as:
    1.  **Terminology mapping (SKOS / RDFS):** Maps dictionary-specific codes and preferred/alternative labels (e.g., ETIM `ECxxxxxx`, Uniclass `Pr_xx_xx`, EU `EN xxx`) to canonical RDL property URIs.
    2.  **Constraint shape (SHACL):** Declares which canonical properties are required, allowed units/datatypes, pass/fail thresholds, and conditional rules for that product class.

### 2. Three-Zone Pathbuilder UX with Dictionary Packs
*   **Top Utility Bar (Product Identity & Dictionary Manager):**
    *   Inputs for Product Name, Manufacturer, SKU/Model, and Canonical Product Type.
    *   **`Data Dictionaries` Button (Pathbuilder "Custom Packs" pattern):** Opens a modal where users toggle built-in dictionaries (e.g., *EU DoPC + ETIM + Uniclass*) or upload a custom Data Dictionary file (JSON/CSV template, SKOS/Turtle, or bSDD export).
    *   **Export Controls:** `Save Build (.pds.json)` and **`Generate Data Sheet`** (allows switching output profile between Canonical PDS, DoPC layout, ETIM sheet, or COBie/JSON-LD export).
*   **Left Pane — Dynamic Canonical Slot List:**
    *   Merges the SHACL requirements of all active Data Dictionaries into one deduplicated list of canonical slots.
    *   Each slot displays badges indicating *which* active dictionaries require it (e.g., `Thermal Transmittance (U-value) [DoPC] [ETIM] [Uniclass]`).
    *   Unfilled or out-of-range slots highlight in red; conditional properties appear automatically as parent values are selected.
*   **Right Pane — Terminology-Aware Inspector & Live Sheet Preview:**
    *   **Inspector Tab:** Clicking a slot shows the canonical input field alongside exact cross-referenced terms, codes, and clause rules for every active dictionary (so the user sees both the ETIM feature code and the EN regulatory clause in one place).
    *   **Live Preview Tab:** Real-time preview of the Product Data Sheet rendered using the currently selected dictionary's terminology and layout.

### 3. Technical Stack (Local-First MVP)
*   **Frontend Framework:** Next.js + TypeScript + Tailwind CSS (high-density, flat utility interface).
*   **Client Semantic & Validation Engine:** Lightweight JavaScript RDF/SHACL toolkit (e.g., `N3.js` + `rdf-validate-shacl` or compiled JSON-LD/SHACL profiles) running entirely in the browser so validation and crosswalk lookups remain instant with zero backend latency.
*   **Dictionary Ingestion ("Fill the Tank" Pipeline):** Build-time and client-side importer scripts that normalize common dictionary formats (CSV property tables, SKOS/OWL files, bSDD JSON) into ready-to-load TLO-mapped Dictionary Packs.
*   **Persistence & Export:** Browser `localStorage` + portable JSON-LD project files (`.pds.jsonld`), paired with client-side PDF generation for human-readable Product Data Sheets.

## Phased Delivery Plan
1.  **Phase 1 — TLO Core & Canonical Crosswalk Slice:** Define the `ont-ies` product extension + starter RDL for one construction/manufacturing product family (e.g., thermal insulation or doors/windows), encoding crosswalks across 3 dictionaries (DoPC, ETIM, Uniclass) to prove enter-once, export-many.
2.  **Phase 2 — User-Uploaded Custom Dictionaries:** Ship the client-side "Custom Dictionary Pack" importer with an interactive crosswalk helper so users can map unaligned custom CSV/SKOS properties to canonical RDL terms in the UI.
3.  **Phase 3 — Automated "Fill the Tank" Registry & Cloud Sync:** Pre-package open industry data dictionaries into a searchable community registry and add optional cloud workspaces for manufacturers managing full SKU catalogs.

## Alternatives Considered
*   **Hardcoded JSON Forms per Standard:** Faster for a single standard, but forces users to re-enter identical physical properties when targeting a second dictionary (e.g., moving from DoPC to ETIM) and cannot ingest external RDF/SKOS industry dictionaries cleanly.
*   **Full Server-Side Triple Store (GraphDB / Jena) for v1:** Necessary if querying millions of cross-industry product graphs centrally, but overkill for an anonymous, single-product builder where in-memory RDF/JSON-LD datasets and SHACL shapes validate in milliseconds in the browser.
*   **Direct Dictionary-to-Dictionary Translation (No TLO):** Breaks down as soon as dictionary concepts overlap partially (e.g., differing temporal states, measurement conditions, or unit conventions), which a 4D TLO derived from `ont-ies` explicitly disambiguates.

## Risks & Open Questions
*   **Hiding Ontology Complexity:** Small manufacturers will abandon the tool if exposed to URIs, triples, or OWL jargon. Every TLO and SHACL construct must stay strictly behind clean builder UI primitives.
*   **Unmapped Terms in User-Uploaded Dictionaries:** When a user imports a custom Data Dictionary containing a property not yet in our RDL, how should the UX handle it—prompt a quick manual link to an existing canonical slot, or spawn a temporary "custom extension slot"?
*   **`ont-ies` Extension Governance:** Should our manufacturing/product domain extension align strictly with `IES-Org/ies-core` and `ies-env-building` namespaces so our `.pds.jsonld` exports remain directly interoperable with wider UK Digital Twin / IES ecosystems?
*   **Reference Product Category:** Which concrete product type from our canonical mapping (e.g., thermal/acoustic insulation panels) should serve as our Phase 1 vertical slice?
