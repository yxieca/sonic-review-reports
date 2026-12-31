# Target merged — action page retired; report coverage qualification remains

<!-- terminal-report85-20261228 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29103 · Report: https://github.com/yxieca/sonic-review-reports/pull/85

The target merged at `2026-12-28T12:08:14Z` with merge commit `7acc5c2f186345e3a0dea847c9e68776ed724212` and terminal HEAD `2e2fdd4e875b70095c650c8530dff2ed03d492a0`. Target merge is an observed repository outcome, not a new source review, proof of hardware safety, or acceptance of every residual concern.

## Terminal finding outcomes

| ID | Preserved outcome |
|---|---|
| R1 | Earlier reporting-error correction remains credited. The residual containment/restoration question remains under Q1; merge does not verify recovery. |
| R2 | Earlier package-specific invalid-input oracle correction remains credited. |
| R3 | Earlier chassis `power_cycle_delay` preservation remains credited. |
| N1 | Wrong-device and broader post-rejection readiness coverage limitation remains historical; no new validation inferred. |
| N2 | Techsupport component-row/version-binding limitation remains historical. |
| N3 | Module-wide loganalyzer limitation and external event-coverage discussion remain historical, not newly resolved. |
| N4 | Paired-host restart-oracle limitation and requested follow-up remain documented; merge is not proof of an implemented fix or explicit acceptance of the deferral. |
| Q1 | Post-failure containment and baseline restoration remain unverified by this report. |
| Coverage | Earlier rebase-final and inherited-guard complete-final evidence qualifications remain open. The qualified bounded author-response checks and all original review history are retained. |

The [historical prior-head approval](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283) is dismissed; it was not replayed and is not current-head approval. Earlier comments and review receipts remain historical evidence. No target review, comment, merge, test, hardware action or CI retry was performed by this cleanup.

**Ready to Archive / Coverage Incomplete.** The named action page is retired and no target action is offered. The report stays open while its existing complete-final evidence qualification is unresolved; no archival merge or branch deletion is claimed. Report maintenance owns that remaining qualification and subsequent report-only archival. A retained historical draft is not authorization to submit feedback to a terminal target.

## Historical drafts — not actionable

