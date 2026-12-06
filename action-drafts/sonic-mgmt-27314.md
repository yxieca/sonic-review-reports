# Archived source review — target MERGED

<!-- terminal-archive-report83-20261206 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/27314 · Report: https://github.com/yxieca/sonic-review-reports/pull/83

The target merged at `2026-12-06T23:24:19Z` with merge commit `69deddc916cf0eeca6ffc0065b34b3a51b4c24c3` and terminal target HEAD `ebb550e227428d2c3e9c8b52d485243a87ce4fea`. No assistant-submitted target approval is established by the retained provenance receipts. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| Q1 | Missing-field CLI output and SONiC-only applicability clarification retained as nonblocking history; merge does not prove clarification. |
| Q2 | Missing Revision fallback clarification retained as nonblocking history. |
| Q3 | Role-specific no-BMC expectation retained as nonblocking history. |
| Coverage | Completed three independent general source passes, separate SME and coordinator grounding preserved at unchanged terminal target head; no fresh review/tests during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Human-operated comment drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/27314
Reviewed HEAD: `ebb550e227428d2c3e9c8b52d485243a87ce4fea`
Report: https://github.com/yxieca/sonic-review-reports/pull/83

## Comment with nonblocking notes

The current plan at `ebb550e227428d2c3e9c8b52d485243a87ce4fea` incorporates the earlier selector and Revision-oracle corrections: TC1 follows per-HwSKU `bmc_os.json` with fallback cases and all-exit restoration, and TC2 compares the complete API EEPROM data with BMC Redis while limiting CLI comparison to displayed fields. No blocking plan defect was established. The author’s correction is already documented at https://github.com/sonic-net/sonic-mgmt/pull/27314#issuecomment-6732427720; this is not a repeat of that historical change request.

**Nonblocking precision:** In `docs/testplan/bmc/sonic-bmc/BMC-Use-Redis-protocol-instead-of-Redfish.md`, TC2 (lines85–113) should state that an absent API field renders as `N/A` for a printed CLI field, and explicitly name the SONiC-only Redis applicability. The Revision adaptation (lines133–145) can use `get_eeprom().get("Revision", "N/A")`, including a missing TLV0x27. For the no-BMC commands case (lines154–163), the `Operation only supported on Switch-Host` stderr expectation should be tied to a non-Switch-Host role, rather than BMC absence alone. These are clarifications, not blockers.

The open test implementation PR29219 still checks the old stdout message in `test_bmc_commands_on_non_bmc_switch`; the plan already calls for changing that expectation. This is companion implementation follow-up, not a defect in this plan.

Source-only test-plan review. No native imports/tests, DUT/Redis/service/firmware actions, builds, installations or CI retries were performed. This is not companion implementation or deployed-image qualification. Reviewed HEAD: `ebb550e227428d2c3e9c8b52d485243a87ce4fea`. Full report: https://github.com/yxieca/sonic-review-reports/pull/83

## Comment as questions

The current plan at `ebb550e227428d2c3e9c8b52d485243a87ce4fea` incorporates the earlier selector and Revision-oracle corrections: TC1 follows per-HwSKU `bmc_os.json` with fallback cases and all-exit restoration, and TC2 compares the complete API EEPROM data with BMC Redis while limiting CLI comparison to displayed fields. No blocking plan defect was established. The author’s correction is already documented at https://github.com/sonic-net/sonic-mgmt/pull/27314#issuecomment-6732427720; this is not a repeat of that historical change request.

Could TC2 explicitly state its SONiC-BMC gate and that a missing API EEPROM field corresponds to CLI `N/A`? Could the Revision adaptation spell out the missing-0x27 fallback as `get_eeprom().get("Revision", "N/A")`? For the no-BMC session-command case, could the test state the non-Switch-Host role precondition, or select the expected error according to the actual role? The linked source guard distinguishes role selection from BMC presence. These questions concern nonblocking precision; the historical selector/Revision corrections are verified.

The open companion PR29219’s old stdout assertion still needs the update already described by this plan; that implementation lag does not block acceptance of the plan.

Source-only test-plan review. No native imports/tests, DUT/Redis/service/firmware actions, builds, installations or CI retries were performed. This is not companion implementation or deployed-image qualification. Reviewed HEAD: `ebb550e227428d2c3e9c8b52d485243a87ce4fea`. Full report: https://github.com/yxieca/sonic-review-reports/pull/83

No approval action is provided for this documentation-only target.
