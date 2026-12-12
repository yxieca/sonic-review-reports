<!-- decision7523110852-receipt -->

## Current target submission status — 2026-12-08

The prepared source approval was submitted once at `2497971960ed1f4aa9f246536167b92039ab1cdc`: [verified target approval](https://github.com/sonic-net/sonic-dash-ha/pull/258#pullrequestreview-6244586807). **Waiting External Review.** Latest repository bot reports 0/4 changed files with qualified approval at the covered head: https://github.com/sonic-net/sonic-dash-ha/pull/258#issuecomment-7523215630 . Our source approval is verified; mapped/CODEOWNER approval remains required. Required CI is green; no merge is authorized. Optional source notes remain nonblocking. Earlier source/publication gate statements below are historical snapshots, not instructions to repeat feedback. No target merge was performed.


**Historical prepared draft — approval already submitted; do not repeat it.**

# Feedback drafts — sonic-dash-ha #258

Report: https://github.com/yxieca/sonic-review-reports/pull/118
Reviewed HEAD: `2497971960ed1f4aa9f246536167b92039ab1cdc`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Source review found no confirmed introduced blocker in the Bazel-only merge-queue changes. One optional documentation follow-up, not an approval condition: README.md:90–110 (https://github.com/sonic-net/sonic-dash-ha/blob/2497971960ed1f4aa9f246536167b92039ab1cdc/README.md#L90-L110) omits the queue-ref ruleset prerequisite recorded separately in this PR description. When administrators follow README alone, they can miss the owner-reported interaction with broad development/ref-lifecycle rulesets. Please mirror the short conditional check there: inspect the applicable rulesets and exclude the exact queue-ref prefix or verify existing queue-service permission, preserving all master protections. This is documentation continuity, not a claim that current policy is blocked or permission to bypass protections. The existing Semgrep objection and author response were read, its thread is resolved, and current required-check output lists successful Azure and EasyCLA; no duplicate Semgrep change is requested. Actual combined-commit Bazel/Azure/EasyCLA behavior and the 120-minute budget still need the documented administrator rollout verification.

Reviewed HEAD: `2497971960ed1f4aa9f246536167b92039ab1cdc`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/118

## Approve with comment

Source review found no confirmed introduced blocker in the Bazel-only merge-queue changes. One optional documentation follow-up, not an approval condition: README.md:90–110 (https://github.com/sonic-net/sonic-dash-ha/blob/2497971960ed1f4aa9f246536167b92039ab1cdc/README.md#L90-L110) omits the queue-ref ruleset prerequisite recorded separately in this PR description. When administrators follow README alone, they can miss the owner-reported interaction with broad development/ref-lifecycle rulesets. Please mirror the short conditional check there: inspect the applicable rulesets and exclude the exact queue-ref prefix or verify existing queue-service permission, preserving all master protections. This is documentation continuity, not a claim that current policy is blocked or permission to bypass protections. The existing Semgrep objection and author response were read, its thread is resolved, and current required-check output lists successful Azure and EasyCLA; no duplicate Semgrep change is requested. Actual combined-commit Bazel/Azure/EasyCLA behavior and the 120-minute budget still need the documented administrator rollout verification.

Reviewed HEAD: `2497971960ed1f4aa9f246536167b92039ab1cdc`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/118

Approved from the inspected source perspective; deployment acceptance and repository merge authority remain separate.
