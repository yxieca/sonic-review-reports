# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29521
Reviewed HEAD: `f08fe115e259b82de4fbd531d5d6d38ed87a3ff2`
Report: https://github.com/yxieca/sonic-review-reports/pull/149
Updated: 2026-12-14

## Approve with comment (`#approve`)

```markdown
Reviewed at `f08fe115e259b` (static source review only; no local pytest/hardware run executed; all 28 CI checks passing).

No code-level defects found in the `bgp_stopped_for_nhop_link_flap()` extraction. The `bgp_stop_attempted` guard correctly gates BGP restoration whether the physical toggle succeeds or raises, matching (and slightly improving on) the original unconditional-restart behavior. The new unit test (`unit_test_nhop_group_bgp_lifecycle.py`) asserts VS-skip, physical ordering, and exception-path restoration via AST-extracted isolation.

One discussion point (not a source defect): on VS testbeds, HEAD now skips the *entire* BGP stop/start/session-recovery sequence (previously only the physical fanout toggle was skipped on VS, per BASE). This is explained as intentional in the docstring, but it does mean VS CI runs no longer exercise that recovery path at all — worth confirming that's the intended tradeoff.

I don't have the physical ordered-ECMP or cSONiC T1-LAG hardware evidence requested in the existing review thread — that evidence gap remains open regardless of this source review.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/149
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `f08fe115e259b` (static source review only; no local pytest/hardware run executed; all 28 CI checks passing).

The `bgp_stopped_for_nhop_link_flap()` extraction and new unit test look correct — no code-level defects found, and the exception-path BGP restoration is in fact improved vs. the original always-restart behavior.

One discussion point: HEAD skips BGP stop/start/session-recovery entirely on VS testbeds (BASE only skipped the physical toggle there). The docstring frames this as intentional since it added no coverage on VS, but it's worth confirming that tradeoff with the author since it changes what VS CI verifies.

This comment doesn't resolve the existing request for physical ordered-ECMP / cSONiC T1-LAG hardware evidence, which remains open.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/149
```
