<!-- evidence-qualification-hold-20261201-2330-report10-9f8dc11ea64dfa6b9e33afb58e71d25436238aee -->

**Historical drafts — inactive pending evidence qualification.**

**Needs Report Update — evidence qualification incomplete.** The latest bounded source correction is retained, but complete independent role finals and canonical source-read responses have not been retained and validated. Saved role summaries/display excerpts are capped; the separately recorded older Q3/Q5 receipt gap also remains. This is an evidence-retention limitation, not a new code defect or rejection of the credited correction. External review and startup/security gates remain separate. Historical feedback drafts are not actionable until the required reconciliation is complete.

# Action drafts — sonic-platform-daemons #923

Reviewed HEAD: `9f8dc11ea64dfa6b9e33afb58e71d25436238aee` (delta from `ea5e907b411a882410f06a31e3fb5fc1c219e22a`, base `31d94a8856e27d1d3a86a16e7cf5ef75dd744ae5`)
Report PR: https://github.com/yxieca/sonic-review-reports/pull/10

> Note: Existing external human gates remain open (formal Changes Requested review `5633988976`, unresolved startup/guard thread `4635132744`/`4637675195`, and open HALT/status/TLS/RPC-auth threads). Prior approval `6026130844` at `ea5e907b41` was externally dismissed. Check current head and gate status before posting.

## comment

Reviewed the delta `ea5e907b -> 9f8dc11e` (`[bmcctld]: Remove the clean-up of a previous run`) and comment https://github.com/sonic-net/sonic-platform-daemons/pull/923#issuecomment-7327350406 at HEAD `9f8dc11ea64dfa6b9e33afb58e71d25436238aee`.

No new blocking implementation defect was found in this delta:
- Removing `_sweep_stale_rm_rows()`, `_drain_on_stop()`, `ActionQueue.notify_all()`/`drain()`, the `init_host_state()` stale-operation rewrite, and the `run()` `try/finally` wrapper aligns restart and exception teardown behavior back toward base `31d94a88`.
- On liquid-cooled systems, a retained `IN_PROGRESS` `POWER_ON`/`POWER_OFF`/`GRACEFUL_SHUT` Rack Manager row still inhibits automatic startup power-on via `_rack_mgr_power_cmd_executed()` (`sonic-bmcctld/scripts/bmcctld:2079-2096`), and `_handle_rack_mgr_command()` ignores replayed `IN_PROGRESS` rows on restart.
- Removing `ActionQueue.notify_all()` adds at most the existing 1.0s `action_queue.get(timeout=1.0)` polling interval on stop.

Nonblocking note: the comment's phrasing ("Only effect logs and op_result, no behaviour change") is slightly broader than exact source behavior, since abandoned/queued Rack Manager commands now remain `IN_PROGRESS` permanently across restarts (matching base, with no terminal status sent to Rack Manager) and an unhandled exception after `event_thread.start()` exits `run()`/`main()` without joining the daemon thread (also matching base).

Existing external human gates remain separate and unchanged by this delta:
- Startup/guard scope discussion (https://github.com/sonic-net/sonic-platform-daemons/pull/923#discussion_r4635132744 / https://github.com/sonic-net/sonic-platform-daemons/pull/923#discussion_r4637675195) and formal Changes Requested review `5633988976`.
- Open HALT/status/TLS/RPC-authorization threads (`4739827272`, `4739865506`, `4739911430`, `4739994980`).
- Prior approval `6026130844` at `ea5e907b41` was externally dismissed and is not a current approval.

Static source review only (bounded independent delta review over `ea5e907b -> 9f8dc11e` with prior full-panel coverage at `ea5e907b` preserved for unchanged files; no reviewer tests, native/gNMI/Redis/TLS/power execution, or CI retries). Full report: https://github.com/yxieca/sonic-review-reports/pull/10

## approve

Reviewed the delta `ea5e907b -> 9f8dc11e` (`[bmcctld]: Remove the clean-up of a previous run`) and comment https://github.com/sonic-net/sonic-platform-daemons/pull/923#issuecomment-7327350406 at HEAD `9f8dc11ea64dfa6b9e33afb58e71d25436238aee`.

No new blocking implementation defect was found in this delta. Removing prior-run Rack Manager sweeping, `init_host_state()` stale-operation rewriting, stop-time queue draining, and the `run()` `try/finally` wrapper aligns restart and exception teardown behavior back toward base `31d94a88`, while preserving liquid-cooled startup power-on suppression for retained `IN_PROGRESS` `POWER_ON`/`POWER_OFF`/`GRACEFUL_SHUT` rows (`sonic-bmcctld/scripts/bmcctld:2079-2096`).

Note: this source approval does not resolve or override existing external human review gates (startup/guard scope discussion at https://github.com/sonic-net/sonic-platform-daemons/pull/923#discussion_r4637675195, formal Changes Requested review `5633988976`, and open HALT/status/TLS/RPC-authorization threads `4739827272`, `4739865506`, `4739911430`, `4739994980`). Check that those gates are reconciled before approving.

Static source review only (bounded independent delta review over `ea5e907b -> 9f8dc11e` with prior full-panel coverage at `ea5e907b` preserved for unchanged files; no reviewer tests, native/gNMI/Redis/TLS/power execution, or CI retries). Full report: https://github.com/yxieca/sonic-review-reports/pull/10
