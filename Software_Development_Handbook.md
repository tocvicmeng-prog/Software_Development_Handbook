# The Holocyte Software Development Handbook & SOP

**A methodology for building solid software — from first principles to ship — at any project size, by humans and AI agents together.**

`Version 1.0.0 · 2026-06-23 · living document (see Ch. 30, Governing this SOP)`

---

> **What this is.** A reusable, methodology-centric guide and Standard Operating Procedure. It is not a tutorial for a language or a framework; it is the *process* by which we turn an intent into software that is correct, economical, secure, and trustworthy — and that another person can take over. It is deliberately technology-neutral: tools change, the method does not.
>
> **What it is for.**
> 1. **Quality, efficiency, consistency** — the same disciplined loop on every project, so outcomes don't depend on who happened to build it.
> 2. **Takeover** — an unfamiliar team member (or a fresh AI agent) can resume work from the written artifacts alone. This is the Handbook's single hardest test, and its definition of done for documentation.
> 3. **Scale in both directions** — the same method dials down to a weekend script and up to a governed, safety-critical, multi-month build.
>
> **How to read it.** Part 0 orients you and ends with one worked pass through the whole loop. Part I states the invariants that never bend. Parts II–IV are the spine you execute. Parts V–VII are discipline and delivery. Part VIII shows the method at three sizes. Part IX is reference. Read Part 0 once; consult the rest.

---

## Table of contents

**PART 0 — ORIENTATION**
- 0.1 Who this is for, and the takeover test
- 0.2 Why you need a method: the cost curve
- 0.3 The scaling dial — match rigor to the project
- 0.4 The cycle on one page
- 0.5 Your first work-node, end to end

**PART I — INVARIANTS (the things that never bend)**
- 1. Six dimensions of good software
- 2. Principles of structural design
- 3. Honesty-first engineering
- 4. Governance and precedence
- 5. Independence and adversarial verification

**PART II — PLAN BEFORE YOU CODE**
- 6. Requirements and traceability
- 7. The four-document foundation and the single source of truth
- 8. Architecture and design discipline
- 9. Multi-lens design review
- 10. Estimation, economy, and model-tier selection
- 11. Risk is the steering wheel

**PART III — THE BUILD LOOP (the execution spine)**
- 12. The work-node lifecycle and the locked cadence
- 13. Compose, don't edit: byte-identity discipline
- 14. Build in waves over the dependency graph
- 15. Built is not validated: honest status

**PART IV — VERIFY & SHIP**
- 16. Quality gates: the verification ladder
- 17. Testing, including mutation-confirmed guards
- 18. Adversarial verification and synthesis
- 19. Version control and review-as-a-gate
- 20. Continuous integration and delivery

**PART V — BUILD DISCIPLINE (craft reference)**
- 21. Coding standards and craftsmanship
- 22. File zones and the frozen set
- 23. Security by design
- 24. Error handling, logging, and observability

**PART VI — AI-ASSISTED DELIVERY (the modern multiplier)**
- 25. Agent orchestration and explicit roles
- 26. Model-tier economy
- 27. Context budget and milestone handover

**PART VII — KNOWLEDGE, MEASUREMENT & DOCUMENTATION**
- 28. Measurements that matter
- 29. The documentation lifecycle and the takeover test
- (Annex K) Knowledge base — for knowledge-intensive projects only

**PART VIII — SCALING THE METHOD**
- The lifecycle at three weights; per-profile matrices

**PART IX — REFERENCE**
- Methodology patterns · Implementation patterns · Common pitfalls · Per-profile quick-start checklists · Templates index · Glossary · Tool categories
- 30. Governing this SOP (how the Handbook itself iterates)

---
---

# PART 0 — ORIENTATION

## 0.1 Who this is for, and the takeover test

This Handbook serves two readers and asks one thing of every artifact it produces.

- **The builder** — whoever (or whatever) writes the code: a solo developer, a team member, or an AI coding agent under an orchestrator. They need the loop, the gates, and the checklists.
- **The steward** — whoever owns the project's health: a lead, an architect, an orchestrator. They need the governance, the audit, the scaling dial, and the status.

**The takeover test** is the bar the whole method is tuned to clear:

> *Could a competent person who has never seen this project become productive — find the current state, the next task, the rules, and the reasons — from the written artifacts alone, without interrupting anyone?*

If yes, the project is healthy. If no, the gap you found is the most important thing to fix. Every practice below is justified, in the end, by whether it makes takeover possible. (This is also why the method is friendly to AI agents: an agent is *always* a fresh takeover.)

## 0.2 Why you need a method: the cost curve

A defect costs more to fix the later it is found. A wrong assumption caught in a requirements review costs a conversation; the same assumption caught in production costs an incident, a hotfix, a post-mortem, and trust. Plotted against time, the cost of fixing a problem rises steeply — often by an order of magnitude per phase.

Every practice in this Handbook is one of two moves against that curve:

1. **Push discovery left** — find the problem earlier (a review, a type, a test, a gate) where it is cheap.
2. **Bound the blast radius** — when something is wrong, make sure it can only damage a little (a contract, a trust boundary, a frozen interface, a fail-closed default).

Two themes run through everything and are worth stating as commitments:

- **Economy.** Over-engineering is a defect, not a virtue. Effort is finite; spend it where the decision value exceeds the cost. A method that adds ceremony without reducing risk or cost has failed its own test.
- **Security and robustness.** Assume hostile input and partial failure. The cheapest security is designed-in at a boundary; the cheapest robustness is a system that fails loudly and closed.

> **A method is not bureaucracy.** Bureaucracy adds steps that protect the process; a method adds steps that reduce risk or cost. If a step does neither at your project's size, the **scaling dial** (next) tells you to turn it off.

## 0.3 The scaling dial — match rigor to the project

The single most common failure of a methodology is being applied at the wrong weight: heavyweight ceremony on a throwaway script, or no discipline on a system that can hurt someone. So before anything else, **set the dial.** Classify the project on two axes:

- **Failure cost** — what happens when it's wrong? *Cosmetic* (a annoyance) → *Costly* (lost money/time/data) → *Critical* (safety, irreversibility, regulatory, scientific truth).
- **Change pressure / lifespan** — *Throwaway* (used once) → *Living* (maintained, extended, handed over).

These select a **rigor profile**. The profile is not advice; it *mechanically selects which gates, documents, and review lenses turn on.* Every chapter carries a **`▸ Dial`** note telling you what it looks like at each weight.

| Profile | Typical project | What turns on |
|---|---|---|
| **Solo** | a script, a spike, a one-person tool | the loop + the gates you can run locally; one short combined Constitution+Architecture note; a TODO dashboard; self-review + mutation-check the risky parts. Skip formal independent audit, waves, byte-identity. |
| **Small** | a maintained product, a small team | the four documents (lightweight); the full per-node cadence with **self**-audit; reviewer≠author on protected code; waves where parallelism pays; honesty gates linted; milestone handovers. |
| **Large / Critical** | governed, safety/▸truth-critical, multi-month, multi-agent | everything: governance-as-code with Articles compiled to gates; the machine-readable single source of truth; **independent** verifier≠author audit recorded and enforced; mutation-confirmed guards; composition/byte-identity every increment; counted milestone sign-offs; multi-lens review + adversarial verification; cross-document consistency audits. |

> **Rule:** set the profile in the project's Constitution on day one, and re-evaluate it at each milestone. *Raising* the dial mid-project is normal as stakes grow; *lowering* it requires a recorded decision.

## 0.4 The cycle on one page

Everything in Parts III–IV is one loop, run on one small unit of work (a **work-node**) at a time. Pin this to the wall.

