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
