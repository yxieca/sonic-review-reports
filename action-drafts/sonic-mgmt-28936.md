<!-- monitor92-changed-3c4c187e-20261215-2030 -->
## Current source correction review — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `3c4c187e32f0f78ae0a22389c8535f352bdf4228` · BASE `9530030a9d1998e59902f14c62842cc12063feca` · prior reviewed HEAD `1f23c3c8906dbe109074ba7e104e19e6c57d5287`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The original R1/R2/R3 source corrections below are credited, not a complete current-head panel acceptance. No confirmed current-scope blocking defect remains after grounding; external review/hardware gates remain separate.

### Current issue index and correction credit

| ID | Current disposition | Source evidence |
|---|---|---|
| R1 | Original unconditional-save and saved-file-loss defects corrected in source | `tests/bmc/conftest.py:72–108` now guards disable/save on `was_enabled`; its backup-fixture dependency restores the saved file after running-console restoration. The dependency's complete generator is in `tests/common/fixtures/duthost_utils.py:31–63`. This does not claim complete running-CONFIG_DB rollback across BMC reboot. |
| R2 | Original UART-after-boot-ID sequencing corrected in source | `_trigger_self_rebooting` yields a refusal callback without waiting for reboot; `_restart(..., reboot_timeout=0)` allows UART readers to start while the command worker remains alive (`test_serial_console_auto_switch.py:180–255,301–316,408–416`). |
| R3 | Missing standalone BMC API teardown corrected in source; resource-ownership limitations must remain explicit | BMC startup now depends on module cleanup in `tests/bmc/conftest.py:22–32`; `stop_platform_api_server` removes matching firewall rules and server files, including partial startup (`device_utils.py:1257–1289`). This cleanup is not an ownership snapshot or restoration of a pre-existing server/rule. |
| N1 | Corrected | Both PDU-cycle phases now run `_wait_bmc_up` in `finally` (`test_serial_console_auto_switch.py:381–396`). |
| N2 | Retained inherited, nonblocking initial-host-availability limitation | `switch_host` still constructs the paired host before the later power-on guard. No new regression is inferred from this unchanged pattern. |
| N3 | Corrected | `_read_restart_refusal` explicitly handles both expected Ansible connection-failure classes (`test_serial_console_auto_switch.py:158–177`). |

Additional source credit: proxy reactivation is required only when it was active before setup; power-off calls avoid the default delay; same-side console setting checks both boot IDs, and the test plan/PR body clarify scenario selection and PDU behavior. An immediate boot-ID comparison after a two-second observation is not a universal proof against delayed reboot.

### Qualification and discussion

The existing target questions at https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7467112345 and the API-cleanup thread https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r4834970137 remain the discussion history; no duplicate target feedback was posted. The earlier external Changes Requested review remains a separate human gate. Its current-head hardware-log/skip-accounting and platform power-policy questions are not satisfied by this static source correction or by the historical PR-body pass counts. No hardware evidence is newly claimed.

No target comment/review/approval/merge, test execution, evaluator, native/DUT operation, build or CI retry was performed. Earlier reasoning and submitted-feedback receipts remain preserved below, but old open-finding wording and old action drafts are historical rather than current submission instructions.

### Bounded follow-up concerns — nonblocking

- **N4 — Refusal diagnostics/latency:** `bmc_utils.py:409–423` invokes the refusal callback inside `wait_until`; `utilities.py:152–163` catches its failure exception, so a refused restart can consume the timeout and end with a generic assertion. This still fails rather than silently accepting a refused reboot; the proposed high/P2 severity was downgraded. Record a settled refusal in the predicate and invoke its verdict outside polling. Two BMC-default-console call sites also discard the callback. These are diagnostic/recovery refinements, not a new approval condition.
- **Q1 — Conditional multi-DUT selector alignment:** BMC startup/cleanup use session `duthost`, while `platform_api_conn` selects the hardware-SKU enumerator (`device_utils.py:1293–1297`). If an admitted testbed can choose a different DUT, align these selectors; otherwise document/enforce the single-DUT precondition. No actual admitted multi-BMC failure was established, so this is not an unconditional blocker.
- **Q2 — Per-case recovery after immediate UART failure:** the host path at `test_serial_console_auto_switch.py:301–316` can exit before its recovery wait if UART EOF occurs just after asynchronous launch. Function setup and module teardown do provide recovery, so “no recovery” is incorrect; an added per-case `finally` would contain the newly opened delayed-restart window. Current evidence supports nonblocking hardening, not a demonstrated new testbed failure.

### Actual review coverage and retained limitation

