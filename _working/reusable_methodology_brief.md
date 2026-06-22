# Reusable Methodology Brief — distilled from a recently-completed project

*Input for the four-role evaluation of the existing Developer's Handbook. This captures the **reusable process patterns** that emerged from building a large, governed, AI-assisted software project end-to-end (a 51-build-unit scientific design toolkit, taken from constitution → architecture → full implementation → consolidated documentation). It deliberately omits domain/technical specifics. The goal is to fold these patterns into a new organizational Software Development Handbook / SOP.*

---

## A. Governance-as-code (a written constitution above the code)

- A single **highest-authority document** ("Constitution") states the project's **scope, objectives, and non-negotiable principles** as numbered **Articles** — affirmative **mandates** ("MUST do") and **prohibitions** ("MUST NOT do"). Every lower document and every line of code is subordinate to it; a strict **precedence chain** resolves conflicts (Constitution → Architecture → Engineering plan → Dashboard → implementation).
- The mandates/prohibitions are not decorative: most are compiled into **automated checks** in the build (a prohibition with no enforcing gate is a known gap, tracked openly).
- **Honesty invariants** are first-class constitutional rules (see §H): no unmeasured claims, no fabricated precision, condition-bound labels.
- Amendments are governed (versioned, with rationale); clarifications that merely record existing practice are marked as such.

## B. The four-document foundation (clean role separation, single source of truth)

The project's knowledge consolidated into **four foundational documents**, each with one job, no overlap:
1. **Constitution** — *why / what* (scope, objectives, principles).
2. **Architecture** — *how it is built* (module responsibilities, algorithms, relationships; how they realize the Constitution).
3. **Engineering plan** — *how to build it, in what order, under what gates* (waves, build order, quality gates, milestone control).
4. **Dashboard** — *current state* (what is built, what is pending, risks and mitigations).

- A separate **machine-readable single source of truth** (a dependency-graph file) holds the build DAG; both the docs and the gate-runner tool are generated from / validated against it — eliminating doc drift.
- **No duplication:** a fact is *owned* by exactly one document; others point to it. Duplicated content is treated as a future-drift hazard.
- Superseded material is **archived, not deleted** (moved to a `superseded/` area with a mapping index), so historical provenance and old cross-references still resolve.

## C. The gate-driven work-node cadence (the core build loop)

Work is decomposed into small **nodes** (units of work with a stable public interface + a sufficient test surface, not a line-count target). Each node runs a **locked, non-negotiable cadence**:

> **build → run the mechanizable gates → independent audit → record the result → mark PASSED → commit → next node**

- **Mechanizable gates** run first and must all pass: tests, linter, type-checker, project-specific invariant linters (e.g. "no bare/un-provenanced outputs"), a precondition check ("every upstream dependency already passed"), and a build-graph reconciliation.
- A node does **not** advance until its gate passes. The cadence is the same for every node — predictable, auditable, resumable.

## D. The verifier≠author firewall + mutation-tested guards (independent verification)

- The **auditor of a node must not be its author.** Independence is recorded and enforced (an "author == verifier" state fails the gate). This is the single most load-bearing quality practice.
- Every safety-critical guard ("firewall") ships with a **pre-declared negative test** that is **mutation-confirmed**: the test must *fail* if the guarded behavior is deleted/broken. A guard whose deletion breaks no test is not trusted.
- The independent audit is adversarial — it tries to *refute* the node, not bless it — and is recorded as an explicit verdict (approved / revision-required / redesign).
- Independence must **survive context resets / handoffs**: a rule prevents a single agent (or person) from becoming both author and verifier of the same firewall after a session boundary.

## E. Composition-only / byte-identity discipline (safe incremental building)

- New work **composes** already-approved ("frozen") units; it never edits them. Building on frozen foundations is verified mechanically: the diff on a frozen file must be **empty** (byte-identical), and a lock-step check confirms the frozen set is unchanged.
- This makes a large build **monotonic and regression-safe**: each increment can only add, and the audited foundation can never silently drift.

## F. Build in waves over a dependency DAG

- Nodes are scheduled in **waves** derived from the dependency graph: independent nodes in a wave build in parallel; a wave completes before the next begins; the critical path is explicit.
- A **milestone sign-off** is a hard serial gate between phases with an explicit, enumerated checklist (e.g. "all N nodes passed; foundation byte-identical; all firewalls re-derived; …"). Sign-off criteria are counted and tracked.

