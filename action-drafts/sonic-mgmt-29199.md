# Archived source review — target MERGED

<!-- terminal-archive-report26-20261202 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29199 · Report: https://github.com/yxieca/sonic-review-reports/pull/26

The target merged at `2026-12-03T03:04:46Z` with merge commit `641ae9ea7351262e5f2bfd9fe26ab7873072a271` and terminal target HEAD `2691f480523e6fde42aefd4ebb564f58f24680bc`. No assistant-submitted target approval exists in the retained target reviews. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Author reports bounded RECORD_TIMEOUT correction in discussion4779096525 at newer target head; not independently verified before merge. |
| R2 | Prior P2 initial DEBUG-baseline finding not independently rechecked at terminal head; outcome unverified. |
| N1 / N2 / N3 | Previously credited corrections and actual503-exercise limitation retained. |
| N5 | Author reports restart-before-row-removal/finally restoration in discussion4779096197; not independently verified. |
| N6 | Zero-subscriber coverage limitation retained; merge alone does not resolve it. |
| Q1 | Earlier external acceptance is historical; prior-head approvals later dismissed. Release202608 applicability remains unverified. |

The completed original independent review and its dissent, approval receipt, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

> Current Q1 external review cleared; own R1/R2 remain correction-required. No source approval or target submission.

# Self-contained reader drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/26

Reviewed target head: `8fd84017fc27f07c22e99346a2b794ba76dface2`. Existing issue dispositions, coverage limits and target-feedback receipts remain unchanged. This presentation update submits no target feedback.



## Questions without verdict

Questions for correction or explanation; no formal verdict.

**Existing discussion, not repeated feedback:** The unbounded audit-baseline concern (R1) is already raised at https://github.com/sonic-net/sonic-mgmt/pull/29199#discussion_r4778597802; conditional bridge-slot cleanup (N5) is already raised at https://github.com/sonic-net/sonic-mgmt/pull/29199#discussion_r4778597792. Please continue those threads rather than posting them again. This draft contains only the remaining distinct R2 correction.

**R2 — initial DEBUG can cause a false no-read failure (P2).** The log_level fixture (212–236) snapshots/restores but does not establish INFO; the test (361–392) asserts no read before changing level. A supported initial DEBUG configuration correctly records that GET and fails the negative assertion. Set/wait for INFO first, exercise DEBUG→INFO and restore original state. Previous readiness/publication/event-filter/analyzer corrections remain credited. Zero-subscriber isolation and conditional command lifecycle remain nonblocking; the external-review objection is cleared; R1 remains tracked in its existing thread; the distinct R2 correction and CI/image qualification remain.

Source: https://github.com/sonic-net/sonic-mgmt/blob/8fd84017fc27f07c22e99346a2b794ba76dface2/tests/redfish/test_redfish_audit_log.py#L119-L131

Reviewed target head: `8fd84017fc27f07c22e99346a2b794ba76dface2`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/26.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Comment without verdict

Comment without a formal verdict.

**Existing discussion, not repeated feedback:** The unbounded audit-baseline concern (R1) is already raised at https://github.com/sonic-net/sonic-mgmt/pull/29199#discussion_r4778597802; conditional bridge-slot cleanup (N5) is already raised at https://github.com/sonic-net/sonic-mgmt/pull/29199#discussion_r4778597792. Please continue those threads rather than posting them again. This draft contains only the remaining distinct R2 correction.

**R2 — initial DEBUG can cause a false no-read failure (P2).** The log_level fixture (212–236) snapshots/restores but does not establish INFO; the test (361–392) asserts no read before changing level. A supported initial DEBUG configuration correctly records that GET and fails the negative assertion. Set/wait for INFO first, exercise DEBUG→INFO and restore original state. Previous readiness/publication/event-filter/analyzer corrections remain credited. Zero-subscriber isolation and conditional command lifecycle remain nonblocking; the external-review objection is cleared; R1 remains tracked in its existing thread; the distinct R2 correction and CI/image qualification remain.

Source: https://github.com/sonic-net/sonic-mgmt/blob/8fd84017fc27f07c22e99346a2b794ba76dface2/tests/redfish/test_redfish_audit_log.py#L119-L131

Reviewed target head: `8fd84017fc27f07c22e99346a2b794ba76dface2`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/26.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Request changes with comment

Request-changes reader draft for the retained findings below.

**Existing discussion, not repeated feedback:** The unbounded audit-baseline concern (R1) is already raised at https://github.com/sonic-net/sonic-mgmt/pull/29199#discussion_r4778597802; conditional bridge-slot cleanup (N5) is already raised at https://github.com/sonic-net/sonic-mgmt/pull/29199#discussion_r4778597792. Please continue those threads rather than posting them again. This draft contains only the remaining distinct R2 correction.

**R2 — initial DEBUG can cause a false no-read failure (P2).** The log_level fixture (212–236) snapshots/restores but does not establish INFO; the test (361–392) asserts no read before changing level. A supported initial DEBUG configuration correctly records that GET and fails the negative assertion. Set/wait for INFO first, exercise DEBUG→INFO and restore original state. Previous readiness/publication/event-filter/analyzer corrections remain credited. Zero-subscriber isolation and conditional command lifecycle remain nonblocking; the external-review objection is cleared; R1 remains tracked in its existing thread; the distinct R2 correction and CI/image qualification remain.

Source: https://github.com/sonic-net/sonic-mgmt/blob/8fd84017fc27f07c22e99346a2b794ba76dface2/tests/redfish/test_redfish_audit_log.py#L119-L131

Reviewed target head: `8fd84017fc27f07c22e99346a2b794ba76dface2`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/26.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Prior draft history

The prior wording is preserved in the preceding report commit. This update expands author-facing explanations only; it does not change findings, severity, source coverage, target verdict or submission state.


**Q1 external-review gate cleared:** [current-head approval6084615107](https://github.com/sonic-net/sonic-mgmt/pull/29199#pullrequestreview-6084615107) explicitly clears the earlier merge-order/external-review objection. Redfish41 is merged; Redfish50 remains a nonblocking follow-up whose final API/record shape should remain aligned with the audit tests. The dated Changes Requested6034554222 record is preserved as historical, not current controlling Q1 state.

**Our distinct R1/R2 remain unchanged and correction-required.** This receipt is not our source approval, a CI-ready claim, target feedback or merge. No independent source panel was rerun solely to reconcile another reviewer's status. Reviewed HEAD `8fd84017fc27f07c22e99346a2b794ba76dface2`; report https://github.com/yxieca/sonic-review-reports/pull/26.