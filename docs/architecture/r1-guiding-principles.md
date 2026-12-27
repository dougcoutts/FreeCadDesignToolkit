# Release 1 — Architectural Guiding Principles

**Status:** Agreed guiding principles; logical architecture review pending  
**Updated:** 2026-12-27  
**Scope:** FreeCAD Engineering Toolkit

## Purpose

The primary purpose of the FreeCAD Engineering Toolkit is to better enable AI agents to create, modify and verify CAD models using FreeCAD. The toolkit contributes to managing the engineering design process, but engineering process management is a supporting capability, not its primary purpose.

## Guiding principles

| ID | Principle | Description |
|---|---|---|
| GP-01 | CAD-centric | Improve AI agents' effectiveness in creating and modifying FreeCAD models. |
| GP-02 | AI enablement | Provide agents with the information and tools necessary to perform useful CAD work. |
| GP-03 | Human-directed | Support the human designer without imposing a formal engineering management process. |
| GP-04 | Minimum necessary structure | Introduce entities, relationships and business rules only where they provide demonstrable value. |
| GP-05 | Progressive formalization | Allow design information to evolve from informal concepts into precise, verifiable requirements. |
| GP-06 | Continuity | Preserve sufficient design knowledge to enable subsequent AI-assisted work. |
| GP-07 | Simplicity | Favor straightforward, local software components and storage mechanisms. |
| GP-08 | Iteration | Support iterative design development, including forking from previous design revisions to investigate alternatives or develop new designs while preserving design history. |

## GP-08 — Iteration and design lineage

The toolkit supports continued refinement of a design, investigation of alternative design approaches, and development of new designs based on a previous revision. Forking preserves the original design and its history.

```mermaid
flowchart LR
    R1["R1"] --> R2["R2"]
    R2 --> R3["R3"] --> R4["R4"]
    R2 --> A1["A1"] --> A2["A2"]
    R2 --> B1["B1"] --> B2["B2"]
    R4 --- REF["Continued refinement"]
    A2 --- ALT["Design alternative"]
    B2 --- DER["Derivative design"]
    classDef main fill:#e2e8f0,stroke:#64748b,color:#172033
    classDef alternative fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef derivative fill:#e0e7ff,stroke:#6366f1,color:#312e81
    class R1,R2,R3,R4 main
    class A1,A2 alternative
    class B1,B2 derivative
```

*Illustrative design lineage, with two forks originating from revision R2. Revision identifiers are illustrative, not a prescribed numbering convention.*

The existing Release 1 logical data model accommodates basic forking through the predecessor relationship between Design Revisions. This capability should be preserved during the logical architecture review. Release 1 shall support forking, but shall not require or implement branch merging, formal alternative selection, or Git-like version control for CAD model files. Whether a derivative design remains within the same project or establishes a new project is an open design question.

## Documentation convention — Mermaid

All diagrams in the toolkit's project documentation shall be authored in Mermaid so that humans and AI agents can readily interpret and edit the underlying text. Keep Mermaid source with the documentation, using fenced Mermaid blocks in Markdown or source-controlled `.mmd` files as appropriate.

## Application to Release 1

These principles are the baseline for reassessing Release 1 functional scope and logical architecture. Evaluate proposed capabilities against their contribution to AI-assisted FreeCAD model development; simplify entities, relationships and rules where appropriate. The existing [design-led engineering architecture](design-led-engineering.md) and Release 1 logical data model remain subject to this review.

Previously agreed physical architecture decisions remain valid: one JSON file per project, including the journal, with the schema version embedded in the file. No change to the logical model or implementation is implied by adopting these principles alone.
