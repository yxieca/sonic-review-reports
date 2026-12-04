# Archived source review — target MERGED

<!-- terminal-archive-report88-20261204 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31174 · Report: https://github.com/yxieca/sonic-review-reports/pull/88

The target merged at `2026-12-03T22:00:36Z` with merge commit `d036f8a08d50fd3fc2a045330c4d5d7115a85067` and terminal target HEAD `e292764595e5b6b61a5fb5cd4df9ad499f512baa`. No assistant-submitted target approval is established by the retained provenance receipts. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Test-fixture correction credited; historical severity disagreement and original reasoning preserved, not a current blocking defect. |
| N1 | Optional oversized-installer/symlink/missing-input regression assertions remain nonblocking and unverified. |
| Coverage | Original completed independent panel and bounded correction preserved; canonical long-source evidence qualification remains incomplete. Empty externally submitted approval is not an assistant-submission receipt. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Current draft status — 2026-12-01

**Inactive: canonical long-source audit remains incomplete.** R1 is fixed in inspected current source; no current blocker was found in the bounded correction. N1 oversized-installer/symlink/missing-input assertions are optional. The prior request-changes/questions drafts below are superseded and must not be submitted. No target feedback or approval was submitted.

Reviewed target HEAD `e292764595e5b6b61a5fb5cd4df9ad499f512baa`; BASE `9ae0e03c883babf3929ce471d3647b69bd2c3ea1`.
Report: https://github.com/yxieca/sonic-review-reports/pull/88
Formatted report: https://github.com/yxieca/sonic-review-reports/blob/review/sonic-buildimage-31174/reports/sonic-buildimage/31174.md

Static source review is distinct from oversized filesystem population, exact-head source-to-image provenance and BIOS/UEFI image qualification; those were not executed. External build/12-of-13-plan/t1-lag claims remain attributed, not automatic blockers. The existing target fixture concern is not repeated.

<details><summary>Historical drafts — inactive and superseded</summary>

<!-- report88-external-evidence-7330385118 -->

**Historical drafts — inactive.**

**Needs Report Update — additional external evidence, current coverage unchanged.** At unchanged target revision `e292764595e5b6b61a5fb5cd4df9ad499f512baa`, an external approval and the qualified-approval bot now report 2/2 changed files covered (https://github.com/sonic-net/sonic-buildimage/pull/31174#pullrequestreview-6142306184; https://github.com/sonic-net/sonic-buildimage/pull/31174#issuecomment-7329847204). These are external approval receipts, not an assistant-submitted approval or completed independent source reconciliation. An external merge-risk assessment (https://github.com/sonic-net/sonic-buildimage/pull/31174#issuecomment-7330385118) reports head-attached successful builds and 12/13 impacted plans complete at its cutoff, with the t1-lag retry unfinished. It identifies missing direct oversized-installer/symlink allocation assertions and an incomplete immutable source-to-image chain. These are attributed external evidence and qualification requests, not reviewer-reproduced test results or confirmed new code blockers. The existing current-source and R1 severity reconciliation remains pending; historical feedback must not be submitted.

<!-- changed-target-e292764595e5b6b61a5fb5cd4df9ad499f512baa -->

**Historical drafts — inactive pending current-source and severity reconciliation.**

**Needs Report Update — changed target and finding-severity reconciliation.** Target advanced from reviewed `51f1d57716b3f01f9b9a2f70fab157730233393b` to `e292764595e5b6b61a5fb5cd4df9ad499f512baa`. Current-source reconciliation is unfinished. The prior fixture finding is historical, not a confirmed blocker at the new head. The reader also questions whether prior R1 should block: https://github.com/yxieca/sonic-review-reports/pull/88#issuecomment-7295916035. No target review or comment is authorized by that question.

# Human-operated target feedback drafts

No feedback has been submitted. Recheck target revision/replies and use the existing thread when appropriate.

## request-changes

Please fix the existing shell-flow test fixture before accepting this change.

The new `stat` in `scripts/build_kvm_image.sh:45` requires a real installer. In `tools/ci/build_dashboard/test_image_timing.py::test_real_bios_uefi_shell_flow_and_boot_or_compression_failure` (lines375-425), `OUTPUT_ONIE_IMAGE=installer.bin` is never created in the fresh temporary directory. The test stubs `cp`, `fallocate` and `mkfs.ext2`, not `stat`, so the new call exits under bash-e before BIOS/UEFI boot or compression. Normal/broken-timing return1 instead of0, compression-failure returns1 instead of43, and the boot-failure case can pass for the wrong reason. The existing exact-head CI run46529775118 confirms three assertion failures.

Create a small real `installer.bin` fixture before the invocation loop, for example `(self.cwd / "installer.bin").write_bytes(b"installer")`; retain the real production measurement. This corroborates the existing thread, not a new independent issue: https://github.com/sonic-net/sonic-buildimage/pull/31174#discussion_r4746573716 . Prefer replying there rather than duplicating it.

Static source review and existing CI log inspection only; no reviewer execution. Full large-installer population/BIOS/UEFI build qualification remains pending. Reviewed HEAD: `51f1d57716b3f01f9b9a2f70fab157730233393b`. Report: https://github.com/yxieca/sonic-review-reports/pull/88

## questions

Could the existing shell-flow test create a real installer fixture before its invocation loop?

The new `stat` in `scripts/build_kvm_image.sh:45` requires a real installer. In `tools/ci/build_dashboard/test_image_timing.py::test_real_bios_uefi_shell_flow_and_boot_or_compression_failure` (lines375-425), `OUTPUT_ONIE_IMAGE=installer.bin` is never created in the fresh temporary directory. The test stubs `cp`, `fallocate` and `mkfs.ext2`, not `stat`, so the new call exits under bash-e before BIOS/UEFI boot or compression. Normal/broken-timing return1 instead of0, compression-failure returns1 instead of43, and the boot-failure case can pass for the wrong reason. The existing exact-head CI run46529775118 confirms three assertion failures.

Create a small real `installer.bin` fixture before the invocation loop, for example `(self.cwd / "installer.bin").write_bytes(b"installer")`; retain the real production measurement. This corroborates the existing thread, not a new independent issue: https://github.com/sonic-net/sonic-buildimage/pull/31174#discussion_r4746573716 . Prefer replying there rather than duplicating it.

Static source review and existing CI log inspection only; no reviewer execution. Full large-installer population/BIOS/UEFI build qualification remains pending. Reviewed HEAD: `51f1d57716b3f01f9b9a2f70fab157730233393b`. Report: https://github.com/yxieca/sonic-review-reports/pull/88

</details>