> Discussion update; historical target drafts remain inactive. The [author response](https://github.com/sonic-net/sonic-mgmt/pull/29103#discussion_r4996611088) acknowledges that a missing/unreadable pre-cycle Switch-Host boot ID can weaken paired-testbed reboot verification and requests a follow-up rather than an in-PR fix. The [external review](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6447359925) prefers that fix here and leaves failed-activation staged-image cleanup to the existing reviewer/author discussion. No acceptance of that deferral is inferred. A separate external approval is not this report's submission or completion of missing independent coverage. The test-plan different-BMC-flavor case and description mismatch are attributed external requests, not newly validated source findings. Existing IDs and inactive drafts remain unchanged.

<!-- monitor85-author-response-20261218-0130 -->
## Current author-response reconciliation — 2026-12-18 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103 · Report: https://github.com/yxieca/sonic-review-reports/pull/85  
Inspected HEAD `2e2fdd4e875b70095c650c8530dff2ed03d492a0` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` (unchanged).

**No additional blocking source defect is established by the author's response. Needs Report Update / Coverage Incomplete remain; target action drafts stay inactive.** The [author's reply](https://github.com/sonic-net/sonic-mgmt/pull/29103#discussion_r4975120031) explains standalone BMC support, the intended scope of paired-host checks, and deliberate failure rather than speculative firmware activation. A separate bounded SME source check and coordinator grounding support those distinctions. The earlier unconditional preflight/automatic-activation remedies must not be read as proven mandatory fixes. This is a technical correction of those overstatements, **not acceptance of a deferral, proof of safe hardware reuse, or approval of the PR**. Existing external discussion and independent evidence/acceptance gates remain open.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Earlier reporting-error correction remains credited: reporting assertions are deferred through activation. Unconfirmed activation now fails explicitly. The remaining containment/restoration question is retained under Q1; no unconditional extra-cycle remedy is established. |
| R2 | Earlier package-specific invalid-input oracle correction retained; no new contrary source evidence. |
| R3 | Earlier chassis `power_cycle_delay` preservation correction retained. |
| N1 | Nonblocking wrong-device / broader post-rejection readiness limitation retained. |
| N2 | Nonblocking techsupport component-row/version-binding limitation retained. |
| N3 | Module-wide loganalyzer limitation and existing external event-coverage objection retained; no new validation or acceptance inferred. |
| N4 | Nonblocking scoped coverage concern: a configured-but-unreachable host and an empty pre-cycle boot ID weaken the optional restart oracle. Mandatory paired-host qualification is not established by the firmware plan; standalone support is preserved. External thread4973012554 remains open. |
| Q1 | Open recovery/containment question: fail-closed teardown is not verified baseline restoration or automated exclusion from later tests. Author rationale recorded; material acceptance/deferral remains unresolved in existing thread4973012564. |

### N4 — distinguish intended scope from a stronger optional oracle

The pinned [firmware test plan](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/docs/testplan/bmc/BMC-firmware-upgrade-test-plan.md) requires BMC firmware/version checks and restoration, but does not explicitly require a paired Switch-Host restart oracle. The [plan PR](https://github.com/sonic-net/sonic-mgmt/pull/26148) is merged. This corroborates the narrow scope statement, not a blanket prior acceptance of every failure mode.

The source limitation remains real: [`get_reachable_switch_host`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L463-L475) returns `None` for either absent pairing or caught lookup/SSH failure, and [`install_bmc_fw`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L503-L551) then omits the paired check. With an empty pre-cycle ID, [`wait_host_rebooted`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/common/platform/bmc_utils.py#L447-L499) can establish later availability without proving a restart. If stronger paired-host coverage is adopted, distinguish absent pairing from unavailable configured pairing and require a valid baseline; do not make all BMC tests or emergency recovery depend on an optional host. The PR body's broader restart-check description should state this conditional behavior. This is not a newly reproduced firmware defect or a reason to require unsupported topology.

### R1 / Q1 — fail closed without assuming a safe activation remedy

The reply correctly identifies [`bmc_firmware_baseline`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/conftest.py#L48-L86)'s explicit failure on `pending != active`. [`complete_install`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L100-L124) calls the transfer-result callback before set-default and reboot. The [callback](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L529-L545) records the requested version; that bookkeeping alone does not establish physical staging, successful activation, or that another PDU cycle is safe. The prior suggestion to activate and restore is a platform-dependent proposal, **not a generally validated correction**. Do not prescribe blind PDU retries or infer the physical state from the active-version string alone.

Conversely, an explicit teardown failure does not prove the fixture's unconditional “newest firmware after every test” promise, restoration of the original firmware required by the plan, or prevention of subsequent testbed reuse. The safe existing-thread question is: **what enforced containment prevents reuse after unconfirmed activation, and who verifies recovery before release?** Narrow the restoration promise to the actual verified behavior. The newest-at-entry convention, existing original-versus-newest distinction, and physical recovery evidence remain separate qualifications. No actual staging failure, automatic quarantine, or safe additional-cycle procedure was demonstrated.

### Discussion, history and evidence limits

The author describes these as previously nonblocking follow-ups. The earlier nonblocking N4 discussion is visible, but that statement does not by itself establish a new human acceptance/deferral decision for the residual recovery concern. Both external reviews are formally COMMENTED; neither their word “blocking” nor the reply is a formal Changes Requested/approval verdict. Preserve discussion in the [restart thread](https://github.com/sonic-net/sonic-mgmt/pull/29103#discussion_r4973012554) and [recovery thread](https://github.com/sonic-net/sonic-mgmt/pull/29103#discussion_r4973012564), including the linked reply; no duplicate target feedback is needed. Earlier R1/R2/R3 fixes remain credited. The historical [prior approval](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283) remains dismissed and was not replayed.

The separate bounded SME completed 34 packet-only read/list calls with paired results; 31 sanitized tool-result projections were masked. Its full visible final was retained through supported sanitized trajectory export and the cited source was directly grounded. Plan scope/merge provenance was checked separately by the coordinator, not claimed as an independent SME plan audit. No prohibited tool/peer access occurred. This current bounded check is qualified; the earlier rebase-final and inherited-guard final-evidence holds remain explicitly unresolved. Those qualifications are not code findings or reasons to repeat completed roles.

No test/import/evaluator/build, PDU/BMC/DUT action, CI retry, target comment/review/approval or thread resolution was performed. No fresh full-panel acceptance or hardware qualification is claimed. Original reports and inactive historical drafts remain below; their recommendations are superseded only where this current section explicitly says so.

[Named action page retired after target merge].

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor85-discussion-20261217-2130 -->
## Current external-review reconciliation — 2026-12-18 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103 · Report: https://github.com/yxieca/sonic-review-reports/pull/85  
Inspected HEAD `2e2fdd4e875b70095c650c8530dff2ed03d492a0` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` (unchanged).

**Acceptance remains held. Needs Report Update / Coverage Incomplete; target action drafts inactive.** Two existing external threads now concretely describe limitations previously retained under N4 and R1/Q1. Independent bounded SME review and coordinator source grounding reconcile those concerns below; this does not replace the original full review or clear earlier final-evidence qualifications. No duplicate target feedback is needed: author response/fix belongs in the linked threads. The external review is formally **COMMENTED**, despite its body calling the concerns blocking; no formal external Changes Requested verdict is invented.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Prior reporting-error correction remains credited. **Open residual recovery concern:** transferred-but-unactivated firmware causes teardown to fail loudly, not activate/cancel the staged image or restore a verified baseline; existing external thread4973012564. |
| R2 | Prior invalid-input oracle correction retained; no new contrary source evidence. |
| R3 | Prior chassis `power_cycle_delay` preservation correction retained. |
| N1 | Nonblocking wrong-device / broader post-rejection readiness limitation retained. |
| N2 | Nonblocking techsupport component-row/version-binding limitation retained. |
| N3 | Module-wide loganalyzer limitation / earlier external event-coverage objection retained; no new validation claim. |
| N4 | **Open paired-host test-oracle concern** in existing thread4973012554: configured host lookup/SSH failure suppresses its restart check; empty pre-cycle boot ID weakens reboot evidence. Former optional classification superseded for the concrete configured-paired test path; unpaired topology and emergency restoration are distinct. |
| Q1 | Newest-at-entry convention retained; post-failure recovery/rotation policy unresolved alongside R1. |

### N4 — paired-host restart evidence can be bypassed

The [external restart-oracle thread](https://github.com/sonic-net/sonic-mgmt/pull/29103#discussion_r4973012554) is source-grounded. [`get_reachable_switch_host`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L463-L475) returns `None` after configured paired-host lookup or SSH errors, just as when no host is configured. [`install_bmc_fw`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L503-L551) then skips the entire `wait_host_rebooted` assertion. With a reachable host but empty initial boot ID, [`wait_host_rebooted`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/common/platform/bmc_utils.py#L447-L499) accepts any later nonempty ID different from `''`; that proves eventual availability, not a restart. The paired-host resolution helper and restart-oracle usage are introduced by this PR relative to BASE; this is not merely an inherited shared-helper defect.

For a configured paired **test operation**, resolve the host and require a nonempty pre-cycle boot ID before flashing, then require a changed ID and healthy services afterward. Do not silently relax paired verification into an unpaired pass. Do not impose that precondition indiscriminately on emergency restoration: recovery may need to run while the paired host is already down, requiring an explicit recovery-only path. No hardware failure was reproduced here.

### R1 / Q1 — failure reporting is not staged-image recovery

The [external recovery thread](https://github.com/sonic-net/sonic-mgmt/pull/29103#discussion_r4973012564) sharpens an already-retained limitation; it does not erase the earlier R1 fix. [`complete_install`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L113-L145) runs the successful-transfer callback before `sonic-installer set-default` and the PDU activation. The callback [records the pending version](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L529-L545). If set-default or another pre-activation step raises after a known successful transfer, [`bmc_firmware_baseline`](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/conftest.py#L73-L86) observes `pending != active` and immediately fails before any restoration. The active image may still be newest while an older image remains staged for a later power cycle. Loud failure detects the uncertainty; it does not prove a safe reusable baseline or prevent later tests using that device.

A minimal **policy-qualified** correction is supported staged-image cancellation, or, for a known successfully transferred test package, a separate activation/reconnect primitive followed by verification of the activated version and restoration/verification of newest. Do not blindly power-cycle an unknown or failed transfer. If recovery cannot be verified, explicitly keep the testbed out of rotation for manual recovery; pytest teardown failure alone is not quarantine. The example in the external thread is a proposed design, not an already-existing helper/API or verified hardware procedure. The generic set-default-before-reboot ordering is inherited; this PR's pending-state fixture and BMC reuse guarantee expose the residual failure path.

### Preserved history and evidence limits

R1's earlier deferral of reporting failures through activation, R2's package-specific invalid-input oracle and R3's chassis-delay preservation remain credited. The [prior approval](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283) is dismissed and was not replayed. Existing source/physical acceptance gates remain. These concrete source conditions are already discussed publicly; no new target comment, verdict, approval or thread resolution was submitted.

The separate bounded SME completed 80 packet-only read/list calls with paired results; 70 sanitized tool-result projections were masked. Its full visible final was retained through a supported interface and the cited source was directly grounded. No prohibited tool/peer access occurred. This current bounded check is qualified; the earlier rebase-final and inherited-guard final-evidence holds remain explicitly unresolved. Those qualifications are not code findings or reasons to repeat completed roles.

No native import/test/evaluator/build, PDU/BMC/DUT action or CI retry was performed. No fresh full-panel acceptance or physical recovery qualification is claimed. Original reports and inactive historical drafts remain below; their older recommendations are superseded where this current section explicitly says so.

[Named action page retired after target merge].

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor85-changed-2e2fdd4e-20261216-0030 -->
## Current rebase assessment — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103 · Report: https://github.com/yxieca/sonic-review-reports/pull/85  
HEAD `2e2fdd4e875b70095c650c8530dff2ed03d492a0` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` · previous assessed HEAD `030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3`.

**No new blocking source defect established by the bounded rebase/caller check. Needs Report Update / Coverage Incomplete remain; target action drafts stay inactive.** Previous source correction credit, independent coverage history and external acceptance gates are preserved, not replaced by a fresh full-panel claim.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Prior core correction retained: pending version recorded before reporting, errors deferred through activation; unconfirmed/unreadable activation fails teardown explicitly. This is not a universal quarantine/recovery guarantee. |
| R2 | Prior correction retained: invalid input rejects `N/A`, uses a unique staged path, truncates to16 bytes, verifies package-specific parsing rejection and unchanged active version. |
| R3 | Prior correction retained: chassis configuration, including `power_cycle_delay`, survives replacement of the single-component list. |
| N1 | Nonblocking wrong-device and broader post-rejection readiness coverage limitation retained. |
| N2 | Nonblocking techsupport version-match/component-row limitation retained. |
| N3 | Nonblocking module-wide loganalyzer limitation retained; explicit external unexpected-event coverage objection remains. |
| N4 | Nonblocking configured-but-unreachable paired Switch-Host fallback limitation retained; external policy objection remains. |
| Q1 | Newest-at-entry convention and post-failure recovery policy remain unqualified by physical evidence. |

### Exact changed-scope evidence

The only change within the seven inspected firmware/helper files versus the previous assessed head is **five added lines in `fwutil_common.py`**: the `is_sonic_bmc_os` import and the dictionary-shaped BMC-entry exclusion. Both are already present in current BASE, as is the detection helper. They are inherited rebase integration, not newly authored fixes. The BMC tests, baseline fixture and BMC helper are byte-identical to their prior assessed versions; the generic `test_fwutil.py` equals current BASE.

- [Dictionary guard and component resolution](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L210-L238): only a BMC entry shaped as a flavor dictionary enters OS detection/deletion. Existing host overrides precede resolution.
- [Dedicated BMC wrapper](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L503-L566): `install_bmc_fw` supplies `BMC: [entry]` inside a fresh chassis-only configuration. That one-entry list bypasses the dictionary guard for install/update and restoration, preserving chassis delay and existing pending-version/reporting checks. No demonstrated deletion/KeyError regression is introduced on this path.
- [Local firmware selection](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/fwutil_common.py#L401-L455) remains separate from generic host-side flavor resolution. [Baseline finalization](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/platform_tests/fwutil/conftest.py#L48-L87) still restores through the dedicated wrapper and fails explicitly for unconfirmed activation.
- [Inherited OS detection](https://github.com/sonic-net/sonic-mgmt/blob/2e2fdd4e875b70095c650c8530dff2ed03d492a0/tests/common/helpers/platform_api/bmc.py#L48-L65) accepts configured `sonic`/`openbmc`, permits the specific missing-`os` subcommand response, and fails unexpected command output. No broader image compatibility or physical execution is inferred.

### Discussion, coverage and remaining gates

The author [reports conflicts resolved and requests another look](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7763837684). Repeated CI-start commands and acknowledgments are not passing CI or new physical evidence. Earlier [external risk objections](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7509924725) remain separate acceptance gates. Existing discussions are preserved without duplicate target feedback. The [historical prior-head approval](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283) remains dismissed, not current-head clearance.

One separate bounded SME source check and coordinator grounding inspected the inherited guard, enclosing functions and reached callers. Its terminal run and45 packet-only read/list calls are verified;43 sanitized source-result projections are masked. Visible history text was retained, but its projection still declares truncation and the supported export masks the final text. This precise final-evidence qualification remains open alongside the earlier rebase-final qualification; it is not a new code defect or a reason to rerun completed roles. No complete fresh-panel acceptance or physical BMC/PDU qualification is claimed.

The report, current status page and saved inactive drafts carry this same disposition. Earlier reports/drafts below are preserved historical evidence, not current submission instructions. No target comment/review/approval/merge, test/import/evaluator/build, hardware action or CI retry was performed.

[Named action page retired after target merge].

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- rebase-report85-20261210-1830 -->
# Current rebase assessment — 2026-12-11 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103  
Report: https://github.com/yxieca/sonic-review-reports/pull/85  
HEAD `030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3` · BASE `9f92e5bb5afec2841c3b9cdfb90c49d0a4eea334`  
Previous assessed HEAD `736146df14519047bc64d388a2533287590cfa70`

## Current recommendation and gates

**No new blocking source defect established by the bounded rebase/caller-compatibility review. Current acceptance remains HELD / Needs Report Update / Coverage Incomplete pending exact final-evidence qualification.** This does not reverse the previous source findings or call the original review incomplete; the current bounded results and their evidence limits are recorded separately. Historical target feedback remains visible but inactive.

The prior [target approval](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283) is now **DISMISSED**, on the old revision. It is not current-head approval, and no new approval/comment was submitted. The author [reports conflict resolution](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7607670326); the current conflict/readiness/CI snapshot is retained below. Prior explicit [external risk objections](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7509924725) remain a separate unresolved acceptance gate, not newly invented source blockers. Earlier Ready to Merge, active-approval and conflict snapshots below are dated history, not current clearance.

## Current issue index

| ID | Disposition at this rebase | Evidence / remaining limit |
|---|---|---|
| R1 | Prior core correction retained | Pending version is recorded before reporting checks; warning/syslog errors are deferred through activation and version checking. Teardown fails explicitly on unconfirmed/unreadable activation. This does not guarantee quarantine or recovery after every activation failure. |
| R2 | Prior correction retained | Invalid-input test rejects `N/A`, uses a unique package path, truncates to16 bytes, checks package-specific parsing rejection and unchanged active version. |
| R3 | Prior correction retained | Chassis settings are copied while replacing only the component list; configured power-cycle delay reaches the activation path. |
| N1 | Nonblocking coverage limitation retained | Wrong-device package and broader post-rejection readiness coverage are not added by this rebase. |
| N2 | Nonblocking retained | Techsupport version match is not bound to a specific BMC component row. |
| N3 | Nonblocking retained; external objection remains | Module-wide loganalyzer disable is unchanged; targeted expected-install rejection checks do not prove broad unexpected-event coverage. |
| N4 | Nonblocking retained; external objection remains | Configured-but-unreachable paired Switch-Host still becomes an optional check through the broad fallback. |
| Q1 | Baseline-policy clarification retained | Newest-at-entry convention and post-failure recovery policy are not hardware-qualified by this static assessment. |

## Rebase provenance and source grounding

The four current PR files were fetched at exact HEAD and compared separately with the previous HEAD and current BASE. `conftest.py` and `test_fwutil_bmc.py` are byte-identical to the previous assessment. Changes entering `bmc_utils.py` through the rebase are upstream PSU-cycle/leak helpers, not newly introduced firmware-test defects. The introduced `wait_host_rebooted()` helper remains unchanged. The generic `test_fwutil.py` backup-fixture change equals current BASE and is outside this PR's authored diff.

- [Shared activation/caller path](https://github.com/sonic-net/sonic-mgmt/blob/030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3/tests/platform_tests/fwutil/fwutil_common.py#L287-L391): the upstream DPU admin/oper precheck is gated by `FPGA` in `component`; the new BMC wrapper passes `BMC`, so it does not enter that branch. Installation still passes the configured chassis delay and post-install callback through the existing completion path.
- [BMC wrapper and restoration caller](https://github.com/sonic-net/sonic-mgmt/blob/030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3/tests/platform_tests/fwutil/fwutil_common.py#L498-L561): pending version, deferred reporting errors, chassis-setting copy, active-version verification and paired-host check are preserved. [Baseline finalizer](https://github.com/sonic-net/sonic-mgmt/blob/030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3/tests/platform_tests/fwutil/conftest.py#L48-L87) explicitly fails on unconfirmed or unreadable activation. These facts credit R1/R3 without overstating quarantine guarantees.
- [Negative tests and staging](https://github.com/sonic-net/sonic-mgmt/blob/030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3/tests/platform_tests/fwutil/test_fwutil_bmc.py#L33-L231) preserve unique package selection, local/HTTP(S) staging and exact rejection reasoning. No regex evaluator, native import or target test was run; this is source verification, not a new executed oracle qualification.
- [Local firmware-flavor selection](https://github.com/sonic-net/sonic-mgmt/blob/030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3/tests/platform_tests/fwutil/fwutil_common.py#L438-L455) still reads the BMC's model locally. [Switch-Host reboot helper](https://github.com/sonic-net/sonic-mgmt/blob/030bc3e8a84e7dcf9ca94de9e9dd369d4f186ab3/tests/common/platform/bmc_utils.py#L488-L499) still compares kernel boot IDs and then critical-service readiness. New upstream APIs are not called from this BMC path merely because they share the file.

## Discussion, evidence and coverage

The author requested another look after resolving conflicts. Two independent general source roles and a separate SME lens assessed the pinned rebase, with coordinator source grounding. All actual calls in supported sanitized role exports are audited as read/list only, confined to the source packet, and paired with returned results. No peer/coordinator outputs were supplied. The second general initially inferred compatibility from diffs without the full shared-helper context; one same-original missing-only continuation read those enclosing source files. Its claim that current BASE lacked the upstream PSU/leak helpers is contradicted by the staged BASE and is excluded; coordinator comparison and the other source lenses establish upstream provenance. Prior unchanged-scope review artifacts and decisions are preserved rather than replaced.

**Current evidence qualification:** the supported history projection for the current general and SME results reports truncation flags, and broad/default source reads do not independently certify every returned range as canonical complete. Sanitized exported finals and call records are retained, but do not certify raw-byte completeness. Current acceptance is therefore not presented as a fresh full-panel PASS; Coverage Incomplete and inactive target drafts remain until exact final/source evidence is qualified. No replacement panel was launched to conceal that limitation.

The earlier reported physical/simulated results are author-attributed; exact-head physical BMC/PDU logs were not independently verified. Existing paired-host policy, unresolved-state quarantine, broad event coverage and wrong-device testing objections remain linked above without duplicate feedback. A CI-start notification is not a successful CI result, and source-favorable reasoning does not reinstate a dismissed approval. Current hosted check state is an observation, not an execution or retry by this review.

No target feedback, native tests/imports/evaluators, firmware operation, power action, target merge or CI retry was performed.

## Reader actions

[Named action page retired after target merge]. No submission-ready draft is offered. Historical feedback is retained below for audit only and must not be copied as current-head approval.

## Live readiness observation

At publication the target is OPEN, mergeability `MERGEABLE`, review decision `REVIEW_REQUIRED`. Hosted rollup states: IN_PROGRESS=13, QUEUED=1, SUCCESS=19. No current qualifying approval is claimed.

## Historical inactive drafts — do not submit

<!-- report85-conflict-20261208-1930 -->

## 2026-12-08 — additional landing gate: merge conflict

GitHub now reports the open target as **CONFLICTING** at unchanged reviewed HEAD `736146df14519047bc64d388a2533287590cfa70` and BASE `1908d41fdfd6e8f020e8f9e6bd8586cdd7b6b632` (confirmed in repeated live metadata reads). **Waiting External Review** remains the workflow state: the existing external risk objection is unresolved, and the merge conflict is an additional landing gate. This metadata observation is not a new source finding, does not invalidate the retained static review of this exact revision, and does not qualify any future conflict-resolution commit. The prior approval remains recorded; historical drafts stay inactive and must not be resubmitted. No target write, merge, CI retry, native test or new source review was performed.

> Current status: Waiting External Review. Earlier drafts are historical, not instructions to repeat feedback. See the latest report discussion below.

## 2026-12-08 — current external readiness gate

The target HEAD remains `736146df14519047bc64d388a2533287590cfa70`. The earlier [source approval](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283) remains submitted; do not repeat it. The later [external merge-risk assessment](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7509924725) explicitly asks for changes before merge: paired Switch-Host reachability/recovery policy, broad unexpected BMC event checks, mismatched-device rejection and immutable physical-run evidence. These overlap retained R1 residual policy and N1/N3/N4 limitations; this maintenance update records the external objection without adopting its severity as a new independent source finding or reversing the completed source review.

The [author response](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7510264049) reports a passing physical BMC run and asks whether remaining items can be follow-ups. No immutable run/log link is supplied in that response, so hardware qualification remains an attributed claim, not verified evidence. The target's landing decision and disposition of that explicit external objection remain with repository reviewers. **Waiting External Review**, not Ready to Merge. No target merge/queue action, additional approval, native test or CI retry was performed. Earlier readiness snapshots below are historical and superseded by this current gate.

> Approval already submitted at reviewed HEAD: https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283. Do not repeat this draft. Retained for history and possible later discussion only.

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103
Reviewed HEAD: `736146df14519047bc64d388a2533287590cfa70`
Report: https://github.com/yxieca/sonic-review-reports/pull/85
Updated: 2026-12-07 (bounded changed-scope reconciliation of `345363d6911c` → `736146df1451`)

Prior submitted target comment at `345363d6911c`: https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7467063683.

## Approve with notes

Static source review of the update at `736146df1451` confirms that all three prior blocking findings (R1–R3) and the three inline review items are addressed cleanly:

- **R1 (pending transfer reconciliation):** `check_install_reported()` now records `request.node.bmc_pending_version` before checking output/syslog and defers reporting errors until after `call_fwutil()` activation and Switch-Host recovery; `bmc_firmware_baseline` explicitly fails teardown if activation is unconfirmed (`active != pending`) or unreadable (`'N/A'`), closing the silent-skip path.
- **R2 (invalid-input oracle):** `test_fwutil_bmc_reject_invalid_input` now rejects `'N/A'` initial versions, uses a unique package path, truncates corrupted packages to 16 bytes (PLDM header UUID), and verifies `Can't parse PLDM package` in syslog tied to that exact file.
- **R3 (`power_cycle_delay` preservation):** `install_bmc_fw()` now copies `chassis_config` from `fw_pkg` and overrides only `component`, preserving configured `power_cycle_delay` through setup, test, and restoration.
- **Flavor resolution & local staging:** multi-flavor selection now reads `/proc/device-tree/model` locally on the BMC DUT, and `stage_bmc_package()` supports both HTTP(S) and local `firmware/` packages across all three negative-test sites.

Nonblocking follow-ups (optional):
- If a mid-reboot/activation failure leaves `bmc_pending_version != active`, teardown fails loudly via `pytest.fail()`, though pytest may continue running later tests in the same session against the same DUT unless quarantined.
- In `test_fwutil_bmc_reject_invalid_input`, moving `rm -f {valid_fw}` into `finally` avoids leaving a temp file on staging/truncation errors.
- Prior nonblocking notes N1 (wrong-device / post-corruption readiness), N2 (techsupport BMC-row binding), N3 (`disable_loganalyzer` scope), N4 (`get_reachable_switch_host` silent fallback), and Q1 (newest-at-entry baseline convention) remain open as follow-up items.

Source: https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/fwutil_common.py#L425-L535 and https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/test_fwutil_bmc.py#L36-L225.

Static source review only; no native imports/tests, PDU/BMC power cycles, or hardware runs were executed. Author-reported AST2700 physical forced-downgrade run and simulated delay test (`issuecomment-7501675707`) are attributed claims not independently verified here. Reviewed HEAD: `736146df14519047bc64d388a2533287590cfa70`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85

## Comment without approval

Static source review of the update at `736146df1451` confirms **R2** (`'N/A'` rejection + unique-file PLDM parse syslog check + 16-byte truncation), **R3** (chassis `power_cycle_delay` preserved via `chassis_config` copy), local `/proc/device-tree/model` flavor resolution, and `stage_bmc_package()` local/HTTP support are cleanly fixed in source.

On **R1**, deferring `report_error` until after `call_fwutil()` activation and tracking `request.node.bmc_pending_version` closes the deterministic pre-activation reporting-assertion bug. One narrow recovery-policy question before approval: if a transfer succeeds and activation/power-cycle itself fails (so `bmc_firmware_baseline` hits `pytest.fail` on `active != pending`), `bmc_pending_version` is scoped to `request.node`, so subsequent tests in the same pytest session can still run against that DUT. Is fail-visible teardown without DUT quarantine intentional here?

Also noting two minor nonblocking items: (1) moving `rm -f {valid_fw}` into `finally` in `corrupted_package`, and (2) the simulated `power_cycle_delay` regression mentioned in `issuecomment-7501675707` is not in the PR diff.

Source: https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/conftest.py#L74-L87 and https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/fwutil_common.py#L498-L530.

Static source review only; no native imports/tests, PDU/BMC power cycles, or hardware runs were executed. Reviewed HEAD: `736146df14519047bc64d388a2533287590cfa70`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85

</details>

</details>

</details>
