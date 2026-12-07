# Archived source review — target MERGED

<!-- terminal-archive-report93-20261206 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/25656 · Report: https://github.com/yxieca/sonic-review-reports/pull/93

The target merged at `2026-12-06T23:39:26Z` with merge commit `e0abf2eeaef306b023a6e73da5ab7d09157c5f48` and terminal target HEAD `5694cab1cb341565beb389f2e767ca243ae07b1e`. Verified assistant-submitted current-head approval before target merge: https://github.com/sonic-net/sonic-mgmt/pull/25656#pullrequestreview-6213911290. Exact published draft and decision receipt reconciled; no target action replayed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Optional nonblocking diagnostic re-query race retained as history; target merge does not prove it fixed. |
| Coverage | Completed three independent general source passes, separate SME and coordinator grounding preserved at unchanged terminal target head; no fresh review/tests during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/25656
Reviewed HEAD: `5694cab1cb341565beb389f2e767ca243ae07b1e`
Report: https://github.com/yxieca/sonic-review-reports/pull/93

## Approve with comment

Source review of `5694cab1cb341565beb389f2e767ca243ae07b1e` looks good — approving.

- Tightening `is_system_ready` in `tests/system_health/test_system_status.py` (`L15-L16`) from `status != "starting"` to `status == "running"` closes the silent pass on `degraded`/failed states and aligns with `config_system_checks_passed()` in `tests/common/config_reload.py`.
- Adding `BMC_SYSTEM_READY_TIMEOUT = 600` via `duthost.is_bmc()` (`L5-L6, L18`) matches `tests/platform_tests/test_reload_config.py`, delegates safely across single- and multi-ASIC DUT hosts (`SonicHost.is_bmc` / `MultiAsicSonicHost.__getattr__`), and is supported by the reported AST2700 BMC validation.
- The earlier review requests (splitting the VS/KVM skip into merged PR #25737, updating the stale routed-interface failure message, and providing physical/BMC validation) are addressed.

**Optional non-blocking nit (N1):** On timeout (`tests/system_health/test_system_status.py:19-21`), `wait_until` sleeps 10s after the final failed poll before returning `False`, so the second `systemctl is-system-running` query can occasionally report `current state: running` if the system converges during that gap. Capturing the last observed status inside `is_system_ready` would avoid that race, though this does not need to block merge.

Source anchor: https://github.com/sonic-net/sonic-mgmt/blob/5694cab1cb341565beb389f2e767ca243ae07b1e/tests/system_health/test_system_status.py#L1-L21

Static source review only; no reviewer pytest/hardware/BMC execution or CI retries. Required checks passed on HEAD (`Azure.sonic-mgmt`, `Semgrep`, `EasyCLA`), with KVM/VS skipping the test per #25737; physical/BMC runs are author-reported. Reviewed HEAD: `5694cab1cb341565beb389f2e767ca243ae07b1e`. Full report: https://github.com/yxieca/sonic-review-reports/pull/93

## Comment without approval

Static source review of `5694cab1cb341565beb389f2e767ca243ae07b1e` found no blocking code defects.

- `tests/system_health/test_system_status.py:15-16`: Requiring `status == "running"` properly catches `degraded`/failed states and aligns with `tests/common/config_reload.py`.
- `tests/system_health/test_system_status.py:5-6,18`: `BMC_SYSTEM_READY_TIMEOUT = 600` via `duthost.is_bmc()` matches `tests/platform_tests/test_reload_config.py` and delegates cleanly on both `SonicHost` and `MultiAsicSonicHost`.
- Prior requests (splitting the VS skip into merged PR #25737, updating the failure message, and adding the BMC timeout with AST2700 validation) are addressed.

**Optional non-blocking nit (N1):** At `tests/system_health/test_system_status.py:19-21`, because `wait_until` sleeps 10s after the final unsuccessful poll before returning `False`, re-running `systemctl is-system-running` for the failure message can report `current state: running` if the DUT finishes converging during that interval. Recording the last polled state inside `is_system_ready` would avoid the extra shell call and boundary mismatch.

**Process note:** Prior approval on `e7290952` was dismissed when `5694cab1cb341565beb389f2e767ca243ae07b1e` landed, so current-head approval is still needed for merge readiness.

Source anchor: https://github.com/sonic-net/sonic-mgmt/blob/5694cab1cb341565beb389f2e767ca243ae07b1e/tests/system_health/test_system_status.py#L1-L21

Static source review only; no reviewer pytest/hardware/BMC execution or CI retries. Required checks passed on HEAD (`Azure.sonic-mgmt`, `Semgrep`, `EasyCLA`), with KVM/VS skipping the test per #25737; physical/BMC runs are author-reported. Reviewed HEAD: `5694cab1cb341565beb389f2e767ca243ae07b1e`. Full report: https://github.com/yxieca/sonic-review-reports/pull/93
