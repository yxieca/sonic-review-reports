# Archived source review — target MERGED

<!-- terminal-archive-report18-20261129 -->
Target: https://github.com/sonic-net/sonic-utilities/pull/5007 · Report: https://github.com/yxieca/sonic-review-reports/pull/18

The target merged at `2026-11-30T01:53:30Z` with merge commit `1b6cfd603958d3a5131836588c66650e53fe5ccd`. Reviewed terminal HEAD: `ba3451bfaabedf9ae3a5341033788a3cb710aea3`. No verified assistant-submitted source approval preceded the target merge. External approval is not our approval, proof remaining qualifications were fixed, or evidence the report was unused or ignored.

## Terminal finding outcomes

| ID | Disposition |
|---|---|
| R1/N1/N2 | Earlier per-target availability, firmware-info and late-generator fixes retained. |
| Q1 | Linked image-switch source correction retained; deployment/runtime qualification remains. |
| N3/N4 | Existing optional handler-setup/detachment hardening retained. |
| N5 | Expanded source-supported Minor: initial Ctrl-C can leave later signals able to interrupt cleanup; aborted log is not CDB Abort acknowledgement. |
| N6 | DOM polling disable/restore documentation prerequisite already raised. |
| N7 | Nonblocking progress announcement test-order predicate gap. |
| Q2 | Conditional #5012 logger composition; keep one logger with consistent callsites. |

These are the last verified source dispositions. Previously verified fixes remain credited. Remaining nonblocking signal, documentation, regression and conditional combined-source integration qualifications are not inferred resolved by target merge. No new source review or runtime validation is claimed.

Temporary actions are retired. Earlier readiness states and reader drafts below are historical, not current submission instructions. Original full independent coverage and subsequent changed-scope checks, dissent, source history and validation limits are preserved. Installed-image qualification is not inferred from merge or external CI. No target merge, feedback, native test, build or CI retry was performed during archival.

## Historical drafts — not actionable

# Current response drafts

## comment
Original R1/N1/N2 lost-session/source fixes remain. N5 concrete Minor: initial Ctrl-C uses default SIGINT instead of _interrupt_on_termination HUP/TERMguard; laterHUP/TERM orsecondCtrlC can interruptAbortcleanup. abortedlog is interruption, notCDBacknowledgement. IncludeSIGINTfirst-signal bookkeeping andlateHUPdetach-only behavior whilepreservingignorednohup/handlerrestoration. Q2conditional5012: avoid logger=Logger beforelog=logger.Logger, which shadowsmodule; resolve tooneconsistentinstance. N6docs mustgivefirst-subportDOMdisable/restore; N7orderregression shouldrecord echo andrun/commit inoneeventtrace, notonlylinebeforeOK. Allalreadyhumanraised, no duplicatedfeedback. External PTY/native/mutation countsattributed, no reviewer signals/tests/imports/device/Redis/build/merge. Originalpanel carried unchangedba3451bf; boundedindependentgeneral/SMEsourcechecks. Report:https://github.com/yxieca/sonic-review-reports/pull/18. Checkcurrentintegration/reviewstatebeforemanualaction.

## approve
Original R1/N1/N2 lost-session/source fixes remain. N5 concrete Minor: initial Ctrl-C uses default SIGINT instead of _interrupt_on_termination HUP/TERMguard; laterHUP/TERM orsecondCtrlC can interruptAbortcleanup. abortedlog is interruption, notCDBacknowledgement. IncludeSIGINTfirst-signal bookkeeping andlateHUPdetach-only behavior whilepreservingignorednohup/handlerrestoration. Q2conditional5012: avoid logger=Logger beforelog=logger.Logger, which shadowsmodule; resolve tooneconsistentinstance. N6docs mustgivefirst-subportDOMdisable/restore; N7orderregression shouldrecord echo andrun/commit inoneeventtrace, notonlylinebeforeOK. Allalreadyhumanraised, no duplicatedfeedback. External PTY/native/mutation countsattributed, no reviewer signals/tests/imports/device/Redis/build/merge. Originalpanel carried unchangedba3451bf; boundedindependentgeneral/SMEsourcechecks. Report:https://github.com/yxieca/sonic-review-reports/pull/18. Checkcurrentintegration/reviewstatebeforemanualaction.