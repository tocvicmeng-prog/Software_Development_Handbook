# Node spec / protocol — <NODE ID>: <name>

`milestone: <…> · wave: <…> · depends on: <node ids> · model tier: most-capable | mid | light (Handbook Ch. 26)`

## Purpose
<One sentence: what this node is responsible for. It must have ONE job (Handbook Ch. 12).>

## Public interface (the contract — Handbook Ch. 8)
- **Inputs:** <typed; conditions/units>
- **Outputs:** <typed; provenance/uncertainty carried (Handbook Ch. 3)>
- **Errors / abstentions:** <each declared error; the typed "not-handled" result with reason + cause + next-best-action>
- **Invariants:** <what is always true at the boundary>

## Algorithm
<Pseudocode or a clear description. Note complexity if it matters. Cite the source/derivation.>

## Safety guards (firewalls — each needs a mutation-confirmed negative test, Handbook Ch. 5, 17)
| Guard | What it forbids | Pre-declared negative test |
|---|---|---|
| <guard name> | <the prohibited behavior> | <the test that fails if the guard is deleted> |

## Test cases (the self-test surface — Handbook Ch. 17)
- Smoke: <…> · Boundaries: <min/max/zero/one/empty> · Error/abstain: <…> · Numerical: <tolerances + seed, if applicable> · Guard mutation: <…>

## Performance budget (if applicable — Handbook Ch. 8)
<latency / memory / cost target, per the non-functional budget>

## Composition (Handbook Ch. 13)
- **Frozen units this node calls (must not edit):** <node ids / files>
- *(Build by composing them; the diff on each frozen file must remain empty.)*
