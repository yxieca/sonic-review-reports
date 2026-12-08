# Feedback drafts — sonic-buildimage #31194

Report PR: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-buildimage-31194
Reviewed HEAD: `62787dfad8def18081ef16e961b3ece2968ecb22`

Freshness warning: recheck the target head, discussions and applicable gates before submission. No feedback is submitted by preparing these drafts.

## Comment without approval

Source review of the CONFIG_DB PMON daemon selector at `62787dfad8def18081ef16e961b3ece2968ecb22` found no confirmed blocking source defect. Independent general source assessments, a separate SME assessment and coordinator grounding were retained; missing source context in one original role was completed without replacing the panel. This is static source acceptance, not integrated daemon-switching or hardware qualification.

Two optional wording/test-oracle notes, not approval conditions:

1. **Overlay transparency versus pre-PR equivalence:** `test_no_rows_render_as_before()` in `src/sonic-config-engine/tests/test_pmon_daemon_select.py` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/src/sonic-config-engine/tests/test_pmon_daemon_select.py#L207-L235) compares two renders using the same HEAD `TEMPLATE`. When both renders share a template change, that assertion does not compare the previous template's output. Please name/describe it as overlay transparency, or use an explicit BASE/golden output if asserting pre-PR byte identity. This is an assertion-scope nit, not a claimed Jinja failure; the real-template matrix already addresses the earlier review request.
2. **Selector inventory versus current template support:** the comment above `DAEMONS` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/pmon_daemon_select.py#L34-L37) says all seven names have either-language template support, but this revision's template implements the new command choice only for ycabled (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/docker-pmon.supervisord.conf.j2#L174-L201), as `TEMPLATE_RUST_DAEMONS` documents. Clarify that the list is the selector-supported/anticipated inventory and actual template support is separate. This does not ask this PR to absorb the separate six-daemon integration.

The earlier real-template and failed-selection/stale-state concerns were reconciled rather than reposted. No native tests, build, imports, Jinja/regex evaluator, Redis/DUT/container operations or CI retry were executed by this review. Author validation is attributed, not independently reproduced. Schema/CLI/GCU/package integration and repository readiness remain separate. The observed `ms_conflict` check is failed despite a MERGEABLE target; its cause has not been diagnosed, so this is not a clean-CI or merge-readiness claim.

Reviewed HEAD: `62787dfad8def18081ef16e961b3ece2968ecb22`. Detailed report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-buildimage-31194

## Approve with comment

Source review of the CONFIG_DB PMON daemon selector at `62787dfad8def18081ef16e961b3ece2968ecb22` found no confirmed blocking source defect. Independent general source assessments, a separate SME assessment and coordinator grounding were retained; missing source context in one original role was completed without replacing the panel. This is static source acceptance, not integrated daemon-switching or hardware qualification.

Two optional wording/test-oracle notes, not approval conditions:

1. **Overlay transparency versus pre-PR equivalence:** `test_no_rows_render_as_before()` in `src/sonic-config-engine/tests/test_pmon_daemon_select.py` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/src/sonic-config-engine/tests/test_pmon_daemon_select.py#L207-L235) compares two renders using the same HEAD `TEMPLATE`. When both renders share a template change, that assertion does not compare the previous template's output. Please name/describe it as overlay transparency, or use an explicit BASE/golden output if asserting pre-PR byte identity. This is an assertion-scope nit, not a claimed Jinja failure; the real-template matrix already addresses the earlier review request.
2. **Selector inventory versus current template support:** the comment above `DAEMONS` (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/pmon_daemon_select.py#L34-L37) says all seven names have either-language template support, but this revision's template implements the new command choice only for ycabled (https://github.com/sonic-net/sonic-buildimage/blob/62787dfad8def18081ef16e961b3ece2968ecb22/dockers/docker-platform-monitor/docker-pmon.supervisord.conf.j2#L174-L201), as `TEMPLATE_RUST_DAEMONS` documents. Clarify that the list is the selector-supported/anticipated inventory and actual template support is separate. This does not ask this PR to absorb the separate six-daemon integration.

The earlier real-template and failed-selection/stale-state concerns were reconciled rather than reposted. No native tests, build, imports, Jinja/regex evaluator, Redis/DUT/container operations or CI retry were executed by this review. Author validation is attributed, not independently reproduced. Schema/CLI/GCU/package integration and repository readiness remain separate. The observed `ms_conflict` check is failed despite a MERGEABLE target; its cause has not been diagnosed, so this is not a clean-CI or merge-readiness claim.

Reviewed HEAD: `62787dfad8def18081ef16e961b3ece2968ecb22`. Detailed report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-buildimage-31194

Approved from the inspected source perspective; the optional notes and separate integration/CI gates remain as described.
