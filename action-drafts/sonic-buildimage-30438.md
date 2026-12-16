<!-- monitor105-changed-4cac021e-20261216-0330 -->
## Current changed-source assessment — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-buildimage/pull/30438 · Report: https://github.com/yxieca/sonic-review-reports/pull/105  
HEAD `4cac021e6e827e271622dffd7cfc7f48de9f9645` · BASE `9ffbe3c0a06be3f5bf3b1d11ee0aa09685ba6459` · previous assessed HEAD `453343423b58ab4194b7ae3d165542919bad3486`.

**The reported startup read-before-watch race (R1) and service start-limit nit (N1) are corrected in source. No additional confirmed introduced blocking code defect was established.** Existing architecture/hardware/backport qualification remains unverified. **Needs Report Update / Coverage Incomplete** applies to the precise independent-final evidence gap below; current target-action drafts remain inactive. Original completed coverage and the separate larger historical intake contract are preserved, not represented as fulfilled by this changed-scope assessment.

### Current issue index

| ID | Kind / current disposition |
|---|---|
| R1 | Original P2 startup race: source correction credited for the read-before-watch interval; successful watch activation and hardware-readiness assumptions remain explicit. Not a current confirmed blocker. |
| R2 | Existing external architecture/lifecycle/backport qualification hold, not a newly identified shell-code defect. Platform-owner resolution, image/log evidence and tracking remain outstanding. |
| N1 | Original grounded service start-limit nit: corrected by `StartLimitIntervalSec=0`; no blanket unlimited-trigger or cross-version-backoff guarantee. |
| Q1 | Prior unconditional boot overwrite/feature-enable premise superseded by inherited current BASE code: initialization now sets missing per-field defaults and preserves existing values; no unconditional `CONSOLE_SWITCH` enable is present. |
| Q2 | Existing detach-write-failure/getty behavior and live package-upgrade/removal policy remain unqualified; no new demonstrated regression is asserted. |

### Source correction and exact boundaries

