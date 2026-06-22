# Holocyte Software Development SOP

This directory holds **Holocyte's organizational Software Development Handbook** — a methodology-centric, continuously-iterated guide and Standard Operating Procedure (SOP) for building software and running large projects. Its job is to make development **quality, efficiency, and consistency** repeatable, and to let an unfamiliar team member (human or AI agent) **take over work from the artifacts alone**.

## What's here

| File / folder | Purpose |
|---|---|
| **`Software_Development_Handbook.md`** | The Handbook itself — the canonical methodology + SOP. Read this. |
| **`templates/`** | Copy-paste artifacts the Handbook refers to (Constitution, ADR, node spec, gate log, milestone handover, node handoff, doc-consistency audit, dashboard). Start every project by copying these. |
| **`CHANGELOG.md`** | The living-SOP version history. The Handbook is versioned (SemVer); amendments are governed (see the Handbook's final chapter). |
| **`_working/`** | Working inputs used to build this SOP (e.g. the reusable-methodology brief distilled from completed projects). Not part of the SOP itself; kept for provenance. |

## How to use it

- **New to a project?** Read Handbook **Part 0 (Orientation)** — it ends with *"Your first work-node, end to end,"* a single worked pass through the whole loop before any theory.
- **Starting a project?** Set the **rigor profile** (Handbook §0.3, the scaling dial), copy the relevant `templates/`, and follow the per-node cadence (Part III).
- **Looking something up?** The Handbook's Part IX is reference — methodology patterns, pitfalls, per-profile checklists, glossary, templates index.

## Status

- **Version 1.0** (see `CHANGELOG.md`). This is the first organizational edition: it fuses a mature general software-methodology handbook with the reusable methodologies proven on a recently-completed large, governed, AI-assisted project.
- **Living document.** It is expected to grow with every project. Proposed changes follow the governance rule in the Handbook's final chapter (versioned, with rationale; a clarification that merely records existing practice is labelled as such).
