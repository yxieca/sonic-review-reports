# Archived source review — target MERGED

<!-- terminal-archive-report107-20261207 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30335 · Report: https://github.com/yxieca/sonic-review-reports/pull/107

Target merged at `2026-12-08T00:44:47Z` with merge commit `a5805b16bacea5f73c304cbf287c242186d544b2` and unchanged covered terminal HEAD `b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1`. No assistant-submitted formal target approval is established in the inspected target reviews; no new target feedback, approval or merge was performed during archival. Existing question-only feedback, if any, remains distinct from approval.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Resolved in the previously reviewed source by the chain-wide nonblocking lock covering assertion/programming/restoration. Credit remains with the author correction and retained independent source verification, not the merge itself. [Original question](https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6703721570); [author correction](https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6933696297). |
| N1 | Optional binary-distribution notice question remains unverified at artifact level; target merge does not prove a packaging correction or establish a licensing violation. |
| Q1 | Future configured-update return-contract note remains inactive for shipped empty CPLD mappings, not a current blocker. |

Original coverage, static-source and hardware/release limitations and attributed evidence remain preserved below. Merge retires actionable follow-up; it does not prove optional findings fixed or physical/crash/release qualification complete. Temporary action pages are retired. Earlier readiness statements, reading links and drafts below are historical, not current submission instructions. No tests, builds, CI retries or target operations were performed during archival.

## Historical drafts — not actionable

# Human-operated comment drafts

Target: https://github.com/sonic-net/sonic-buildimage/pull/30335
Reviewed HEAD: `b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1`
Report: https://github.com/yxieca/sonic-review-reports/pull/107

Comment-only source reconciliation. No approval or Changes Requested verdict is offered by these drafts. Existing R1 question is answered; do not repost it. Recheck target freshness.

## Comment acknowledging the correction

Thanks for the chain-wide lock correction. In `ComponentCPLD._run_ispvme`, the common nonblocking lock is acquired before `_burn_vme` and held through gate restoration, so a rejected contender cannot deassert the shared gate while the owner is programming. The overlap/public-error regression cases are present in `platform/aspeed/sonic-platform-modules-nvidia-bmc/ast2700/tests/test_component.py`. This resolves the live-holder gate-ownership concern raised in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6703721570 and answered in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6933696297; this comment is not a repeat request for that fix.

This is a source-only acknowledgment, not a formal approval or hardware/crash-recovery certification. No tests, firmware operations, builds or CI retries were performed in the current reconciliation. The author-listed activation, invalid-image and known-bad-image recovery qualifications remain separate.

Reviewed HEAD: `b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1`. Report: https://github.com/yxieca/sonic-review-reports/pull/107

## Optional packaging question without verdict

Thanks for the chain-wide lock correction. In `ComponentCPLD._run_ispvme`, the common nonblocking lock is acquired before `_burn_vme` and held through gate restoration, so a rejected contender cannot deassert the shared gate while the owner is programming. The overlap/public-error regression cases are present in `platform/aspeed/sonic-platform-modules-nvidia-bmc/ast2700/tests/test_component.py`. This resolves the live-holder gate-ownership concern raised in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6703721570 and answered in https://github.com/sonic-net/sonic-buildimage/pull/30335#issuecomment-6933696297; this comment is not a repeat request for that fix.

This is a source-only acknowledgment, not a formal approval or hardware/crash-recovery certification. No tests, firmware operations, builds or CI retries were performed in the current reconciliation. The author-listed activation, invalid-image and known-bad-image recovery qualifications remain separate.

Reviewed HEAD: `b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1`. Report: https://github.com/yxieca/sonic-review-reports/pull/107

Optional packaging question, not a blocker: for the ispvme package built by https://github.com/sonic-net/sonic-buildimage/blob/b7d6c29a065f9b19635231ddb2a7c8f1fdf4fcb1/platform/aspeed/ispvme/Makefile#L1-L41 and the new Debian metadata, where is the upstream binary-redistribution notice included in the shipped distribution? If it is not already provided elsewhere, could the appropriate Debian copyright/documentation entry make that explicit? No built package was inspected, so this is not an assertion of a licensing violation.
