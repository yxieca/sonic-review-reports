# Archived source review — target MERGED

<!-- terminal-archive-report24-20261203 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/937 · Report: https://github.com/yxieca/sonic-review-reports/pull/24

The target merged at `2026-12-03T16:22:13Z` with merge commit `4a2097311e192f8270ccb40f16ba925b77ddc0e2` and terminal target HEAD `554b76a22e4af30a35ba39b63df40f02bff47f84`. No assistant-submitted target approval exists in the retained target reviews. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Corrected bank-aware reader credited; compatible selected integration remains unverified, not fixed by merge. |
| N1 / Q1 | Post-power metadata retry and shared-OE ownership questions remain unverified at terminal state. |
| N2 / Q2 / Q2-E1 | Previously verified optional-hook, VDM API/wrapper and unknown-factory corrections retained; no new terminal re-review. |
| N3 | External test-quality suggestion retained as nonblocking and attributed. |
| N4 | Conditional optional PM-port-method compatibility follow-up retained; no universal supported-vendor failure proved and no new hardware qualification. |
| Q3 | Companion selection and conditional daemon946 dependency/rebase sequencing remain separate integration/documentation qualifications. |
| Coverage | Completed original full independent panels and bounded current-head evidence preserved, with recorded sanitizer/envelope and static-only limits; archival is not new source or integration clearance. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Source follow-up complete — retained drafts, no duplicate submission

Reviewed HEAD `554b76a22e4af30a35ba39b63df40f02bff47f84` · BASE `ec2f48525155da2ac061b131fda665b8458b3976`  
Report: https://github.com/yxieca/sonic-review-reports/pull/24

Source follow-up complete; Waiting Author Response. Existing Q2 API/factory and N2 optional-hook fixes are credited. R1 remains a compatible-reader integration condition, not an unfixed algorithm in the corrected companion. New N4 is a conditional residual PM-port compatibility follow-up, not a proven failure on every supported platform. N1 metadata retry and Q1 shared-OE ownership questions remain. No target feedback submitted.

The alternatives below are self-contained reference drafts, **inactive** while equivalent target discussions await responses. They do not record a target submission or authorize a verdict. Historical drafts after the separator remain superseded/inactive.

## questions

At reviewed HEAD `554b76a22e4af30a35ba39b63df40f02bff47f84`, the CPO VDM API/factory and optional post-power-hook corrections are credited. The statistics step in `dom/dom_mgr.py::publish_vdm_data()` still calls `post_port_pm_info_to_db()` and `common._wrapper_get_transceiver_pm()`, which invokes the CPO **port** object's `get_transceiver_pm()`. For a present, non-flat, statistics-capable port with successful freeze but no PM method, `AttributeError` escapes local KeyError/TypeError guards and reaches the task's stop-event boundary. Could unsupported optional PM be skipped/capability-checked without suppressing VDM or valid pluggable PM? This is a conditional follow-up, not a claim that the reported NVIDIA/Micas implementations fail. Existing discussion: https://github.com/sonic-net/sonic-platform-daemons/pull/937#discussion_r4746732006 .

Please also identify the selected bank-aware Common #790 revision before enabling CPO VDM and reconcile the existing post-power metadata retry/shared-OE ownership questions. The corrected raw reader is credited; an OPEN dependency link is not an installed version. These concerns already have target threads; do not repost this draft without checking replies. Source-only follow-up: no new tests/native/device/build/CI execution. Report: https://github.com/yxieca/sonic-review-reports/pull/24.

## request-changes

Conditional integration draft only, not a new unconditional changes-requested verdict. At reviewed HEAD `554b76a22e4af30a35ba39b63df40f02bff47f84`, if the selected integration still uses a bankless Common raw VDM reader, include the corrected bank-aware reader or gate CPO VDM before enabling it. The corrected companion source is credited; this draft must not assert its algorithm is still broken. Current Common #790 is OPEN and dependency selection/PR description needs reconciliation. Existing metadata retry/shared-OE questions remain in their current discussions.

The residual PM-port hook in `publish_vdm_data()` -> `post_port_pm_info_to_db()` -> `common._wrapper_get_transceiver_pm()` is an optional follow-up for reported vendor support: a present/non-flat statistics-capable CPO port without `get_transceiver_pm()` can raise AttributeError through local guards to the task stop-event boundary. Skip/guard unsupported CPO PM while retaining VDM and pluggable PM. Do not turn this conditional note into a claim of universal supported-platform failure. Existing PM thread: https://github.com/sonic-net/sonic-platform-daemons/pull/937#discussion_r4746732006 . No new tests/native/device/build/CI execution. Report: https://github.com/yxieca/sonic-review-reports/pull/24. Do not duplicate existing feedback or select a verdict automatically.

---

## Historical drafts — superseded and inactive

<!-- discussion-reconciliation-6122106104 -->

**Historical drafts — inactive pending additional-evidence reconciliation.**

**Needs Report Update — additional external evidence requires reconciliation.** Additional external review at unchanged covered HEAD `554b76a22e4af30a35ba39b63df40f02bff47f84`: External reviewer approves conditionally with platform-common790 dependency, reports source fixes and tests, identifies residual CpoBase PM publication compatibility, unanswered metadata cases and daemon946 rebase dependency. Discussion: https://github.com/sonic-net/sonic-platform-daemons/pull/937#pullrequestreview-6122106104 These are attributed external conclusions and test reports, not newly executed validation, accepted fixes or confirmed new blockers. Original completed coverage, findings, decisions and limits are retained; additional evidence requires source and discussion reconciliation before current drafts are actionable.

# Current changed-source drafts

## questions
Current554b76a2 source fixes: CPOVDMUtils nowgetsbankboundget_xcvr_api andcontainsfactoryValueErrorasNone; bothDOM/VDMDBfactories, freeze/unfreeze/flags useAPI, fixingpriorQ2wrapper/factorytaskexit. OptionalpostpowergetattrguardfixesN2absentmethoderror; Nonewarn isnotN1READYretry. CompanionCommon7906da rawbankstride correctedsource, butmustselectcompatible reader beforeCPOVDM enable; thisPRdoesnotinstallitandbodydependency remainsstale. Q1sharedOEownership/N1metadataretry stillopen. Priorpanelscarriedonlyunchanged,new3generalSMEmaterialsourcecoverageandmissingownrolecontext no nativeimports/pytest/EEPROM/Redis/device/build/network. Allalreadyhumanraised WaitingAuthorResponse no duplicatefeedback. Report:https://github.com/yxieca/sonic-review-reports/pull/24. Sourcefixesnotmergeorapprovalauthority.

## request-changes
Current554b76a2 source fixes: CPOVDMUtils nowgetsbankboundget_xcvr_api andcontainsfactoryValueErrorasNone; bothDOM/VDMDBfactories, freeze/unfreeze/flags useAPI, fixingpriorQ2wrapper/factorytaskexit. OptionalpostpowergetattrguardfixesN2absentmethoderror; Nonewarn isnotN1READYretry. CompanionCommon7906da rawbankstride correctedsource, butmustselectcompatible reader beforeCPOVDM enable; thisPRdoesnotinstallitandbodydependency remainsstale. Q1sharedOEownership/N1metadataretry stillopen. Priorpanelscarriedonlyunchanged,new3generalSMEmaterialsourcecoverageandmissingownrolecontext no nativeimports/pytest/EEPROM/Redis/device/build/network. Allalreadyhumanraised WaitingAuthorResponse no duplicatefeedback. Report:https://github.com/yxieca/sonic-review-reports/pull/24. Sourcefixesnotmergeorapprovalauthority.