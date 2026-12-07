# Archived source review — target MERGED

<!-- terminal-archive-report94-20261207 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31120 · Report: https://github.com/yxieca/sonic-review-reports/pull/94

The target merged at `2026-12-07T17:33:02Z` with merge commit `755a3f3fa556896240b3580d38cc3309892acd88` and terminal target HEAD `5d079102d7ee63983b210eb551529e5d5a2a5450`. No assistant-submitted target approval is established by the retained provenance receipts. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Package-test discovery note retained as nonblocking history; merge does not demonstrate test collection was changed. |
| N2 | Stale test-count description note retained as history; merge does not establish correction. |
| N3 | Malformed-input/CRC diagnostic behavior remains a nonblocking clarification, not a confirmed defect. |
| N4 | Requested 202608 backport qualification and conflict remain separate from this master merge; no release qualification claimed. |
| Coverage | Completed three independent general source passes, separate SME and coordinator grounding preserved at unchanged terminal target head; no fresh review/tests during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Action drafts: sonic-net/sonic-buildimage #31120

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31120
- **Reviewed HEAD:** `5d079102d7ee63983b210eb551529e5d5a2a5450`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/94
- **Formatted report:** https://github.com/yxieca/sonic-review-reports/blob/review/sonic-buildimage-31120/reports/sonic-buildimage/31120.md
- **Hosted action page:** https://yxieca.github.io/sonic-review-reports/sonic-buildimage-31120.html

> Static source review only. Recheck target HEAD and latest discussion before submitting. Drafts are never submitted automatically.

## Approve with comment (`#approve`)

```markdown
Source review of `5d079102d7ee` looks good — approving.

- `platform/aspeed/sonic-platform-modules-nexthop/common/sonic_platform/eeprom.py` (`_SystemEepromInfoVisitor`, `Eeprom.system_eeprom_info`): cleanly reuses `TlvInfoDecoder.visit_eeprom()` on a stock `TlvInfoDecoder` (verified attribute-only `__init__`, no extra I/O) so `0xFD` vendor extensions stay a list of raw hex strings instead of hitting `nexthop_utils.eeprom_utils.Eeprom.decoder()`, matching Mellanox and the Nexthop switch platform.
- `platform/aspeed/sonic-platform-modules-nexthop/common/sonic_platform/chassis.py` (`Chassis.get_system_eeprom_info`): delegates to `self._eeprom.system_eeprom_info()` with the same guarded fallback pattern as `get_base_mac`/`get_model`/`get_serial_number`.
- `platform/aspeed/sonic-platform-modules-nexthop/common/tests/test_eeprom.py`: verifies keying, repeated `0xFD` raw-hex preservation against a stubbed subclass `decoder()` override, missing-header fallback, and read-failure fallback.

**Non-blocking follow-up notes:**
- (N1) `debian/rules` (`override_dh_auto_test`) currently runs `python3 -m pytest tests/`, so `common/tests/test_eeprom.py` (like the pre-existing `common/tests/*` files) is not collected during package builds. Worth wiring `common/tests/` into the test target in a follow-up if intended for CI execution.
- (N2) The PR description still states `6 passed` from before commit `5d079102d7`; HEAD has 4 test functions.
- (N4) For the requested `202608` backport, note `Cherry Pick Conflict_msft-202608` (`ms_conflict` failing) and the blank tracking work item / unchecked `master` tested-branch box.

Static source review only (no reviewer pytest/hardware/BMC execution; required `master` CI checks passed on `5d079102d7ee` and BMC hardware test results are author-reported). Reviewed HEAD: `5d079102d7ee63983b210eb551529e5d5a2a5450`. Full report: https://github.com/yxieca/sonic-review-reports/pull/94 (https://github.com/yxieca/sonic-review-reports/blob/review/sonic-buildimage-31120/reports/sonic-buildimage/31120.md)
```

## Comment without approval (`#comment`)

```markdown
Static source review of `5d079102d7ee` found no blocking runtime defects in `chassis.py`, `eeprom.py`, or `test_eeprom.py`.

A few grounded non-blocking notes/questions:

1. **Package test discovery (N1):** `platform/aspeed/sonic-platform-modules-nexthop/debian/rules` (`override_dh_auto_test`, line 50) runs `python3 -m pytest tests/`, whereas `test_eeprom.py` lives under `common/tests/` (matching the pre-existing `common/tests/test_*.py` layout). As a result, `test_eeprom.py` is not collected by the Debian package test target (and uses `pytest.importorskip("sonic_platform_base.sonic_eeprom.eeprom_tlvinfo")`). Should `common/tests/` be wired into `override_dh_auto_test` (or a follow-up PR)?
2. **Stale PR body test count (N2):** `How to verify it` still says `6 passed`, while `common/tests/test_eeprom.py` at `5d079102d7ee` has 4 test functions after removing the 2 walk tests in commit `5d079102d7`.
3. **Malformed-input / CRC policy (N3):** `TlvInfoDecoder.visit_eeprom()` stops at `0xFE` without verifying the CRC-32 checksum and does not clear visited TLVs if a trailing TLV is truncated (matching Mellanox's `EepromContentVisitor` and Nexthop Broadcom's `_parse_raw_buffer`). Confirming whether raw-walk behavior without CRC rejection is the intended contract (or noting it in the docstring) would make the behavior explicit.
4. **202608 backport metadata (N4):** `Request for msft-202608 Branch` currently has `Cherry Pick Conflict_msft-202608` (`ms_conflict` failing), `master` is unchecked under `Tested branch`, and the tracking issue/ADO field is blank.

Static source review only (no reviewer pytest/hardware/BMC execution; required `master` CI checks passed on `5d079102d7ee` and BMC hardware test results are author-reported). Reviewed HEAD: `5d079102d7ee63983b210eb551529e5d5a2a5450`. Full report: https://github.com/yxieca/sonic-review-reports/pull/94 (https://github.com/yxieca/sonic-review-reports/blob/review/sonic-buildimage-31120/reports/sonic-buildimage/31120.md)
```
