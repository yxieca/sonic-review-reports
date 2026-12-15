# Archived source review — target merged

<!-- monitor-archive150-20261215-0930 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29530 · Report: https://github.com/yxieca/sonic-review-reports/pull/150

The target merged at `2026-12-15T17:02:33Z`, unchanged reviewed HEAD `8bff7d89e0d7eedc694e8f50724f9962903c5155`, merge commit `bdda8001cf1d45d379750b346d050f57d0bacd6a`. This report was opened before the target merged. No verified assistant-submitted approval preceded merge; this does not establish that the report was unused or ignored.

## Terminal finding outcomes

- **N1 — inherited, nonblocking:** the fixed three-second subscription delay in `run_events_test.py` remains a timing heuristic, not a readiness handshake. The helper is unchanged, but enabling its earlier threaded invocation does not prove that timing risk cannot affect this call site. Existing target discussion already raised the concern; target merge does not prove a correction or independent hardware validation.
- **Source assessment:** no grounded introduced defect was retained. The completed two independent general passes, separate SME and same-original dependency addendum are reused, not rerun. Their actual omitted source ranges and hardware limitations remain. The addendum's implicit-None/floating-time claim and imprecise wait_until line numbers were rejected by coordinator source grounding, not adopted as findings.
- **Evidence qualification:** complete visible final reports were reconciled with exact successful restricted runs and packet-only read/list call audits. Sanitized tool-result bodies remain partly masked; raw canonical source-response byte completeness is not claimed. Source claims were grounded directly against the staged revision. This qualification is distinct from runtime or deployment acceptance.

All target actions and temporary reader pages are retired. Earlier action links/drafts and waiting-state prose below are preserved history, not submission instructions. No target feedback, native tests, CI retry, replacement panel or target merge was performed by this lifecycle update.

## Historical drafts — inactive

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
