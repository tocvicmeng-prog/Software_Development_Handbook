# Cross-document consistency audit — <date>

`auditor: <independent — not the author of the documents> · scope: <which documents>`
*Checks the RELATIONSHIPS between the documents — not each in isolation. Run at milestones and before releases (Handbook Ch. 29).*

## Verdict
**CONSISTENT / MINOR ISSUES / MATERIAL ISSUES** — <one line>

## Findings
| # | Severity | Type | Location(s) | The issue | Recommended fix |
|---|---|---|---|---|---|
| 1 | HIGH/MED/LOW | gap / contradiction / duplication / stale / dangling-ref | <doc:section on each side> | <what's wrong, with evidence> | <the fix> |

*Types: **gap** (a fact owned by no document) · **contradiction** (two documents disagree) · **duplication** (a fact maintained in two places — a drift hazard) · **stale** (contradicts current reality) · **dangling-ref** (points to moved/renamed/archived material).*

## Spine check (state explicitly what holds)
- Precedence chain stated & consistent: <yes/no>
- One-fact-one-owner respected: <yes/no — exceptions>
- Source-of-truth ↔ docs reconcile: <yes/no>
- Front-door (README) readable to a newcomer; codes introduced/indexed: <yes/no>

## Onboarding verdict (the takeover test)
<Could a fresh team member orient from these documents alone? What gap would stop them?>
