# Archived source review — target MERGED

<!-- terminal-archive-report56-20261204 -->
Target: https://github.com/sonic-net/sonic-swss/pull/5100 · Report: https://github.com/yxieca/sonic-review-reports/pull/56

The target merged at `2026-12-03T19:25:40Z` with merge commit `f51d5bf65f66bc669d6b18351618749f6a5c878d` and terminal target HEAD `8a829d3442e8fe3a68337c3d9227881a709d0148`. No assistant-submitted target approval is established by the retained provenance receipts. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Correction credited in the retained bounded update; original fully covered scope and current canonical evidence qualification remain distinguished. |
| N1 / N2 / Q1 | Schema documentation, timing and best-effort recording follow-ups remain nonblocking/optional. The newer schema author response is retained without claiming its independent corroboration completed. |
| Coverage | Original completed independent panel preserved; current bounded-update canonical evidence gaps remain unresolved at terminal state. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Current state — 2026-12-01: no actionable target draft

Target HEAD `8a829d3442e8fe3a68337c3d9227881a709d0148` · BASE `86cc0e8ff34aaff3e76eaed37b7e450c97873ecc`. Report: https://github.com/yxieca/sonic-review-reports/pull/56

R1 is corrected in the inspected current source. No new blocking source issue was found in the bounded update; complete current-revision evidence qualification remains pending. N1/N2 remain nonblocking and Q1 optional. This is not a new full-panel approval or permission to submit feedback.

Two independent general update reviews, a separate SME update review and coordinator grounding were performed. The original completed review is retained, not replayed. A same-role addendum repairs an actual initial test-source/diff read gap. Successful source-read calls and compact complete conclusions are retained, but some exported public-source response text is elided and an exact-message history response is literally capped. That retention/audit gate remains incomplete; it is not evidence that every elided source response was unread, and it is not a new code defect. No full canonical current-head coverage receipt is claimed.

R1's earlier requested correction is present in both teardown loops. Do not copy or repost the historical R1 request below. N1/N2 remain optional nonblocking follow-ups; Q1 remains optional. Existing question receipt: https://github.com/sonic-net/sonic-swss/pull/5100#issuecomment-7175239897. No new target action is prepared or authorized by this source update. Controls remain inactive.

---

## Historical draft source — superseded and non-actionable

<!-- source-evidence-hold-20261130-1330-8a829d3442e8fe3a68337c3d9227881a709d0148 -->

**Historical drafts — not actionable at the current head.**

**Needs Report Update — current revision not yet qualified.** Target advanced from the covered revision `ebb7de7807ecf97dc17c79f2aeeea3512087da9a` to `8a829d3442e8fe3a68337c3d9227881a709d0148`. Changed source and its reached dependency contracts require independent reconciliation. Prior completed full-panel and bounded follow-up evidence remain preserved; historical findings are not current-head qualification. The author reports correction of R1 in both hardware teardown loops and new regression tests, while N1/N2 remain unchanged (https://github.com/sonic-net/sonic-swss/pull/5100#issuecomment-7292225107). These claims require source verification; prior submitted questions remain recorded without duplication. The coverage gap is not a confirmed code defect. Do not submit historical feedback drafts.

# Self-contained reader drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/56

Reviewed target head: `ebb7de7807ecf97dc17c79f2aeeea3512087da9a`. Existing issue dispositions, coverage limits and target-feedback receipts remain unchanged. This presentation update submits no target feedback.



## Questions without verdict

Questions for correction or explanation; no formal verdict.

**R1 — hardware retirement must terminate removed-TC history (P2).** In `orchagent/pfcwdhworch.cpp` reconfiguration/current-mask guard (468–490,1170–1210), a valid PORT_QOS_MAP SET changes pfcwd_sw_enable3,4→4 while TC3 is stormed; a subsequent valid PFC_WD SET skips TC3 in the guard. Successful old-mapping teardown (909–995) closes counters and erases its saved alias/TC mapping without interrupting history; initialization (1116–1150) visits TC4 only. The retired TC3 row retains storm_N_detected without restored/interrupted or the actual terminal timestamp. Later TC3 registration interrupts it late, so no inevitable future-storm merge or forwarding outage is claimed. After each successful tracked-queue disable, interrupt history using saved alias/TC before erasing the mapping, covering both teardown loops. Preserve open tracking on disable failure; retain warm-start interruption and add removed-TC SET, unchanged-mask, DELETE and RECOVERED-first controls. The earlier warm-history fix is credited, not reopened.

**N1/N2 — nonblocking:** document last-event/optional-prior/reset semantics in doc/swss-schema.md; make tests/mock_tests/pfcwd_history_ut.cpp's duration check deterministic instead of a real-clock roughly300ms scheduling allowance. No live/C++ execution was performed.

Source: https://github.com/sonic-net/sonic-swss/blob/ebb7de7807ecf97dc17c79f2aeeea3512087da9a/orchagent/pfcwdhworch.cpp#L909-L995

Reviewed target head: `ebb7de7807ecf97dc17c79f2aeeea3512087da9a`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/56.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Request changes with comment

Request-changes reader draft for the retained findings below.

**R1 — hardware retirement must terminate removed-TC history (P2).** In `orchagent/pfcwdhworch.cpp` reconfiguration/current-mask guard (468–490,1170–1210), a valid PORT_QOS_MAP SET changes pfcwd_sw_enable3,4→4 while TC3 is stormed; a subsequent valid PFC_WD SET skips TC3 in the guard. Successful old-mapping teardown (909–995) closes counters and erases its saved alias/TC mapping without interrupting history; initialization (1116–1150) visits TC4 only. The retired TC3 row retains storm_N_detected without restored/interrupted or the actual terminal timestamp. Later TC3 registration interrupts it late, so no inevitable future-storm merge or forwarding outage is claimed. After each successful tracked-queue disable, interrupt history using saved alias/TC before erasing the mapping, covering both teardown loops. Preserve open tracking on disable failure; retain warm-start interruption and add removed-TC SET, unchanged-mask, DELETE and RECOVERED-first controls. The earlier warm-history fix is credited, not reopened.

**N1/N2 — nonblocking:** document last-event/optional-prior/reset semantics in doc/swss-schema.md; make tests/mock_tests/pfcwd_history_ut.cpp's duration check deterministic instead of a real-clock roughly300ms scheduling allowance. No live/C++ execution was performed.

Source: https://github.com/sonic-net/sonic-swss/blob/ebb7de7807ecf97dc17c79f2aeeea3512087da9a/orchagent/pfcwdhworch.cpp#L909-L995

Reviewed target head: `ebb7de7807ecf97dc17c79f2aeeea3512087da9a`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/56.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Prior draft history

The prior wording is preserved in the preceding report commit. This update expands author-facing explanations only; it does not change findings, severity, source coverage, target verdict or submission state.
