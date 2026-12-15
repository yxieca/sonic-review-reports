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
