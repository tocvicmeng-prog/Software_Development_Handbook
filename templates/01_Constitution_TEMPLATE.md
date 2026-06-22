# Constitution — <PROJECT NAME>

`version: 0.1 · date: <YYYY-MM-DD> · status: draft`
*Highest-authority document. Precedence: **this Constitution → Architecture → Engineering plan → Dashboard → implementation.** A lower document must not silently override a higher one. (Handbook Ch. 4, 7.)*

## 1. Scope & objectives
- **What this project is / is not.** <one paragraph>
- **Primary objective(s).** <the measurable outcome(s)>
- **Out of scope.** <explicit non-goals>

## 2. Rigor profile (the dial — Handbook §0.3)
- **Failure cost:** Cosmetic / Costly / **Critical** → <choose>
- **Change pressure:** Throwaway / **Living** → <choose>
- **Selected profile:** Solo / Small / **Large-Critical** → <choose>
- *(Re-evaluate at each milestone. Lowering the profile requires a recorded decision below.)*

## 3. Governing principles
<the project's non-negotiable scientific / domain / engineering principles, stated plainly>

## 4. Articles
*Numbered, enforceable. Each MUST map to an enforcing gate, or be listed as an open gap with an owner (Handbook Ch. 4, 15).*

### Mandates (MUST)
| # | The project MUST… | Enforcing gate | Status |
|---|---|---|---|
| A-1 | <e.g. carry provenance on every quantitative output> | honesty linter | enforced / **open gap (owner: …)** |

### Prohibitions (MUST NOT)
| # | The project MUST NOT… | Enforcing gate | Status |
|---|---|---|---|
| N-1 | <e.g. assert an unmeasured performance figure as measured> | honesty linter | enforced / open gap |

## 5. Honesty invariants (Handbook Ch. 3 — adopt as Articles)
Abstain over fabricate · no bare numbers · no unmeasured claims · condition-bound labels · two-axis trust for production defaults · decomposed decisions (near-ties escalate) · never claim a test passed that was not run.

## 6. Amendment & precedence
- Amendments are versioned with rationale; a clarification that records existing practice is labelled as such.
- Substantive amendments get an independent read (verifier≠author) before landing.

## Decision log (recorded dial changes & key choices)
| date | decision | why |
|---|---|---|
