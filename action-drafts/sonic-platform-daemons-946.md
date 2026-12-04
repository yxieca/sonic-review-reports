# Archived source review — target MERGED

<!-- terminal-archive-report82-20261204 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/946 · Report: https://github.com/yxieca/sonic-review-reports/pull/82

The target merged at `2026-12-03T20:26:02Z` with merge commit `f9002a03e9bdee7d1bf846721ace7de55477e0cd` and terminal target HEAD `837f2634b3500960d81cb4b30c5a5ae7b3f93ea4`. No assistant-submitted target approval is established by the retained provenance receipts. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Fixed at the retained reviewed revision f25b549a; no terminal re-review of newer revision 837f2634 is claimed. |
| N1–N5 | Previously accepted API contract, optional lifecycle tests, promised HLD and inherited mapping/sentinel qualifications remain as recorded below; merge does not verify completion. |
| Coverage | Original completed panel and three-file incremental evidence preserved. Newer terminal source remains unreviewed. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Human-operated target drafts — current incremental source review

Target: https://github.com/sonic-net/sonic-platform-daemons/pull/946  
Reviewed HEAD: `f25b549a8bfcff87920dcf3f7b52610b1c19c8f2`  
Report: https://github.com/yxieca/sonic-review-reports/pull/82

Current source is favorable; target submission remains human-operated. These drafts do not submit automatically. Verify HEAD and repository permissions first. Historical R1 request-changes/questions drafts are superseded and must not be replayed.

## Comment without approval

Thank you for the update. At reviewed HEAD `f25b549a8bfcff87920dcf3f7b52610b1c19c8f2`, `sonic-xcvrd/xcvrd/cpo/cpo_dom_mgr.py::_collect_and_publish_temperature` now publishes returned-None temperatures through the shared serializer, replacing the stale numeric value with the failed-read sentinel. This fixes the concern already raised at https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485067; no repeated request for that correction is needed.

The enabled mixed-port daemon test now checks both thermal task names. The inspected CPO factories provide temperature implementations, so the intentional NotImplementedError handling is not a required correction. Optional follow-ups remain: a serialized good-read→failed-read→recovery test and explicit lifecycle assertions; the promised HLD thermal-task/table clarification; and the previously conditional unsupported-sentinel/inherited dynamic-remap limits. These are not blocking demands or claims of a current hardware failure.

Static source review only; no reviewer tests/imports/native/hardware or CI retry execution. This is incremental correction coverage with the original review preserved, not a fresh full panel or installed-image qualification. No new blocker was established in this scope. Full report: https://github.com/yxieca/sonic-review-reports/pull/82

## Approve with comment

Thank you for the update. At reviewed HEAD `f25b549a8bfcff87920dcf3f7b52610b1c19c8f2`, `sonic-xcvrd/xcvrd/cpo/cpo_dom_mgr.py::_collect_and_publish_temperature` now publishes returned-None temperatures through the shared serializer, replacing the stale numeric value with the failed-read sentinel. This fixes the concern already raised at https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485067; no repeated request for that correction is needed.

The enabled mixed-port daemon test now checks both thermal task names. The inspected CPO factories provide temperature implementations, so the intentional NotImplementedError handling is not a required correction. Optional follow-ups remain: a serialized good-read→failed-read→recovery test and explicit lifecycle assertions; the promised HLD thermal-task/table clarification; and the previously conditional unsupported-sentinel/inherited dynamic-remap limits. These are not blocking demands or claims of a current hardware failure.

Static source review only; no reviewer tests/imports/native/hardware or CI retry execution. This is incremental correction coverage with the original review preserved, not a fresh full panel or installed-image qualification. No new blocker was established in this scope. Full report: https://github.com/yxieca/sonic-review-reports/pull/82

Approval, if selected and permitted, is the submitting reader's decision; this prepared text does not assert that another reviewer approved.

<details><summary>Historical inactive drafts — superseded; do not submit</summary>

<!-- source-evidence-hold-20261201-1030-f25b549a8bfcff87920dcf3f7b52610b1c19c8f2 -->

**Historical drafts — not actionable at the current head.**

**Needs Report Update — current revision not yet qualified.** Target advanced from the covered revision `e89185031f1f169d8bf9725fe18f545ae2529856` to `f25b549a8bfcff87920dcf3f7b52610b1c19c8f2`. Changed source and its reached dependency contracts require independent reconciliation. Prior completed full-panel and bounded follow-up evidence remain preserved; historical findings are not current-head qualification. The author reports extended thread coverage (https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4758749022), explains intentional NotImplementedError handling based on the CPO API contract (https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4758830621), and promises an HLD thermal-task update (https://github.com/sonic-net/sonic-platform-daemons/pull/946#issuecomment-7320878754). These are attributed statements, not accepted corrections or independent test results. The prior external approval is now dismissed. Existing resolved-thread flags do not independently establish a source fix. The coverage gap is not a confirmed code defect. Do not submit historical feedback drafts.

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-platform-daemons/pull/946
Reviewed HEAD: `e89185031f1f169d8bf9725fe18f545ae2529856`
Report: https://github.com/yxieca/sonic-review-reports/pull/82

## Request changes with comments

The unresolved failed-read discussion already explains the main concern: https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485067. In `sonic-xcvrd/xcvrd/cpo/cpo_dom_mgr.py::_collect_and_publish_temperature` (lines394–413), a `None` read suppresses publication, preserving an old numeric temperature. The existing temperature-table consumer maps the string `None` to read failure but does not check row age. Please publish the cached failed read through the existing serializer for each affected sharing-group interface, preserving one read per device/pass, and change `test_none_temperature_read_is_skipped` to verify the failed value. A good-read → failed-read → recovery serialization test would protect this contract. This source concern remains unresolved; this is a reference to the existing discussion, not a new independent finding.

Nonblocking follow-ups are already discussed for unsupported-method handling and daemon wiring: https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485083 and https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485101. Please consider documenting the thermal/failure contract and checking conditional unsupported-sentinel and inherited dynamic-remap behavior separately. No current deployed vendor outage or hardware qualification is claimed.

Static source review only; no reviewer tests, native imports, installed-image, hardware or CI retry execution. Proposed CPO consumer reach is not released-image qualification. Reviewed HEAD: `e89185031f1f169d8bf9725fe18f545ae2529856`. Full report: https://github.com/yxieca/sonic-review-reports/pull/82

## Comment as questions

Could you address or clarify the existing failed-read thread https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485067 before this new temperature publisher is accepted? `_collect_and_publish_temperature` retains an old numeric row when the module returns `None`, while the reached numeric consumer checks only the `None` string, not row age. Would publishing the cached failed read through the shared serializer, with good → failure → recovery coverage for all sharing siblings, preserve the intended contract?

The unsupported-method and enabled daemon-wiring questions are already at https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485083 and https://github.com/sonic-net/sonic-platform-daemons/pull/946#discussion_r4722485101; these are nonblocking compatibility/test notes, not claims of a current deployed outage. Can the HLD or description also specify thermal failure/unsupported-value semantics?

Static source review only; no reviewer tests, native imports, installed-image, hardware or CI retry execution. Proposed CPO consumer reach is not released-image qualification. Reviewed HEAD: `e89185031f1f169d8bf9725fe18f545ae2529856`. Full report: https://github.com/yxieca/sonic-review-reports/pull/82

</details>
