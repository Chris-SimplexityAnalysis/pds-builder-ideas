# Product Data Sheet (PDS) Builder — Ideas & RFCs

This repository is our workspace for brainstorming, debating technical trade-offs, and documenting key design decisions before writing code.

## Project Vision

*   **What we are building:** A utility-first Product Data Sheet (PDS) builder that lets manufacturers enter their product data once against a canonical model—grounded in a Top-Level Ontology (TLO) derived from `IES-Org/ont-ies`—and validate or export it against any industry Data Dictionary or regulatory standard.
*   **Who it is for:** Small manufacturers, product engineers, and technical authors who need their product specifications to comply simultaneously with regulatory frameworks (e.g., DoPC / EN standards) and industry data dictionaries (e.g., ETIM, Uniclass/COBie, BIM/IFC, PDT Norge, or custom buyer dictionaries).
*   **UX Philosophy (The "Character Builder + Custom Packs" Model):** Inspired by Pathbuilder 2e, the app skips login walls and complex ontology tooling in favor of a single-screen, slot-based workspace. Users pick a product archetype, toggle or import their chosen Data Dictionaries like "sourcebooks," fill highlighted requirement slots once, and generate compliant Product Data Sheets (PDF, JSON-LD, or Turtle/CSV).
*   **Current focus:** Defining the `ont-ies`-derived canonical product ontology and Reference Data Library (RDL), building the SHACL-driven slot UI, and supporting pluggable Data Dictionary packs.
*   **Out of scope (for v1):** User authentication, multi-tenant cloud databases, and acting as a legal certifying body.

---

## Repository Layout

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── idea-pitch.md        # Template for quick, rough pitches
│   └── pull_request_template.md # Checklist for submitting RFCs
├── rfcs/
│   ├── 0000-template.md         # Master RFC template (copy this for new proposals)
│   └── 0001-initial-architecture.md
├── assets/                      # Wireframes, mockups, and reference diagrams
└── README.md
```

---

## How to Propose an Idea

### 1. Pitch a rough idea (low friction)
Before spending time on a full design doc, test the waters:
*   Open a new **Issue** using the **Idea Pitch** template (or start a thread in **Discussions**).
*   Describe the problem, your rough solution, and any open questions.
*   Gather initial feedback to confirm the idea is worth exploring further.

### 2. Draft an RFC
Once an idea has traction and requires a concrete decision:
1.  Create a new branch from `main` (e.g., `rfc/dictionary-schema`).
2.  Copy `rfcs/0000-template.md` and rename it with the next sequential number (e.g., `rfcs/0002-dictionary-schema.md`).
3.  Fill out the sections. Add any supporting sketches or diagrams to `assets/` and link them in your doc.
4.  Set the status at the top of the file to **In Review**.

### 3. Open a Pull Request for review
*   Open a PR targeting `main` and fill out the PR checklist.
*   Call out the specific feedback you need most (e.g., architecture, ontology mapping, edge cases, or scope).
*   Collaborators review the proposal using line-by-line PR comments. Update the document as discussions resolve.

### 4. Reach a decision
*   **Accepted:** Update the RFC status to **Accepted** and merge the PR into `main`. It is now ready to be broken down into implementation Issues.
*   **Rejected / Deferred:** Update the status to **Rejected**, add a brief note summarizing why, and close the PR (or merge it into `rfcs/` if you want the rejected context easily searchable in the main branch).

---

## RFC Status Guide

| Status | Meaning |
| :--- | :--- |
| **Draft** | Work in progress; not ready for formal review. |
| **In Review** | Open as a PR and actively collecting feedback. |
| **Accepted** | Approved and merged; ready for implementation. |
| **Rejected** | Not moving forward; preserved for historical context. |
