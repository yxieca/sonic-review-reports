# Human-operated comment drafts

Target: https://github.com/sonic-net/sonic-buildimage/pull/30335
Reviewed HEAD: `b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1`
Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-buildimage-30335

Comment-only source reconciliation. No approval or Changes Requested verdict is offered by these drafts. Existing R1 question is answered; do not repost it. Recheck target freshness.

## Comment acknowledging the correction

Thanks for the chain-wide lock correction. In `ComponentCPLD._run_ispvme`, the common nonblocking lock is acquired before `_burn_vme` and held through gate restoration, so a rejected contender cannot deassert the shared gate while the owner is programming. The overlap/public-error regression cases are present in `platform/aspeed/sonic-platform-modules-nvidia-bmc/ast2700/tests/test_component.py`. This resolves the live-holder gate-ownership concern raised in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6703721570 and answered in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6933696297; this comment is not a repeat request for that fix.

This is a source-only acknowledgment, not a formal approval or hardware/crash-recovery certification. No tests, firmware operations, builds or CI retries were performed in the current reconciliation. The author-listed activation, invalid-image and known-bad-image recovery qualifications remain separate.

Reviewed HEAD: `b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1`. Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-buildimage-30335

## Optional packaging question without verdict

Thanks for the chain-wide lock correction. In `ComponentCPLD._run_ispvme`, the common nonblocking lock is acquired before `_burn_vme` and held through gate restoration, so a rejected contender cannot deassert the shared gate while the owner is programming. The overlap/public-error regression cases are present in `platform/aspeed/sonic-platform-modules-nvidia-bmc/ast2700/tests/test_component.py`. This resolves the live-holder gate-ownership concern raised in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6703721570 and answered in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6933696297; this comment is not a repeat request for that fix.

This is a source-only acknowledgment, not a formal approval or hardware/crash-recovery certification. No tests, firmware operations, builds or CI retries were performed in the current reconciliation. The author-listed activation, invalid-image and known-bad-image recovery qualifications remain separate.

Reviewed HEAD: `b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1`. Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-buildimage-30335

Optional packaging question, not a blocker: for the ispvme package built by https://github.com/sonic-net/sonic-buildimage/blob/b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1/platform/aspeed/ispvme/Makefile#L1-L41 and the new Debian metadata, where is the upstream binary-redistribution notice included in the shipped distribution? If it is not already provided elsewhere, could the appropriate Debian copyright/documentation entry make that explicit? No built package was inspected, so this is not an assertion of a licensing violation.