```
            ┌───────────────────────────────────────────────────────────┐
            │   PLAN (once per project, then per milestone)              │
            │   requirements → 4 documents over 1 source of truth →      │
            │   architecture → multi-lens review → risk-first wave plan  │
            └───────────────────────────┬───────────────────────────────┘
                                        │  one work-node at a time
                                        ▼
   ┌─────────────────────────  THE LOCKED CADENCE  ──────────────────────────┐
   │                                                                          │
   │   build  →  mechanizable gates  →  independent audit  →  record  →       │
   │   mark GATES-PASSED  →  commit  →  next node                             │
   │      │            │                    │                                 │
   │      │            │                    └─ verifier ≠ author; adversarial; │
   │      │            │                       mutation-confirmed guards       │
   │      │            └─ tests · lint · types · honesty linter · precondition │
   │      │               (upstream passed) · byte-identity of the frozen set  │
   │      └─ compose frozen units, never edit them                            │
   │                                                                          │
   │   if a gate fails → fix → re-run (≤ 3 rounds, then escalate to REDESIGN) │
   └──────────────────────────────────────────────────────────────────────────┘
                                        │  nodes complete a wave
                                        ▼
            ┌───────────────────────────────────────────────────────────┐
            │   MILESTONE SIGN-OFF (counted checklist) → then VALIDATE    │
            │   built ≠ validated: acceptance closes the loop            │
            └───────────────────────────────────────────────────────────┘
```

Three properties make this loop trustworthy, and they are the Handbook's spine:
- **It is gated** — a node cannot advance until mechanical checks pass (Ch. 16).
- **It is independent** — the verifier is not the author, and the guards are proven able to fail (Ch. 5, 17, 18).
- **It is monotonic** — new work composes frozen work and never edits it, so the audited foundation cannot silently drift (Ch. 13).

## 0.5 Your first work-node, end to end

Before the theory, walk the loop once. A **work-node** is the smallest unit with a stable public interface and a sufficient test surface — *not* a line-count target. Suppose the node is *"parse and validate an input record."*

1. **Read the spec / protocol.** What is the interface (inputs, outputs, errors), the algorithm, the test cases, the performance budget? If something isn't specified, you'll make the smallest safe assumption and **mark it** (`# ASSUMPTION:`), then surface it at handoff. (Ch. 8, 21)
2. **Confirm preconditions.** Every upstream node this one depends on is already GATES-PASSED. If not, you're building on sand — stop and reorder. (Ch. 12, 16)
3. **Build it**, composing the frozen units it depends on. You do **not** edit those units; you call them. (Ch. 13)
4. **Self-verify.** Run the self-debug checklist (control flow, types, shapes, edges, overflow) and the self-test checklist (smoke, every spec case, boundaries, error cases, a **negative test for each guard that fails if the guard is deleted**). (Ch. 17)
5. **Run the gates.** One command runs the ladder: preconditions → code present → tests → lint → types → honesty linter → byte-identity of the frozen set. It writes an immutable log. The *script*, not you, decides pass/fail. (Ch. 16)
6. **Independent audit.** A different party (person or agent) — *not* you — adversarially reviews the node, tries to refute it, confirms each guard's negative test actually fails when mutated, and records a verdict: APPROVED / REVISION / REDESIGN. (Ch. 5, 18)
7. **Write the handoff record** — the node's interface, what was tested and what wasn't, assumptions surfaced, residual risks. This is the artifact that makes the node *resumable by a stranger.* (Ch. 27)
8. **Mark GATES-PASSED and commit.** Only now. Then take the next node.

That is the whole method in miniature. Everything else sharpens one of these eight steps or tells you which to skip at a smaller dial.

---
---

# PART I — INVARIANTS

*These five chapters state things that do not bend with project size (only their enforcement does). State them once; the rest of the Handbook refers back to them. Each is justified from a deeper principle, because a rule you understand you can apply to a case it didn't anticipate.*

## 1. Six dimensions of good software

"Good" is not one axis. When someone says code is good or bad, ask *on which dimension* — most disputes are two people optimizing different ones. Use these six as a checklist of blind spots, not a score.

| Dimension | The question it asks | A passing signal | A failing signal |
|---|---|---|---|
| **Structural** | Is it organized so change is local? | a change touches one module | a small change ripples everywhere |
| **Functional** | Does it do the right thing, including at the edges? | edge cases handled and tested | "works on the happy path" |
| **Operational** | Does it behave well in production (perf, resource, failure)? | degrades gracefully, observable | mystery failures, no logs |
| **Evolutional** | Can it be changed and extended safely? | new feature = additive | every change is a risk |
| **Auditable** | Can you tell what it did, and why, after the fact? | provenance, logs, decision records | "we think it did X" |
| **Resistant** | Does it withstand hostile input and partial failure? | validates, fails closed | trusts input, fails open |

> **Cross-walk to the gates.** Each dimension is *evidenced* by a specific gate, so "is it good?" becomes checkable: Structural→architecture review + dependency-acyclicity check; Functional→tests incl. boundaries; Operational→observability + perf budget; Evolutional→composition/byte-identity + contract tests; Auditable→provenance/honesty linter + immutable logs; Resistant→security review + fail-closed defaults. A dimension with no gate is a dimension you are only hoping for.

`▸ Dial: at Solo, hold all six in your head as a pre-ship checklist. At Large, each maps to an enforced gate.`

## 2. Principles of structural design

State design principles as **strong priors you override only with a stated reason** — not laws. The reason is usually traceable to one tiebreaker: *prefer the option that lowers the lifetime cost of change.*

- **Separation of concerns.** Each unit has one job and one reason to change. *Why:* coupling is what turns a small change into a big one.
- **Depend on contracts, not internals.** A module knows another's interface, never its implementation. *Why:* internals must be free to change without breaking callers.
- **One writer per fact.** Each piece of data (and each fact in the docs) has exactly one owner that may write it; everyone else reads or points. *Why:* two writers is a race and a drift.
- **The dependency graph is acyclic.** If A needs B and B needs A, you have one tangled thing, not two. *Fix:* invert a dependency (extract the shared contract) until the cycle is gone. This is non-negotiable — cycles defeat independent building, testing, and reasoning.
- **Design for deletion.** Make it easy to remove a feature, not just add one. *Why:* a system you can delete from is a system you understand the boundaries of.
- **DRY is about knowledge, not characters.** De-duplicate a *decision*; do not unify two things that merely look alike today. *Honest corollary:* a little duplication is cheaper than the wrong abstraction — wait until the third occurrence before abstracting.

`▸ Dial: these are size-independent. The acyclic-graph rule and one-writer-per-fact especially earn their keep as projects grow.`

## 3. Honesty-first engineering

*This is the invariant most often missing from otherwise-good methods, and the one that most distinguishes a trustworthy system. Its principle: an invented certainty is worse than an admitted uncertainty, because it is negative information — it costs you the bad decision plus the search for why.* Make these enforceable rules, not virtues.

- **Abstain over fabricate.** When no validated method covers a case, return an explicit, typed *"not handled"* result carrying a **reason, a quantified cause, and a ranked next-best action** — never a silent failure, a default that pretends, or an invented number. Abstention is a first-class result, designed for, not an error path.
- **No bare numbers.** Every quantitative output carries its provenance and uncertainty (where it came from, under what conditions, how sure). Enforce it with a linter so an un-provenanced number cannot ship.
- **No unmeasured claims.** Do not assert a performance, accuracy, or saving figure until it is measured on the real system. Figures inherited from elsewhere or projected are labelled *"projected, not measured."*
- **Condition-bound labels.** A result is valid only within its stated conditions and must not be transferred outside them. State the conditions next to the result.
- **Two-axis trust.** Rate each input/datum on two independent axes — *how strong the evidence is* × *how authoritative the source is* — and allow only strong-evidence-from-an-authoritative-source to be a silent production default. Everything weaker is opt-in with conspicuous uncertainty.
- **Decomposed decisions.** Rank options on a transparent multi-criteria profile, never a single opaque score; a near-tie (within the uncertainty band) resolves to *escalate / get more evidence*, not a forced pick.
- **Never claim a test passed that was not run.** Report what was tested, what was not, and what risk remains. (This applies identically to humans and AI agents; it is a professional obligation, and Ch. 18 makes it auditable.)

