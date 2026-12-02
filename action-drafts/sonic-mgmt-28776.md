<!-- evidence-qualification-hold-20261201-2330-report37-b0dc8046d6f91cb9c339f122b5e503e26963a2c6 -->

**Historical drafts — inactive pending evidence qualification.**

**Needs Report Update — evidence qualification incomplete.** The identical-tree DCO correction and bounded source assessment are retained, but saved independent run summaries are capped and canonical full-final/source-read validation remains missing. A new author reply explains that the IxNetwork-specific CRC view is unavailable on the TestCenter backend and standard OTG port metrics do not expose a CRC counter (https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4766073797). This is an attributed scope explanation pending bounded independent reconciliation, not proof of backend-wide compatibility or acceptance of the external question. CI remains pending separately. Historical feedback drafts are not actionable until the required reconciliation is complete.

# Human-operated target feedback drafts

**Reviewed HEAD:** `b0dc8046d6f91cb9c339f122b5e503e26963a2c6` (compared against `master` `9054124524da6d383a6f729ba43a5acee8bb3b70`)
**Report:** https://github.com/yxieca/sonic-review-reports/pull/37
**Open gates:** Unresolved external reviewer question (`sdszhang`, https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4761858729) and in-progress Azure Pipelines CI. Verify current replies and CI before submitting any feedback.

## Comment without approval

Source review observations on `b0dc8046d6f91cb9c339f122b5e503e26963a2c6`:

- **Guard check:** The four-line `if not hasattr(api, '_ixnetwork'): return` guard in `tests/common/snappi_tests/traffic_generation.py` (`check_for_crc_errors`) safely avoids the IxNetwork-only `StatViewAssistant` lookup on non-IxNetwork (`GrpcApi`) backends without weakening IxNetwork CRC failure detection, and merges cleanly with current `master` (`90541245`).
- **Nonblocking scope note (N1):** Please narrow the PR description's claim that this fixes `run_traffic()` end-to-end for `GrpcApi` backends. `_log_in_flight_stats()` in `tests/common/snappi_tests/traffic_generation.py` still unconditionally dereferences `api._ixnetwork` on the non-MACsec path before `check_for_crc_errors()` is reached (unchanged from base). Describing this patch as fixing `check_for_crc_errors()` / the non-IMIX `run_traffic_and_collect_stats()` path—or handling `_log_in_flight_stats()` in a follow-up—keeps the scope accurate.
- **Open scope question (Q1):** Please also respond to @sdszhang's open question on `tests/common/snappi_tests/traffic_generation.py:639` ("Can TestCenter have CRC checks too?", https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4761858729) — in-repo `snappi` helpers currently do not read a generic `port_metrics` CRC counter, so clarifying whether TestCenter/OTG exposes a usable CRC metric or whether CRC checking remains IxNetwork-only for now will help resolve that thread.

Evidence limits: Prior full-panel source review and inert controls are carried forward for the unchanged Git tree (`b0dc8046` amended DCO sign-off only); current-head, upstream-base (`90541245`), and discussion reconciliation was static-only (no live testbed or hardware run).
Reviewed HEAD: b0dc8046d6f91cb9c339f122b5e503e26963a2c6
Report: https://github.com/yxieca/sonic-review-reports/pull/37
Check the current target head, author replies, and CI before using this edited draft. Nothing is submitted automatically.

## Approve with comment

Source approval draft (hold until @sdszhang's open thread and CI checks are addressed, subject to independent reader review):

The four-line `if not hasattr(api, '_ixnetwork'): return` guard in `tests/common/snappi_tests/traffic_generation.py` (`check_for_crc_errors`) is a narrow, source-acceptable fix that avoids the IxNetwork-only `StatViewAssistant` crash on non-IxNetwork (`GrpcApi`) backends while preserving IxNetwork CRC error detection, and it merges cleanly against current `master` (`90541245`).

Nonblocking follow-ups:
- **N1 (`_log_in_flight_stats` scope):** Please narrow the PR description's `run_traffic()` compatibility claim (or address `_log_in_flight_stats()` in a follow-up PR), since `_log_in_flight_stats()` still dereferences `api._ixnetwork` on non-MACsec traffic before `check_for_crc_errors()` is called.
- **Q1 (TestCenter CRC scope):** Pending your reply to @sdszhang's question at https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4761858729 on whether TestCenter/OTG can support CRC checks or if skipping remains intended for now.

Evidence limits: Prior full-panel source review and inert controls are carried forward for the unchanged Git tree (`b0dc8046` amended DCO sign-off only); current-head, upstream-base (`90541245`), and discussion reconciliation was static-only (no live testbed or hardware run).
Reviewed HEAD: b0dc8046d6f91cb9c339f122b5e503e26963a2c6
Report: https://github.com/yxieca/sonic-review-reports/pull/37
Check the current target head, author replies, and CI before using this edited draft. Nothing is submitted automatically.
