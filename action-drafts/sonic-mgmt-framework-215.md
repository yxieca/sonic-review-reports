# Current feedback drafts — sonic-mgmt-framework #215

Report: https://github.com/yxieca/sonic-review-reports/pull/129
Reviewed HEAD: `75b6523859a693ded5a32fb8ed716423cf250e30`

Freshness warning: recheck the target head and report before submission. The previous decision is not replayed at this revision. Do not repeat historical N1 feedback.

## Comment without approval

Static source review at `75b6523859a693ded5a32fb8ed716423cf250e30` supports carrying forward the previous source assessment after rebase: the five introduced file patches and all16 retained source snapshots are unchanged. The merge-group result still requires successful execution of the reused native Bazel workflow, while Azure acknowledges queue refs without legacy builds and Semgrep deliberately skips queue-event scanning. No newly introduced blocking defect was found in the bounded rebase review. This is retained two-general/separate-SME coverage plus an independent rebase cross-check, not a new full panel or test run.

The previous documentation feedback is already posted and is not repeated here. This follow-up requests no additional author correction. Existing required checks, qualifying approval and administrator activation/first-combined-SHA qualification remain separate gates; no live deployment is certified.

Reviewed HEAD: `75b6523859a693ded5a32fb8ed716423cf250e30`. Static review only: no reviewer-executed tests, native imports/builds/services, hardware actions or CI retries. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/129. Existing source review receipt (original body names old head; live API attaches the same review ID to this head; no new submission): https://github.com/sonic-net/sonic-mgmt-framework/pull/215#pullrequestreview-6255942326.

## Approve with comment

Static source review at `75b6523859a693ded5a32fb8ed716423cf250e30` supports carrying forward the previous source assessment after rebase: the five introduced file patches and all16 retained source snapshots are unchanged. The merge-group result still requires successful execution of the reused native Bazel workflow, while Azure acknowledges queue refs without legacy builds and Semgrep deliberately skips queue-event scanning. No newly introduced blocking defect was found in the bounded rebase review. This is retained two-general/separate-SME coverage plus an independent rebase cross-check, not a new full panel or test run.

The previous documentation feedback is already posted and is not repeated here. This follow-up requests no additional author correction. Existing required checks, qualifying approval and administrator activation/first-combined-SHA qualification remain separate gates; no live deployment is certified.

Reviewed HEAD: `75b6523859a693ded5a32fb8ed716423cf250e30`. Static review only: no reviewer-executed tests, native imports/builds/services, hardware actions or CI retries. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/129. Existing source review receipt (original body names old head; live API attaches the same review ID to this head; no new submission): https://github.com/sonic-net/sonic-mgmt-framework/pull/215#pullrequestreview-6255942326.

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.

## Preserved historical submitted drafts — not actionable

<!-- current-external-gates-129-20261208-2330 -->
## Current external gate evidence — 2026-12-09

**Waiting External Review.** Current-head [qualified-approval coverage](https://github.com/sonic-net/sonic-mgmt-framework/pull/215#issuecomment-7543988069) is **0/5**; mapped/CODEOWNER approval coverage remains outstanding despite the source approval. Existing administrator activation, reporter trust/app and first-live-queue qualification limits remain separate; no settings, tests or target merge were performed.

<!-- decision-sync-7542777657 -->
## Current source decision — 2026-12-09

Source **APPROVED** at `18be8a668552b63b47c4d9a111570cfdc6f0bf95`: [verified target review](https://github.com/sonic-net/sonic-mgmt-framework/pull/215#pullrequestreview-6255942326). Workflow: **Waiting External Review**. Documented administrator activation, reporter trust/app bindings and first combined-SHA queue qualification remain separate prerequisites; no live rollout is certified.

The prior complete independent source coverage and all validation limits are retained; no new tests, CI retries, settings changes or target merge were performed. Earlier recommendations and unsubmitted-feedback statements below are explicitly historical and superseded only by the decision above. Do not duplicate the submitted review.

## Historical submitted drafts — do not repeat

# Feedback drafts — sonic-mgmt-framework #215

Report: https://github.com/yxieca/sonic-review-reports/pull/129
Reviewed HEAD: `18be8a668552b63b47c4d9a111570cfdc6f0bf95`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Static source review at `18be8a668552b63b47c4d9a111570cfdc6f0bf95` found no introduced blocking defect. The merge-group result requires the reused native Bazel workflow to succeed, preserving existing source/test/consumer/runtime/debugger/TAR checks. Azure maps the queue companion-repository ref to master and acknowledges queue refs without legacy builds; Semgrep is intentionally skipped on queue events, not claimed executed. Administrator setup and a first combined-SHA queue pilot remain separate deployment prerequisites.

Optional documentation nit, not an approval condition: the new `README.md` Merge queue CI rollout section (https://github.com/sonic-net/sonic-mgmt-framework/blob/18be8a668552b63b47c4d9a111570cfdc6f0bf95/README.md#L96-L129) omits the PR description’s “Queue-ref ruleset prerequisite” for broad ruleset27604305. Consider carrying over the exclusion of temporary `refs/heads/gh-readonly-queue/master/**` refs from unrelated development/ref-lifecycle rulesets, or confirmation of sufficient queue-service bypass, while preserving master PR protections. Readers following only the README otherwise miss that already acknowledged activation check. No live settings change or merge action is requested by this review.

Reviewed HEAD: `18be8a668552b63b47c4d9a111570cfdc6f0bf95`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/129

## Approve with comment

Static source review at `18be8a668552b63b47c4d9a111570cfdc6f0bf95` found no introduced blocking defect. The merge-group result requires the reused native Bazel workflow to succeed, preserving existing source/test/consumer/runtime/debugger/TAR checks. Azure maps the queue companion-repository ref to master and acknowledges queue refs without legacy builds; Semgrep is intentionally skipped on queue events, not claimed executed. Administrator setup and a first combined-SHA queue pilot remain separate deployment prerequisites.

Optional documentation nit, not an approval condition: the new `README.md` Merge queue CI rollout section (https://github.com/sonic-net/sonic-mgmt-framework/blob/18be8a668552b63b47c4d9a111570cfdc6f0bf95/README.md#L96-L129) omits the PR description’s “Queue-ref ruleset prerequisite” for broad ruleset27604305. Consider carrying over the exclusion of temporary `refs/heads/gh-readonly-queue/master/**` refs from unrelated development/ref-lifecycle rulesets, or confirmation of sufficient queue-service bypass, while preserving master PR protections. Readers following only the README otherwise miss that already acknowledged activation check. No live settings change or merge action is requested by this review.

Reviewed HEAD: `18be8a668552b63b47c4d9a111570cfdc6f0bf95`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/129

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