The author [acknowledges and links the startup correction](https://github.com/sonic-net/sonic-buildimage/pull/30438#issuecomment-7767902847). This assessment independently checked the current source, not only that acknowledgment:

- **R1 — watch before sampling:** the [path unit](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/sonic-platform-modules-nvidia-bmc/systemd/nvidia-bmc-console-mux-reconcile@.path#L24-L31) now orders `Before=console-monitor-proxy@%i.service`. The [attach path](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/sonic-platform-modules-nvidia-bmc/scripts/nvidia-bmc-console-mux.sh#L86-L114) creates the attached marker before sampling `pwr_down`; an earlier power-on is seen by that sample, while a later write can trigger the armed watch. The reconcile service no longer waits for an already-active proxy, so it can act during startup. This fixes the original read-before-watch interval when watch activation and hardware files are available.
- **Detach correction:** [detach and reconcile](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/sonic-platform-modules-nvidia-bmc/scripts/nvidia-bmc-console-mux.sh#L116-L164) share a lock. Detach removes the marker and writes0 under it; a normal late reconcile checks the marker under that same lock and does not undo detach. This is source reasoning, not measured systemd/hardware execution.
- **N1 — rate limiting:** the [oneshot service](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/sonic-platform-modules-nvidia-bmc/systemd/nvidia-bmc-console-mux-reconcile@.service#L25-L35) disables its service start limit and retries failed passes. The path unit has its own trigger limits; the configured stepped-backoff keys depend on target systemd support. Neither a persistent-error retry guarantee nor an image-version qualification is claimed.
- **Lifecycle limits retained under R2:** the path now watches only `pwr_down`, not `uart_sel`; an external mux-only write after reconciliation is therefore not independently watched. Also, [the initial `mux_present` check](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/sonic-platform-modules-nvidia-bmc/scripts/nvidia-bmc-console-mux.sh#L131-L142) returns success when the mux is not yet writable, so that early exit does not schedule an error retry. The coordinator additionally checked the target-pinned hw-management dependency: its physical-button helper writes power then mux, but has no caller in the inspected dispatch path; the active power-control start path writes only power. A later mux-only write is therefore a conditional boundary, not a confirmed reachable regression. The complete proxy lifecycle and hardware readiness still require qualification. No claim that every boot/power transition is solved.
- **Q1 — inherited correction:** current [console initialization](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/aspeed-platform-services/scripts/sonic-switchcpu-console-init.sh#L60-L82) preserves existing CONFIG_DB field values and only supplies missing defaults. This helper is byte-identical between current HEAD and BASE; credit the current behavior without attributing the inherited change to this PR.
- **Q2 — unchanged limits:** [detach](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/sonic-platform-modules-nvidia-bmc/scripts/nvidia-bmc-console-mux.sh#L116-L129) still attempts getty restoration after logging a failed mux write. The package [installation rules](https://github.com/sonic-net/sonic-buildimage/blob/4cac021e6e827e271622dffd7cfc7f48de9f9645/platform/aspeed/sonic-platform-modules-nvidia-bmc/debian/rules#L47-L59) explicitly install the helper, drop-in and reconcile units, but do not by themselves establish live upgrade/removal behavior.

### Discussion and remaining qualification

The [existing external review](https://github.com/sonic-net/sonic-buildimage/pull/30438#pullrequestreview-5985240908) already asks for the architecture-owner resolution for `uart_sel=3`, acceptance of shared `ttyS12`/kernel-message interleaving, tested images and mux-specific lifecycle evidence. The current target description names general console tests, but still does not attach that qualification or complete the backport issue/work-item and master tested-branch fields. Its statement that both mux and power paths are watched is also outdated: current source watches only `pwr_down`. These are not new target feedback submissions. Repeated pipeline-start commands and acknowledgments do not establish passing CI or lifecycle evidence. Prior approvals are dismissed; no current approval by this review is claimed.

### Actual review coverage and retained history

Two independent general roles and a separate SME role finished through platform-enforced read/list-only jobs, with coordinator source grounding. The second general role initially read only metadata/delta/discussion while claiming fuller coverage; that claim was rejected and retained. A bounded **same-original-role** missing-source continuation explicitly corrected the claim, but still substituted patch content for full changed HEAD-file reads and listed its parent artifact directory despite the packet-only restriction. That continuation is excluded from independent coverage; no replacement panel was launched. The SME final is fully visible in its supported retained export. The first-general tool audit confirms full changed-source reads, but its supported export masks the final and its visible history projection still declares display truncation. **The first-general final-evidence gap and second-general source/boundary qualification remain open; this is not full fresh-panel acceptance.** Masked source-result projections are recorded separately and are not themselves a reason to reject otherwise qualified role coverage.

All 102 audited tool calls used only read/list; 52 source-result projections were masked. One parent-directory listing in the second-general continuation violated its path boundary (no peer file-content read was observed); that continuation is excluded, while unaffected source evidence is preserved. No completed role was replaced or rerun merely to conceal collection limits. No native test, import/evaluator, build, DUT/hardware action, target feedback/review/approval/merge, target label edit or CI retry was performed. Original R1/R2/N1/Q1/Q2 history and older inactive drafts remain below as historical evidence, superseded only as stated here.

[Named report status page — target actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30438.html).

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

# Current draft status — inactive; do not submit

## 2026-12-08 — existing target discussion; author response is next

At unchanged HEAD `453343423b58ab4194b7ae3d165542919bad3486`, the [new external startup-race comment](https://github.com/sonic-net/sonic-buildimage/pull/30438#issuecomment-7529379421) already raises R1 and the N1 start-limit suggestion. Its [follow-up](https://github.com/sonic-net/sonic-buildimage/pull/30438#issuecomment-7529401664) explicitly links this report and asks the author to check. R2's architecture-owner/lifecycle-evidence hold already exists in [the prior target review](https://github.com/sonic-net/sonic-buildimage/pull/30438#pullrequestreview-5985240908), with [backport metadata guidance](https://github.com/sonic-net/sonic-buildimage/pull/30438#issuecomment-6982876642). All retained concerns therefore have existing target discussion: **Waiting Author Response**, with no distinct new feedback to duplicate.

This is discussion reconciliation, not an additional source pass, author acceptance, verified fix or hardware reproduction. Original R1/R2/N1 and Q1/Q2 reasoning remains below; the larger original intake coverage receipt is still parked with its existing owner, and is not satisfied by this update. No target feedback or CI retry was submitted. Historical drafts are inactive pending a substantive author response and exact-revision reconciliation.

## Historical drafts — superseded for submission, retained for audit

# Action Drafts: sonic-net/sonic-buildimage#30438

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/30438
- **Reviewed HEAD:** `453343423b58ab4194b7ae3d165542919bad3486`
- **Recommended Action:** `request-changes`

## Draft — Request Changes

```markdown
Reviewed HEAD `453343423b58`. The shell helper, udev/console device files, and Debian packaging are clean and well-scoped to `arm64-aspeed_nvidia_ast2700_bmc-r0`. Requesting changes on one systemd startup/reconciliation race and one unresolved qualification/evidence hold:

1. **Startup/reconciliation window can leave `uart_sel=0` indefinitely (`nvidia-bmc-console-mux-reconcile@.path:38-45`, `10-nvidia-console-mux.conf:42-47`, `nvidia-bmc-console-mux.sh:68-89`):** When `console-monitor-proxy@0.service` starts while `pwr_down=1` (host off) or before `hw-management` creates `/run/hw-management/system/uart_sel`, `attach` stops `serial-getty@ttyS12` and exits `0` without setting `uart_sel=3`. Because `nvidia-bmc-console-mux-reconcile@0.path` starts `After=console-monitor-proxy@0.service` and `PathModified=` is edge-triggered, a host power-on (`pwr_down=0`, where `power_on()` does not write `uart_sel`), late `hw-management` readiness, or mux move between `attach` and `.path` watch arming is missed, leaving the proxy active with `uart_sel=0`. Please add a watch-then-reconcile handshake (run a one-shot `reconcile` after the `.path` watches are armed and the proxy is active, and optionally order `After=hw-management.service` if present on BMC).
2. **Unresolved HLD exception, lifecycle test evidence, and `202608` backport metadata (`nvidia-bmc-console-mux.sh:22-37`):** HEAD `45334342` removed the open Auto-Switch HLD exception note for `uart_sel=3` without recording the platform/architecture-owner resolution (including shared `ttyS12` kernel-console interleaving). Please link/confirm that resolution, add tested image version + mux lifecycle test results (host shutdown/startup while attached, host-off attach -> power-on, proxy restart, `config console disable`), and fill in the `202608` backport tracking issue/ADO item and `Tested branch` checkboxes.
3. **Nit (`nvidia-bmc-console-mux-reconcile@.service:24-32`):** Consider adding `StartLimitIntervalSec=0` under `[Unit]` so rapid `pwr_down`/`uart_sel` writes cannot trip systemd's default `5/10s` start limit on the oneshot reconciler.
```

## Draft — Comment Only

```markdown
Reviewed HEAD `453343423b58`. The shell helper, device files, and Debian packaging look clean and well-scoped. Two items to clarify/address before merge:

1. **Startup/reconciliation window (`nvidia-bmc-console-mux-reconcile@.path:38-45`, `nvidia-bmc-console-mux.sh:68-89`):** Because the `.path` unit starts `After=console-monitor-proxy@%i.service` and `PathModified=` is edge-triggered, a host power-on (`pwr_down=0`) or late `hw-management` init between `attach` and watch arming is missed, leaving `uart_sel=0` indefinitely. Running an unconditional one-shot `reconcile` once the `.path` unit is active closes this window.
2. **Qualification & backport tracking:** Please confirm the architecture-owner resolution for `uart_sel=3` (removed from the script comment in `45334342`), attach mux lifecycle test evidence + image version, and complete the `202608` backport tracking field and `Tested branch` checkboxes.
3. **Nit:** Adding `StartLimitIntervalSec=0` under `[Unit]` in `nvidia-bmc-console-mux-reconcile@.service` avoids hitting systemd's default `5/10s` burst limit during rapid power transitions.
```

</details>
