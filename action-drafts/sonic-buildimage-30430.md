<!-- report20-external-approval-6269142240 -->
## Current external review — 2026-12-09 UTC

**Needs Report Update / Coverage Incomplete remains; target-action drafts remain inactive.** The [new external approval](https://github.com/sonic-net/sonic-buildimage/pull/30430#pullrequestreview-6269142240) is explicitly on current HEAD `ca7648c71ab7111a5204ce8a87ae09477c56f480`. It confirms the already-credited modular port-count and ELS-object refusal corrections. A [new reply on the existing modular discussion](https://github.com/sonic-net/sonic-buildimage/pull/30430#discussion_r4863554934) also reports four ports restored. This is additional corroborating external evidence, not a new whole-PR source review or clearance of retained coverage gaps.

| Scope | Current disposition |
| --- | --- |
| E1 and ELS-object guard | Previously source-credited corrections retained; external reviewer now approves this same head and reports the regression/mutation checks pass. No new code finding or duplicate target feedback. |
| R1 / selected Common dependency | External reviewer still requires Common #790 to merge and the containing gitlink to move before merge. The selected gitlink remains `abf04bcd0935807eba2153fd75387a6fa8826e34`; Common #790 remains OPEN. |
| External validation | Reviewer reports 701 platform tests on Python 3.13 with Common #790 head `a4b63ac`, including when combined with Common master `5d2b3a7`, and five mutations detected; reports six collection errors with the selected gitlink. These are attributed claims, not validation reproduced by this review or evidence the selected image includes the dependency. |
| Q3 / byte-26 locking | External reviewer still permits a follow-up; this does not change the report's retained scope/acceptance history. The ELS description update is requested externally, not a new blocking finding here. |
| Coverage / readiness | Original canonical source/final qualifications and partial additional general evidence remain. External source approval does not satisfy this report's missing coverage, dependency integration or CI/image gates. |

No new source head or materially new defect/fix was introduced by these replies; the already-reviewed corrections are not re-dispatched. Earlier source findings, stable IDs, review coverage, owners, decisions and discussion history remain preserved. No target feedback, native test/build/import, CI retry or merge was performed.


## Preserved inactive historical drafts

<!-- report20-els-controls-ca7648c-20261209 -->
# ELS control guard correction — 2026-12-09 UTC

Target: https://github.com/sonic-net/sonic-buildimage/pull/30430 · Report: https://github.com/yxieca/sonic-review-reports/pull/20
Reviewed bounded correction HEAD: `ca7648c71ab7111a5204ce8a87ae09477c56f480` · BASE: `0b4959b960562301a54d56239c9960e0c884db31` · prior HEAD: `e161545f2d2c4bcbfbe2cb85634697da59c9d9e6`.

**The new ELS-object refusal is source-verified within its narrow entry-point boundary. Needs Report Update / Coverage Incomplete remains; target-facing drafts remain inactive.** The two-file change adds 31 lines and removes one. No introduced blocker or nit was retained from this correction; this does not clear the original whole-PR evidence qualification, dependency gate or external review.

## Current issue and gate index

| ID / scope | Current disposition |
| --- | --- |
| ELS control correction (informational, not a new finding) | `NvidiaSysfsElsfp.reset()` and `set_lpmode()` now explicitly raise `NotImplementedError` before API access. New tests assert refusal and no API lookup. This is object-entry-point scoped, not an API-wide guard or hardware-support qualification. |
| E1 — SN4800 modular discovery | Prior `e161545` source correction remains credited; this two-file delta does not alter it. |
| R1 — selected dependency | Common gitlink remains `abf04bcd0935807eba2153fd75387a6fa8826e34`; Common #790 remains OPEN. Prospective dependency-source inspection is not selected-gitlink or image qualification. |
| R5 / Q5 | Prior daemon media-key correction and completed #29725 rebase remain credited; selected daemon pin is unchanged. |
| Q3 / Q4 and prior scope | Byte-26 locking follow-up and port/OE contract history remain unchanged. No acceptance or deferral is inferred from silence. Earlier #29725-scoped findings stay historical/outside the remaining diff. |
| Coverage / readiness | Original canonical source/final qualification remains unresolved. Current-head source acceptance, external approvals and CI/image/dependency readiness remain separate gates. No target action is prepared. |

## Verified entry-point change and test boundary

The [new overrides](https://github.com/sonic-net/sonic-buildimage/blob/ca7648c71ab7111a5204ce8a87ae09477c56f480/platform/mellanox/mlnx-platform-api/sonic_platform/cpo_device.py#L204-L212) stop the inherited ELS-object API forwarding by raising immediately for reset and either low-power value. In the prospective Common #790 context, `ElsfpBase` forwards these methods to `get_api()`. That forwarding is real behavior, not an inherited unsupported stub; the change is an explicit platform-level refusal.

The [new regression](https://github.com/sonic-net/sonic-buildimage/blob/ca7648c71ab7111a5204ce8a87ae09477c56f480/platform/mellanox/mlnx-platform-api/tests/test_cpo_port.py#L301-L322) constructs the ELS object, expects `NotImplementedError` for reset and both low-power values, and asserts `get_api()` was not called. Removing the overrides would violate those assertions. Its OE-reset check verifies separate method ownership, not execution of an OE reset. No tests were run in this review.

[Actual `CpoPort` context](https://github.com/sonic-net/sonic-buildimage/blob/ca7648c71ab7111a5204ce8a87ae09477c56f480/platform/mellanox/mlnx-platform-api/sonic_platform/cpo.py#L47-L117) constructs separate OE/ELS objects and delegates port low-power control to OE; the staged common `CpoBase` likewise delegates port reset to OE. **The new ELS-object guards do not prevent direct `elsfp.get_api().reset()` or `set_lpmode()` calls.** The underlying prospective ELS API still implements control writes and reset polling. This API implementation does not prove that the hardware supports or honors those operations, and no global external-caller/exception-handling audit or API-wide prohibition is claimed. No evidenced caller regression was established; these boundaries are not invented blockers.

## Coverage and discussion reconciliation

Independent general and separate SME bounded checks, followed by same-original missing-context continuations and coordinator grounding, support the narrow entry-point correction. An initial staging-path error was recovered by supplying the actual `cpo.py` and reached API implementations; completed source assessments were not replaced. One general attempt's full-test-read and whole-scope caller claims are not adopted: its actual read audit omits the test file and it remains partial. Another general attempt listed the workspace root outside the assigned packet; no peer report/source read was observed, and this scope deviation is retained in the evidence qualification. The SME retained the explicit direct-API and external-caller limits. No blanket full-panel PASS is claimed.

Actual read extents, complete visible original/addendum reports and sanitized source-response limitations remain retained privately. This is not a new whole-PR review or clearance of original canonical evidence. All original findings, stable IDs, decisions, independent coverage and dated history remain below, clearly historical where superseded.

Existing human discussions and author replies were re-read; the prior modular correction reply and byte-26 follow-up remain intact. No new standalone report decision appeared. The two new target conversation entries are an external CI command and its bot acknowledgment, not new technical evidence or a monitor-triggered retry. Historical external test counts and prior-head approvals are not current reviewer execution or qualification.

## Reader actions

[Named report status page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30430.html) · [Target discussion](https://github.com/sonic-net/sonic-buildimage/pull/30430). Drafts remain inactive while original coverage/dependency gates remain. No target feedback, native test/build/import, CI retry or merge was performed.

---

## Preserved source review and dated history — superseded status is historical

## Preserved inactive historical drafts

<!-- report20-correction-e161545-20261209 -->
# Modular port-count correction — 2026-12-09 UTC

Target: https://github.com/sonic-net/sonic-buildimage/pull/30430 · Report: https://github.com/yxieca/sonic-review-reports/pull/20
Reviewed correction HEAD: `e161545f2d2c4bcbfbe2cb85634697da59c9d9e6` · BASE: `0b4959b960562301a54d56239c9960e0c884db31` · prior HEAD: `15fe46b85c3748e35dba8292cb1da77e8099ed33`.

**E1 source correction credited. Needs Report Update / Coverage Incomplete remains for the original canonical evidence qualification; target-action drafts remain inactive.** The new two-file, 18-line addition restores modular port counting in the shared initialization path and adds a matching regression test. It is not a new whole-PR review or clearance of the retained original source/final collection hold.

## Current issue and gate index

| ID | Current disposition |
| --- | --- |
| E1 — SN4800 modular discovery | **Source-corrected at this HEAD.** `ModularChassis.get_num_ports()` delegates to its existing line-card SFP aggregate; the regression checks four created ports when the fixed-chassis count is zero. No new blocker in this bounded correction. |
| R1 — selected dependency | Retained external integration gate: Common gitlink remains `abf04bcd0935807eba2153fd75387a6fa8826e34`; Common #790 is still OPEN. This correction does not supply or qualify the CPO dependency. |
| R5 / Q5 | Prior daemon media-key correction and completed #29725 rebase remain credited; selected daemon pin is unchanged. |
| Q3 / Q4 and prior scope | Byte-26 follow-up and port/OE contract history retained unchanged. Earlier #29725-scoped findings are historical/outside this remaining diff, not newly reasserted current blockers. |
| Coverage / external readiness | Original canonical collection qualification remains unresolved. Current `reviewDecision` is `REVIEW_REQUIRED`; the prior-head approvals are dismissed. CI/dependency qualification remains separate from this source correction. |

## E1 — verified correction and test boundary

The [new override](https://github.com/sonic-net/sonic-buildimage/blob/e161545f2d2c4bcbfbe2cb85634697da59c9d9e6/platform/mellanox/mlnx-platform-api/sonic_platform/chassis.py#L2063-L2079) returns the existing modular sum from `get_num_sfps()`. [Shared initialization](https://github.com/sonic-net/sonic-buildimage/blob/e161545f2d2c4bcbfbe2cb85634697da59c9d9e6/platform/mellanox/mlnx-platform-api/sonic_platform/chassis.py#L480-L492) uses that count to allocate lists and create each port; [the polling-list helper](https://github.com/sonic-net/sonic-buildimage/blob/e161545f2d2c4bcbfbe2cb85634697da59c9d9e6/platform/mellanox/mlnx-platform-api/sonic_platform/chassis.py#L885-L899) consumes the created objects. This restores the modular count route that the prior inherited fixed-chassis counter bypassed. It does not change module indexing or certify physical events.

The [new regression](https://github.com/sonic-net/sonic-buildimage/blob/e161545f2d2c4bcbfbe2cb85634697da59c9d9e6/platform/mellanox/mlnx-platform-api/tests/test_module.py#L48-L69) uses the existing two-line-card/two-SFP fixture, forces `DeviceDataManager.get_sfp_count()` to zero, calls `initialize_sfp()`, and asserts four initialized/listed ports. It exercises allocation/creation, not only the override. No native test was run here; event delivery, hotplug, sysfs and hardware behavior are not inferred from source inspection.

[Existing human concern](https://github.com/sonic-net/sonic-buildimage/pull/30430#discussion_r4848575833) and [author correction reply](https://github.com/sonic-net/sonic-buildimage/pull/30430#discussion_r4855881318) are reconciled without duplicate feedback. The original reviewer allowed a follow-up; this update credits the actual source correction instead of assuming that deferral fixed it.

## Coverage and readiness

An independent general lens and separate guidance-driven SME lens returned favorable bounded read/list-only correction checks, followed by coordinator grounding. A second general attempt and same-original missing-read continuation corrected its call-graph and human-acceptance overclaims, but still left requested source ranges unread; it is retained as partial, not counted as complete coverage. Large-file context limits, complete visible finals, actual read-call audits and remaining sanitized source-response visibility qualifications are retained privately. This is **not a fresh full panel or full coverage of the original 19-file PR**, and does not replace missing original canonical evidence. All earlier completed work and precise evidence qualifications are preserved below.

The [prior external approval](https://github.com/sonic-net/sonic-buildimage/pull/30430#pullrequestreview-6250536610) is now DISMISSED, as is the other prior-head approval; historical 696-test/11-mutation claims are not current-head acceptance or reviewer reproduction. Azure aggregate/build work remains queued/in progress. The two Bazel OCI child failures are observed without attributing their cause to this narrow correction. Common #790 remains open; its future merge and containing gitlink, image qualification and external review are separate requirements. No target feedback, native test/build/import, CI retry or merge was performed.

## Reader actions

Historical target-facing drafts remain inactive. [Named review status page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30430.html) · [Target discussion](https://github.com/sonic-net/sonic-buildimage/pull/30430). No approval or request-changes action is prepared while the canonical coverage qualification remains.

---

## Preserved source review and dated history — superseded status is historical

## Preserved historical drafts — not actionable

<!-- report20-discussion-20261208-1430 -->
## Current external discussion — 2026-12-08 UTC

**Needs Report Update / Coverage Incomplete remains controlling; target-action drafts remain inactive.** The [new external current-head review](https://github.com/sonic-net/sonic-buildimage/pull/30430#pullrequestreview-6250536610) approves `15fe46b85c3748e35dba8292cb1da77e8099ed33`, reports 696 platform tests and 11 mutation checks, and retains the before-merge requirement that common #790 land and the image gitlink include it. Those are attributed external results, not reviewer reproduction or release qualification. The review also accepts byte-26 locking as a follow-up and requests description updates; no material deferral by this report is inferred.

### Current discussion index (external evidence, not newly adjudicated findings)

| Reference | Status / next action |
| --- | --- |
| E1 — SN4800 modular discovery | A [new inline concern](https://github.com/sonic-net/sonic-buildimage/pull/30430#discussion_r4848575833) reports that `Chassis.initialize_sfp()` now reaches `get_num_ports()` rather than the modular `get_num_sfps()` override, yielding zero ports on SN4800. The external reviewer proposes a `ModularChassis.get_num_ports()` override and regression test, and explicitly permits a follow-up. This is a material source allegation awaiting independent reconciliation, not a confirmed new blocker or an accepted report-level deferral. |
| R1 / dependency | The external review still requires common #790 and containing gitlink propagation before merge. Existing dependency/source qualifications remain unchanged. |
| Existing R5/Q5 and coverage | Earlier corrections and canonical-artifact qualifications remain retained; the new external review neither replaces missing original artifacts nor independently qualifies the entire current scope. |

Do not duplicate the existing inline feedback. Preserve the parked original-owner continuation and its required source review; no replacement panel, target submission, test execution or merge occurred in this update.

<!-- report20-external-discussion-20261204-0830 -->

## 2026-12-04 — Bounded source conclusions and evidence-retention qualification

**Needs Report Update / Coverage Incomplete for exact retained role evidence. Historical target-action drafts are inactive.** Target HEAD `15fe46b85c3748e35dba8292cb1da77e8099ed33`. The published bounded rebase/dependency conclusions at this head are preserved, and all three restricted independent roles have terminal substantive results. However, the retained per-role summary files are capped at approximately 2,000 characters, while supported session-history retrieval also truncates each final response with a display-cap marker. Complete per-pass evidence collection is not verified. This is an evidence-retention qualification, not a new code defect or a withdrawal of credited source corrections. R1 remains the previously identified external dependency gate; R5 and Q5 retain their published corrections. Original full-panel history and precise earlier canonical qualifications remain preserved.

[Published bounded reconciliation](https://github.com/yxieca/sonic-review-reports/pull/20#issuecomment-7390311413). Original completed panel coverage remains retained; no new native validation or target action was performed.

## Retained prior drafts — historical, not actionable

<!-- report20-reconcile-15fe46b8-20261203 -->

**Status: Awaiting Reviewer (source-clean at `15fe46b8`; external dependency gate `R1` + in-progress CI remain; no target feedback posted).**

Rebase onto `master` (`0b4959b9`, after `#29725` merged) is clean: 18 of 19 files are byte-identical to `23161547`, and `rules/docker-platform-monitor.mk` cleanly preserves the Mellanox `/var/lock/nvidia-cpo` mount alongside master's VS-only Bazel block. `R5` is retired (`src/sonic-platform-daemons` @ `3a3c5e78` includes `#945`); `Q5` is resolved. `R1` remains an external blocking dependency gate (`src/sonic-platform-common` @ `abf04bcd` still lacks open `#790` and merged `#829`).

---

<!-- report-monitor-20261202-2330-20 -->

## 2026-12-03 — Current revision and evidence status

**Needs Report Update / Coverage Incomplete; target-action drafts remain inactive.** Target HEAD advanced from the previously assessed `2316154779b2f60ed93f636959f23a18b68d2c30` to `15fe46b85c3748e35dba8292cb1da77e8099ed33`; BASE is now `0b4959b960562301a54d56239c9960e0c884db31`. Prior exact-head approvals were dismissed. The earlier completed source passes and precise canonical evidence qualifications remain historical; they do not establish coverage of this new revision. Changed source, rebase history and selected dependency contracts require reconciliation. Previously retained findings are not newly confirmed at this head. No fixes or external test claims are accepted by this freshness notice.

No target feedback, approval or merge is authorized by this notice. Prior reasoning, stable finding IDs and dated discussion history are retained below.

## Retained historical drafts — not actionable

# Inactive historical feedback drafts

Target: https://github.com/sonic-net/sonic-buildimage/pull/30430
Report: https://github.com/yxieca/sonic-review-reports/pull/20
Reviewed HEAD: `2316154779b2f60ed93f636959f23a18b68d2c30`

**Do not submit historical drafts.** Physical-index, bank-zero ownership, legacy first-poll and modular aggregation corrections are credited. All required bounded role reads are retained, but executable constant-value sanitization and explicit canonical visibility qualifications remain; this is not unrestricted current-evidence clearance. R2/R3 deferrals, selected Common/daemon integration and image/repository qualification remain separate. No current approval or request-changes action is prepared.

## Preserved historical drafts — not actionable

<!-- report-monitor-evidence-20261201-0730-20-2316154779b2f60ed93f636959f23a18b68d2c30 -->

**Historical drafts — inactive pending source/evidence reconciliation.**

**Needs Report Update — current scope/evidence reconciliation incomplete.** Observed target HEAD `2316154779b2f60ed93f636959f23a18b68d2c30`; retained reviewed HEAD `49c37d1f9e1ca01dea413769fa33678765640c6d`. External reviewer now approves the unchanged observed head and reports the29725 rebase, polling-owner guard and bank-0 test corrections verified, with 690 branch-head tests and695 CI-merge tests passing;691 reportedly pass when combined with the latest29725 head. The reviewer still requires29725 first, then common790 and an updated gitlink, and attributes six collection errors to the master common pin. Byte26 locking remains an agreed followup. These are attributed claims, not independently accepted fixes or newly executed validation. Review: https://github.com/sonic-net/sonic-buildimage/pull/30430#pullrequestreview-6133853433 . The build bot separately reports 0/45 changed files with qualified approval; this differs from the external source approval.

<!-- report-monitor-evidence-20261201-20-2316154779b2f60ed93f636959f23a18b68d2c30 -->

**Historical drafts — inactive pending source/evidence reconciliation.**

**Needs Report Update — current scope/evidence reconciliation incomplete.** Observed target HEAD `2316154779b2f60ed93f636959f23a18b68d2c30`; retained reviewed HEAD `49c37d1f9e1ca01dea413769fa33678765640c6d`. The target head and base advanced beyond the previously observed revision. Rebase history and actual source changes must be separated before carrying conclusions forward; prior source and external approval qualifications do not establish current-head coverage.

<!-- discussion-reconciliation-6122112545 -->

**Historical drafts — inactive pending additional-evidence reconciliation.**

**Needs Report Update — additional external evidence requires reconciliation.** Additional external review at unchanged covered HEAD `49c37d1f9e1ca01dea413769fa33678765640c6d`: External reviewer credits retry/import/firmware-control fixes but retains29725 rebase and common790 gitlink dependencies, reports a combined-rebase cpo_port_map fixture mismatch and CI import failures, and accepts byte26 locking only as a followup. Discussion: https://github.com/sonic-net/sonic-buildimage/pull/30430#pullrequestreview-6122112545 These are attributed external conclusions and test reports, not newly executed validation, accepted fixes or confirmed new blockers. Original completed coverage, findings, decisions and limits are retained; additional evidence requires source and discussion reconciliation before current drafts are actionable.

# Current correction drafts

## questions
Current49c37d1f source corrections: noCPOmap returnsportlistbeforecpomodule import, narrowingR1 toactualCPOdependencygate. CpoPortset_lpmode delegatesOE andbothdocumentFWcontrolOSError, fixingQ4disagreement. ELSreaderrors nowdelaywhennoeventsreturned, fixingR8persistentready no-backoffcondition. FinitewaittimestampbeforeSleep meansnotstrictdeadlineproof; healthychangedportsreturnfirst. RemainingR2ASICkeys/R3ELSfd/R4routing/R5media/R6disputedabsencepower/R7thermal andQ3softwarebyte26lockingremain; dedicatedfuturePRandnonCDBscopeclaimnotfix. CurrentCommon3374/daemon5c167sourcepin remains, OPEN790 notinstalled. Priorpanelscarriedunchangedscope, independentgeneralSMEaffectedmethod/testsource crosschecks complete, no native/import/pytest/FD/EEPROM/Redis/DUT/build/install/networkoperations. Report:https://github.com/yxieca/sonic-review-reports/pull/20. Allremaininghumanraised WaitingAuthorResponse no duplicatedfeedback; do notretainoldfixedno-backoff/import/port-disagreementwording.

## request-changes
Current49c37d1f source corrections: noCPOmap returnsportlistbeforecpomodule import, narrowingR1 toactualCPOdependencygate. CpoPortset_lpmode delegatesOE andbothdocumentFWcontrolOSError, fixingQ4disagreement. ELSreaderrors nowdelaywhennoeventsreturned, fixingR8persistentready no-backoffcondition. FinitewaittimestampbeforeSleep meansnotstrictdeadlineproof; healthychangedportsreturnfirst. RemainingR2ASICkeys/R3ELSfd/R4routing/R5media/R6disputedabsencepower/R7thermal andQ3softwarebyte26lockingremain; dedicatedfuturePRandnonCDBscopeclaimnotfix. CurrentCommon3374/daemon5c167sourcepin remains, OPEN790 notinstalled. Priorpanelscarriedunchangedscope, independentgeneralSMEaffectedmethod/testsource crosschecks complete, no native/import/pytest/FD/EEPROM/Redis/DUT/build/install/networkoperations. Report:https://github.com/yxieca/sonic-review-reports/pull/20. Allremaininghumanraised WaitingAuthorResponse no duplicatedfeedback; do notretainoldfixedno-backoff/import/port-disagreementwording.