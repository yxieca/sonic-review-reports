# Terminal target — source review retained for archival

<!-- terminal-report21-20261231 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30716 · Report: https://github.com/yxieca/sonic-review-reports/pull/21

The target **closed without merge** at `2026-12-31T10:05:37Z`, with terminal HEAD `bb9507f33c9f0b0bceeb7657a61847b679c8ed23`, unchanged from the covered revision. Closure does not establish a source fix, acceptance of the findings, or incorporation elsewhere. No target feedback or merge was performed by this monitor.

## Terminal finding outcomes

| ID | Outcome at closure |
|---|---|
| R1 | Stale-bank worker starvation retained unresolved; no correction verified. |
| R2 | Dead-worker recovery finding retained unresolved; no correction verified. |
| R3 | Watermark-before-delivery and partial-fanout recovery finding retained unresolved. |
| R4 | Selected case-temperature/custom-monitor semantic mismatch retained unresolved. |
| R5 | Stale breakout fanout finding retained unresolved. |
| N1 | Nonblocking repeated ELS fanout concern retained; no correction claimed. |
| Q1 | Startup/readiness contract question retained unanswered. |
| Q2 | Nonblocking history/current-state and reset contract question remains unresolved; prior COR correction and evidence limits preserved. |
| Q3 | Nonblocking supported fault-vocabulary question retained unanswered. |

Completed source coverage and all prior findings, corrections, discussion and dissent are retained below. This lifecycle update adds no source review, tests or CI retries. The previous question decision was already reconciled without reposting existing target discussions; it is not replayed.

## Reader actions and archive status

Target-facing actions are retired. Historical drafts are inactive and must not be submitted to the closed target. Earlier OPEN/waiting-state statements and action links below are dated history, superseded by this notice. The completed report remains open **Ready to Archive**, pending report-only archival by a permitted repository maintainer; its branch is retained until archival is verified. This is not a request to merge or reopen the target.

## Historical draft text — inactive

# Current report21 reconciled drafts

## Questions
Please clarify or address the open source conditions and reconciled contract questions below while preserving existing discussions.

Existing R1/R2 discussions remain open: FaultIndicationTask::_report_banks_as_they_tick can wait indefinitely for a stale existing bank heartbeat, blocking later modules and idle sweeps (selected DOM-disable handling supplies one trigger); bound or defer unfinished work while preserving freshness. Chassis::_ensure_fault_indication_task retains a failed/terminated worker after setup or uncontained main-loop errors; recover worker liveness without losing queued faults. Reconcile these in their existing threads rather than reposting.

R3 remains open: FaultIndicationTask::_report_one_bank advances its latch watermark before _emit, so a failed or partial fan-out acknowledges undelivered copies, and _sweep_lane_codes checks only the lead port. Commit acknowledgement after delivery or retain pending destinations, with failed-read, partial-write, and success controls.

R4 remains open: the selected ELS producer (sonic-platform-common@3374ab3a get_non_banked_elsfp_dom_flags) maps byte 9 case-temperature flags to temperature_alarm_*/temperature_warn_*, which xcvr_fault.py maps to xcvr_cpo_els_custom_mon_* tokens. Align selected producer/token semantics and test the actual projection.

