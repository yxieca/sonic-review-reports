# Feedback drafts — sonic-wpa-supplicant #154

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-wpa-supplicant-154
Reviewed HEAD: `a0429ee8f9a34b0ae748e8bfcfbbe54c8c9bbbdf`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

No introduced blocker was identified in the changed WPA source and inspected consumer contract. One nonblocking scope clarification: MODULE.bazel:12 and tools/bazel/validate.py:122–127 change Common from 0.0.8-2a4ddd07 to 0.0.9-3caa533c plus its expected archive digest, while the description calls the PR CI-configuration-only. Please mention that refresh and its rationale. The unchanged src/drivers/sonic_operators.cpp:143 already uses the authenticated five-argument DBConnector constructor supplied by the newly selected Common header, so this is not a request to undo the refresh. This review does not certify the full transitive Common/libyang implementation or native runtime behavior. Preserve existing required-check/app bindings and complete the documented combined-SHA queue pilot separately.

Reviewed HEAD: `a0429ee8f9a34b0ae748e8bfcfbbe54c8c9bbbdf`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-wpa-supplicant-154

## Approve with comment

No introduced blocker was identified in the changed WPA source and inspected consumer contract. One nonblocking scope clarification: MODULE.bazel:12 and tools/bazel/validate.py:122–127 change Common from 0.0.8-2a4ddd07 to 0.0.9-3caa533c plus its expected archive digest, while the description calls the PR CI-configuration-only. Please mention that refresh and its rationale. The unchanged src/drivers/sonic_operators.cpp:143 already uses the authenticated five-argument DBConnector constructor supplied by the newly selected Common header, so this is not a request to undo the refresh. This review does not certify the full transitive Common/libyang implementation or native runtime behavior. Preserve existing required-check/app bindings and complete the documented combined-SHA queue pilot separately.

Reviewed HEAD: `a0429ee8f9a34b0ae748e8bfcfbbe54c8c9bbbdf`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-wpa-supplicant-154

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