Original full-review history remains preserved at the prior head. This changed-scope run used two general roles, a separate SME role and an additional shared-cleanup risk lens with read/list-only tool enforcement. The first general final is capped/masked in supported projections; the second general omitted parts of the changed source and read guidance reserved for the SME role. The risk job executed on the same model family as the second general (not the requested distinct risk model), omitted source ranges, and its complete final is unavailable. Those slots are not counted as complete current coverage. There were no non-read/list tools or out-of-packet accesses; the guidance-access deviation remains recorded rather than concealed by a replacement.

The original separate SME read all seven changed HEAD files. Its first pass failed a mistakenly staged 41,944-line direct-base comparison obligation; the same original restricted job then reconciled the correct 1,725-line merge-base PR diff and retained its complete final. Its proportional severity corrections above were independently grounded. This correction did not rerun or replace either general role. Source-result masking is distinguished from missing final text and missing reads.

The full current-head review remains held for complete original general-final retention, remaining second-general source coverage/instruction-boundary reconciliation and the risk-lens evidence gap. No unrestricted replacement panel was launched. Unrelated queues remain independent of these scoped holds.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- report92-external-review-6281793386 -->
## Current external review and author gate — 2026-12-10 UTC

**Waiting Author Response.** Target HEAD remains `1f23c3c8906dbe109074ba7e104e19e6c57d5287`. A current-head [external Changes Requested review](https://github.com/sonic-net/sonic-mgmt/pull/28936#pullrequestreview-6281793386) is effective. This is another reviewer’s verdict, not an assistant-submitted target action. No report decision or second target feedback is requested for concerns already in that discussion.

The external review repeats the already-grounded persistent-save concern R1, UART timing R2 and platform-API cleanup R3, alongside existing nits and hardware qualification. It also asserts proxy-startup teardown and other platform/precondition concerns which are recorded as external claims, not new independently confirmed findings. Current R1/R2/R3 and prior submitted questions remain unchanged; the author can answer in the existing target discussions without duplicate feedback.

Earlier source findings, stable IDs, full-review coverage and discussion/submission history remain preserved. No source recommendation is changed merely from an external verdict. Historical target drafts are inactive while this external gate is unresolved; source acceptance, CI and product/hardware qualification remain separate. No target feedback, merge, native test, build or CI retry was performed.

## Historical drafts — inactive while external author gate remains

<!-- report92-r3-fixture-ownership-20261208 -->

# Current issue update — 2026-12-08

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · reviewed HEAD unchanged: `1f23c3c8906dbe109074ba7e104e19e6c57d5287`. **Waiting Author Response.** Current source concerns R1/R2 remain; R3 below is a newly grounded concern already raised by another reviewer. Existing assistant questions remain at https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7467112345. No duplicate target feedback or new formal verdict is needed or submitted.

## Current issue index

| ID | Priority / disposition | Next action |
|---|---|---|
| R1 | P2, open: unconditional persistent console-disable/save | Author response/fix to existing questions |
| R2 | P2, open: UART observation starts after reboot-ID wait | Author response/fix to existing questions |
| R3 | P2, open: standalone BMC test startup lacks matching platform-API server/firewall cleanup | Author response/fix in [existing external thread](https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r4834970137); do not duplicate |
| N1–N3 | Prior grounded nonblocking notes retained | Optional; not additional approval conditions |

## R3 — Scope platform-API server and firewall cleanup to the new BMC consumers

**Introduced, P2; already externally raised.** The new [BMC conftest imports startup/client fixtures](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/bmc/conftest.py#L7-L10), and the new [power/reset tests request `platform_api_conn`](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/bmc/test_serial_console_auto_switch.py#L472-L502). When port8000 is initially unavailable, [the complete startup helper](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/common/platform/device_utils.py#L1193-L1250) copies an autostart/autorestart server and supervisor configuration into pmon, inserts an IPv4 or IPv6 INPUT ACCEPT rule, then reloads Supervisor. [The client finalizer](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/common/platform/device_utils.py#L1253-L1264) only closes HTTPConnection.

For a standalone run of the new BMC module, the entire84-line BMC conftest registers no corresponding cleanup. The available [module-scoped server/firewall cleanup](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/platform_tests/api/conftest.py#L19-L81) is in a sibling conftest, not automatically imported by BMC tests. Countercheck: [root plugin registration](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/conftest.py#L138-L160) loads the `tests.platform_tests.api` package; [that package](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/platform_tests/api/__init__.py) only registers an option and does not export the sibling cleanup fixture. Thus a standalone BMC run that starts the server can leave its autostarting process/configuration and port8000 rule for later tests. This is not a claim that every combined test selection necessarily leaks; an independently collected API module can have its own cleanup.

Provide matching scoped cleanup/finalization for the resources this test run creates, including setup-failure paths, while preserving any pre-existing server/rules. Reuse an appropriately scoped existing cleanup helper or factor common ownership-aware cleanup rather than relying on a sibling module being selected. Continue the [existing reviewer thread](https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r4834970137); no second identical question is requested.

## Evidence and retained coverage

This bounded same-head discussion reconciliation read the complete BMC conftest, complete startup/client fixture symbols, their actual test consumers, the sibling cleanup and package plugin, and the relevant root plugin-registration list. Both BMC files are newly added by the PR, confirmed via its live file inventory. Original full-panel current-head coverage and R1/R2 reasoning are carried forward; this is not a new whole-head panel. The separate CodeQL annotations were not adopted as findings. No pytest, imports, service/DUT operations, native tests, build or CI retry was run. No target write was performed.

## Historical inactive drafts — do not repeat already-posted feedback

# Editable target feedback drafts: sonic-net/sonic-mgmt #28936

> 2026-12-06: Questions were posted as a plain target comment (no formal verdict): https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7467112345. Waiting Author Response; R1–R2 remain unresolved. Do not repost the same feedback. Drafts below are retained for history/reference, not a pending decision.

- **Target PR:** https://github.com/sonic-net/sonic-mgmt/pull/28936
- **Reviewed HEAD:** `1f23c3c8906dbe109074ba7e104e19e6c57d5287`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/92
- **Evidence limits:** Static-only source review (3 independent general lenses + 1 separate SME lens + coordinator grounding; no pytest, BMC, or hardware execution). Verify current target head and recent replies before posting. Nothing is submitted automatically.

---

## Draft 1: Request changes with comments (`#request-changes`)

Thanks for addressing the earlier review feedback — the `SSHConsoleConn(console_only=True)` integration, AuthType credential handling, narrow restart-refusal skip logic, mux teardown restore, and post-PDU `ensure_host_on` all look solid.

Two blocking issues remain before approval:

### Must fix

1. **`console_switch_disabled` unconditionally runs `config console disable` and `config save -y` without preserving saved config (`tests/bmc/conftest.py:55-84`)** [R1]
   - **Condition:** `console_switch_disabled` (pulled in by the module `autouse=True` fixture `restore_switch_host`) checks only whether running `CONFIG_DB` has `CONSOLE_SWITCH|console_mgmt enabled == yes` (`was_enabled`), then unconditionally runs `sudo config console disable` and `sudo config save -y` even when `was_enabled` is `False`, and in teardown runs `sudo config console enable` + `sudo config save -y`.
   - **Consequence:**
     1. On BMC images that do not ship `config console disable`, module setup fails with `RunAnsibleModuleFail` before any test runs.
     2. Even when the CLI exists and the feature is already disabled, `sudo config save -y` still executes with no teardown restore.
     3. Running an unrestricted `sudo config save -y` persists the *entire* running `CONFIG_DB` into `/etc/sonic/config_db.json`, overwriting any intentional difference between running and saved BMC configuration (and leaking across the BMC reboots in this module into later test suites).
   - **Suggested fix:** Guard disabling/saving on `was_enabled` (or active proxy state), back up `/etc/sonic/config_db.json` before `sudo config save -y`, and restore the original saved `config_db.json` in `finally` alongside restoring the running state.

2. **UART boot/panic observation starts only after `_trigger_self_rebooting()` waits for a new boot ID (`tests/bmc/test_serial_console_auto_switch.py:185-265`, `:300-316`, `:406-425`)** [R2]
   - **Condition:** `_assert_host_restart_leaves_console` (for `reboot` and `panic`) and `test_bmc_reboot_uart_shows_bmc_boot` call `_restart(..., wait=False)` and then `uart.expect_host_boot_log()` / `uart.expect_panic()` / `uart.expect_bmc_boot_log()`. However, `wait=False` only skips the trailing `wait_host_rebooted()` call; `_trigger_self_rebooting()` still blocks in `wait_until(reboot_timeout, 1, 0, _settled)` until `_boot_id_changed()` succeeds (i.e., until the host/BMC has already finished rebooting and SSH is back up).
   - **Consequence:** Nothing reads from the `SharedUart` SSH channel during the entire reboot window. Early bootloader/panic fingerprints (`GNU GRUB`/AMI, `Kernel panic`/`SysRq`, `U-Boot`) are emitted minutes before `_restart()` returns, so capture depends on unread console-server/SSH buffers surviving the full reboot without stalling or dropping — defeating the intent of `wait=False` and `pool.terminate()`.
   - **Suggested fix:** When UART observation is requested, start reading the UART immediately after dispatching the async restart (instead of blocking on `_boot_id_changed()` first), checking for restart refusal and waiting for the new boot ID alongside or after the UART expect while still cleaning up the pool in `finally`.

### Non-blocking follow-ups (optional)

- **PDU power-cycle `try/finally` (`tests/bmc/test_serial_console_auto_switch.py:381-403`)** [N1]: Unlike `test_bmc_reboot_uart_shows_bmc_boot`, `test_bmc_power_cycle_routes_console_to_bmc` does not wrap `uart.expect_bmc_boot_log()` in `try ... finally: _wait_bmc_up(duthost, boot_id_before, console_mux)`. If the UART check fails while the BMC is still booting, teardown fixtures will hit an unreachable BMC.
- **Explicit disconnect handling in `_read_restart_refusal()` (`tests/bmc/test_serial_console_auto_switch.py:166-205`)** [N3]: Catching `(AnsibleConnectionFailure, PytestAnsibleConnectionFailure)` around `async_res.get()` avoids relying on `wait_until()` swallowing the exception when SSH drops mid-reboot.
- **Pre-powered-off `SWITCH-HOST` (`tests/bmc/conftest.py:29-32`)** [N2]: `switch_host` calls `duthost.get_bmc_host()` (which gathers running `config_facts` over SSH) before `_ensure_switch_host_on` can run. Inherited from existing BMC tests, so fine to handle separately if needed.

Reviewed HEAD: `1f23c3c8906dbe109074ba7e104e19e6c57d5287` (static source review only; no live BMC/hardware execution).  
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/92

---

## Draft 2: Comment as questions without a verdict (`#questions`)

Thanks for the updates on this PR — the `SSHConsoleConn(console_only=True)` integration, AuthType credential handling, narrow restart-refusal skip logic, mux restore, and post-PDU recovery look clean. A few questions before finalizing review:

1. **`console_switch_disabled` persistent config save and `was_enabled` guard (`tests/bmc/conftest.py:55-84`)** [R1]:
   - Currently `console_switch_disabled` (used by autouse `restore_switch_host`) runs `sudo config console disable` and `sudo config save -y` unconditionally, even when `was_enabled` is `False`, and `config save -y` persists the full running `CONFIG_DB` into `/etc/sonic/config_db.json`.
   - Could we guard disabling/saving on `was_enabled` (so images without `config console disable` or with it already disabled don't fail or write `config_db.json`) and back up/restore `/etc/sonic/config_db.json` in `finally` so unrelated running-vs-saved BMC config differences are preserved across BMC reboots?

2. **UART observation timing vs `_trigger_self_rebooting()` boot-ID wait (`tests/bmc/test_serial_console_auto_switch.py:185-265`, `:300-316`, `:406-425`)** [R2]:
   - Even when callers pass `wait=False` to `_restart(...)`, `_trigger_self_rebooting()` still polls until `_boot_id_changed()` succeeds before returning, so `uart.expect_host_boot_log()`, `uart.expect_panic()`, and `uart.expect_bmc_boot_log()` only begin reading the UART after SSH is back up.
   - Should UART capture start immediately after launching the async restart (similar to the PDU case) rather than relying on unread console-server/SSH buffers retaining early GRUB/SysRq/U-Boot output across the full reboot?

3. **PDU power-cycle teardown safety (`tests/bmc/test_serial_console_auto_switch.py:381-403`)** [N1]:
   - Should both `uart.expect_bmc_boot_log()` calls in `test_bmc_power_cycle_routes_console_to_bmc` be wrapped in `try ... finally: _wait_bmc_up(duthost, boot_id_before, console_mux)` (matching `test_bmc_reboot_uart_shows_bmc_boot`) so a UART failure during boot doesn't leave the BMC unreachable for module teardown?

4. **Minor (`tests/bmc/test_serial_console_auto_switch.py:166-205` and `tests/bmc/conftest.py:29-32`)** [N3, N2]:
   - Would it be cleaner to catch `(AnsibleConnectionFailure, PytestAnsibleConnectionFailure)` explicitly around `async_res.get()` in `_read_restart_refusal()` instead of relying on `wait_until()` swallowing it?
   - Is starting with `SWITCH-HOST` powered off out of scope for `switch_host` (`duthost.get_bmc_host()` gathers `config_facts` over SSH before `_ensure_switch_host_on` runs)?

Reviewed HEAD: `1f23c3c8906dbe109074ba7e104e19e6c57d5287` (static source review only; no live BMC/hardware execution).  
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/92

</details>
