# Inactive historical drafts — revision changed

<!-- changed-target-29719-be8fac0499c5 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29719
Report: https://github.com/yxieca/sonic-review-reports/pull/104
Current target: `be8fac0499c5c6688e5742d2677240ece4d05508`
Previously reviewed: `4b8c39abc5f24df98bd5aad6ee64bcf5cb4c7a1f`

**Do not submit these historical drafts.** Current changed-scope coverage is incomplete. Original source coverage and all hardware/metadata gates remain preserved; author-fix claims are not verification. No current approval or comment draft is active.

<details><summary>Historical drafts at the prior reviewed revision (inactive)</summary>

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29719
Reviewed HEAD: `4b8c39abc5f24df98bd5aad6ee64bcf5cb4c7a1f`
Report: https://github.com/yxieca/sonic-review-reports/pull/104

## Comment without approval

Static source review of `4b8c39abc5f2` found no blocking code defects — strict `get_pdu_controller(switch_host, require_complete=True)` lookup before config mutation, independent inventory SSH ports, `PR_SET_CHILD_SUBREAPER` + `psutil` descendant cancellation, and the AST unit-test updates all look solid.

Before approval, two readiness/metadata items and a few minor nits to clarify:

1. **Physical hardware validation of the PSU fallback:** The attached `202608` run skipped `test_bmcctld_power_on_delay` (`No PDU controller wired`), so `do_system_power_cycle()`, both `Power Loss` reboot-cause assertions, and cooling-aware startup timing have not yet been verified on an allowlisted `Arista-7060XE7-64PRS` chassis without a PDU. Could you share a passing no-PDU hardware run (with image version and commit) exercising this fallback?
2. **Contradictory `202608` backport/tested checkboxes:** Both **Back port request** and **Tested branch** check `202608` (adding `Request for msft-202608 branch` and `Tested for msft-202608 Branch`), while the description says *"no backport requested or fresh target-branch hardware validation of the PSU fallback established"* with no linked tracking issue. Could you uncheck `202608` if no backport is intended, or link the tracker and attach passing `202608` evidence for `test_bmcctld_power_on_delay`?
3. **Minor non-blocking nits:**
   - `tests/common/platform/bmc_utils.py:94-97, 113-116`: Move `root = psutil.Process(worker.pid)` inside `try ... finally: worker.join(timeout=10)` with a `psutil.NoSuchProcess` guard on `Process`/`suspend()`, and consider naming `PR_SET_CHILD_SUBREAPER = 36` with explicit `libc.prctl` `argtypes`/`restype`.
   - `tests/common/unit_tests/unit_test_bmcctld_startup.py:18, 275, 305` & `README.md`: Add a short comment on `except psutil.NoSuchProcess: pass` (line 275, CodeQL `#4821520303`), replace the stale `os.killpg` assertion (line 305) with `_cancel_psu_command_tree`, and note that `psutil` is imported unconditionally at collection time (or import lazily).
   - Also worth responding to `@sdszhang`'s suggestion on a per-SKU handler map (`PSU_POWER_CYCLE_HANDLERS`) for future multi-vendor extensibility.

Static source review only; no reviewer pytest or hardware BMC execution performed. Reviewed HEAD: `4b8c39abc5f24df98bd5aad6ee64bcf5cb4c7a1f`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/104

## Approve with comment

Static source review of `4b8c39abc5f2` looks clean — approving the source implementation.

- Strict `get_pdu_controller(switch_host, require_complete=True)` resolution before `CONFIG_DB` mutation prevents lookup errors from selecting the disruptive PSU fallback and skips unlisted SKUs cleanly.
- Independent inventory SSH ports for BMC and Switch-Host, Linux `PR_SET_CHILD_SUBREAPER` + recursive `psutil` process-tree cancellation, and the updated AST unit tests address the earlier safety and reliability findings.

**Readiness & optional follow-ups (separate from source acceptance):**
- Physical no-PDU `Arista-7060XE7-64PRS` validation of `test_bmcctld_power_on_delay` and reconciliation of the contradictory `202608` backport/tested checkboxes remain outstanding before merge/backport.
- Optional nits: guard `psutil.Process(worker.pid)` / `root.suspend()` inside `try ... finally: worker.join(timeout=10)` (`bmc_utils.py:113-116`), add a comment on `unit_test_bmcctld_startup.py:275` (`except psutil.NoSuchProcess: pass`), and update the stale `os.killpg` assertion at line 305.

Static source review only; no reviewer pytest or hardware BMC execution performed. Reviewed HEAD: `4b8c39abc5f24df98bd5aad6ee64bcf5cb4c7a1f`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/104


</details>