R5 remains open (already raised in external thread #discussion_r4699561415 — avoid duplicate posting): module_xcvr.py::build_port_mapping/get_logical_port appends to port_mapping_all_splits and skips rebuilding while the first logical name remains; fault_indication_task.py::_fan_out_xcvr_fault writes cached splits even if xcvrd removed their rows, which can recreate deleted rows on shrink or omit new splits on expansion. Derive fanout from current CONFIG_DB or a port-change-tracked map and avoid resurrecting deleted rows.

N1 (repeated widening of shared ELS latches across banks), Q1 (late interrupt FD registration leaving the independent sweep unstarted when initial registration had no interrupt FD), and Q3 (whether laser-bias and voltage ELS flags belong in _FLAG_TO_TOKEN) remain open and nonblocking.

Q2 (reconciled after external reply #discussion_r4773735265 to #discussion_r4765792736, remains open nonblocking): xcvr_fault is implemented as a deduplicated append-only union (matching the sonic-mgmt#29021 test plan). However, the earlier COR rationale does not settle recovery observability: (1) pinned xcvrd (dom/utilities/db/utils.py) stamps *_CLEAR_TIME only on observed flag value changes (normally True->False), while whether CPO OE/ELSFP hardware/firmware reasserts persistent COR flags (as az-pz cites CMIS 5.0 s8.1.4.2) is hardware/spec-dependent and not established by static Python source; under either branch, noaOrMlnx's #discussion_r4765792736 reply is internally inconsistent (if flags reassert while active, *_CLEAR_TIME tracks recovery; if they do not, TRANSCEIVER_*_FLAG / TRANSCEIVER_ELS_*_FLAG do not show authoritative current state); (2) ELS per-lane codes (pg1A:212-219, published in TRANSCEIVER_ELS_STATUS) are explicitly non-COR (xcvr_fault.py:207) and reread by the 60s idle sweep, so FaultIndicationTask can observe return to 0 and retaining them is a policy choice; (3) please document publicly (HLD) whether xcvr_fault is cumulative history or active state, its lifetime/reset boundaries, the exact per-source current-state fields, and a supported operator clear command (including interaction with lane-code sweep replay, in-memory _SET_TIME watermarks, and gNMI on_change consumers) — or implement validity-aware token removal on source clear.

HEAD bb9507f33c9f0b0bceeb7657a61847b679c8ed23 · BASE 93f8290638bb838004aaf27c918c44bf98efa607 · parent 97dd087f. Original full-panel review and prior reconciliations preserved; bounded static Q2 reconciliation of #discussion_r4773735265 completed. Static source review only: no native imports, tests, Redis, gNMI, device, firmware, build, install, or network execution. Report: https://github.com/yxieca/sonic-review-reports/pull/21. Check current source/dependency pins and replies before manual submission; no automatic submission.

## Request changes
Please correct R1–R5 before source acceptance, and clarify the open contract questions below.

Existing R1/R2 discussions remain open: FaultIndicationTask::_report_banks_as_they_tick can wait indefinitely for a stale existing bank heartbeat, blocking later modules and idle sweeps (selected DOM-disable handling supplies one trigger); bound or defer unfinished work while preserving freshness. Chassis::_ensure_fault_indication_task retains a failed/terminated worker after setup or uncontained main-loop errors; recover worker liveness without losing queued faults. Reconcile these in their existing threads rather than reposting.

R3 remains open: FaultIndicationTask::_report_one_bank advances its latch watermark before _emit, so a failed or partial fan-out acknowledges undelivered copies, and _sweep_lane_codes checks only the lead port. Commit acknowledgement after delivery or retain pending destinations, with failed-read, partial-write, and success controls.

R4 remains open: the selected ELS producer (sonic-platform-common@3374ab3a get_non_banked_elsfp_dom_flags) maps byte 9 case-temperature flags to temperature_alarm_*/temperature_warn_*, which xcvr_fault.py maps to xcvr_cpo_els_custom_mon_* tokens. Align selected producer/token semantics and test the actual projection.

R5 remains open (already raised in external thread #discussion_r4699561415 — avoid duplicate posting): module_xcvr.py::build_port_mapping/get_logical_port appends to port_mapping_all_splits and skips rebuilding while the first logical name remains; fault_indication_task.py::_fan_out_xcvr_fault writes cached splits even if xcvrd removed their rows, which can recreate deleted rows on shrink or omit new splits on expansion. Derive fanout from current CONFIG_DB or a port-change-tracked map and avoid resurrecting deleted rows.

N1 (repeated widening of shared ELS latches across banks), Q1 (late interrupt FD registration leaving the independent sweep unstarted when initial registration had no interrupt FD), and Q3 (whether laser-bias and voltage ELS flags belong in _FLAG_TO_TOKEN) remain open and nonblocking.

Q2 (reconciled after external reply #discussion_r4773735265 to #discussion_r4765792736, remains open nonblocking): xcvr_fault is implemented as a deduplicated append-only union (matching the sonic-mgmt#29021 test plan). However, the earlier COR rationale does not settle recovery observability: (1) pinned xcvrd (dom/utilities/db/utils.py) stamps *_CLEAR_TIME only on observed flag value changes (normally True->False), while whether CPO OE/ELSFP hardware/firmware reasserts persistent COR flags (as az-pz cites CMIS 5.0 s8.1.4.2) is hardware/spec-dependent and not established by static Python source; under either branch, noaOrMlnx's #discussion_r4765792736 reply is internally inconsistent (if flags reassert while active, *_CLEAR_TIME tracks recovery; if they do not, TRANSCEIVER_*_FLAG / TRANSCEIVER_ELS_*_FLAG do not show authoritative current state); (2) ELS per-lane codes (pg1A:212-219, published in TRANSCEIVER_ELS_STATUS) are explicitly non-COR (xcvr_fault.py:207) and reread by the 60s idle sweep, so FaultIndicationTask can observe return to 0 and retaining them is a policy choice; (3) please document publicly (HLD) whether xcvr_fault is cumulative history or active state, its lifetime/reset boundaries, the exact per-source current-state fields, and a supported operator clear command (including interaction with lane-code sweep replay, in-memory _SET_TIME watermarks, and gNMI on_change consumers) — or implement validity-aware token removal on source clear.

HEAD bb9507f33c9f0b0bceeb7657a61847b679c8ed23 · BASE 93f8290638bb838004aaf27c918c44bf98efa607 · parent 97dd087f. Original full-panel review and prior reconciliations preserved; bounded static Q2 reconciliation of #discussion_r4773735265 completed. Static source review only: no native imports, tests, Redis, gNMI, device, firmware, build, install, or network execution. Report: https://github.com/yxieca/sonic-review-reports/pull/21. Check current source/dependency pins and replies before manual submission; no automatic submission.
