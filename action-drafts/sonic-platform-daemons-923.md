# Archived source review — target MERGED

<!-- terminal-archive-report10-20261204 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/923 · Report: https://github.com/yxieca/sonic-review-reports/pull/10

The target merged at `2026-12-03T20:42:40Z` with merge commit `0bb95cb305ce19ae9c5c628cc448b6eb8da5f760` and terminal target HEAD `b5bc2d4b717f919976fc01ece7f599456af7acf6`. A historical assistant approval at the earlier covered head was subsequently DISMISSED (https://github.com/sonic-net/sonic-platform-daemons/pull/923#pullrequestreview-6026130844); it is not effective terminal-head clearance. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| Q5 / Q6 | CN authorization, certificate peer-name provisioning and existing integration-test evidence questions remain unresolved and attributed. No verification bypass was adopted or endorsed. |
| Q3 / other historical items | Original stable IDs, corrected findings and dissent remain preserved below. Isolated historical canonical evidence qualifications remain unresolved. |
| Coverage | Original completed independent panel and bounded source/security reconciliations preserved. Latest external questions were not independently completed before target merge; no new fix or source clearance inferred. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

<!-- report-monitor-20261202-2330-10 -->

## 2026-12-03 — Current revision and evidence status

**Needs Report Update / Coverage Incomplete; target-action drafts remain inactive.** Target HEAD remains `b5bc2d4b717f919976fc01ece7f599456af7acf6` (BASE `31d94a8856e27d1d3a86a16e7cf5ef75dd744ae5`). A new reviewer [asks for the server-side CN authorization code](https://github.com/sonic-net/sonic-platform-daemons/pull/923#discussion_r4780874705), following the author’s earlier claimed CN-to-role behavior, and [requests certificate-name validation details and existing bmcctld integration-test evidence](https://github.com/sonic-net/sonic-platform-daemons/pull/923#pullrequestreview-6164872381). These questions relate to retained Q5/Q6 and are not confirmed new code defects. The new external approval and reported9/9 qualified coverage do not settle these security-contract questions or remove the isolated historical evidence qualifications. Earlier bounded source reconciliation remains preserved; external testing is not newly executed validation.

No target feedback, approval or merge is authorized by this notice. Prior reasoning, stable finding IDs and dated discussion history are retained below.

## Retained historical drafts — not actionable

<!-- report10-qualified-reconcile-4779232388-4779345427-20261202 -->

**Status: Waiting External Review (HELD — qualifying reconciliation of author replies `4779232388` + `4779345427` complete at unchanged HEAD `b5bc2d4b`; no target feedback posted).**

Author replies corroborate that Switch-Host gNMI server certificates use a random name and propose fixed IP (`169.254.100.2`), fixed hostname (`switch-host.bmc-link.sonic`), or skipping hostname/IP verification, plus optional configurability. No code change or bypass has been adopted at `b5bc2d4b`. Skipping hostname/IP verification is flagged as a security red flag on privileged HALT RPCs; configurable `server_name` preserving strict TLS verification is the recommended direction. `Q6` and `Q5` remain Open; drafts remain inactive.

---

<!-- report10-coverage-hold-4779232388-4779345427-20261202 -->

**Status: Needs Report Update — drafts inactive.**

Required independent source-review coverage for author replies [4779232388](https://github.com/sonic-net/sonic-platform-daemons/pull/923#discussion_r4779232388) and [4779345427](https://github.com/sonic-net/sonic-platform-daemons/pull/923#discussion_r4779345427) at unchanged HEAD `b5bc2d4b717f919976fc01ece7f599456af7acf6` remains incomplete. The earlier completion description is withdrawn; existing findings and dated history remain preserved, and drafts remain inactive.

---

<!-- report10-reconcile-replies-4779232388-4779345427-20261202 -->

**Status: Waiting External Review (HELD — reconciled author replies `4779232388` + `4779345427` at unchanged HEAD `b5bc2d4b`; no target feedback posted).**

Author replies confirm Switch-Host gNMI server certs use a random name and float 3 options (fixed IP `169.254.100.2`, fixed hostname `switch-host.bmc-link.sonic`, or skipping hostname/IP verification) plus optional configurability. No code change or bypass has been adopted at `b5bc2d4b`. Skipping hostname/IP verification is flagged as a security red flag (weakens mTLS peer-identity binding on privileged HALT RPCs; do not adopt without explicit security sign-off); configurable `server_name` preserving strict TLS verification is the recommended path. `Q6` and `Q5` remain Open.

---

<!-- report10-reconcile-b5bc2d4b-20261202 -->

**Status: Waiting External Review (HELD — no target feedback posted).**

Delta `9f8dc11e -> b5bc2d4b` (`[bmcctld]: Restore the clean-up of a previous run`) cleanly restores the exact `ea5e907b` tree (`abe5ccba8eff55ff343de5d610afa6dc0c9b8ca8`, 0 changed files vs `ea5e907b`) with no new code defect. Existing external human gates (`5633988976`, `Q1`–`Q5`) and the newly raised `GNOI_SERVER_NAME` TLS server-name contract question (`Q6`, `4779069520`) remain open between author and external reviewers; no duplicate target feedback is staged.

---

<!-- report10-hourly1830-20261202 -->

**Historical drafts — inactive pending current evidence reconciliation.**

**Needs Report Update — current evidence reconciliation pending.** The target advanced from covered 9f8dc11ea64dfa6b9e33afb58e71d25436238aee to b5bc2d4b717f919976fc01ece7f599456af7acf6. Current source and reached contracts require changed-scope reconciliation; the prior favorable delta is historical, not current-head clearance. The external reviewer asks to restore prior-run cleanup (https://github.com/sonic-net/sonic-platform-daemons/pull/923#issuecomment-7364494178) and questions whether the configured server name matches the switch-host gNMI certificate (https://github.com/sonic-net/sonic-platform-daemons/pull/923#discussion_r4779069520). These are attributed review questions, not independently confirmed defects or accepted fixes. Existing startup/guard/security discussions, dismissed prior approval and the isolated historical Q3/Q5 receipt qualification remain preserved.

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
