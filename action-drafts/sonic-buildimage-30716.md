<!-- report21-external-evidence-20261202-1030 -->

**Historical drafts — inactive pending Q2 evidence reconciliation.**

**Needs Report Update — Q2 hardware-semantics evidence contested.** A subsequent external reply (https://github.com/sonic-net/sonic-buildimage/pull/30716#discussion_r4773735265) disputes the earlier COR interpretation, quoting CMIS 5.0 section 8.1.4.2 that flags reassert while the condition persists. It also reiterates the non-COR lane-code distinction and requests token removal on source clear, or a public history/lifetime/reset/current-state contract. The CMIS quotation and persistent-condition interpretation are attributed external evidence, not independently verified by this monitoring update. Q2 remains an open nonblocking question; the earlier COR/current-state conclusion is contested and must not be used as settled clearance. R1–R5 remain retained open; no new code defect or fix is asserted. The target HEAD is unchanged.

# Current report21 reconciled drafts

## Questions
Please clarify or address the open source conditions and refined contract questions below while preserving existing discussions.

Existing R1/R2 discussions remain open: FaultIndicationTask::_report_banks_as_they_tick can wait indefinitely for a stale existing bank heartbeat, blocking later modules and idle sweeps (selected DOM-disable handling supplies one trigger); bound or defer unfinished work while preserving freshness. Chassis::_ensure_fault_indication_task retains a failed/terminated worker after setup or uncontained main-loop errors; recover worker liveness without losing queued faults. Reconcile these in their existing threads rather than reposting.

R3 remains open: FaultIndicationTask::_report_one_bank advances its latch watermark before _emit, so a failed or partial fan-out acknowledges undelivered copies, and _sweep_lane_codes checks only the lead port. Commit acknowledgement after delivery or retain pending destinations, with failed-read, partial-write, and success controls.

R4 remains open: the selected ELS producer (sonic-platform-common@3374ab3a get_non_banked_elsfp_dom_flags) maps byte 9 case-temperature flags to temperature_alarm_*/temperature_warn_*, which xcvr_fault.py maps to xcvr_cpo_els_custom_mon_* tokens. Align selected producer/token semantics and test the actual projection.

R5 remains open (already raised in external thread #discussion_r4699561415 — avoid duplicate posting): module_xcvr.py::build_port_mapping/get_logical_port appends to port_mapping_all_splits and skips rebuilding while the first logical name remains; fault_indication_task.py::_fan_out_xcvr_fault writes cached splits even if xcvrd removed their rows, which can recreate deleted rows on shrink or omit new splits on expansion. Derive fanout from current CONFIG_DB or a port-change-tracked map and avoid resurrecting deleted rows.

N1 (repeated widening of shared ELS latches across banks), Q1 (late interrupt FD registration leaving the independent sweep unstarted when initial registration had no interrupt FD), and Q3 (whether laser-bias and voltage ELS flags belong in _FLAG_TO_TOKEN) remain open and nonblocking.

Q2 (refined after reply #discussion_r4765792736, remains nonblocking): the reply confirms append-only history intent and gives a source-grounded COR rationale for flag-derived tokens (since dom_mgr polls COR flags and overwrites _FLAG/_CLEAR_TIME on the next read). However, (1) ELS per-lane fault/warning codes (pg1A:212-219, published in TRANSCEIVER_ELS_STATUS) are explicitly non-COR in xcvr_fault.py and fault_indication_task.py, so the COR rationale does not explain retaining lane-code tokens after hardware returns to 0; (2) TRANSCEIVER_*_FLAG / TRANSCEIVER_ELS_*_FLAG reflect latest COR poll reads rather than authoritative active-fault state; and (3) no operator-facing clear/reset mechanism, replay contract (asymmetric between lane-code sweep repopulation and in-memory _SET_TIME watermarks), or public HLD/gNMI consumer contract is documented. Please clarify and document these contract boundaries.

HEAD bb9507f33c9f0b0bceeb7657a61847b679c8ed23 · BASE 93f8290638bb838004aaf27c918c44bf98efa607 · parent 97dd087f. Original full-panel review and prior material-claims reconciliation preserved; bounded static reconciliation of #discussion_r4765792736 completed. Static source review only: no native imports, tests, Redis, gNMI, device, firmware, build, install, or network execution. Report: https://github.com/yxieca/sonic-review-reports/pull/21. Check current source/dependency pins and replies before manual submission; no automatic submission.

## Request changes
Please correct R1–R5 before source acceptance, and clarify the open contract questions below.

Existing R1/R2 discussions remain open: FaultIndicationTask::_report_banks_as_they_tick can wait indefinitely for a stale existing bank heartbeat, blocking later modules and idle sweeps (selected DOM-disable handling supplies one trigger); bound or defer unfinished work while preserving freshness. Chassis::_ensure_fault_indication_task retains a failed/terminated worker after setup or uncontained main-loop errors; recover worker liveness without losing queued faults. Reconcile these in their existing threads rather than reposting.

R3 remains open: FaultIndicationTask::_report_one_bank advances its latch watermark before _emit, so a failed or partial fan-out acknowledges undelivered copies, and _sweep_lane_codes checks only the lead port. Commit acknowledgement after delivery or retain pending destinations, with failed-read, partial-write, and success controls.

R4 remains open: the selected ELS producer (sonic-platform-common@3374ab3a get_non_banked_elsfp_dom_flags) maps byte 9 case-temperature flags to temperature_alarm_*/temperature_warn_*, which xcvr_fault.py maps to xcvr_cpo_els_custom_mon_* tokens. Align selected producer/token semantics and test the actual projection.

R5 remains open (already raised in external thread #discussion_r4699561415 — avoid duplicate posting): module_xcvr.py::build_port_mapping/get_logical_port appends to port_mapping_all_splits and skips rebuilding while the first logical name remains; fault_indication_task.py::_fan_out_xcvr_fault writes cached splits even if xcvrd removed their rows, which can recreate deleted rows on shrink or omit new splits on expansion. Derive fanout from current CONFIG_DB or a port-change-tracked map and avoid resurrecting deleted rows.

N1 (repeated widening of shared ELS latches across banks), Q1 (late interrupt FD registration leaving the independent sweep unstarted when initial registration had no interrupt FD), and Q3 (whether laser-bias and voltage ELS flags belong in _FLAG_TO_TOKEN) remain open and nonblocking.

Q2 (refined after reply #discussion_r4765792736, remains nonblocking): the reply confirms append-only history intent and gives a source-grounded COR rationale for flag-derived tokens (since dom_mgr polls COR flags and overwrites _FLAG/_CLEAR_TIME on the next read). However, (1) ELS per-lane fault/warning codes (pg1A:212-219, published in TRANSCEIVER_ELS_STATUS) are explicitly non-COR in xcvr_fault.py and fault_indication_task.py, so the COR rationale does not explain retaining lane-code tokens after hardware returns to 0; (2) TRANSCEIVER_*_FLAG / TRANSCEIVER_ELS_*_FLAG reflect latest COR poll reads rather than authoritative active-fault state; and (3) no operator-facing clear/reset mechanism, replay contract (asymmetric between lane-code sweep repopulation and in-memory _SET_TIME watermarks), or public HLD/gNMI consumer contract is documented. Please clarify and document these contract boundaries.

HEAD bb9507f33c9f0b0bceeb7657a61847b679c8ed23 · BASE 93f8290638bb838004aaf27c918c44bf98efa607 · parent 97dd087f. Original full-panel review and prior material-claims reconciliation preserved; bounded static reconciliation of #discussion_r4765792736 completed. Static source review only: no native imports, tests, Redis, gNMI, device, firmware, build, install, or network execution. Report: https://github.com/yxieca/sonic-review-reports/pull/21. Check current source/dependency pins and replies before manual submission; no automatic submission.