`▸ Dial: at Solo, these are habits ("don't lie to future-you"). At Large, each is a gate: an un-provenanced number or an unmeasured claim fails the audit.`

## 4. Governance and precedence

A project of any size benefits from **one document that is allowed to say no.** Above a certain size, that document becomes *governance-as-code*.

- **The Constitution** states scope, objectives, and the non-negotiable rules as numbered **Articles** — affirmative **mandates** ("MUST") and **prohibitions** ("MUST NOT"). It changes only by recorded amendment.
- **Compile rules to gates.** Most Articles map to an automated check. An Article with no enforcing gate is a *known gap, tracked openly* (with an owner) — never a rule you merely hope holds. This single practice is what turns principles into properties.
- **Precedence resolves conflict.** State the chain explicitly: **Constitution → Architecture → Engineering plan → Dashboard → implementation.** When two artifacts disagree, the higher wins, and the lower is corrected — silently overriding upward is forbidden.
- **Honesty invariants (Ch. 3) live here**, as Articles, so they have teeth.

`▸ Dial: at Solo, the "Constitution" is three bullet points at the top of the README. At Large, it is a governed document whose Articles are enumerated and gate-mapped, and whose amendments are versioned.`

## 5. Independence and adversarial verification

The most load-bearing quality practice in this Handbook, stated as a principle: **evidence from a party trying to refute a claim is far stronger than evidence from the party that made it.** Self-certification is the weakest possible verification.

- **Verifier ≠ author.** The party that audits a unit must not be the party that built it. Record both; an `author == verifier` state **fails the gate.** This holds for code review, for node audits, and for milestone sign-offs.
- **The audit is adversarial.** The verifier's job is to *refute* the node — find the input that breaks it, the case it abstains on wrongly, the guard that doesn't guard — not to bless it. A verdict is explicit: APPROVED / REVISION-REQUIRED / REDESIGN.
- **Guards must be proven able to fail (mutation testing).** Every safety-critical guard ("firewall") ships a **pre-declared negative test that fails if the guard is deleted or broken.** A guard whose removal breaks no test is not trusted — it is decoration. (Ch. 17 operationalizes this.)
- **Independence survives handoffs.** A single person or agent must not become both author and verifier of the same unit across a context reset, a session boundary, or a compaction. The record of who-built-what persists with the artifact, not in someone's memory.
- **Diverse lenses beat redundant ones.** When several verifiers are warranted, give them *different* angles (correctness, security, does-it-reproduce) rather than the same checklist repeated; diversity catches failure modes redundancy cannot. (Ch. 9, 18.)

`▸ Dial: at Solo, you are both author and verifier — so verify on a different day, against the spec not the code, and mutation-check your guards. At Small, reviewer≠author on protected code. At Large, independence is recorded and gate-enforced, and survives resets.`

---
---

# PART II — PLAN BEFORE YOU CODE

*Planning is the cheapest place on the cost curve. These chapters produce the artifacts the build loop consumes — and they are themselves built to pass the takeover test.*

## 6. Requirements and traceability

You cannot build the right thing if "right" is undefined. Capture requirements so they are **testable, prioritized, and traceable.**

- **Testable.** Each requirement implies an observable check. "Fast" is not a requirement; "responds within 200 ms at the 95th percentile under N concurrent users" is. If you can't write its test, you can't tell when it's met.
- **Prioritized.** Distinguish *must / should / could.* Scope is the variable you control; without priorities you cannot cut.
- **Traceable.** Every requirement traces forward to the module(s) that satisfy it and the test(s) that prove it; every module traces back to a requirement. An untraceable module is either gold-plating or a missing requirement — find out which.
- **Bound the unknowns.** Requirements you cannot yet pin become explicit *spikes* (Ch. 11) — time-boxed investigations that retire risk — not vague promises.

`▸ Dial: at Solo, a prioritized bullet list with a one-line acceptance check each. At Large, a traceability matrix that the architecture and tests are validated against.`

## 7. The four-document foundation and the single source of truth

Consolidate the project's knowledge into **four documents with one job each and no overlap**, sitting over **one machine-readable source of truth.** This structure is what makes a project navigable, drift-proof, and take-over-able.

| Document | Its one job (and altitude) |
|---|---|
| **Constitution** | *Why / what* — scope, objectives, the governing principles and Articles (Ch. 4). The highest authority. |
| **Architecture** | *How it is built* — module responsibilities, interfaces, the dependency graph, data ownership, trust boundaries, the non-functional budget, and how these realize the Constitution. |
| **Engineering plan** | *How to build it, in what order, under what gates* — the build sequence, waves, quality gates, milestone control. |
| **Dashboard** | *Current state* — what is built, what is validated, what is pending, the risks and their mitigations. |

Four rules keep this foundation honest:

1. **One fact, one owner.** A fact is *defined* in exactly one document; the others point to it. Duplicated content is a future-drift hazard — the thing the method exists to prevent. (When two documents must mention the same thing, one owns the definition and the other links.)
2. **A machine-readable single source of truth.** The build's dependency graph (nodes, dependencies, waves, ownership) lives in a structured file (e.g. a `build_graph` / `deps` file). The human documents and the gate-runner tool are **generated from or validated against it** — so the prose and the tooling cannot disagree.
3. **Superseded, not deleted.** When material is replaced, move it to a `superseded/` archive with a mapping index, so historical provenance and old cross-references still resolve. You never lose the record of why.
4. **Precedence is stated** (Ch. 4), so a reader knows which document wins.

> **Decision capture.** Record consequential decisions as immutable, numbered **Architecture Decision Records (ADRs)** — context, decision, consequences, alternatives rejected — and supersede (never edit) them. Keep a lightweight **decision/why-log** for the rationale that code and version history cannot hold. This is the memory that survives people leaving.

`▸ Dial: at Solo, the Constitution and Architecture can be one short file; the Dashboard is a TODO list; the "source of truth" is a single dependency list you keep by hand. At Large, all four are full, the source-of-truth file is authoritative, and the documents are validated against it in CI.`

## 8. Architecture and design discipline

Architecture is decomposition into units that can be built, tested, and reasoned about independently. The deliverable is concrete, not a diagram for its own sake.

- **Decompose along seams** — the natural lines where data transforms, decisions are made, or responsibilities change. A good seam minimizes the interface across it.
- **The module table** is the architectural core, and it is the human-readable face of the source-of-truth file: each module with its *responsibility, public interface, what it depends on, its size estimate, and its test tier.* This table generates the build order and the dependency graph.
- **Interfaces are contracts.** Specify inputs, outputs, errors, and invariants at the boundary. Callers depend on the contract; the implementation is free behind it.
- **One writer per datum.** Each piece of state has exactly one module allowed to write it (Ch. 2). This is the difference between a system and a pile of shared mutable state.
- **Put trust boundaries on the diagram.** Mark every line where data crosses from less-trusted to more-trusted (network, user input, third-party). These are where validation and security live (Ch. 23).
- **A non-functional budget.** Turn non-functional requirements (latency, memory, cost, throughput) into *checkable numbers per module*, so "is it fast enough?" is a gate, not an argument.

`▸ Dial: at Solo, the module table is a few rows in your head or a comment block. At Large, it is generated from the source of truth, and the audit (Ch. 18) checks the decomposition.`

## 9. Multi-lens design review

Before committing to a design — *before any code* — review it through **multiple independent expert lenses in parallel.** This is the cheapest adversarial verification there is, run at the cheapest point on the cost curve.

- **Pick lenses for the project's risks** — e.g. a feasibility/correctness lens, a usability/operability lens, a security lens, a cost lens. Each reviewer works *independently* and produces a verdict; they do not converge in a meeting first (that launders disagreement into groupthink).
- **Surface and reconcile conflicts explicitly.** Where lenses disagree, that is signal — resolve it in the design, and record the resolution (an ADR).
- **Revise before building.** The output is a revised design plus a list of resolved questions. A design that survives independent skeptics is worth building; one that hasn't been tried is a hypothesis.
- **Synthesis is a distinct step** (Ch. 18): merging independent reviews is its own pass, not an averaging.

