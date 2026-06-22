# Changelog — Holocyte Software Development Handbook

All notable changes to the Handbook are recorded here. The Handbook is versioned with **SemVer**:
- **MAJOR** — a change that reverses or removes a standing rule (a mandate/prohibition), or restructures the SOP such that existing project artifacts must change.
- **MINOR** — a new chapter, pattern, template, or practice added without breaking existing ones.
- **PATCH** — clarifications, examples, fixes, and wording that record existing practice without changing it.

Amendments are **governed** (Handbook, final chapter): each entry states *what changed and why*, and clarifications that merely record current practice are labelled `(clarification)`.

---

## [1.0.1] — 2026-06-23 — Public release (MIT)

- Published as a **public, MIT-licensed** repository authored by **Tocvic Meng**. Added `LICENSE` (MIT, © 2026 Tocvic Meng).
- Reframed `README.md` as a public front door: who it is for (fresh coders building a relatively complex project), the purpose (learn from experience already paid for, at the right time), author/copyright, and license. No change to the Handbook's methodology content.

---

## [1.0.0] — 2026-06-23 — First organizational edition

**Summary.** Fused a mature general software-development methodology handbook (the prior *Developer's Handbook*, 28 chapters) with the reusable methodologies proven on a recently-completed large, governed, AI-assisted project, after an independent four-role evaluation (Scientific Advisor, Architect, Dev-Orchestrator, Scientific Coder).

**Retained from the prior handbook** (validated as mature, reusable method): the cost-curve rationale, the six quality dimensions, structural-design priors, requirements & traceability, architecture & design discipline (module table, contracts, data ownership, trust boundaries, NFR budget), estimation & the economy of effort, risk-as-the-steering-wheel, the work-node state machine, build-in-waves, the verification ladder + single gate script + immutable log, the five-zone file system, security-by-design, error-handling/observability, measurements & Goodhart, common pitfalls, coding craftsmanship.

**Added** (net-new reusable methodology proven at scale):
- Honesty-first engineering as a first-class, gate-enforced invariant (abstain over fabricate; no bare numbers; no unmeasured claims; condition-bound labels; two-axis trust; decomposed decisions; no fabricated results).
- Governance-as-code (numbered MUST/MUST-NOT Articles compiled to gates; precedence chain) and the four-document foundation over a machine-readable single source of truth.
- The verifier≠author firewall + mutation-confirmed guards; multi-lens design review + adversarial verification + synthesis.
- Composition-only / byte-identity discipline for monotonic, regression-safe incremental builds.
- The built-vs-validated distinction and honest status/open-gap tracking.
- An AI-assisted delivery part: agent orchestration & roles, model-tier economy, context-budget & milestone-handover continuity.
- A documentation-lifecycle chapter (consolidation → cross-document consistency audit → lock-step) and the takeover test as documentation's definition of done.

**Restructured:** a two-layer spine (invariants stated once → the per-node execution loop); a **scaling dial** (project type × failure-cost → a named rigor profile shown at solo / small / large weights); reference patterns split into *methodology patterns* (named process modules) and *implementation patterns* (code idioms); the knowledge-base material demoted to an optional, project-type-gated annex.

**Merged/cut:** the standalone flow-chart and the triple-serialized phase lists collapsed into one canonical lifecycle plus one checklist; CI/CD folded into the gates chapter; code-snippet patterns moved to an appendix.
