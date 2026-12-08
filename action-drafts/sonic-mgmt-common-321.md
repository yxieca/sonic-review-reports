# Feedback drafts — sonic-mgmt-common #321

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-mgmt-common-321-20261208
Reviewed HEAD: `1d7a3f98445a2fca6495641ec09fd7a700d1eb68`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Static source review at `1d7a3f98445a2fca6495641ec09fd7a700d1eb68` found no introduced blocking defect. The queue result requires the reused native Bazel workflow to succeed on merge groups, while ordinary PR Bazel remains optional; the existing schema, transformer, downstream consumer and exact-TAR evidence chain are preserved. Azure explicitly routes master queue refs to an agentless acknowledgement. The documented administrator ruleset/check/app setup and first combined-SHA queue pilot remain deployment prerequisites rather than validation performed here. No settings change, CI retry or merge operation is requested.

Optional documentation nit, not an approval condition: in `README.bazel.md`’s new Merge queue CI rollout checklist (https://github.com/sonic-net/sonic-mgmt-common/blob/1d7a3f98445a2fca6495641ec09fd7a700d1eb68/README.bazel.md#L143-L167), consider carrying over the PR description’s “Queue-ref ruleset prerequisite” for broad ruleset26246050: exclude temporary `refs/heads/gh-readonly-queue/master/**` refs from unrelated development/ref-lifecycle rulesets, or confirm sufficient queue-service bypass, while preserving master protections. Readers following only the README otherwise miss that already acknowledged activation check. No live ruleset change is requested by this review.

Reviewed HEAD: `1d7a3f98445a2fca6495641ec09fd7a700d1eb68`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-mgmt-common-321-20261208

## Approve with comment

Static source review at `1d7a3f98445a2fca6495641ec09fd7a700d1eb68` found no introduced blocking defect. The queue result requires the reused native Bazel workflow to succeed on merge groups, while ordinary PR Bazel remains optional; the existing schema, transformer, downstream consumer and exact-TAR evidence chain are preserved. Azure explicitly routes master queue refs to an agentless acknowledgement. The documented administrator ruleset/check/app setup and first combined-SHA queue pilot remain deployment prerequisites rather than validation performed here. No settings change, CI retry or merge operation is requested.

Optional documentation nit, not an approval condition: in `README.bazel.md`’s new Merge queue CI rollout checklist (https://github.com/sonic-net/sonic-mgmt-common/blob/1d7a3f98445a2fca6495641ec09fd7a700d1eb68/README.bazel.md#L143-L167), consider carrying over the PR description’s “Queue-ref ruleset prerequisite” for broad ruleset26246050: exclude temporary `refs/heads/gh-readonly-queue/master/**` refs from unrelated development/ref-lifecycle rulesets, or confirm sufficient queue-service bypass, while preserving master protections. Readers following only the README otherwise miss that already acknowledged activation check. No live ruleset change is requested by this review.

Reviewed HEAD: `1d7a3f98445a2fca6495641ec09fd7a700d1eb68`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-mgmt-common-321-20261208

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