`▸ Dial: at Solo, get one outside lens on the risky core (a colleague, or a different AI agent prompted to refute). At Large, run parallel independent lenses and reconcile before the wave plan is frozen.`

## 10. Estimation, economy, and model-tier selection

Estimate to **make trade-offs visible, not to predict the future.** Treat effort as a first-class engineering variable.

- **Estimate in ranges, three-point.** Best / likely / worst. A point estimate is a false certainty (Ch. 3); a range shows the risk and tells you where to spike.
- **Build / buy / borrow.** Decide by one question: *is this our differentiator?* Build what is; buy or borrow what isn't. Re-implementing a solved, non-differentiating problem is the most common self-inflicted cost.
- **Technical debt is a ledger, not a sin.** Taking a shortcut is sometimes correct — but you must **record it, price it (interest = the cost it adds to every future change), and schedule repayment.** Unrecorded debt is the kind that bankrupts.
- **Model-tier economy (for AI-assisted work).** When agents do the work, match the model/effort tier to the task: the most capable models for design, audit, and novel/high-risk nodes; lighter, cheaper models for boilerplate and routine transforms. **Document the choice** — tier selection is an estimation decision and belongs in the record. The principle is the same as build/buy/borrow: spend the expensive resource only where decision value justifies it. (Ch. 26.)

`▸ Dial: every project has this chapter; only the formality changes. At Solo, a mental range and a one-line debt note. At Large, three-point estimates per node, a debt ledger, and a documented tier per node.`

## 11. Risk is the steering wheel

Risk is not a register you file and forget; it is how you decide **what to build first.**

- **Schedule the riskiest, least-understood thing first**, while failure is still cheap (Ch. 0.2). If the hard part can't work, you want to learn that in week one, not month three.
- **Spike to retire risk.** A spike is a time-boxed, throwaway investigation whose only output is *knowledge* — does the approach work, what is the real constraint. It is not production code and is not held to the same gates; it is held to "did we learn the answer?"
- **A live risk register** lists each risk with its severity, its owner, and its mitigation. It is part of the Dashboard, and it drives the wave order (Ch. 14).
- **Re-evaluate the dial.** As risk is retired or stakes grow, the rigor profile (Ch. 0.3) may change. Record it.

`▸ Dial: at every size, "do the scary part first" is the highest-leverage scheduling rule in this book.`

---
---

# PART III — THE BUILD LOOP

*This is the execution spine: one small unit of work, run through a locked, gated, independent, monotonic cadence, scheduled in waves. It is the same loop the orientation showed on one page (§0.4) — now in detail.*

## 12. The work-node lifecycle and the locked cadence

A **work-node** is the atom of work: the smallest unit with one stable public interface and a sufficient test surface. "Sufficient" — not a line count — is the size rule: at least one test per public function and one per hard guard, plus its audit and its traceability. A node may be one file or a small package; size is only a scheduling estimate, never a definition of done.

Every node moves through an explicit **state machine**, and the states are facts, not opinions:

```
NOT-STARTED → IN-PROGRESS → CODE-READY → UNDER-VERIFICATION → GATES-PASSED → ACCEPTED
                                                                    │
                                  (fix ≤ 3 rounds, else → REDESIGN) ┘
```

Three hard rules make the machine trustworthy:

1. **No skipping.** A node cannot reach GATES-PASSED without passing every gate in order (Ch. 16).
2. **Only the tool promotes.** A human (or agent) never hand-edits a node's status to "passed." The gate-runner writes status from the actual result; a hand-edit is a violation, not a shortcut. The Dashboard is *read-only* to people.
3. **Violations block progress.** A failed gate stops the node; you fix the cause and re-run. Cap the fix loop at **three rounds** — if a node isn't accepted after three, the problem is the design, not the code: escalate to REDESIGN (back to Ch. 8).

**The locked cadence** — identical for every node, which is what makes the project predictable and resumable:

> **build → mechanizable gates → independent audit → record the result → mark GATES-PASSED → commit → next node**

- **build** — implement the node, composing frozen dependencies (Ch. 13), marking every assumption (Ch. 21).
- **mechanizable gates** — the verification ladder (Ch. 16), run by one script, all green.
- **independent audit** — a verifier who is *not* the author adversarially reviews it (Ch. 5, 18) and records a verdict.
- **record** — the gate log and the audit verdict are written to durable, immutable artifacts.
- **commit** — one coherent commit per node, after (never before) it is GATES-PASSED.

`▸ Dial: at Solo, the "independent audit" is you, on a different day, reading the spec not the code, mutation-checking the guards. At Large, it is a different person/agent, recorded, with an enforced author≠verifier check that survives session boundaries.`

## 13. Compose, don't edit: byte-identity discipline

This is the property that lets a large build grow without rotting: **new work composes already-approved ("frozen") units; it never edits them.**

- **Frozen means frozen.** Once a node is ACCEPTED, its source is a fixed foundation. A later node that needs its behavior *calls* it; it does not reach in and change it. If you genuinely need different behavior, you add a new node that composes the old one — you do not mutate the audited artifact.
- **Verify it mechanically.** The discipline is checkable, not aspirational: the `git diff` on every frozen file must be **empty (byte-identical)**, and a lock-step check confirms the frozen set's hashes are unchanged at each increment. If a frozen file changed, the gate fails.
- **Why it matters.** This makes the build **monotonic** (each increment only adds) and **regression-safe** (an audited foundation cannot silently drift out from under everything built on it). It is what makes "we verified node N" still true at node N+50. It also makes review trivial: the diff is *only* the new work.

> **The composition test, per node:** □ I edited only new files. □ `git diff` on every frozen file I depend on is empty. □ The frozen-set hash in the gate log is unchanged.

`▸ Dial: at Solo, optional — but freezing interfaces at milestones still pays. At Small, freeze at milestone boundaries. At Large, enforce byte-identity on every increment; it is the backbone that lets many hands (and agents) build in parallel safely.`

## 14. Build in waves over the dependency graph

Schedule the nodes from the dependency graph (the single source of truth, Ch. 7), not from a wish list.

- **A wave is a set of nodes with no dependencies on each other** — they can be built in parallel. Wave *k+1* begins only when wave *k* has fully converged (every node GATES-PASSED).
- **The convergence gate is real.** "We'll finish that one later and move on" turns a checkpoint into a comment. A wave boundary that you cross with a red node is not a wave boundary.
- **Order within the freedom the graph allows by risk** (Ch. 11): pull the scary, least-understood nodes earlier.
- **Derive the wave plan; don't hand-draw it.** Because the graph is machine-readable, the waves, the critical path, and the parallelism are computed from it — and stay correct when the graph changes.

**Milestone sign-off** is the hard serial gate between phases, and it is a **counted checklist**, not a feeling: e.g. *"all N nodes in this milestone GATES-PASSED; the frozen foundation is byte-identical; every safety guard re-derived and mutation-confirmed; the honesty linter is green; the source-of-truth file and the docs reconcile."* Enumerate the criteria and check them off; record how many of how many passed.

`▸ Dial: at Solo, the "graph" is in your head and the build is linear. At Large, waves are derived from the source of truth, the critical path is explicit, and milestone sign-offs are counted and recorded.`

## 15. Built is not validated: honest status

The most common honest-looking lie in software status is letting **"the build passed its gates"** masquerade as **"the work is proven."** They are different states, and the Dashboard must show both.

- **GATES-PASSED** means: the code exists, the mechanical checks are green, and an independent audit approved it. It is a real, earned state — but it is a statement about the *artifact*, not about reality.
- **ACCEPTED / VALIDATED** means: the thing it claims has been confirmed against the world — the experiment ran, the user accepted it, the benchmark measured it, the acceptance criteria were met. This closes the loop.
- **Track the gap honestly.** A node or milestone can be GATES-PASSED with validation still open; say so. Known gaps — including a documented-but-not-yet-enforced obligation (an Article without its gate yet) — are *first-class, tracked items with owners and mitigations*, not things hidden in someone's head.

