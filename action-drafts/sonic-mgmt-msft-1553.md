<!-- report97-hourly1830-discussion-20261202 -->

**Historical drafts — inactive to avoid repeating existing R1 feedback.**

**Waiting Author Response — existing R1 discussion, no duplicate feedback needed.** R1 is already raised by an external reviewer in both the upstream source PR (https://github.com/sonic-net/sonic-mgmt/pull/28145#issuecomment-7364483901) and this backport (https://github.com/Azure/sonic-mgmt.msft/pull/1553#issuecomment-7364498700). Both comments describe strict docker top aborting recover_cert_config before Supervisor restoration and common-name cleanup, and request a master fix followed by a separate backport. The current backport HEAD remains unchanged. This establishes existing discussion ownership, not that a fix has landed, that all branch differences were audited, or that R1 is accepted by the original author. R1 remains open P2; Q1 and N1–N3 remain nonblocking with their original limits. Waiting Author Response is now the controlling gate; duplicate R1 feedback is not needed. No assistant target comment/review has been submitted.

# Action Drafts — `Azure/sonic-mgmt.msft#1553`

- **Target PR:** https://github.com/Azure/sonic-mgmt.msft/pull/1553
- **Reviewed HEAD:** `70227aa818ae51e6a2b2331778761c40ad4d916e`
- **Reviewed BASE:** `835e3d99468410f2e2fe1858c0bbb024ff30b16d` (`202608`)
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/97
- **Source Recommendation:** Request Changes (1 blocking finding `R1`; 4 non-blocking items `Q1`, `N1`–`N3`)
- **Evidence limits:** Static-only multi-model source review (3 independent general lenses + 1 separate SME lens + coordinator source grounding, read-only). No pytest, `flake8`, `py_compile`, or `202608` testbed runs were executed; `/usr/bin/container_checker` is image-owned and absent from this repository.

---

## Option 1: Comment as questions (no verdict)

```markdown
Thanks for backporting `#28145` to `202608` — scoping process discovery via `docker top <container> -eo pid,args` + host-side `kill -9` cleanly fixes the shared-PID-namespace `pkill` collision with `telemetry`, and omitting the `--gnmi_vrf` lines matches `202608`'s `apply_cert_config(duthost)` signature.

Before finalizing review at HEAD `70227aa818ae`, a couple of questions on `recover_cert_config()`:

1. **Strict `get_container_processes()` before independent cleanup (`tests/gnmi/helper.py:87-105`, `tests/common/helpers/dut_utils.py:258-266`) [R1]:**
   - `get_container_processes()` runs `duthost.shell("docker top {} -eo pid,args".format(container_name))` without `module_ignore_errors=True`, so `AnsibleHostBase._run` raises `RunAnsibleModuleFail` if the selected container stops between `GNMIEnvironment` selection and `docker top`.
   - Unlike `BASE` (where `pkill` used `module_ignore_errors=True` and `wait_until` swallowed predicate exceptions), a failed `docker top` now aborts `recover_cert_config()` before restarting `stopped_programs`, deleting both `GNMI_CLIENT_CERT` common names (`test.client.gnmi.sonic` / `test.client.revoked.gnmi.sonic`), and reaching the `telemetry` restart fallback.
   - Should `recover_cert_config()` tolerate a stopped/absent container during process discovery and keep the independent cleanup steps in a `finally` block (reporting restoration failure separately)?

2. **Direct `sudo /usr/bin/container_checker` after `systemctl restart telemetry` (`tests/gnmi/helper.py:114-118`) [Q1]:**
   - Replacing `wait_until(120, 10, 30, _check_monit_container_checker, ...)` with a direct `duthost.shell("sudo /usr/bin/container_checker")` immediately propagates any nonzero exit as a teardown failure. If `systemctl restart telemetry` runs at line 116, does `container_checker` wait for `telemetry` to come up, or could it fail teardown immediately on a transient restart race?

3. **Minor follow-ups [N1–N3]:**
   - **PR description [N1]:** `### Test result` currently says `202608: pass`, while `How did you verify/test it?` clarifies static checks only (not run on a `202608` testbed) — could `### Test result` be updated to match?
   - **Optional [N2, N3]:** Confirm whether a brief wait for `get_container_processes()` to clear is needed before `supervisorctl start`, and consider guarding `line.split(None, 1)` / `int(pid)` in `get_container_processes()` against malformed/empty `docker top` lines.

Reviewed HEAD: `70227aa818ae51e6a2b2331778761c40ad4d916e` (static source review only; no testbed or command execution).
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/97
```

---

## Option 2: Request changes with comments

```markdown
Thanks for backporting `#28145` to `202608`. Replacing unscoped `docker exec <container> pkill` with container-scoped `docker top` + host-side `kill -9` properly addresses the shared-PID-namespace collision with `telemetry`, and omitting the `--gnmi_vrf` lines matches `202608`'s `apply_cert_config(duthost)` API.

One recovery regression needs to be addressed before approval at HEAD `70227aa818ae`:

### Must fix

1. **Strict `get_container_processes()` aborts `recover_cert_config()` before independent cleanup (`tests/gnmi/helper.py:87-105`, `tests/common/helpers/dut_utils.py:258-266`) [R1]**
   - **Condition:** `recover_cert_config()` calls `get_container_processes(duthost, env.gnmi_container, env.gnmi_process)`, which runs `duthost.shell("docker top {} -eo pid,args".format(container_name))` without `module_ignore_errors=True`. If the selected container stops between `GNMIEnvironment` selection and `docker top`, `AnsibleHostBase._run` raises `RunAnsibleModuleFail`.
   - **Consequence:** Recovery exits early at line 89, skipping `supervisorctl start` for `stopped_programs`, both `del_gnmi_client_common_name()` deletions (`test.client.gnmi.sonic` and `test.client.revoked.gnmi.sonic`), and the `telemetry` container restart fallback. In `BASE`, `pkill` ignored errors and `wait_until` caught predicate exceptions, so those independent cleanup steps still ran.
   - **Suggested fix:** Tolerate a stopped/absent container during discovery in `recover_cert_config()` (treat as no remaining process to terminate), preserve independent cleanup (`del_gnmi_client_common_name()` and container restoration) in a `finally` block, and report actual restoration failure separately.

### Non-blocking questions & nits

- **Direct `sudo /usr/bin/container_checker` after `systemctl restart telemetry` (`tests/gnmi/helper.py:114-118`) [Q1]:** Please confirm whether `/usr/bin/container_checker` tolerates a freshly restarted `telemetry` container without failing teardown immediately on a transient startup window (previously `BASE` waited via `wait_until(120, 10, 30, _check_monit_container_checker, ...)`).
- **PR description [N1]:** Update `### Test result` from `202608: pass` to match `How did you verify/test it?` (`Static checks only; not run on a 202608 testbed`).
- **Optional hardening [N2, N3]:** Guard `line.split(None, 1)` / `int(pid)` in `get_container_processes()` (`tests/common/helpers/dut_utils.py:258-266`) against empty/malformed lines, and consider a short poll ensuring `get_container_processes()` is empty before `supervisorctl start`.

Reviewed HEAD: `70227aa818ae51e6a2b2331778761c40ad4d916e` (static source review only; no testbed or command execution).
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/97
```
