## New author boot-up hardware evidence — 2026-12-16 UTC

<!-- monitor47-bootup-evidence-20261216-1430 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28356 · Report: https://github.com/yxieca/sonic-review-reports/pull/47

Observed unchanged HEAD `a6a65550f1bd02580bf0b2fbde8be5f9c928833f` · BASE `f04b2265789aedfbb58870d60f68dcab8037abbb`.

**Needs Report Update / Coverage Incomplete — target action drafts remain inactive.** The author has now supplied the previously requested CMIS boot-up test result. Credit this new evidence; the earlier statement that no boot-up hardware run was available is superseded for the reported run/platform, not silently retained as the current evidence state.

The [new author comment](https://github.com/sonic-net/sonic-mgmt/pull/28356#issuecomment-7787914895) links a pytest HTML report. It was retrieved and parsed as inert data; no attachment scripts or tests were executed. Its two recorded results are `test_system_low_power_mode` **Passed, 00:02:47** and `test_system_cmis_bootup_low_power_mode` **Passed, 00:07:07**. The report identifies an Arista-7060X6-64PE-B-C512S2 DUT with image20260510.11/internal-202605. The controller's WSL2/Python/pytest metadata is not the DUT's operating environment.

The boot-up log contains a successful original control-file read, a `skip_xcvrd=true` write, cold-reboot initiation/completion, low-power verification, original-file restoration with the original checksum and successful later readback, followed by post-recovery validation for24ports and post-session LLDP success. These are attributed observations from the supplied artifact, not independently reproduced hardware behavior or blanket qualification of cleanup under failures. The source test's success path includes restoration/readback and recovery checks; a green external record does not prove all failure branches safe.

**Remaining limits:** no sonic-mgmt tested Git HEAD was found in the report. The displayed image commit `8b5b8dc6ed` identifies the DUT image, not the test-source revision. Accordingly, the attachment is useful author evidence but does not independently bind execution to the exact currently reviewed source. The raw report contains operational details and remains private; only the relevant aggregate outcomes are summarized here. No new demand for duplicate target feedback is introduced.

The source has not changed. R1–R3 correction credits, R4's corrected selected-port matching and remaining observation limits, R5's conditional unknown-readback issue, R6's conditional historical-anchor self-match and N1 remain at their prior dispositions. This successful external run does not resolve those source conditions, and it does not supply the missing original general-role evidence. Stable IDs, prior discussion and inactive drafts are preserved.

A separate independent SME lens performed a bounded source/evidence reconciliation using platform-enforced read/list-only tools: 13packet-only calls,0prohibited/outside calls,0missing/error results. Its full visible final is retained via supported sanitized export; 2tool-result bodies are masked separately. The supplied summary was coordinator-extracted from the artifact and explicitly treated as attributed input, not an independent hardware run or fresh full panel. No target feedback/approval/merge, native/hardware tests, builds, evaluator execution or CI retries were performed.

[Named report page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28356.html). Earlier report text below is dated history where superseded.

## Inactive historical drafts — do not submit

<details><summary>Historical drafts retained</summary>

<!-- monitor47-reconcile-20261216-0830 -->
### Discussion reconciliation — 2026-12-16 UTC

The [external current-head re-review](https://github.com/sonic-net/sonic-mgmt/pull/28356#pullrequestreview-6375559949) credits the OIR selected-port/prefix correction and the description's platform, topology and TC5 information. It reports fake-DUT/GNU-grep checks, static checks and passing CI; these are attributed reviewer results, not tests performed by this review. The [inline acknowledgment](https://github.com/sonic-net/sonic-mgmt/pull/28356#discussion_r4949364950) agrees that unrelated ports no longer match. This corroborates the already-recorded source correction; it does not change any finding's severity or disposition.

The reviewer still requests hardware execution of `test_system_cmis_bootup_low_power_mode`, which modifies `pmon_daemon_control.json` and cold-reboots the DUT, or an explanation of why that run is unavailable. That remains an external validation request, not an independently discovered source defect. Existing independent-evidence qualification gaps and inactive target drafts remain unchanged: **Needs Report Update / Coverage Incomplete**. No duplicate target feedback or hardware/CI action was performed.

## Current selected-port correction — 2026-12-15 UTC

<!-- monitor47-portfilter-a6a65550-20261215-1330 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28356 · Report: https://github.com/yxieca/sonic-review-reports/pull/47  
Inspected HEAD `a6a65550f1bd02580bf0b2fbde8be5f9c928833f` · BASE `f04b2265789aedfbb58870d60f68dcab8037abbb` · previous HEAD `e66b21e20c925c11d7942fcf02f063496a4af66f`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The one-file update fixes the selected-port OIR-filtering portion of R4 and adds per-port diagnostics. It does not change the syslog helper, LPMode restoration gate or missing original general-role evidence. A bounded independent SME cross-check and coordinator grounding were completed for this correction; this is not a replacement full panel, hardware run or current-head approval.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Historical argument-contract fixes retained. |
| R2 | Historical pmon backup-ownership fix retained. |
| R3 | Complete-lane/timing source corrections remain credited; no hardware timing qualification inferred. |
| R4 | PARTIALLY CORRECTED: selected-module sub-port filtering and per-port reporting now fixed; observation endpoint, source-read/error handling and rotation-race limitations remain. |
| R5 | OPEN bounded P2: unchanged unknown/partial rc=0 LPMode readback can bypass restoration safety. |
| R6 | OPEN conditional P2: a historical selected-port OIR anchor can still be replayed via logged scan-command arguments. |
| N1 | Nonblocking lane-count documentation nit retained. |
| External evidence | Earlier attributed hardware results and boot-up-skip/platform/test-plan requests retained; this update adds no independent runtime qualification. |

### R4 correction explicitly credited

[The new pattern builder](https://github.com/sonic-net/sonic-mgmt/blob/a6a65550f1bd02580bf0b2fbde8be5f9c928833f/tests/transceiver/system/event_handling/test_transceiver_reset.py#L66-L83) escapes the selected logical names and requires a leading start/whitespace boundary plus a trailing colon. The `ports` list contains the reset modules' inventory sub-ports, not unrelated ports. For ordinary ASCII SONiC logical names, the POSIX `grep -E` whitespace alternative and Python parser agree. [The callback](https://github.com/sonic-net/sonic-mgmt/blob/a6a65550f1bd02580bf0b2fbde8be5f9c928833f/tests/transceiver/system/event_handling/test_transceiver_reset.py#L128-L146) additionally requires exact parsed-port membership and reports matches per port. Thus Ethernet200 or a name containing Ethernet0 no longer qualifies merely because Ethernet0 is selected, and diagnostics identify the affected selected port. This addresses the existing [selected-port discussion](https://github.com/sonic-net/sonic-mgmt/pull/28356#discussion_r4922917834); thread resolution alone was not used as fix evidence.

This is a real correction, not a reason to clear all R4: the scan still runs only inside the pre-shutdown callback, before remaining register reads and recovery. No later scan establishes the full reset-to-recovery absence window. Expected shutdown/startup events must be separated when defining that endpoint, rather than blindly classifying every later OIR as a reset defect. The unchanged helper's anchor-check/pathname-read sequence is not an atomic rotation-safe snapshot, and a final grep status does not establish successful source reads. Normal completed single-rotation fallback remains credited. These source limitations are not a reproduced device failure.

### R5/R6 and prior outcomes preserved

R5 concerns the unchanged LPMode safety gate, not selected-port matching; no source in that path changed. Preserve its exact missing/unparseable readback condition and smallest correction from the dated assessment below, including the distinction between positively confirmed Off and unknown restoration.

For R6, [the unchanged helper](https://github.com/sonic-net/sonic-mgmt/blob/a6a65550f1bd02580bf0b2fbde8be5f9c928833f/tests/transceiver/common/syslog_helpers.py#L73-L112) embeds the raw prior last-line anchor in the command. When command arguments are logged as anticipated by its own comment, a prior **selected-port** `Ethernet0: Got SFP removed event` payload can still satisfy the new whitespace/colon pattern and exact membership parser inside that logged command. The new port restriction narrows this conditional concern to selected ports; it does not validate the log producer or distinguish echoed historical text. Avoid putting raw anchor text in logged arguments (e.g. compare a safe digest) and/or validate genuine producer/message boundaries. No new universal logging assumption, hardware reproduction or blocker ID is introduced; R6 is inherited from the preceding revision and remains introduced relative to the earlier pre-anchor design.

Original R1–R3 corrections, N1, author evidence and external boot-up/test-plan requests remain visible below. Existing concerns are mapped to their target threads; no duplicate target feedback was posted. No new author hardware evidence was supplied by the CI command/acknowledgment observed with this push.

### Independent evidence and limits

The exact separate SME run succeeded with platform-enforced read/list-only tools: 27packet-only calls,0prohibited/outside calls,0missing/error results. Its complete visible final is retained through END REVIEW; 19sanitized tool-result bodies are masked and disclosed separately, not misrepresented as raw canonical byte evidence. Coordinator grounding inspected the complete changed test, prior diff and unchanged syslog helper. The SME read full current/prior reset/syslog source and selected verification ranges; it omitted the tail of the duplicate inline-comment export and did not inspect BASE, scenario_ops, external producer dependencies or hardware. No claim is made beyond this bounded correction.

The original second-general timeout/missing final remains an independent full-coverage hold. Historical draft text stays inactive; this successful bounded supplement does not fulfill the missing original role or authorize a target submission. [Named status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28356.html). No target feedback/approval/merge, test execution, evaluator/import/build or CI retry was performed. Prior recommendations below are preserved dated history where superseded.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

## External discussion reconciliation — 2026-12-15 UTC

<!-- monitor47-external-20261214-1730 -->
At unchanged target HEAD `e66b21e20c925c11d7942fcf02f063496a4af66f`, the [external reviewer’s follow-up](https://github.com/sonic-net/sonic-mgmt/pull/28356#pullrequestreview-6342751183) credits the shared-helper argument fixes, backup ownership, complete-lane/timing checks, boot-up precondition and normal syslog-rotation correction. These agree with the source corrections already credited in R1–R3 and the corrected portion of R4; they do not withdraw R4’s remaining observation limitations, R5’s unknown-readback condition or R6’s conditional anchor self-match.

The reviewer reports passing physical reset/low-power/Tx-disable runs on the stated Arista platform, plus fake-DUT and lint checks. These are **attributed external results, not tests independently executed or qualified by this report**. The reviewer states the cold-reboot boot-up test remains skipped because no port enables its support flag, and requests a run or an explanation; platform/topology description and Event Handling TC5 follow-up documentation remain requested.

[The existing selected-port OIR thread](https://github.com/sonic-net/sonic-mgmt/pull/28356#discussion_r4922917834) remains open: the reviewer reports that resetting Ethernet0 can match an Ethernet200 record and requests anchoring to selected ports. This is existing R4 discussion, not a new finding or permission to duplicate feedback. Their [LPMode reply](https://github.com/sonic-net/sonic-mgmt/pull/28356#discussion_r4922916723) credits known-Off behavior and says failed reads stop the session; it does not explicitly address R5’s distinct rc=0 partial/empty-map or unparseable-value condition. No finding is silently cleared from that reply.

**Current dispositions unchanged:** R1/R2 fixed, R3 source correction credited, R4 partially open, R5/R6 retained bounded concerns, N1 nonblocking. **Needs Report Update / Coverage Incomplete**, controls inactive: original general2 timeout/missing final and supported source-result qualification remain unresolved. The external review does not supply missing independent coverage. No new source acceptance, target feedback, test execution or CI retry.

# Current feedback status — sonic-mgmt #28356

Report: https://github.com/yxieca/sonic-review-reports/pull/47
Inspected HEAD: `e66b21e20c925c11d7942fcf02f063496a4af66f`

**INACTIVE — Coverage Incomplete. No current draft is authorized for submission.** R1/R2 and the bounded R3 source correction are credited. R4 remains partially open; R5/R6 are new bounded source concerns detailed in the formatted report. The second general pass timed out without a final, and complete current independent source-response evidence is not retained. Do not replay old feedback or historical decisions.

<details><summary>Historical drafts — superseded, not for submission</summary>

# Self-contained reader drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/47

Reviewed target head: `aeb2f1ca6f02a5315f44a56ebb72d0c101a8bf8a`. Existing issue dispositions, coverage limits and target-feedback receipts remain unchanged. This presentation update submits no target feedback.



## Questions without verdict

Questions for correction or explanation; no formal verdict.

**R2 — failed backup read must not delete existing pmon configuration (P2).** `tests/transceiver/common/state_management.py:167–173` sees an existing `pmon_daemon_control.json` but returns `(None,error)` when reading it fails. `tests/transceiver/system/event_handling/test_low_power_mode.py:198–203` passes that value to `restore_pmon_daemon_control`; `state_management.py:241–260` interprets None as originally absent and removes the existing file. A transient/read-permission failure can therefore delete configuration before setup mutated it, with no captured backup to reconstruct it. Distinguish unavailable backup from genuine absence and do not perform destructive restoration after pre-mutation backup failure; preserve valid absent-file cleanup and controller-resident backups. This is distinct from the fixed reboot-cleared backup issue. Existing mandatory-argument, lane/timing and rotation/window concerns remain in their existing threads, not new duplicate feedback.

Source: https://github.com/sonic-net/sonic-mgmt/blob/aeb2f1ca6f02a5315f44a56ebb72d0c101a8bf8a/tests/transceiver/common/state_management.py#L167-L173

Reviewed target head: `aeb2f1ca6f02a5315f44a56ebb72d0c101a8bf8a`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/47.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Request changes with comment

Request-changes reader draft for the retained findings below.

**R2 — failed backup read must not delete existing pmon configuration (P2).** `tests/transceiver/common/state_management.py:167–173` sees an existing `pmon_daemon_control.json` but returns `(None,error)` when reading it fails. `tests/transceiver/system/event_handling/test_low_power_mode.py:198–203` passes that value to `restore_pmon_daemon_control`; `state_management.py:241–260` interprets None as originally absent and removes the existing file. A transient/read-permission failure can therefore delete configuration before setup mutated it, with no captured backup to reconstruct it. Distinguish unavailable backup from genuine absence and do not perform destructive restoration after pre-mutation backup failure; preserve valid absent-file cleanup and controller-resident backups. This is distinct from the fixed reboot-cleared backup issue. Existing mandatory-argument, lane/timing and rotation/window concerns remain in their existing threads, not new duplicate feedback.

Source: https://github.com/sonic-net/sonic-mgmt/blob/aeb2f1ca6f02a5315f44a56ebb72d0c101a8bf8a/tests/transceiver/common/state_management.py#L167-L173

Reviewed target head: `aeb2f1ca6f02a5315f44a56ebb72d0c101a8bf8a`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/47.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Prior draft history

The prior wording is preserved in the preceding report commit. This update expands author-facing explanations only; it does not change findings, severity, source coverage, target verdict or submission state.

</details>

</details>

</details>