> **Dashboard columns:** *built / gates-passed* and *validated / accepted* are separate, and the open-items register is visible. "Done" without saying *done on which axis* is not a status.

`▸ Dial: this distinction matters at every size — the smallest version is two checkboxes per task ("works" / "verified against the real thing").`

---
---

# PART IV — VERIFY & SHIP

*Verification is where honesty (Ch. 3) and independence (Ch. 5) become mechanical. The ordering principle is the cost curve applied to the pipeline itself: run the cheapest, most-fundamental checks first so failures are caught for free.*

## 16. Quality gates: the verification ladder

A **gate** is an automated check a node must pass to advance. The gates form a **ladder, ordered cheapest-and-most-fundamental first**, run by **one script** that writes an **immutable log**. The script — not a person — decides pass/fail.

A representative ladder (rungs are added or removed by the dial):

```
 1. PRECONDITIONS      every upstream dependency is already GATES-PASSED
 2. VERIFIER ≠ AUTHOR  the recorded author and verifier differ (Ch. 5)
 3. CODE PRESENT       the node's code and tests exist and import
 4. TESTS              the node's tests pass (Ch. 17)
 5. GUARD / MUTATION   each safety guard's negative test fails when the guard is mutated
 6. LINT               style/static checks clean
 7. TYPES              type-checker clean
 8. HONESTY LINTER     no bare numbers / un-provenanced outputs (Ch. 3)
 9. BYTE-IDENTITY      the frozen set is unchanged (Ch. 13)
10. REGRESSION         the whole suite still passes
```

- **Cheap before expensive.** Precondition and import checks (milliseconds) gate the full regression suite (minutes). Fail fast, fail cheap.
- **One orchestrating script, one immutable log per run** — recording, at minimum: the node, the author, the verifier, each check's result, the frozen-set hash, and a timestamp. The log is the evidence; it is never edited.
- **The gate enforces the invariants.** Independence (rung 2), mutation-proven guards (rung 5), honesty (rung 8), and byte-identity (rung 9) are not aspirations stated elsewhere — they are *rungs*, so the build cannot proceed without them.

`▸ Dial: at Solo, rungs 3-4-6-7-10 you can run locally are enough. At Small, add 5 and 8. At Large, all ten, plus the same script runs in CI (Ch. 20).`

## 17. Testing, including mutation-confirmed guards

Tests are how you push functional defects left. The discipline is concrete — a green suite proves nothing if the tests can't fail.

**The per-node self-test checklist** (run before you call a node code-ready):
- □ **Smoke** — it runs at all on a normal input.
- □ **Every specified case** — each behavior the spec names has a test.
- □ **Boundaries** — min, max, zero, one, empty, just-over, just-under.
- □ **Shape / type** — outputs have the right structure, type, and (for numeric work) dtype.
- □ **Error cases** — each declared error is provoked and asserted, including the abstain/"not-handled" path (Ch. 3).
- □ **Numerical sanity** (if applicable) — explicit tolerances (`atol`/`rtol`) and fixed seeds; never an exact-equality assertion on a float.
- □ **Negative guard tests (mutation-confirmed)** — for every safety-critical guard, a test that **fails if the guard is deleted or broken.** Confirm it by actually mutating the guard once and watching the test go red. A guard whose removal breaks no test is decoration (Ch. 5).
- □ **Regression snapshot** — the behavior ships *with* its tests, so the next change can't silently break it.

**The per-section self-debug checklist** (run while building):
- □ Control flow — every path returns; loops terminate; no fall-through.
- □ Inputs — types, shapes, null/empty, index bounds checked.
- □ Numerics — overflow, divide-by-zero, NaN, catastrophic cancellation considered.
- □ Contract — matches the interface; upstream/downstream compatible; side effects intended.
- □ Hygiene — dead code and unused imports removed; assumptions marked (Ch. 21).

- **Right-size the test tier** by the module's risk (the architecture table set this): a pure function needs unit tests; a trust boundary needs adversarial and integration tests.
- **Coverage measures which lines ran, not whether they were checked.** Use it to find *untested* code, never as a quality target — a number you optimize stops measuring what it meant (Ch. 28).

`▸ Dial: at Solo, smoke + boundaries + a mutation-check on anything dangerous. At Large, the full checklist is the node's test surface, and the mutation rung is gated.`

## 18. Adversarial verification and synthesis

Verification is not "read it and nod." It is an attempt to **refute.**

- **The independent audit (per node).** The verifier (≠ author, Ch. 5) tries to break the node: the input it mishandles, the case it wrongly abstains on or wrongly answers, the guard that doesn't guard. They confirm the guards are mutation-proven. They issue a verdict — APPROVED / REVISION-REQUIRED / REDESIGN — with severity-rated findings. The author responds with a structured fix report (what changed, the regression test added, the result), within the three-round limit (Ch. 12).
- **A six-dimension audit instrument** (reusable): review each node on structure, algorithm/correctness, data flow, performance, maintainability, and first-principles soundness, against a fixed report template. Make the audit itself a copy-paste artifact (Templates, Part IX) so it is consistent across nodes and auditors.
- **Adversarial verification of findings (for reviews and research).** When the work product is a set of *claims* (a review, an audit, a set of bugs), verify each by trying to **refute** it; a claim survives only if it withstands refutation. Use *diverse* refuters (different lenses), not redundant ones.
- **Synthesis is a distinct pass.** Merging independent reviews or parallel agent outputs is its own step — it resolves conflicts and keeps the best of each, rather than averaging them into mush. Do not skip it; independent outputs that are never synthesized are just noise.

`▸ Dial: at Solo, adversarial verification is a deliberate "now try to break it" pass, ideally a day later or by a second agent. At Large, it is independent, recorded, multi-lens, and synthesized.`

## 19. Version control and review-as-a-gate

Version control is the project's memory and its safety net; review is where independence (Ch. 5) meets the everyday.

- **Small, coherent commits**, one logical change each, with a message that says *why*, not just *what*. One node, one commit, after it passes (Ch. 12).
- **Never commit secrets; never rewrite shared history.** These are absolutes, not preferences.
- **The pull request is a quality gate, not a formality.** Its checklist binds to the verification log: *no green gate log → no merge.* The reviewer is **not** the author (the same firewall as everywhere else). The review is adversarial (Ch. 18), and its scope is the diff against the base — which, under byte-identity (Ch. 13), is *only* the new work.
- **Branch protection encodes the rules** so they can't be skipped under deadline pressure.

`▸ Dial: at Solo, commit discipline + self-review of the diff against the spec. At Small/Large, protected branches, reviewer≠author enforced, PR gated on the log.`

## 20. Continuous integration and delivery

CI is the gate-runner, automated; CD is shipping with the blast radius bounded.

- **CI runs the *same* gate script as local** (Ch. 16) — not a parallel, weaker set of checks. The thing that says "passed" on your machine is the thing that says "passed" in the pipeline. Add the heavier rungs here (full regression, security scan, mutation run) that are too slow to run on every save.
- **Build once, promote the same artifact** through environments; never rebuild per stage (a rebuilt artifact is a different artifact).
- **Ship with a bounded blast radius** — gradual rollout / canary, health checks, and a tested rollback. A deploy you can't roll back is a bet, not a release.
- **Migrations are backward-compatible** across a deploy (expand, migrate, contract), so a rollback never strands data.

`▸ Dial: at Solo, "CI" may be a pre-push hook running the gates. At Large, a pipeline enforcing the full ladder, canary rollout, and automatic rollback on health-check failure.`

---
---

# PART V — BUILD DISCIPLINE

*Reference-grade craft. These chapters are consulted, not memorized; they make the daily work of building a node correct and safe. They are deliberately concrete — a practice named without its checklist is not yet operable.*

## 21. Coding standards and craftsmanship

Code is read far more than written, and the next reader may be a stranger or an agent. Optimize for them.

