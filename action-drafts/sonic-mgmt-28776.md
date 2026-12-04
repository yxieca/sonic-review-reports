<!-- required-ci-green-20261202-0130-report37-b0dc8046d6f91cb9c339f122b5e503e26963a2c6 -->

**Current remaining gate — Waiting External Review.** Required Azure.sonic-mgmt, Semgrep and EasyCLA checks are now green at the covered head. Source remains favorable with N1 nonblocking; Q1 has a source-reconciled author reply, but its external review thread remains unresolved. External reviewer disposition is the remaining gate; green CI does not resolve that discussion or establish a target approval.

# Human-operated target feedback drafts

**Reviewed HEAD:** `b0dc8046d6f91cb9c339f122b5e503e26963a2c6` (compared against `master` `9054124524da6d383a6f729ba43a5acee8bb3b70`)
**Report:** https://github.com/yxieca/sonic-review-reports/pull/37
**Open gates:** Unresolved external reviewer thread (`sdszhang` / author reply https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4766073797) and in-progress Azure Pipelines CI. Verify thread resolution and CI before submitting any feedback.

## Comment without approval

Source review observations on `b0dc8046d6f91cb9c339f122b5e503e26963a2c6`:

- **Guard check:** The four-line `if not hasattr(api, '_ixnetwork'): return` guard in `tests/common/snappi_tests/traffic_generation.py` (`check_for_crc_errors`) safely avoids the IxNetwork-only `StatViewAssistant` lookup on non-IxNetwork (`GrpcApi`) backends without weakening IxNetwork CRC failure detection, and merges cleanly with current `master` (`90541245`).
- **Nonblocking scope note (N1):** Please narrow the PR description's claim that this fixes `run_traffic()` end-to-end for `GrpcApi` backends. `_log_in_flight_stats()` in `tests/common/snappi_tests/traffic_generation.py` still unconditionally dereferences `api._ixnetwork` on the non-MACsec path before `check_for_crc_errors()` is reached (unchanged from base). Describing this patch as fixing `check_for_crc_errors()` / the non-IMIX `run_traffic_and_collect_stats()` path—or handling `_log_in_flight_stats()` in a follow-up—keeps the scope accurate.
- **Q1 thread note:** Your reply on `tests/common/snappi_tests/traffic_generation.py:639` (https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4766073797) aligns with in-repo `snappi` usage (`port_metrics` callers in-repo do not read a CRC counter). Holding formal approval until @sdszhang's thread is resolved and CI completes.

Evidence limits: Prior full-panel source review and inert controls are carried forward for the unchanged Git tree (`b0dc8046` amended DCO sign-off only); current-head, upstream-base (`90541245`), and author-reply reconciliations were static-only (no live testbed, hardware run, or external TestCenter SDK schema inspection).
Reviewed HEAD: b0dc8046d6f91cb9c339f122b5e503e26963a2c6
Report: https://github.com/yxieca/sonic-review-reports/pull/37
Check the current target head, thread resolution, and CI before using this edited draft. Nothing is submitted automatically.

## Approve with comment

Source approval draft (hold until @sdszhang's open thread is resolved and CI checks complete, subject to independent reader review):

The four-line `if not hasattr(api, '_ixnetwork'): return` guard in `tests/common/snappi_tests/traffic_generation.py` (`check_for_crc_errors`) is a narrow, source-acceptable fix that avoids the IxNetwork-only `StatViewAssistant` crash on non-IxNetwork (`GrpcApi`) backends while preserving IxNetwork CRC error detection, and it merges cleanly against current `master` (`90541245`).

Nonblocking follow-up:
- **N1 (`_log_in_flight_stats` scope):** Please narrow the PR description's `run_traffic()` compatibility claim (or address `_log_in_flight_stats()` in a follow-up PR), since `_log_in_flight_stats()` still dereferences `api._ixnetwork` on non-MACsec traffic before `check_for_crc_errors()` is called.

Evidence limits: Prior full-panel source review and inert controls are carried forward for the unchanged Git tree (`b0dc8046` amended DCO sign-off only); current-head, upstream-base (`90541245`), and author-reply reconciliations were static-only (no live testbed, hardware run, or external TestCenter SDK schema inspection).
Reviewed HEAD: b0dc8046d6f91cb9c339f122b5e503e26963a2c6
Report: https://github.com/yxieca/sonic-review-reports/pull/37
Check the current target head, thread resolution, and CI before using this edited draft. Nothing is submitted automatically.
