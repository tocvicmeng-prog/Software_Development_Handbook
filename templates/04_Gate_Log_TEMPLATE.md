# Gate log (immutable record — one per node run, Handbook Ch. 16)

*The gate-runner writes this; humans never hand-edit it. Stored durably (e.g. `.gate_log/<node>_<timestamp>.json`). Below is the schema + a worked example.*

```json
{
  "node": "<NODE ID>",
  "timestamp": "<ISO-8601>",
  "author": "<who/which agent built it>",
  "verifier": "<who/which agent audited it — MUST differ from author>",
  "model_tier": "most-capable | mid | light",
  "checks": {
    "PRECONDITIONS":   "PASS | FAIL (upstream not done: [...])",
    "VERIFIER_NEQ_AUTHOR": "PASS | FAIL (author == verifier)",
    "CODE_PRESENT":    "PASS | FAIL",
    "TESTS":           "PASS | FAIL",
    "GUARD_MUTATION":  "PASS | FAIL (guard X not caught by any test)",
    "LINT":            "PASS | FAIL",
    "TYPES":           "PASS | FAIL",
    "HONESTY_LINTER":  "PASS | FAIL (un-provenanced output at ...)",
    "BYTE_IDENTITY":   "PASS | FAIL (frozen file changed: ...)",
    "REGRESSION":      "PASS | FAIL"
  },
  "frozen_set_hash": "<hash of the frozen foundation at this run>",
  "audit_verdict": "APPROVED | REVISION-REQUIRED | REDESIGN",
  "result": "GATES-PASSED | BLOCKED"
}
```

**Rules:** cheapest checks first; any FAIL blocks the node; the log is append-only evidence; the Dashboard reads from these, never the reverse.
