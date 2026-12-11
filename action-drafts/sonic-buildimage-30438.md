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