- **Names are documentation.** A good name removes the need for a comment. If you need a comment to say *what* a thing is, rename it; reserve comments for *why*.
- **One job per function, an honest signature.** Inputs and outputs reflect what it actually does and touches. Keep functions small enough to hold in the head.
- **Guard clauses over nesting.** Handle the invalid and edge cases up front and return; keep the happy path flat and last. Deeply nested conditionals hide the main line.
- **Comments explain *why*, assumptions are marked.** Any decision the spec did not dictate gets a `# ASSUMPTION: [reason]`. Code that will cross a language, platform, or performance boundary gets a `# MIGRATION:` / `# PERF:` note. Every marked assumption is surfaced at handoff (Ch. 27) — no hidden decisions.
- **Consistency is tool-enforced**, not argued. A formatter and a linter end the debate; the standard is whatever they enforce.

> **Before I write a non-trivial block:** □ name removes the need for a comment □ one job, honest signature □ guard clauses, shallow nesting □ spec-undictated decisions marked `# ASSUMPTION:` □ boundary-crossing code annotated □ errors handled where actionable, never swallowed.

## 22. File zones and the frozen set

Organize files by **how dangerous they are to change**, so blast radius is visible in the layout. A five-zone scheme:

| Zone | Contains | Edit rule |
|---|---|---|
| **Red** | core domain, identity, trust, security | change only with design + independent review |
| **Yellow** | shared contracts, interfaces, schemas | change is a versioned, announced event (breaks callers) |
| **Blue** | feature modules, business logic | normal development zone |
| **Green** | tests, fixtures, tooling | freely editable |
| **Gray** | generated, vendored, third-party | never hand-edit; regenerate or re-vendor |

- **Naming is a convention, enforced** — predictable file/module names are how a newcomer (and a search tool, and an agent) navigates.
- **The frozen set is a layer on top of the zones** (Ch. 13): once a node is ACCEPTED its files are frozen regardless of zone, and byte-identity is checked. Zones say *how careful to be*; frozen says *do not touch at all, compose instead.*

> **Composition safety check:** □ edited only new (or explicitly-unfrozen) files □ frozen files byte-identical □ Yellow-zone contract changes are versioned and announced.

## 23. Security by design

The cheapest security is designed in at a boundary; the most expensive is bolted on after a breach. Spend roughly *thirty minutes of deliberate paranoia per trust boundary.*

- **Threat-model each trust boundary** (the lines drawn in Ch. 8). A lightweight STRIDE pass — spoofing, tampering, repudiation, information disclosure, denial of service, elevation — turns "is it secure?" into a list of specific, testable threats.
- **Validate at the boundary; reject, don't sanitize-and-hope.** Accept only what matches an explicit allowlist/shape; reject the rest. Trying to clean hostile input is a losing game against the injection/XSS/SSRF family.
- **Authentication ≠ authorization, and default-deny.** Knowing *who* someone is does not say *what* they may do; check both, and deny unless explicitly allowed.
- **Secrets, least privilege, supply chain.** Never in source; every component gets the minimum access it needs; pin and verify third-party dependencies (Gray zone).
- **Fail closed.** On error or ambiguity, deny and log — never open. A system that fails open is one bug away from no security at all.
- **The threat list becomes test cases and review items**, so security is verified (Ch. 17), not assumed.

`▸ Dial: a public-facing or data-handling system runs this at full weight regardless of other dials — failure cost is what sets security rigor, and an exposed boundary is high failure cost by definition.`

## 24. Error handling, logging, and observability

You cannot fix what you cannot see, and you cannot operate what you cannot observe.

- **Three pillars:** *logs* (what happened), *metrics* (how much/how often), *traces* (the path through the system). Decide what each must capture as you build, not after the incident.
- **Handle errors where you can act on them.** Catch at the layer that can do something meaningful; let the rest propagate to a single top-level handler that logs with context and fails closed (Ch. 23). Never swallow an error to make a test pass.
- **Log for the stranger debugging at 3 a.m.** — enough context to reconstruct the event, never a secret or raw personal data.
- **Audit events for consequential actions** — an immutable record of who/what/when for anything that changes state or makes a decision (this is the Auditable dimension, Ch. 1).
- **Blameless post-mortems.** When something fails, the target is the *cause in the system*, never the person; the output is a change that makes the class of failure impossible or cheap (push the fix left, Ch. 0.2).

> **No bare numbers, here too** (Ch. 3): a metric or a computed output that ships without provenance/uncertainty is an un-auditable claim. The honesty linter applies to outputs, not just to reports.

`▸ Dial: at Solo, structured logs + a top-level handler. At Large, the three pillars wired to dashboards and alerts, audit events on every state change.`

---
---

# PART VI — AI-ASSISTED DELIVERY

*The modern multiplier. AI coding agents do not replace the method — they make its discipline more necessary, because an agent is fast, tireless, and a perfect stranger to your project every single time. The good news: everything in Parts I–V was built to be executed by a fresh party, so it transfers directly. This part adds what is specific to orchestrating agents.*

## 25. Agent orchestration and explicit roles

Treat AI-assisted development as a coordinated **cycle of explicit roles**, run one node at a time — the same cadence (Ch. 12), now with the seats named.

- **The roles** (a person or an agent may fill each, but the *seat* is explicit):
  - **Design authority** — owns the architecture, the protocol for each node, the audit, and the verdict. The most senior seat.
  - **Implementer** — builds the node to the protocol, self-verifies, hands off.
  - **Advisor** — supplies domain/scientific/specialist judgment on demand.
  - **Orchestrator** — runs the loop: pre-flight checks, role and tier assignment, gate enforcement, handover.
- **The inner loop:** design the node's protocol → implement → run gates → **independent audit** → fix (≤3 rounds) → approve → register → next. This is §0.4 with roles attached.
- **Separation of concerns applies to roles, not just modules.** The implementer does not audit its own node; the design authority does not also quietly rewrite the implementation. This is the verifier≠author firewall (Ch. 5) expressed organizationally — and it is *why* the firewall must survive context resets: a new agent session must inherit the record of who-built-what, or independence is lost.
- **Parallel independent agents where independence is the point.** Multi-lens review (Ch. 9), per-finding adversarial verification (Ch. 18), large consolidations, and cross-document audits (Ch. 29) are run as *concurrent, independent* agents and then **synthesized**. Use them when you need breadth or independence; do not use them for a single linear task.
- **The orchestrator is accountable for the whole**, including knowing when to compress or hand off (Ch. 27).

`▸ Dial: at Solo with an agent, you are the orchestrator + design authority and the agent implements; still keep the audit a separate pass. At Large, the seats are distinct agents/people, and the loop is recorded per node.`

## 26. Model-tier economy

Compute and capability cost money; spend them where decision value justifies it (the economy theme, Ch. 10, applied to agents).

- **Match the tier to the task.** Use the most capable models for **design, audit, novel algorithms, and high-risk nodes** — the places where a mistake is expensive and judgment matters. Use lighter, cheaper, faster models for **boilerplate, mechanical transforms, and routine glue.**
- **Document the choice.** The tier chosen for a node is an estimation decision (Ch. 10) and belongs in the record, so it is reviewable and so a pattern of "cheap tier kept failing the audit on this kind of node" becomes visible.
- **A worked default table** (adapt to your providers):

  | Task | Default tier |
  |---|---|
  | Architecture, full audit, milestone handover, novel/high-risk design | most capable |
  | Standard node implementation, standard protocol, numerical/scientific tests | mid |
  | Boilerplate, config, simple assertions, docs polish | light |

- **Never let the cheap tier self-certify high-risk work.** Tier economy is bounded by the independence and honesty invariants — saving cost by skipping the audit is not an economy, it is a deferred failure.

`▸ Dial: the table is the same at every size; at Large, tier-by-node is recorded and the spend is tracked against the budget (Ch. 10).`

## 27. Context budget and milestone handover

A long project outlives any single working context — a human's week, an agent's window. Treat continuity as a managed resource, not an accident.

