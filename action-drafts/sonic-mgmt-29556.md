# Archived source review — target MERGED

<!-- terminal-archive-report101-20261204 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29556 · Report: https://github.com/yxieca/sonic-review-reports/pull/101

The target merged at `2026-12-05T02:18:23Z` with merge commit `84bbff235486d0abe68b041bea978f165dba6f64` and terminal target HEAD `96f3356d643e1dd16f95368b862fa97a4ca15ec0`. No assistant-submitted target approval is established by the retained provenance receipts. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Optional duplicate diagnostic formatting note remains historical; target merge does not demonstrate a correction. |
| N2 | Optional standalone TC 6a inactive-bank recovery note remains historical; no new native or hardware qualification claimed. |
| Coverage | Completed two independent general passes, separate SME and coordinator grounding preserved for the unchanged terminal target head; no fresh review or tests run during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Action Drafts — sonic-mgmt #29556

- **Target PR:** https://github.com/sonic-net/sonic-mgmt/pull/29556
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/101
- **Reviewed HEAD:** `96f3356d643e1dd16f95368b862fa97a4ca15ec0`
- **Source Recommendation:** APPROVE (0 blocking findings; 2 optional non-blocking notes `N1`–`N2`)

---

## Approve with comment (`#approve`)

```markdown
Source review of `96f3356d` looks good — approving.

- `verify_firmware_state()` (`tests/transceiver/cdb_firmware_upgrade/firmware_operations.py:185-194`) cleanly widens `expected_inactive` to accept a tuple while preserving existing single-value callers and failure text.
- `_download_invalid_binary_op()` (`firmware_operations.py:623-637`) correctly accepts either the prior inactive bank version or `N/A` for TC 6a (`expect_inactive_invalid=False`), keeps TC 6b requiring `N/A`, and ignores the module's cleanup abort reply while still failing on `cleanup_err` (script execution error or `NO_CDB`).
- Test docstring (`test_firmware_download.py:104`) and test plan (`cdb_firmware_upgrade_test_plan.md:284,365`) match the updated behavior.

Optional non-blocking notes (no action required to merge):
1. `firmware_operations.py:193`: if `before_banks.get(FW_INACTIVE)` is already `"N/A"`, `allowed_inactive` is `("N/A", "N/A")` and formats as `!= expected N/A or N/A` on mismatch; deduplicating (e.g. `dict.fromkeys(allowed_inactive)`) avoids the cosmetic duplicate.
2. `firmware_operations.py:642-647`: now that TC 6a permits an `"N/A"` inactive bank, note that unlike TC 6b it does not restore a valid image in `finally:` (fine in full suite order / module teardown, though a standalone TC 6a run can leave the inactive bank `"N/A"`).

Review report: https://github.com/yxieca/sonic-review-reports/pull/101 (reviewed HEAD `96f3356d643e`; static source review, no hardware tests executed by reviewer).
```

---

## Comment without approval (`#comment`)

```markdown
Source review of `96f3356d` found no blocking issues.

- `verify_firmware_state()` (`tests/transceiver/cdb_firmware_upgrade/firmware_operations.py:185-194`) safely accepts a tuple for `expected_inactive` without changing single-value callers.
- `_download_invalid_binary_op()` (`firmware_operations.py:623-637`) properly allows unchanged or `N/A` inactive bank for TC 6a while keeping TC 6b strict, and ignores `cleanup_status` while preserving `cleanup_err` failures.
- Docstring and test plan updates match the implementation.

Optional non-blocking notes:
1. `firmware_operations.py:193`: if `before_banks.get(FW_INACTIVE)` is already `"N/A"`, the failure message formats as `!= expected N/A or N/A`; deduplicating `allowed_inactive` avoids this cosmetic repetition.
2. `firmware_operations.py:642-647`: unlike TC 6b, TC 6a does not restore a valid inactive-bank image in `finally:`, so a standalone TC 6a run on a module that invalidates the inactive bank at Complete Firmware Download will leave that bank `"N/A"` until module teardown.

Review report: https://github.com/yxieca/sonic-review-reports/pull/101 (reviewed HEAD `96f3356d643e`; static source review, no hardware tests executed by reviewer).
```
