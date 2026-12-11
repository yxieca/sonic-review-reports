> **INACTIVE: required compliant source coverage is incomplete. Do not submit historical drafts.** https://github.com/yxieca/sonic-review-reports/pull/112

<!-- coverage-gate-report112-20261208 -->

> **Coverage incomplete — actions inactive.** The existing single-model source assessment below is preserved, not a completed independent multi-model review. Report-repository monitoring now owns lifecycle maintenance; the earlier pending-handoff text is historical. Required independent general/SME coverage and coordinator reconciliation remain outstanding. This report is **Needs Report Update**, not awaiting a reader decision. Source drafts are retained for history only; no hosted action page is deployed and no target feedback is authorized by this maintenance update.

# Editable feedback: sonic-mgmt #25287

**Target:** https://github.com/sonic-net/sonic-mgmt/pull/25287  
**Reviewed head:** `12d3808c1db9552099fe4c8488387a45e0e1fd85`  
**Reviewed base:** `e5d8481c7d4c973a30c0ba99db5f44542e1e25e6`  
**Report PR:** https://github.com/yxieca/sonic-review-reports/pull/112

Drafts only; nothing has been submitted. Recheck that the target is open at the reviewed head/base and no equivalent feedback has appeared. R1/R2 are open P2 findings from a single-model static review, not executed reproductions. No approval draft is available. The BSL sanity/log checks are intentionally disabled by the change and remain a coverage limitation. HTML is not deployed; browser interaction is unverified.

## Questions

Review note (questions only, no verdict):

- R1: In `tests/run_tests.sh:489-492`, could debug mode take precedence over the new BSL dispatch, or could the combination be rejected explicitly? With valid environment arguments and `-B -m debug`, the current code calls `run_bsl_tests` instead of `run_debug_tests`, while the guards at lines 468-485 and 495-497 still skip validation and utility preparation/cleanup. This can execute DUT fixtures rather than only print BSL settings.
- R2: Could `run_bsl_tests` at `tests/run_tests.sh:369-374` forward the extra pytest arguments parsed by `-e`? Unlike group/individual and utility invocations, it omits `EXTRA_PARAMETERS`. With otherwise valid arguments, `-B -u -e --collect-only` therefore launches pytest without `--collect-only` and can execute marked tests. Please preserve supported parameters or reject them explicitly rather than silently dropping them.
- These are static traces, not executed reproductions; a working BSL environment and successful collection are assumed for the runtime consequences. Please verify the two combinations with an isolated command-capture harness, not the real wrapper in a shared environment. No equivalent target review thread was present when inspected.

Source anchors: https://github.com/sonic-net/sonic-mgmt/blob/12d3808c1db9552099fe4c8488387a45e0e1fd85/tests/run_tests.sh#L489-L497 and https://github.com/sonic-net/sonic-mgmt/blob/12d3808c1db9552099fe4c8488387a45e0e1fd85/tests/run_tests.sh#L369-L374

Reviewed head: `12d3808c1db9552099fe4c8488387a45e0e1fd85`. Report: https://github.com/yxieca/sonic-review-reports/pull/112

AI-assisted draft for human editing; no independent consensus or submitted review.

## Request changes

Review note (request-changes draft; human-selected verdict required):

- R1 (P2): Preserve the settings-only test dispatch for `-B -m debug` in `tests/run_tests.sh:489-492`. The new BSL-first branch invokes pytest instead of `run_debug_tests`, yet debug mode still suppresses validation and utility preparation/cleanup. With a valid BSL environment this can run DUT fixtures unexpectedly. Give debug mode precedence or reject the combination explicitly before test dispatch. Existing host-side startup effects are not part of this finding.
- R2 (P2): Forward `EXTRA_PARAMETERS` in `run_bsl_tests` at `tests/run_tests.sh:369-374`, or reject unsupported parameters explicitly. The parser accepts `-e`, but the BSL command discards it. Consequently `-B -u -e --collect-only` can execute tests instead of only collecting them. The group/individual and utility paths already forward the extra arguments; the BSL path needs consistent treatment.
- Please cover both combinations using an isolated command-capture harness. These findings are grounded in the pinned source, not a completed runtime reproduction; successful collection in a usable BSL environment is the condition for the execution consequences. Green existing checks and the historical upstream basic-run claim do not cover these combinations. No equivalent target review thread was present when inspected.

Source anchors: https://github.com/sonic-net/sonic-mgmt/blob/12d3808c1db9552099fe4c8488387a45e0e1fd85/tests/run_tests.sh#L489-L497 and https://github.com/sonic-net/sonic-mgmt/blob/12d3808c1db9552099fe4c8488387a45e0e1fd85/tests/run_tests.sh#L369-L374

Reviewed head: `12d3808c1db9552099fe4c8488387a45e0e1fd85`. Report: https://github.com/yxieca/sonic-review-reports/pull/112

AI-assisted draft for human editing; no independent consensus or submitted review.