- **The working-context budget has zones.** Green (plenty) → Yellow (assess) → Red (compress now) → Emergency (hand off and stop). The rule: **compress or hand off *before* the work that would exhaust the budget, never after** — a context that runs out mid-node loses the very state needed to finish it safely.
- **Milestone handover makes every phase boundary a safe resume point.** A handover document is self-contained: current state, what is done vs validated, the next task, the decisions and their reasons, the open risks. Its acceptance test is the takeover test (§0.1): *a fresh person or agent can resume from it alone.*
- **The decision/why-log (Ch. 7) is the long memory.** Code and version history record *what* changed; they do not record the constraint you discovered, the option you rejected and why, or the assumption you are living with. Write those down where the next steward will find them.
- **Independence survives the handoff (Ch. 5).** Carry the author/verifier record across the boundary so the next session cannot accidentally let one party become both.

> **The node handoff record** (the artifact a node produces at ACCEPTED, Ch. 12): purpose · public interface · files delivered (paths) · *tests run vs not-run* (the Ch. 17 summary) · assumptions surfaced · performance measured vs budget · residual risks · how to resume.

`▸ Dial: at Solo, a short "where I left off" note before a break. At Large, formal milestone-handover documents at every phase boundary, and a per-node handoff as the completion artifact.`

---
---

# PART VII — KNOWLEDGE, MEASUREMENT & DOCUMENTATION

## 28. Measurements that matter

Measure to **steer**, not to decorate. The discipline here is mostly about *not* fooling yourself.

- **A few honest metrics beat many vanity ones.** Delivery health (lead time, deploy frequency, change-failure rate, time-to-restore) tells you about the *system*; pair them — speed without stability is recklessness, stability without speed is paralysis.
- **Every metric has a target, an owner, and a review cadence**, and names the decision or gate it feeds. A metric nobody owns and nothing acts on is noise.
- **Goodhart's Law is the governing caution:** *when a measure becomes a target, it stops being a good measure.* Coverage optimized to 100% breeds assertion-free tests; velocity optimized breeds inflation. Metrics are thermometers, not steering wheels — they tell you to look, they do not tell you you're done.
- **Measure built vs validated separately** (Ch. 15). A burn-down of "nodes gates-passed" is not a burn-down of "value validated."

`▸ Dial: at Solo, two or three metrics you actually look at. At Large, a metrics table with targets/owners/cadence, fed into the Dashboard.`

## 29. The documentation lifecycle and the takeover test

Documentation is not a deliverable you write at the end; it is a living part of the system, and its definition of done is **takeover** (§0.1).

- **Consolidate to the canonical set** (the four documents, Ch. 7); resist sprawl. Every new document is a new place for the truth to drift.
- **Keep docs in lock-step with the code.** A doc that disagrees with the code is worse than no doc — it actively misleads. Update the doc in the same change as the code; under one-fact-one-owner, you know exactly which doc.
- **Run a cross-document consistency audit.** Periodically (and at milestones), an *independent* pass checks the **relationships between documents** — gaps (something owned by none), contradictions (two docs disagree), and duplication (two docs maintain the same fact) — not just each document in isolation. This is the documentation analog of the node audit (Ch. 18), and it is where drift is actually caught.
- **Front door vs internal spec.** The entry document (the README) is written in **plain language for a newcomer**: internal codes, IDs, and abbreviations are replaced with descriptive phrases, and any code that must remain is introduced by a plain description and indexed. Internal specs may use precise codes *because they carry their own indexes.* A reader should never meet a context-free code at the front door.
- **Superseded, not deleted** (Ch. 7): archive replaced material with a mapping, so old references resolve and provenance survives.

`▸ Dial: at Solo, a README that passes the takeover test and an honest TODO. At Large, the four-document foundation, independent cross-document consistency audits, and the README-front-door discipline.`

## Annex K — Knowledge base (knowledge-intensive projects only)

Some projects are *knowledge-intensive* — their hard part is not the code but the science, the domain rules, or the evidence behind decisions. For these (and only these), add a **knowledge base**: a curated, referenced, versioned store of the domain facts the software depends on, each carrying its evidence and its two-axis trust rating (Ch. 3). It is the upstream source the Constitution's scientific claims derive from. For ordinary software projects this annex is **off** — do not impose knowledge-base machinery on a project whose knowledge is just "the requirements." (Set by the project type, Ch. 0.3.)

---
---

# PART VIII — SCALING THE METHOD

The method is one loop shown at three weights. The dial (§0.3) is the through-line; this part makes it concrete. Read down your column.

| Practice | **Solo / throwaway** | **Small / maintained** | **Large / critical** |
|---|---|---|---|
| **Governance (Ch. 4)** | 3 bullets atop the README | a short Constitution | numbered Articles compiled to gates; precedence chain |
| **Documents (Ch. 7)** | one note (why+how) + a TODO | the four docs, light | four docs over a machine-readable source of truth, validated in CI |
| **Source of truth (Ch. 7)** | a dependency list in your head | a hand-kept graph file | authoritative graph file; docs + gate-runner generated/validated from it |
| **Node cadence (Ch. 12)** | build → local gates → commit | full cadence, self-audit | full cadence, **independent** audit, recorded |
| **Independence (Ch. 5)** | verify on a different day; mutation-check guards | reviewer ≠ author on protected code | author≠verifier gate-enforced, survives resets |
| **Byte-identity (Ch. 13)** | optional | freeze at milestones | enforced every increment |
| **Waves (Ch. 14)** | linear | waves where parallelism pays | derived from the graph; counted milestone sign-offs |
| **Design review (Ch. 9)** | one outside lens on the risky core | 2 lenses on the design | parallel independent lenses + adversarial verification + synthesis |
| **Honesty gates (Ch. 3)** | habits | linted | linted + two-axis trust + typed abstention, gate-enforced |
| **Verification ladder (Ch. 16)** | the rungs you can run locally | + guards + honesty linter | all rungs, same script in CI |
| **AI delivery (Part VI)** | you orchestrate, agent implements, separate audit pass | roles named; model-tier per node | distinct role-agents; tier recorded; milestone handovers |
| **Status (Ch. 15)** | "works / verified" checkboxes | built vs validated columns | built/validated split + open-gap register with owners |
| **Docs (Ch. 29)** | README passes the takeover test | docs lock-step with code | + independent cross-document consistency audits |

**The rule of the dial:** start at the lightest profile the *failure cost* permits, set it in the Constitution on day one, and re-evaluate at each milestone. Raising the dial as stakes grow is routine; lowering it requires a recorded decision. Never run heavyweight ceremony on a throwaway, and never run a critical system on Solo discipline.

---
---

# PART IX — REFERENCE

## R1. Methodology patterns (named, reusable process modules)

These are the reusable *process* building blocks this Handbook is built from — name them so teams can refer to them. For each: when to apply, what it costs, how to verify it's working.

