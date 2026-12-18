# Current revision-pinned feedback drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/114
Reviewed HEAD: `84b10dec3426267494ba94b9df4f195187fd0d52`

Prior approval dismissed; no current submission from this update. Recheck freshness before use.

## Comment without approval

Rebase/conflict-resolution source review at `84b10dec3426267494ba94b9df4f195187fd0d52` found no introduced blocking defect in the PMON_DAEMON CLI/GCU contribution. The eight contribution diffs remain equivalent after upstream rebase, including preserved PMON service mapping and the restart-failure exception. Upstream removal of the neighboring chrony/rsyslog validators does not remove this PMON activation hook. CLI validation remains a single dry-run followed by ordinary deferred writes; show still compares consumed fields.

Previously raised N1 diagnostic wording and N2 activation-failure recovery documentation remain optional, not approval conditions; they are already described in the prior review and are not reposted as new correction requests. A failed automatic restart can still leave desired CONFIG_DB values written, so identical patch replay is not guaranteed activation recovery. No general rollback redesign is requested.

This combines retained original full-panel source evidence with a bounded independent rebase check and source grounding, not a fresh full-repository review or runtime test. Author validation remains attributed. Required Azure CI was queued; source acceptance does not certify companion image integration, daemon health, CI completion or merge readiness. The prior-head approval is dismissed; this text does not claim it remains effective. Reviewed HEAD: `84b10dec3426267494ba94b9df4f195187fd0d52`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/114

## Approve with comment

Rebase/conflict-resolution source review at `84b10dec3426267494ba94b9df4f195187fd0d52` found no introduced blocking defect in the PMON_DAEMON CLI/GCU contribution. The eight contribution diffs remain equivalent after upstream rebase, including preserved PMON service mapping and the restart-failure exception. Upstream removal of the neighboring chrony/rsyslog validators does not remove this PMON activation hook. CLI validation remains a single dry-run followed by ordinary deferred writes; show still compares consumed fields.

Previously raised N1 diagnostic wording and N2 activation-failure recovery documentation remain optional, not approval conditions; they are already described in the prior review and are not reposted as new correction requests. A failed automatic restart can still leave desired CONFIG_DB values written, so identical patch replay is not guaranteed activation recovery. No general rollback redesign is requested.

This combines retained original full-panel source evidence with a bounded independent rebase check and source grounding, not a fresh full-repository review or runtime test. Author validation remains attributed. Required Azure CI was queued; source acceptance does not certify companion image integration, daemon health, CI completion or merge readiness. The prior-head approval is dismissed; this text does not claim it remains effective. Reviewed HEAD: `84b10dec3426267494ba94b9df4f195187fd0d52`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/114

Approved from the inspected source perspective; optional follow-ups are not approval conditions and do not certify integrated deployment.

<details><summary>Historical drafts — old SHA; do not submit</summary>

# Approval already submitted — retained reference drafts

https://github.com/sonic-net/sonic-utilities/pull/5132#pullrequestreview-6235705969
Do not repeat the approval.

# Feedback drafts — sonic-utilities #5132

Report: https://github.com/yxieca/sonic-review-reports/pull/114
Reviewed HEAD: `a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83`

Freshness warning: verify current target revision/discussion and applicable submission gates. No target action occurs by preparing these drafts.

## Comment without approval

Source review at `a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83` found no confirmed blocking defect in the PMON_DAEMON CLI/GCU changes. The single validation dry-run followed by ordinary connector writes preserves deferred CLI activation; the explicit GCU hook raises on failed automatic restart; pending display compares consumed configuration fields, including resets. The earlier restart/pending concerns were reconciled rather than reposted.

Two optional follow-ups, not approval conditions:

1. **More precise CLI diagnostics:** in `config/pmon_daemon.py::targets` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/config/pmon_daemon.py#L37-L55), a running PMON that reports only ycabled leaves no platform-api-eligible daemon after filtering, but receives “pmon has not reported a daemon it can switch; is pmon running?”. Report no API-eligible daemon instead. In `update` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/config/pmon_daemon.py#L83-L88), a specific daemon without the requested field should be named in the no-op message rather than implying no entry anywhere sets that field. The current refusals avoid writes; this is wording only.
2. **Document activation-failure recovery:** `pmon_daemon_validator` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/generic_config_updater/services_validator.py#L168-L177) correctly raises on exhausted restart attempts, but inherited `ChangeApplier.apply` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/generic_config_updater/change_applier.py#L139-L179) already writes CONFIG_DB before service validation. Please clarify the PMON command documentation/hook comment: failed activation can leave desired DB values present, so an identical patch is not a guaranteed restart retry; inspect/recover PMON and persisted configuration explicitly. No transactional rollback redesign is requested.

Static source assessment only: no native tests/imports/builds, YANG evaluator, Redis/DUT/service actions or CI retries were run by this review. Author validation remains attributed; companion schema/PMON image integration and actual process health are separate. Required CI was green at inspection, but qualifying repository approval is still required. Reviewed HEAD: `a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/114

## Approve with comment

Source review at `a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83` found no confirmed blocking defect in the PMON_DAEMON CLI/GCU changes. The single validation dry-run followed by ordinary connector writes preserves deferred CLI activation; the explicit GCU hook raises on failed automatic restart; pending display compares consumed configuration fields, including resets. The earlier restart/pending concerns were reconciled rather than reposted.

Two optional follow-ups, not approval conditions:

1. **More precise CLI diagnostics:** in `config/pmon_daemon.py::targets` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/config/pmon_daemon.py#L37-L55), a running PMON that reports only ycabled leaves no platform-api-eligible daemon after filtering, but receives “pmon has not reported a daemon it can switch; is pmon running?”. Report no API-eligible daemon instead. In `update` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/config/pmon_daemon.py#L83-L88), a specific daemon without the requested field should be named in the no-op message rather than implying no entry anywhere sets that field. The current refusals avoid writes; this is wording only.
2. **Document activation-failure recovery:** `pmon_daemon_validator` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/generic_config_updater/services_validator.py#L168-L177) correctly raises on exhausted restart attempts, but inherited `ChangeApplier.apply` (https://github.com/sonic-net/sonic-utilities/blob/a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83/generic_config_updater/change_applier.py#L139-L179) already writes CONFIG_DB before service validation. Please clarify the PMON command documentation/hook comment: failed activation can leave desired DB values present, so an identical patch is not a guaranteed restart retry; inspect/recover PMON and persisted configuration explicitly. No transactional rollback redesign is requested.

Static source assessment only: no native tests/imports/builds, YANG evaluator, Redis/DUT/service actions or CI retries were run by this review. Author validation remains attributed; companion schema/PMON image integration and actual process health are separate. Required CI was green at inspection, but qualifying repository approval is still required. Reviewed HEAD: `a9c1fd07ed4210d14fd7c33a7e9fb35909be6a83`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/114

Approved from the inspected source perspective; the optional follow-ups are not approval conditions and do not certify integrated deployment.

</details>
