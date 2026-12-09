<!-- late-risk-7544206456 -->
## Completed external merge-risk assessment — 2026-12-09

**Waiting External Review.** [Current-head external assessment](https://github.com/sonic-net/sonic-linux-kernel/pull/683#issuecomment-7544206456) is now complete, superseding the earlier submission-only description below. The external assessment is **medium risk / high confidence**, explicitly recommending **validation before merge**. It reports no observed real merge-group run or deployed ruleset evaluation and calls for combined-SHA failure/cancel/skip/missing behavior, required app bindings, timeout and queue-ref checks. The attributed before-merge recommendation remains an external gate; green ordinary-PR checks and source approval are not that validation. No target feedback, settings change, test, CI retry or merge was performed. Original source findings, their nonblocking/fixed dispositions and validation limits remain unchanged.

<!-- current-external-gates-127-20261208-2330 -->
## Current external gate evidence — 2026-12-09

**Waiting External Review.** Current-head [qualified-approval coverage](https://github.com/sonic-net/sonic-linux-kernel/pull/683#issuecomment-7543984956) is **4/4 complete**; no missing mapped approval is asserted. [External merge-risk assessment request](https://github.com/sonic-net/sonic-linux-kernel/pull/683#issuecomment-7544095662) is a submission receipt only, not a completed risk verdict or merge permission. Existing administrator activation, reporter trust/app and first-live-queue qualification limits remain separate; no settings, tests or target merge were performed.

<!-- decision-sync-7542768536 -->
## Current source decision — 2026-12-09

Source **APPROVED** at `3eb5f41b1d100b8341f32fa2ebbe969a6d0ea187`: [verified target review](https://github.com/sonic-net/sonic-linux-kernel/pull/683#pullrequestreview-6255931980). Workflow: **Waiting External Review**. Documented administrator activation, reporter trust/app bindings and first combined-SHA queue qualification remain separate prerequisites; no live rollout is certified.

The prior complete independent source coverage and all validation limits are retained; no new tests, CI retries, settings changes or target merge were performed. Earlier recommendations and unsubmitted-feedback statements below are explicitly historical and superseded only by the decision above. Do not duplicate the submitted review.

## Historical submitted drafts — do not repeat

# Feedback drafts — sonic-linux-kernel #683

Report: https://github.com/yxieca/sonic-review-reports/pull/127
Reviewed HEAD: `3eb5f41b1d100b8341f32fa2ebbe969a6d0ea187`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Static source review at `3eb5f41b1d100b8341f32fa2ebbe969a6d0ea187` found no introduced blocking defect or grounded nit in the merge-queue integration. The reused Bazel workflow retains its existing unit/source/cache/install matrices and success aggregate; queue events require its success, ordinary PR Bazel stays optional, and Azure acknowledges queue refs without legacy builds. The documented administrator setup, required-check/app bindings, Azure/EasyCLA confirmation and first combined-SHA queue pilot remain deployment prerequisites rather than validation performed by this review. No repository setting or merge action is requested.

Reviewed HEAD: `3eb5f41b1d100b8341f32fa2ebbe969a6d0ea187`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/127

## Approve with comment

Static source review at `3eb5f41b1d100b8341f32fa2ebbe969a6d0ea187` found no introduced blocking defect or grounded nit in the merge-queue integration. The reused Bazel workflow retains its existing unit/source/cache/install matrices and success aggregate; queue events require its success, ordinary PR Bazel stays optional, and Azure acknowledges queue refs without legacy builds. The documented administrator setup, required-check/app bindings, Azure/EasyCLA confirmation and first combined-SHA queue pilot remain deployment prerequisites rather than validation performed by this review. No repository setting or merge action is requested.

Reviewed HEAD: `3eb5f41b1d100b8341f32fa2ebbe969a6d0ea187`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/127

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
