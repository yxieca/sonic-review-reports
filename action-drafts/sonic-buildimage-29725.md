<!-- report22-source-contract-reconciliation-20261201-f42a5e4a -->

# Historical drafts — inactive

Current source reconciliation credits R9 pacing and R4 media correction in the merge-preview only. R2/R6/R7 and Q5 selected dependency gates remain distinct. Canonical evidence qualification remains explicit; no target action is prepared or authorized by this update.

Target HEAD `f42a5e4a113fc239202497a12b0f72c91a737364`.

Four canonical source responses—one per independent lens—retain a sanitizer replacement in the same nonsecret source comment (cpo_device.py line40); those bytes do not exactly match the pinned source and were neither restored nor substituted. The final missing-only Sonnet addendum retains a complete-looking visible conclusion but its anchored history still reports truncation, so completeness of that final is not certified. Private SME guidance responses also remain display-capped, and ancillary supporting responses are not all materialized. All required bounded source-packet receipts and eight certified complete visible finals are retained alongside that qualified ninth final; canonical evidence qualification remains explicit rather than claiming unrestricted full-content clearance.

[Current report](https://github.com/yxieca/sonic-review-reports/pull/22).

## Preserved inactive draft history

<!-- report22-external-evidence-7332892760 -->

**Historical drafts — inactive.**

**Needs Report Update — additional external evidence, current coverage unchanged.** At unchanged target revision `f42a5e4a113fc239202497a12b0f72c91a737364`, the author credits the media-settings lookup correction through the current merge-preview daemon pin while explicitly distinguishing the older branch pin and declining to claim new cold-start hardware validation (https://github.com/sonic-net/sonic-buildimage/pull/29725#issuecomment-7332403715). The same reply and https://github.com/sonic-net/sonic-buildimage/pull/29725#discussion_r4763740304 explicitly leave quiet-stream zero/long timeout behavior and stale ELS descriptor recreation after ASIC/control-mode transitions unfixed, deferred to a dedicated follow-up. Read-error backoff is not claimed to fix those contracts. A new external merge-risk assessment (https://github.com/sonic-net/sonic-buildimage/pull/29725#issuecomment-7332892760) alleges a selected Common API/pin mismatch and CPO/SFP ASIC-event routing limitations, and reports build/test counts plus missing exact-head hardware qualification. Those assertions and pin/provenance claims remain attributed pending independent source reconciliation, not accepted new findings or reviewer-executed tests. Qualified external approval coverage now reports 40/40 files (https://github.com/sonic-net/sonic-buildimage/pull/29725#issuecomment-7332135003); that is neither our approval receipt nor clearance of source/dependency/coverage holds. Existing historical feedback remains inactive.

<!-- report-monitor-evidence-20261201-0730-22-f42a5e4a113fc239202497a12b0f72c91a737364 -->

**Historical drafts — inactive pending source/evidence reconciliation.**

**Needs Report Update — current scope/evidence reconciliation incomplete.** Observed target HEAD `f42a5e4a113fc239202497a12b0f72c91a737364`; retained reviewed HEAD `7d75e3cc2ded6a1fefa0053a732e48685e0bd3fe`. External reviewer now approves the unchanged observed head and reports ELS error pacing plus both nits corrected, with 633 branch-pin tests and 638 merge-commit tests passing. The reviewer accepts ASIC keys, ELS descriptor ownership, zero-timeout polling and forwarders as followups, while retaining ASIC-reset descriptor recovery and a platform-common829-or-later gitlink prerequisite. These are attributed review/test claims, not independently accepted fixes or newly executed validation. Review: https://github.com/sonic-net/sonic-buildimage/pull/29725#pullrequestreview-6133845573 . The build bot separately reports 0/40 changed files with qualified approval; this differs from the external source approval.

<!-- report-monitor-evidence-20261201-22-f42a5e4a113fc239202497a12b0f72c91a737364 -->

**Historical drafts — inactive pending source/evidence reconciliation.**

**Needs Report Update — current scope/evidence reconciliation incomplete.** Observed target HEAD `f42a5e4a113fc239202497a12b0f72c91a737364`; retained reviewed HEAD `7d75e3cc2ded6a1fefa0053a732e48685e0bd3fe`. The target advanced again. The author reports a first-poll regression test and existing restart-detection coverage. A reviewer newly raises ELS descriptor cleanup/re-registration across ASIC reset. These are attributed source/test claims and a review concern, not independently confirmed fixes or a newly confirmed blocking defect. Existing findings and original independent coverage remain preserved for changed-scope reconciliation.

<!-- report-monitor-evidence-20261201-22-bbec7f8673fd26490177d6e8a791c242ebe86ed5 -->

**Historical drafts — inactive pending source/evidence reconciliation.**

**Needs Report Update — current scope/evidence reconciliation incomplete.** Observed target HEAD `bbec7f8673fd26490177d6e8a791c242ebe86ed5`; retained reviewed HEAD `7d75e3cc2ded6a1fefa0053a732e48685e0bd3fe`. The target advanced beyond the covered revision. The author reports cherry-picking a correction and defers the pure-forwarder/mixin cleanup to a follow-up. Those are attributed claims, not verified fixes or accepted deferrals. Approval coverage comments name an intermediate revision and do not establish current source clearance.

<!-- discussion-reconciliation-6122108976 -->

**Historical drafts — inactive pending additional-evidence reconciliation.**

**Needs Report Update — additional external evidence requires reconciliation.** Additional external review at unchanged covered HEAD `7d75e3cc2ded6a1fefa0053a732e48685e0bd3fe`: External reviewer credits init/poll/retry fixes but retains ELS read-error pacing as unresolved, requests the30430 correction, accepts limited hardware assumptions/followups, and reports source-pin, zero-timeout and common790-or829 dependency qualifications. Discussion: https://github.com/sonic-net/sonic-buildimage/pull/29725#pullrequestreview-6122108976 These are attributed external conclusions and test reports, not newly executed validation, accepted fixes or confirmed new blockers. Original completed coverage, findings, decisions and limits are retained; additional evidence requires source and discussion reconciliation before current drafts are actionable.

# Current changed-source drafts

## questions
Current7d75e3cc source update: main poller tracks first successfulFD polls separately, synthesizes deferred insertion after applicable fastreplacement, clears deferred records onASICdown; legacy rawstatushistory separatefromreturnedremoval. Initializer rechecksreadybitmap underlock; detectionflow restartsoriginalchosenstate, EBUSY EEPROMread retriesbounded. These are source-supported improvements, not end-to-end everyASICreset proof. Q6conditional readySDKcompletion vsfilteredlistposition stillinherited, canindexwrong/outofrange afternonzeroSDKsubset. ELSsource R2routing/R6timeout/R7FDrefresh/R8disputedabsentpower/R9readyreadbackoff unchanged; authordedicatedPRdeferral andcherrypickquestion do notfix. Power-good hardwareinvariant is contraryclaim, not independentlyproven/disproven.

Verified latest fixes: chassis.py::_enable_polling_for_asic now uses the port-object dummy-state key consumed by the legacy event stream, closing N1. ModularChassis.get_all_ports delegates to existing line-card get_all_sfps aggregation, closing R5; both have regression source tests. No physical thermal/ASIC operation was performed. Earlier hook and geometry/order/alias corrections remain credited.

Remaining source conditions: R2 ASIC events still enter sfp while CPO state consumes elsfp, so physical-key correction does not complete CPO routing. R4 selected media_settings_parser.py dereferences get_sfp(CPO)==None before applicable profile selection on eligible cold startup; use the shared device getter/gate. R6 get_elsfp_change_event uses poll0 for infinite quiet wait and overwrites long finite deadlines with1000ms; preserve the request and positive slices. R7 ELS descriptors chosen once do not follow mode/ASIC node transitions; reconcile independent ownership without sharing a concurrently polled object. R8 power_good0 can overwrite confirmed absence with inserted-error5; derive coherent presence precedence and safe read-failure behavior. R9 persistent immediately-ready unreadable nodes retry/log without backoff; bound failure pacing or safely retire/reopen. Add corresponding routing, timeout, transition, combined-node and error controls; these are source conditions, not universal physical-outage claims.

Q5 companion sequencing: Common829 changes NvidiaCpoOeCmisApi from generic CmisApi to CpoCmisApi, supplying split getters the selected CPO DOM caller uses. The inspected companion is OPEN and current buildimage still selectsCommon3374. Do not mark the current image corrected from an open PR link or reported hardware test; verify compatible dependency selection. This is distinct from R4’s media lookup and not a new defect introduced by these two fixes. R3’s default wrong-device claim remains withdrawn; Q4 forwarder ownership remains optional.

HEAD7d75e3cc2ded6a1fefa0053a732e48685e0bd3fe OLD17b40cf1d4c29cf2901b8531b2c45ce6989703d6 BASE93f8290638bb838004aaf27c918c44bf98efa607. Original full panel and17b source review carried unchangedGitentries; new independent general/SME correction checks and own missing split-API source closure only. No native imports/tests/Redis/firmware/device/DUT/build/Bazel/install/network payload probe. Report:https://github.com/yxieca/sonic-review-reports/pull/22. Credit fixes, preserve existing discussions and check current source/dependencies before manual feedback. Nothing submits automatically.

## request-changes
Current7d75e3cc source update: main poller tracks first successfulFD polls separately, synthesizes deferred insertion after applicable fastreplacement, clears deferred records onASICdown; legacy rawstatushistory separatefromreturnedremoval. Initializer rechecksreadybitmap underlock; detectionflow restartsoriginalchosenstate, EBUSY EEPROMread retriesbounded. These are source-supported improvements, not end-to-end everyASICreset proof. Q6conditional readySDKcompletion vsfilteredlistposition stillinherited, canindexwrong/outofrange afternonzeroSDKsubset. ELSsource R2routing/R6timeout/R7FDrefresh/R8disputedabsentpower/R9readyreadbackoff unchanged; authordedicatedPRdeferral andcherrypickquestion do notfix. Power-good hardwareinvariant is contraryclaim, not independentlyproven/disproven.

Please resolve the remaining source conditions before acceptance; the latest fixes are credited.

Verified latest fixes: chassis.py::_enable_polling_for_asic now uses the port-object dummy-state key consumed by the legacy event stream, closing N1. ModularChassis.get_all_ports delegates to existing line-card get_all_sfps aggregation, closing R5; both have regression source tests. No physical thermal/ASIC operation was performed. Earlier hook and geometry/order/alias corrections remain credited.

Remaining source conditions: R2 ASIC events still enter sfp while CPO state consumes elsfp, so physical-key correction does not complete CPO routing. R4 selected media_settings_parser.py dereferences get_sfp(CPO)==None before applicable profile selection on eligible cold startup; use the shared device getter/gate. R6 get_elsfp_change_event uses poll0 for infinite quiet wait and overwrites long finite deadlines with1000ms; preserve the request and positive slices. R7 ELS descriptors chosen once do not follow mode/ASIC node transitions; reconcile independent ownership without sharing a concurrently polled object. R8 power_good0 can overwrite confirmed absence with inserted-error5; derive coherent presence precedence and safe read-failure behavior. R9 persistent immediately-ready unreadable nodes retry/log without backoff; bound failure pacing or safely retire/reopen. Add corresponding routing, timeout, transition, combined-node and error controls; these are source conditions, not universal physical-outage claims.

Q5 companion sequencing: Common829 changes NvidiaCpoOeCmisApi from generic CmisApi to CpoCmisApi, supplying split getters the selected CPO DOM caller uses. The inspected companion is OPEN and current buildimage still selectsCommon3374. Do not mark the current image corrected from an open PR link or reported hardware test; verify compatible dependency selection. This is distinct from R4’s media lookup and not a new defect introduced by these two fixes. R3’s default wrong-device claim remains withdrawn; Q4 forwarder ownership remains optional.

HEAD7d75e3cc2ded6a1fefa0053a732e48685e0bd3fe OLD17b40cf1d4c29cf2901b8531b2c45ce6989703d6 BASE93f8290638bb838004aaf27c918c44bf98efa607. Original full panel and17b source review carried unchangedGitentries; new independent general/SME correction checks and own missing split-API source closure only. No native imports/tests/Redis/firmware/device/DUT/build/Bazel/install/network payload probe. Report:https://github.com/yxieca/sonic-review-reports/pull/22. Credit fixes, preserve existing discussions and check current source/dependencies before manual feedback. Nothing submits automatically.