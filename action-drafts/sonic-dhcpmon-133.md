<!-- external-risk-20261208-2230 -->

## External rollout validation remains unqualified — 2026-12-09

The current-head external [merge-risk assessment](https://github.com/sonic-net/sonic-dhcpmon/pull/133#issuecomment-7541698693) requests validation before merge: a controlled live merge-queue entry, expected check-app/ruleset bindings, agentless Azure queue contexts, fail-closed behavior and timeout/cleanup verification. These are attributed external rollout requirements, not newly confirmed source defects or tests executed by this review. The verified prior source approval is preserved; green ordinary PR checks do not prove queue-path qualification. **Waiting External Review** replaces Ready to Merge until the responsible rollout owner supplies that evidence or explicitly resolves the external requirement. No duplicate approval, native execution, queue entry, CI retry or target merge is authorized or performed. Historical approval drafts are inactive; do not resubmit.

## Preserved report and draft history — not current submission instructions

<!-- decision7541405750-receipt -->

## Current target submission status — 2026-12-09

The prepared source approval was submitted once at `007812847e937d3149ace0819c42be9a2e773421`: [verified target approval](https://github.com/sonic-net/sonic-dhcpmon/pull/133#pullrequestreview-6254655883). **Ready to Merge.** Required checks and observed checks are green, current approval is verified and GitHub reports APPROVED / CLEAN; no unresolved review thread or source blocker was found. This is report metadata only, not merge authority. Optional source notes remain nonblocking. Earlier source/publication gate statements below are historical snapshots, not instructions to repeat feedback. No target merge was performed.


**Historical prepared draft — approval already submitted; do not repeat it.**

# Feedback drafts — sonic-dhcpmon #133

Report: https://github.com/yxieca/sonic-review-reports/pull/121
Reviewed HEAD: `007812847e937d3149ace0819c42be9a2e773421`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Source review found no confirmed introduced blocker or actionable nit in the merge-queue CI changes. The local reusable Bazel call retains the existing AMD64/ARM64 matrix; the independent queue result is designed to require reusable-call success, while ordinary PR Bazel remains optional. The Azure template intentionally acknowledges queue refs through agentless jobs while preserving ordinary architecture builds. Please retain the documented administrator rollout verification on an actual combined queue commit: check both Bazel architectures, existing required Azure acknowledgements and check/app mappings without removing existing protections. This is a known deployment qualification limit, not a new code defect. No native test, evaluator, import, build or CI retry was executed by this review.

Reviewed HEAD: `007812847e937d3149ace0819c42be9a2e773421`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/121

## Approve with comment

Source review found no confirmed introduced blocker or actionable nit in the merge-queue CI changes. The local reusable Bazel call retains the existing AMD64/ARM64 matrix; the independent queue result is designed to require reusable-call success, while ordinary PR Bazel remains optional. The Azure template intentionally acknowledges queue refs through agentless jobs while preserving ordinary architecture builds. Please retain the documented administrator rollout verification on an actual combined queue commit: check both Bazel architectures, existing required Azure acknowledgements and check/app mappings without removing existing protections. This is a known deployment qualification limit, not a new code defect. No native test, evaluator, import, build or CI retry was executed by this review.

Reviewed HEAD: `007812847e937d3149ace0819c42be9a2e773421`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/121

Approved from the inspected source perspective; deployment acceptance and repository merge authority remain separate.
