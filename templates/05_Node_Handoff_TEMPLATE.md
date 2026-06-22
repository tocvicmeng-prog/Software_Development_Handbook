# Node handoff record — <NODE ID>: <name>

`produced at: ACCEPTED · author: <…> · verifier: <…> · date: <YYYY-MM-DD>`
*The artifact a node produces when it completes. Its test: a stranger can pick this node up from this record alone (Handbook Ch. 27).*

## Purpose & public interface
<one line + the contract: inputs, outputs, errors/abstentions, invariants>

## Files delivered
| path | role |
|---|---|
| <src/...> | implementation |
| <tests/...> | tests |

## Tested vs not-tested (honest — Handbook Ch. 3, 17)
- **Tested:** <smoke / boundaries / error / abstain / guard-mutation / numerical …>
- **NOT tested (and why):** <e.g. real-engine path — skipped without the binary>
- **Guard mutation confirmed:** yes / no — <which guards>

## Assumptions surfaced (Handbook Ch. 21)
- `# ASSUMPTION:` <each decision the spec did not dictate>

## Performance vs budget
- <measured value> vs <budget> — or "not measured (out of scope)" — **never a projected figure stated as measured**

## Residual risks & how to resume
- **Risks:** <known gaps, edge cases left, debt incurred>
- **To resume / extend:** <what a next builder should know; what is frozen and must be composed, not edited>
