<!-- report85-conflict-20261208-1930 -->

## 2026-12-08 — additional landing gate: merge conflict

GitHub now reports the open target as **CONFLICTING** at unchanged reviewed HEAD `736146df14519047bc64d388a2533287590cfa70` and BASE `1908d41fdfd6e8f020e8f9e6bd8586cdd7b6b632` (confirmed in repeated live metadata reads). **Waiting External Review** remains the workflow state: the existing external risk objection is unresolved, and the merge conflict is an additional landing gate. This metadata observation is not a new source finding, does not invalidate the retained static review of this exact revision, and does not qualify any future conflict-resolution commit. The prior approval remains recorded; historical drafts stay inactive and must not be resubmitted. No target write, merge, CI retry, native test or new source review was performed.

> Current status: Waiting External Review. Earlier drafts are historical, not instructions to repeat feedback. See the latest report discussion below.

## 2026-12-08 — current external readiness gate

The target HEAD remains `736146df14519047bc64d388a2533287590cfa70`. The earlier [source approval](https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283) remains submitted; do not repeat it. The later [external merge-risk assessment](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7509924725) explicitly asks for changes before merge: paired Switch-Host reachability/recovery policy, broad unexpected BMC event checks, mismatched-device rejection and immutable physical-run evidence. These overlap retained R1 residual policy and N1/N3/N4 limitations; this maintenance update records the external objection without adopting its severity as a new independent source finding or reversing the completed source review.

The [author response](https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7510264049) reports a passing physical BMC run and asks whether remaining items can be follow-ups. No immutable run/log link is supplied in that response, so hardware qualification remains an attributed claim, not verified evidence. The target's landing decision and disposition of that explicit external objection remain with repository reviewers. **Waiting External Review**, not Ready to Merge. No target merge/queue action, additional approval, native test or CI retry was performed. Earlier readiness snapshots below are historical and superseded by this current gate.

> Approval already submitted at reviewed HEAD: https://github.com/sonic-net/sonic-mgmt/pull/29103#pullrequestreview-6235765283. Do not repeat this draft. Retained for history and possible later discussion only.

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103
Reviewed HEAD: `736146df14519047bc64d388a2533287590cfa70`
Report: https://github.com/yxieca/sonic-review-reports/pull/85
Updated: 2026-12-07 (bounded changed-scope reconciliation of `345363d6911c` → `736146df1451`)

Prior submitted target comment at `345363d6911c`: https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7467063683.

## Approve with notes

Static source review of the update at `736146df1451` confirms that all three prior blocking findings (R1–R3) and the three inline review items are addressed cleanly:

- **R1 (pending transfer reconciliation):** `check_install_reported()` now records `request.node.bmc_pending_version` before checking output/syslog and defers reporting errors until after `call_fwutil()` activation and Switch-Host recovery; `bmc_firmware_baseline` explicitly fails teardown if activation is unconfirmed (`active != pending`) or unreadable (`'N/A'`), closing the silent-skip path.
- **R2 (invalid-input oracle):** `test_fwutil_bmc_reject_invalid_input` now rejects `'N/A'` initial versions, uses a unique package path, truncates corrupted packages to 16 bytes (PLDM header UUID), and verifies `Can't parse PLDM package` in syslog tied to that exact file.
- **R3 (`power_cycle_delay` preservation):** `install_bmc_fw()` now copies `chassis_config` from `fw_pkg` and overrides only `component`, preserving configured `power_cycle_delay` through setup, test, and restoration.
- **Flavor resolution & local staging:** multi-flavor selection now reads `/proc/device-tree/model` locally on the BMC DUT, and `stage_bmc_package()` supports both HTTP(S) and local `firmware/` packages across all three negative-test sites.

Nonblocking follow-ups (optional):
- If a mid-reboot/activation failure leaves `bmc_pending_version != active`, teardown fails loudly via `pytest.fail()`, though pytest may continue running later tests in the same session against the same DUT unless quarantined.
- In `test_fwutil_bmc_reject_invalid_input`, moving `rm -f {valid_fw}` into `finally` avoids leaving a temp file on staging/truncation errors.
- Prior nonblocking notes N1 (wrong-device / post-corruption readiness), N2 (techsupport BMC-row binding), N3 (`disable_loganalyzer` scope), N4 (`get_reachable_switch_host` silent fallback), and Q1 (newest-at-entry baseline convention) remain open as follow-up items.

Source: https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/fwutil_common.py#L425-L535 and https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/test_fwutil_bmc.py#L36-L225.

Static source review only; no native imports/tests, PDU/BMC power cycles, or hardware runs were executed. Author-reported AST2700 physical forced-downgrade run and simulated delay test (`issuecomment-7501675707`) are attributed claims not independently verified here. Reviewed HEAD: `736146df14519047bc64d388a2533287590cfa70`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85

## Comment without approval

Static source review of the update at `736146df1451` confirms **R2** (`'N/A'` rejection + unique-file PLDM parse syslog check + 16-byte truncation), **R3** (chassis `power_cycle_delay` preserved via `chassis_config` copy), local `/proc/device-tree/model` flavor resolution, and `stage_bmc_package()` local/HTTP support are cleanly fixed in source.

On **R1**, deferring `report_error` until after `call_fwutil()` activation and tracking `request.node.bmc_pending_version` closes the deterministic pre-activation reporting-assertion bug. One narrow recovery-policy question before approval: if a transfer succeeds and activation/power-cycle itself fails (so `bmc_firmware_baseline` hits `pytest.fail` on `active != pending`), `bmc_pending_version` is scoped to `request.node`, so subsequent tests in the same pytest session can still run against that DUT. Is fail-visible teardown without DUT quarantine intentional here?

Also noting two minor nonblocking items: (1) moving `rm -f {valid_fw}` into `finally` in `corrupted_package`, and (2) the simulated `power_cycle_delay` regression mentioned in `issuecomment-7501675707` is not in the PR diff.

Source: https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/conftest.py#L74-L87 and https://github.com/sonic-net/sonic-mgmt/blob/736146df14519047bc64d388a2533287590cfa70/tests/platform_tests/fwutil/fwutil_common.py#L498-L530.

Static source review only; no native imports/tests, PDU/BMC power cycles, or hardware runs were executed. Reviewed HEAD: `736146df14519047bc64d388a2533287590cfa70`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85