| Pattern | What it is | Apply when | Cost | Verify by |
|---|---|---|---|---|
| **Governance-as-code** | Constitution of numbered MUST/MUST-NOT Articles, each compiled to a gate or logged as an open gap; precedence chain (Ch. 4) | failure cost is Costly+ or many contributors | a governed document + gate wiring | every Article maps to a gate or a tracked gap |
| **Four-document foundation + single source of truth** | 4 docs, one-fact-one-owner, over a machine-readable graph; superseded-not-deleted (Ch. 7) | any maintained project | discipline; tooling at Large | docs reconcile with the graph; no duplicated fact |
| **Gate-driven node cadence** | build→gates→audit→record→pass→commit, locked (Ch. 12, 16) | every project (the atom) | a gate-runner script | the script, not a person, marks status |
| **Verifier≠author firewall + mutation-confirmed guards** | independent adversarial audit; guards proven able to fail (Ch. 5, 17, 18) | any node with a safety-critical guard | a second party; a mutation step | author≠verifier recorded; deleting a guard reddens a test |
| **Composition / byte-identity** | compose frozen units, never edit; empty-diff check (Ch. 13) | incremental builds that must stay regression-safe | freeze discipline; a diff check | frozen-set hash unchanged each increment |
| **Waves over a DAG + counted sign-off** | parallel-within-wave, hard convergence, enumerated milestone checklist (Ch. 14) | multi-node builds with parallelism | a dependency graph | waves derived from the graph; sign-off counted |
| **Multi-lens review + adversarial verification + synthesis** | independent lenses before; refutation after; a distinct merge (Ch. 9, 18) | consequential designs and claim-producing work | several reviewers/agents | a finding survives only if it withstands refutation |
| **Honesty-first engineering** | abstain over fabricate; no bare numbers; no unmeasured claims; condition-bound; two-axis trust (Ch. 3) | any system that emits quantitative or decision output | a linter + typed abstention | un-provenanced/unmeasured output fails the gate |
| **Agent orchestration + model-tier economy** | named roles; design→implement→audit→fix→approve; tier matched to task (Ch. 25, 26) | AI-assisted work | an orchestrator + a tier policy | tier recorded per node; roles separated |
| **Context budget + milestone handover** | green/yellow/red budget; handover as a resume point (Ch. 27) | work longer than one context | a handover template | a fresh party resumes from the artifact alone |
| **Documentation lifecycle + takeover test** | consolidate → cross-doc consistency audit → lock-step; front-door readability (Ch. 29) | any maintained project | an audit pass | a newcomer becomes productive from docs alone |
| **Built-vs-validated status** | separate gates-passed from accepted; track open gaps (Ch. 15) | any project that reports status | two columns | no "done" without saying *on which axis* |

## R2. Implementation patterns (code idioms)

Reusable *code* skeletons (distinct from the process patterns above; keep an organization-specific cookbook): input **normalization** with the divide-by-zero/empty guard; **idempotency** keyed by a stable id; **circuit-breaker + timeout** around a flaky dependency; a uniform **audit-event** shape; a typed **result/abstention** object (reason + cause + next-best-action). These live near the code; the Handbook only points at them.

## R3. Common pitfalls (and the gate that prevents each)

| Pitfall | Prevented by |
|---|---|
| "Done" too early (code written ≠ verified ≠ validated) | the state machine + built-vs-validated (Ch. 12, 15) |
| Happy-path-only testing | the self-test checklist: boundaries + error cases (Ch. 17) |
| A green suite that can't fail | mutation-confirmed guards (Ch. 5, 17) |
| The author marks their own work passed | verifier≠author firewall (Ch. 5) |
| Fixing symptoms, not causes | root-cause iron rule; blameless post-mortem (Ch. 24) |
| Premature abstraction | DRY-is-knowledge; wait for the third case (Ch. 2) |
| Silent drift between two copies of a fact | one-fact-one-owner + cross-doc audit (Ch. 7, 29) |
| A frozen foundation changing under you | byte-identity check (Ch. 13) |
| An invented number passing as measured | honesty linter; no-unmeasured-claims (Ch. 3) |
| Context exhausted mid-task | budget zones; compress-before (Ch. 27) |
| Heavyweight ceremony on a throwaway | set the dial (Ch. 0.3) |
| A code-name no newcomer understands | front-door readability (Ch. 29) |

## R4. Per-profile quick-start checklists

**Solo / throwaway**
□ One note: why + how + the risky part. □ Do the scary part first (spike). □ Build → run local gates → commit, per unit. □ Mutation-check any dangerous guard. □ README passes the takeover test. □ "works / verified" checkboxes.

**Small / maintained**
□ Set the dial in a short Constitution. □ Four light documents + a dependency list. □ Requirements testable + prioritized. □ One outside lens on the design. □ Per-node cadence with self-audit; reviewer≠author on protected code. □ Gates incl. guards + honesty linter. □ Built-vs-validated columns. □ Milestone handover at each phase.

**Large / critical**
□ Constitution with Articles compiled to gates; precedence chain. □ Four documents over a machine-readable source of truth, validated in CI. □ Architecture: module table, contracts, data ownership, trust boundaries, NFR budget. □ Multi-lens review + reconciliation before the wave plan. □ Per-node locked cadence with **independent** recorded audit; mutation-confirmed guards; byte-identity every increment. □ Waves derived from the graph; counted milestone sign-offs. □ Adversarial verification + synthesis. □ AI: distinct role-agents, tier recorded, milestone handovers. □ Honesty gates enforced. □ Independent cross-document consistency audits. □ Built/validated split + open-gap register.

## R5. Templates index

Copy these from `templates/` to start a project (each is a fill-in-the-blanks artifact):
- **Constitution** — scope, objectives, the rigor-profile dial, numbered Articles (mandates/prohibitions), precedence chain.
- **Architecture Decision Record (ADR)** — context, decision, consequences, alternatives rejected (immutable, numbered).
- **Node spec / protocol** — interface, algorithm, test cases, performance budget, model tier.
- **Gate log** — node, author, verifier, per-rung result, frozen-set hash, timestamp.
- **Node handoff record** — the ACCEPTED-state artifact (Ch. 27).
- **Milestone handover** — current state, done-vs-validated, next task, decisions, risks.
- **Cross-document consistency audit** — gaps / contradictions / duplication findings + verdict.
- **Dashboard** — milestone/node board with built-vs-validated columns + open-gap register.

## R6. Glossary

**Abstention** — a typed "not handled" result carrying reason + cause + next-best-action; a first-class result, not an error. **ACCEPTED / validated** — confirmed against the world (vs *gates-passed*). **Article** — a numbered MUST/MUST-NOT in the Constitution. **Byte-identity** — a frozen file's diff is empty; checked mechanically. **Composition** — building by calling frozen units, never editing them. **Dial / rigor profile** — the project-size setting that turns gates/docs/lenses on or off. **Firewall / guard** — a safety-critical check shipped with a mutation-confirmed negative test. **Gate** — an automated check a node must pass to advance. **GATES-PASSED** — code present + mechanical checks green + independent audit approved (vs *validated*). **Handoff / handover** — the artifact that makes a node/milestone resumable by a stranger. **Model tier** — the capability/cost level of the AI model assigned to a task. **Mutation test** — deleting/breaking a guard to confirm a test catches it. **Single source of truth** — the machine-readable graph the docs and tooling are validated against. **Takeover test** — can a fresh party become productive from the artifacts alone? **Two-axis trust** — evidence strength × source authority. **Verifier≠author** — the auditor is never the builder. **Wave** — a set of mutually-independent nodes built in parallel. **Work-node** — the atom of work: one interface + a sufficient test surface.

## R7. Tool categories (categories don't change; tools do)

Version control · formatter + linter · type checker · test runner + property-testing · **mutation tester** · coverage (as a finder, not a target) · **provenance/honesty linter** (project-specific) · **frozen-file byte-diff check** · secret scanner · dependency/supply-chain scanner · CI/CD runner · observability (logs/metrics/traces) · the **gate-runner** that orchestrates the ladder and writes the immutable log. Choose specific tools per stack; keep the categories.

---

## 30. Governing this SOP (how the Handbook itself iterates)

This Handbook is a living document and is governed by its own method.

- **It is versioned (SemVer)** — MAJOR reverses/removes a rule or forces artifact changes; MINOR adds a chapter/pattern/template; PATCH clarifies. See `CHANGELOG.md`.
- **Amendments are governed.** A change states *what changed and why*; a change that merely records existing practice is labelled a clarification. Substantive changes get an independent read before they land (the SOP holds itself to verifier≠author).
- **It grows from projects.** After each project, a short retrospective asks: *what reusable methodology did we learn, what pitfall recurred, which practice was ceremony at our size?* The answers become PATCH/MINOR amendments. Over time this file becomes the organization's development standard and knowledge repository.
- **One fact, one owner** applies to the Handbook too: a practice is defined in exactly one chapter; the rest cross-reference it. Keep it consolidated; resist sprawl.
- **The Handbook passes its own takeover test.** If a newcomer cannot run a project from it alone, the gap they hit is the next amendment.

> *The method is not the point; shipping correct, economical, trustworthy software that someone else can carry forward is the point. The method is just how we make that repeatable — and how we keep getting better at it.*
