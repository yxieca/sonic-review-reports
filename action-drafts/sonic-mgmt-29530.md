# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29530
Reviewed HEAD: `8bff7d89e0d7eedc694e8f50724f9962903c5155`
Report: https://github.com/yxieca/sonic-review-reports/pull/150
Updated: 2026-12-15

## Approve with comment (`#approve`)

```markdown
Reviewed at `8bff7d89e0d7` (static source review only; no local pytest/hardware run executed).

No code-level defects found. The single-line `start_listen_first=True` addition reuses the existing listener-first path in `run_test()` (unchanged in this diff), matching `run_test`'s keyword signature exactly. `GNMIEnvironment` construction and `wait_until`'s poll semantics are unaffected by this flag — it only changes when the listener thread starts relative to the trigger, not which code paths execute. This correctly fixes the race described in the PR body (cached subscription receiving only empty heartbeats before `DEADLINE_EXCEEDED`).

One pre-existing nonblocking note (not introduced here, already raised in this thread): the fixed 3-second `pre_trigger_wait` in `run_events_test.py` is a timing heuristic rather than a subscription-readiness confirmation. `@bhouse-nexthop`'s round-2 approval and the cited full-suite `gnmi/test_events.py` pass are reassuring but attributed test evidence, not independently re-executed here.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/150
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `8bff7d89e0d7` (static source review only; no local pytest/hardware run executed).

The `start_listen_first=True` change correctly reuses the existing listener-first path; no new defects introduced. `GNMIEnvironment`/`wait_until` dependency chains are confirmed unaffected by this flag.

The fixed 3-second `pre_trigger_wait` heuristic (already discussed in this thread) remains a nonblocking inherited concern, not something this PR worsens or needs to fix.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/150
```
