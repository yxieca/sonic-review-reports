<!-- late-risk-7544206437 -->
## Completed external merge-risk assessment — 2026-12-09

**Waiting External Review.** [Current-head external assessment](https://github.com/sonic-net/sonic-mgmt-common/pull/321#issuecomment-7544206437) is now complete, superseding the earlier submission-only description below. The external assessment is **medium risk / high confidence**, explicitly recommending **validation before merge**. It reports no observed real merge-group run or deployed ruleset evaluation and calls for combined-SHA failure/cancel/skip/missing behavior, required app bindings, timeout and queue-ref checks. The attributed before-merge recommendation remains an external gate; green ordinary-PR checks and source approval are not that validation. No target feedback, settings change, test, CI retry or merge was performed. Original source findings, their nonblocking/fixed dispositions and validation limits remain unchanged.

<!-- current-external-gates-128-20261208-2330 -->
## Current external gate evidence — 2026-12-09

**Waiting External Review.** Current-head [qualified-approval coverage](https://github.com/sonic-net/sonic-mgmt-common/pull/321#issuecomment-7543986642) is **4/4 complete**; no missing mapped approval is asserted. [External merge-risk assessment request](https://github.com/sonic-net/sonic-mgmt-common/pull/321#issuecomment-7544095664) is a submission receipt only, not a completed risk verdict or merge permission. Existing administrator activation, reporter trust/app and first-live-queue qualification limits remain separate; no settings, tests or target merge were performed.

<!-- decision-sync-7542773821 -->
## Current source decision — 2026-12-09

Source **APPROVED** at `1d7a3f98445a2fca6495641ec09fd7a700d1eb68`: [verified target review](https://github.com/sonic-net/sonic-mgmt-common/pull/321#pullrequestreview-6255937042). Workflow: **Waiting External Review**. Documented administrator activation, reporter trust/app bindings and first combined-SHA queue qualification remain separate prerequisites; no live rollout is certified.

The prior complete independent source coverage and all validation limits are retained; no new tests, CI retries, settings changes or target merge were performed. Earlier recommendations and unsubmitted-feedback statements below are explicitly historical and superseded only by the decision above. Do not duplicate the submitted review.

## Historical submitted drafts — do not repeat

# Feedback drafts — sonic-mgmt-common #321

Report: https://github.com/yxieca/sonic-review-reports/pull/128
Reviewed HEAD: `1d7a3f98445a2fca6495641ec09fd7a700d1eb68`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Static source review at `1d7a3f98445a2fca6495641ec09fd7a700d1eb68` found no introduced blocking defect. The queue result requires the reused native Bazel workflow to succeed on merge groups, while ordinary PR Bazel remains optional; the existing schema, transformer, downstream consumer and exact-TAR evidence chain are preserved. Azure explicitly routes master queue refs to an agentless acknowledgement. The documented administrator ruleset/check/app setup and first combined-SHA queue pilot remain deployment prerequisites rather than validation performed here. No settings change, CI retry or merge operation is requested.

Optional documentation nit, not an approval condition: in `README.bazel.md`’s new Merge queue CI rollout checklist (https://github.com/sonic-net/sonic-mgmt-common/blob/1d7a3f98445a2fca6495641ec09fd7a700d1eb68/README.bazel.md#L143-L167), consider carrying over the PR description’s “Queue-ref ruleset prerequisite” for broad ruleset26246050: exclude temporary `refs/heads/gh-readonly-queue/master/**` refs from unrelated development/ref-lifecycle rulesets, or confirm sufficient queue-service bypass, while preserving master protections. Readers following only the README otherwise miss that already acknowledged activation check. No live ruleset change is requested by this review.

Reviewed HEAD: `1d7a3f98445a2fca6495641ec09fd7a700d1eb68`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/128

## Approve with comment

Static source review at `1d7a3f98445a2fca6495641ec09fd7a700d1eb68` found no introduced blocking defect. The queue result requires the reused native Bazel workflow to succeed on merge groups, while ordinary PR Bazel remains optional; the existing schema, transformer, downstream consumer and exact-TAR evidence chain are preserved. Azure explicitly routes master queue refs to an agentless acknowledgement. The documented administrator ruleset/check/app setup and first combined-SHA queue pilot remain deployment prerequisites rather than validation performed here. No settings change, CI retry or merge operation is requested.

Optional documentation nit, not an approval condition: in `README.bazel.md`’s new Merge queue CI rollout checklist (https://github.com/sonic-net/sonic-mgmt-common/blob/1d7a3f98445a2fca6495641ec09fd7a700d1eb68/README.bazel.md#L143-L167), consider carrying over the PR description’s “Queue-ref ruleset prerequisite” for broad ruleset26246050: exclude temporary `refs/heads/gh-readonly-queue/master/**` refs from unrelated development/ref-lifecycle rulesets, or confirm sufficient queue-service bypass, while preserving master protections. Readers following only the README otherwise miss that already acknowledged activation check. No live ruleset change is requested by this review.

Reviewed HEAD: `1d7a3f98445a2fca6495641ec09fd7a700d1eb68`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/128

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
