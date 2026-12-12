<!-- current-external-gates-138-20261208-2330 -->
## Current external gate evidence — 2026-12-09

**Waiting External Review.** Current-head [qualified-approval coverage](https://github.com/sonic-net/sonic-wpa-supplicant/pull/154#issuecomment-7544051071) is **0/8**; mapped/CODEOWNER approval coverage remains outstanding despite the source approval. Existing administrator activation, reporter trust/app and first-live-queue qualification limits remain separate; no settings, tests or target merge were performed.

<!-- decision-sync-7542828840 -->
## Current source decision — 2026-12-09

Source **APPROVED** at `a0429ee8f9a34b0ae748e8bfcfbbe54c8c9bbbdf`: [verified target review](https://github.com/sonic-net/sonic-wpa-supplicant/pull/154#pullrequestreview-6255987068). Workflow: **Waiting External Review**. Documented administrator activation, reporter trust/app bindings and first combined-SHA queue qualification remain separate prerequisites; no live rollout is certified.

The prior complete independent source coverage and all validation limits are retained; no new tests, CI retries, settings changes or target merge were performed. Earlier recommendations and unsubmitted-feedback statements below are explicitly historical and superseded only by the decision above. Do not duplicate the submitted review.

## Historical submitted drafts — do not repeat

# Feedback drafts — sonic-wpa-supplicant #154

Report: https://github.com/yxieca/sonic-review-reports/pull/138
Reviewed HEAD: `a0429ee8f9a34b0ae748e8bfcfbbe54c8c9bbbdf`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

No introduced blocker was identified in the changed WPA source and inspected consumer contract. One nonblocking scope clarification: MODULE.bazel:12 and tools/bazel/validate.py:122–127 change Common from 0.0.8-2a4ddd07 to 0.0.9-3caa533c plus its expected archive digest, while the description calls the PR CI-configuration-only. Please mention that refresh and its rationale. The unchanged src/drivers/sonic_operators.cpp:143 already uses the authenticated five-argument DBConnector constructor supplied by the newly selected Common header, so this is not a request to undo the refresh. This review does not certify the full transitive Common/libyang implementation or native runtime behavior. Preserve existing required-check/app bindings and complete the documented combined-SHA queue pilot separately.

Reviewed HEAD: `a0429ee8f9a34b0ae748e8bfcfbbe54c8c9bbbdf`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/138

## Approve with comment

No introduced blocker was identified in the changed WPA source and inspected consumer contract. One nonblocking scope clarification: MODULE.bazel:12 and tools/bazel/validate.py:122–127 change Common from 0.0.8-2a4ddd07 to 0.0.9-3caa533c plus its expected archive digest, while the description calls the PR CI-configuration-only. Please mention that refresh and its rationale. The unchanged src/drivers/sonic_operators.cpp:143 already uses the authenticated five-argument DBConnector constructor supplied by the newly selected Common header, so this is not a request to undo the refresh. This review does not certify the full transitive Common/libyang implementation or native runtime behavior. Preserve existing required-check/app bindings and complete the documented combined-SHA queue pilot separately.

Reviewed HEAD: `a0429ee8f9a34b0ae748e8bfcfbbe54c8c9bbbdf`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/138

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
