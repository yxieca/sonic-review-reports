# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `62787dfad8def18081ef16e961b3ece2968ecb22` to `0e9ee20719343686a9a1725bfa1ebf9dbda9883b`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

<!-- report-decision-sync-7790112439 -->
## Current target feedback — 2026-12-17 UTC

**Source approval submitted and verified at HEAD `62787dfad8def18081ef16e961b3ece2968ecb22`.** [Approval receipt](https://github.com/sonic-net/sonic-buildimage/pull/31194#pullrequestreview-6382936327). The exact published approval draft and its evidence limits were used; this does not assert new tests, source coverage or hardware qualification. The original source findings, correction credit and dated history remain preserved below. Feedback has already been submitted; do not duplicate it.

**Remaining gate: Waiting CI.** Formal required Azure, Semgrep and EasyCLA checks pass, but the existing `ms_conflict` check remains failed and undiagnosed. This known repository-check gate is not erased merely because it is nonrequired; no all-green or merge-readiness claim is made. Separate schema/CLI/GCU/Rust-package and six-daemon template integration scope remains unchanged. No target or report merge, CI retry, build or native test was performed.

Target: https://github.com/sonic-net/sonic-buildimage/pull/31194 · Report: https://github.com/yxieca/sonic-review-reports/pull/113

Covered HEAD `62787dfad8def18081ef16e961b3ece2968ecb22` · BASE `eb714dacc74f576b66b399ce608b187288a07e70`.

---

# Feedback drafts — sonic-buildimage #31194

Report PR: https://github.com/yxieca/sonic-review-reports/pull/113
Reviewed HEAD: `62787dfad8def18081ef16e961b3ece2968ecb22`

Freshness warning: recheck the target head, discussions and applicable gates before submission. No feedback is submitted by preparing these drafts.

## Comment without approval

Source review of the CONFIG_DB PMON daemon selector at `62787dfad8def18081ef16e961b3ece2968ecb22` found no confirmed blocking source defect. Independent general source assessments, a separate SME assessment and coordinator grounding were retained; missing source context in one original role was completed without replacing the panel. This is static source acceptance, not integrated daemon-switching or hardware qualification.

Two optional wording/test-oracle notes, not approval conditions:

1. **Overlay transparency versus pre-PR equivalence:** `test_no_rows_render_as_before()` in `src/sonic-config-engine/tests/test_pmon_daemon_select.py` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/src/sonic-config-engine/tests/test_pmon_daemon_select.py#L207-L235) compares two renders using the same HEAD `TEMPLATE`. When both renders share a template change, that assertion does not compare the previous template's output. Please name/describe it as overlay transparency, or use an explicit BASE/golden output if asserting pre-PR byte identity. This is an assertion-scope nit, not a claimed Jinja failure; the real-template matrix already addresses the earlier review request.
2. **Selector inventory versus current template support:** the comment above `DAEMONS` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/pmon_daemon_select.py#L34-L37) says all seven names have either-language template support, but this revision's template implements the new command choice only for ycabled (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/docker-pmon.supervisord.conf.j2#L174-L201), as `TEMPLATE_RUST_DAEMONS` documents. Clarify that the list is the selector-supported/anticipated inventory and actual template support is separate. This does not ask this PR to absorb the separate six-daemon integration.

The earlier real-template and failed-selection/stale-state concerns were reconciled rather than reposted. No native tests, build, imports, Jinja/regex evaluator, Redis/DUT/container operations or CI retry were executed by this review. Author validation is attributed, not independently reproduced. Schema/CLI/GCU/package integration and repository readiness remain separate. The observed `ms_conflict` check is failed despite a MERGEABLE target; its cause has not been diagnosed, so this is not a clean-CI or merge-readiness claim.

Reviewed HEAD: `62787dfad8def18081ef16e961b3ece2968ecb22`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/113

## Approve with comment

Source review of the CONFIG_DB PMON daemon selector at `62787dfad8def18081ef16e961b3ece2968ecb22` found no confirmed blocking source defect. Independent general source assessments, a separate SME assessment and coordinator grounding were retained; missing source context in one original role was completed without replacing the panel. This is static source acceptance, not integrated daemon-switching or hardware qualification.

Two optional wording/test-oracle notes, not approval conditions:

1. **Overlay transparency versus pre-PR equivalence:** `test_no_rows_render_as_before()` in `src/sonic-config-engine/tests/test_pmon_daemon_select.py` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/src/sonic-config-engine/tests/test_pmon_daemon_select.py#L207-L235) compares two renders using the same HEAD `TEMPLATE`. When both renders share a template change, that assertion does not compare the previous template's output. Please name/describe it as overlay transparency, or use an explicit BASE/golden output if asserting pre-PR byte identity. This is an assertion-scope nit, not a claimed Jinja failure; the real-template matrix already addresses the earlier review request.
2. **Selector inventory versus current template support:** the comment above `DAEMONS` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/pmon_daemon_select.py#L34-L37) says all seven names have either-language template support, but this revision's template implements the new command choice only for ycabled (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/docker-pmon.supervisord.conf.j2#L174-L201), as `TEMPLATE_RUST_DAEMONS` documents. Clarify that the list is the selector-supported/anticipated inventory and actual template support is separate. This does not ask this PR to absorb the separate six-daemon integration.

The earlier real-template and failed-selection/stale-state concerns were reconciled rather than reposted. No native tests, build, imports, Jinja/regex evaluator, Redis/DUT/container operations or CI retry were executed by this review. Author validation is attributed, not independently reproduced. Schema/CLI/GCU/package integration and repository readiness remain separate. The observed `ms_conflict` check is failed despite a MERGEABLE target; its cause has not been diagnosed, so this is not a clean-CI or merge-readiness claim.

Reviewed HEAD: `62787dfad8def18081ef16e961b3ece2968ecb22`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/113

Approved from the inspected source perspective; the optional notes and separate integration/CI gates remain as described.