## G. Multi-lens review before building, and adversarial verification after

- Before committing to a design, it is reviewed through **multiple independent expert lenses in parallel** (e.g. a scientific/feasibility lens + a usability/operability lens), each producing an independent verdict; conflicts are surfaced and reconciled; the design is revised before any code.
- After building, findings are **adversarially verified** (independent skeptics try to refute each claim/finding; a finding survives only if it withstands refutation). Diverse lenses catch failure modes that redundant identical reviewers miss.
- **Synthesis** is a distinct step: independent outputs are merged by a separate pass that resolves conflicts and keeps the best of each.

## H. Honesty-first engineering (abstain over fabricate)

- **Abstention is a first-class result.** When no validated model/answer covers a case, the system returns an explicit, typed "not modeled / not configured" result carrying a *reason, a quantified cause, and a ranked next-best action* — never a silent failure or an invented number.
- **No bare numbers:** every quantitative output carries provenance/uncertainty; a linter enforces this.
- **No unmeasured claims:** no performance/saving/accuracy figure is asserted until measured on the real system; inherited or projected figures are explicitly labeled "projected, not measured."
- **Condition-bound labels:** a result is valid only within its stated conditions and must not be transferred outside them.
- **Two-axis trust:** every datum carries *how strong the evidence is* × *how authoritative the source is*; only strong-evidence-from-an-authoritative-source may be a production default.
- **Decomposed decisions:** rank on a transparent multi-criteria profile, never a single opaque score; near-ties resolve to "abstain / escalate," not a forced pick.

## I. AI-assisted, agent-orchestrated development (the modern multiplier)

- Work is coordinated by an **orchestrator** that runs a disciplined **design → implement → audit → fix → approve** cycle, one node at a time.
- **Model-tier economy:** match the model/effort to the task — the most capable models for design, audit, and novel/high-risk work; lighter models for routine/boilerplate. Document the choice.
- **Parallel independent agents** are used wherever independence is the point: multi-lens review, per-finding verification, doc-consistency audits, large consolidations. They run concurrently and are then synthesized.
- **Roles** are explicit (design authority / implementer / domain advisor / orchestrator); separation of concerns applies to roles as well as modules.

## J. Context-budget & continuity discipline (long projects, finite context)

- Treat the working-context budget as a managed resource (green/yellow/red zones); **compress or hand off before** starting work that would exhaust it, never after.
- **Milestone handover documents** make every phase boundary a safe resume point; a project must be resumable by a new person/agent from the artifacts alone.
- A **persistent memory / decision log** records the non-obvious *why* (decisions, constraints, rejected options) that the code and git history do not capture.

## K. Documentation lifecycle & onboarding readability

- Documentation is **consolidated** into the minimal canonical set, **audited for cross-document consistency** (an independent pass that checks the *relationships* between documents — gaps, contradictions, duplication — not just each in isolation), and kept in lock-step with the code.
- **Front-door vs internal-spec distinction:** the entry-point document (README) is written in **plain language for a newcomer** — internal codes/IDs are replaced with descriptive phrases, and any code that remains is introduced by a plain description and/or indexed. Internal specs may use precise codes because they carry their own indexes.
- The test of good documentation is **takeover**: can an unfamiliar team member become productive from the documents alone?

## L. Open, honest status tracking

- A live **dashboard** distinguishes "**code built / gates passed**" from "**validated / accepted**" — completing the build is never conflated with the work being proven.
- **Open items are tracked honestly** (including known gaps, e.g. a documented-but-not-yet-enforced obligation) rather than hidden; risks carry owners and mitigations.

---

### How these relate to the existing Handbook (for the evaluators)
The existing Handbook already contains adjacent material — a work-node lifecycle, build-in-waves, a verification ladder / quality gates, a knowledge base, the five-zone file system, security-by-design, and measurements. The patterns above are largely **refinements proven by running such a method at scale with AI agents**: the verifier≠author firewall + mutation testing, composition/byte-identity, governance-as-code with a precedence chain, the four-document foundation + single source of truth, honesty-first invariants, agent orchestration + model-tier economy, and the documentation-consolidation/onboarding-readability discipline. Evaluate which of these the Handbook covers well, covers weakly, or omits — and how a rewrite should integrate them.
