# Archived source review — target merged

<!-- monitor-archive37-20261215-1530 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28776 · Report: https://github.com/yxieca/sonic-review-reports/pull/37

The target merged at `2026-12-15T22:53:28Z`, terminal HEAD `f6d30f9f481fb8e1111eb3d841a084056b002a7d`, merge commit `e4fecfb17614d079c09e6812f08a7276e645f34d`. A [current-head external approval](https://github.com/sonic-net/sonic-mgmt/pull/28776#pullrequestreview-6361646568) preceded merge. No verified assistant-submitted approval preceded merge; this does not establish that the report was unused or ignored.

## Terminal finding outcomes and source limits

- **Q1 — warning request source-corrected:** the five-line warning at the terminal head identifies the API type and IxNetwork-statistics requirement before returning. The author reply and later external approval are credited. Thread resolution and merge are not used as substitutes for source evidence, nor as proof of general TestCenter CRC support.
- **N1 — retained nonblocking inherited limitation:** `_log_in_flight_stats()` still requires `api._ixnetwork` on the non-MACsec path. The narrow guard does not establish universal backend compatibility. The separately tracked framework follow-up was explicitly nonblocking.
- **Original completed review preserved:** the original three independent general passes, separate SME and coordinator grounding are retained and verified, not rerun. They cover the earlier guard revision and previously reconciled identical-tree amendment; they are not relabeled final-base integration evidence.
- **Later warning/base qualification remains incomplete:** the bounded warning assessment was not a fresh full panel. Its earlier source-result projection qualification and broader current-base integration limitation are preserved in history; no final-base/runtime qualification is inferred from merge. Archival preserves the valid completed earlier review and these later limits; it does not clear them or accept the target implementation anew.

All temporary reader actions are retired. Earlier waiting-state prose and reader links/drafts below are historical only, not submission instructions. No target feedback, target merge, new source panel, test or CI retry was performed by this lifecycle update.

## Historical drafts — inactive

## Current warning correction and qualification — 2026-12-15 UTC

<!-- monitor37-bounded-followup-20261215-0030 -->
**Needs Report Update / Coverage Incomplete.** Target remains OPEN at HEAD `f6d30f9f481fb8e1111eb3d841a084056b002a7d` against observed BASE `c6ae91c3f535820406e4ee619a8754c348b8db9c`. Previously completed full review and exact-head history remain preserved; this is a bounded warning-fix assessment, not a fresh full panel.

| ID | Current disposition |
|---|---|
| Q1 | Warning request source-corrected: [the five added lines](https://github.com/sonic-net/sonic-mgmt/blob/f6d30f9f481fb8e1111eb3d841a084056b002a7d/tests/common/snappi_tests/traffic_generation.py#L643-L647) log the API type and IxNetwork-statistics requirement before the early return. The [author response](https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4926132976) matches the inspected source. Existing external thread remains unresolved pending reviewer disposition; no duplicate feedback needed. |
| N1 | Nonblocking inherited scope limit retained: `_log_in_flight_stats()` still uses `api._ixnetwork` on the non-MACsec path. The narrow CRC guard is not universal backend support. The [framework follow-up](https://github.com/sonic-net/sonic-mgmt/issues/29916) was explicitly declared nonblocking by its requesting reviewer. |
| Introduced source blockers | None established in the warning-only correction. |
| Current-base qualification | Not complete. Direct base-versus-head includes substantial upstream evolution; it is not evidence that the five-line warning introduced those differences or reverted them in the PR contribution. Broader integration is not certified by this bounded pass. |

Coordinator compared the complete old/new source and statically parsed the changed function: the only old-to-new file edit is the warning, the `hasattr` predicate and IxNetwork statistics branch are unchanged, and the module logger is defined. The PR's three-dot diff retains one changed file. No target code was imported or executed. A separate independent **SME lens** completed the bounded source cross-check; its final is retained, but supported export masks **30 of 42** tool-response contents. This limits independent source-result qualification; current coverage remains incomplete and historical drafts stay inactive. The original completed coverage is not erased or relabeled as new evidence.

External review acceptance, current required CI and live TestCenter/IxNetwork qualification remain separate. No runtime test, native build, CI retry, target feedback, approval or merge was performed. No additional reader decision is needed for the already-raised warning request.

## Inactive historical drafts

Do not submit historical drafts.

<details><summary>Prior draft text retained for history only</summary>

## Current author follow-up — 2026-12-15 UTC

<!-- monitor37-warning-request-4924357710 -->
**Waiting Author Response.** The target remains OPEN at unchanged reviewed HEAD `b0dc8046d6f91cb9c339f122b5e503e26963a2c6`. In the [existing Q1 discussion](https://github.com/sonic-net/sonic-mgmt/pull/28776#discussion_r4924357710), the external reviewer now requests a warning before the non-IxNetwork early return, so skipped CRC checking is visible. The proposed message identifies the API type and explains that the implementation requires IxNetwork REST statistics. The reviewer separately opened [framework issue #29916](https://github.com/sonic-net/sonic-mgmt/issues/29916) and explicitly says that framework work should **not block this narrow crash fix**.

This is an attributed existing reviewer request, not a newly discovered blocking source defect or an assistant-submitted Changes Requested review. The previous source-favorable assessment and completed independent coverage remain retained at the unchanged head; no new source review or runtime qualification is claimed. N1 remains a nonblocking inherited compatibility/documentation scope limit. Q1's backend-neutral CRC question has an author explanation and now a concrete warning request awaiting the author. The thread remains unresolved. No duplicate target feedback or additional report decision is needed for this already-raised request.

| ID | Kind / priority | Current disposition |
|---|---|---|
| N1 | Nonblocking inherited scope limit | Retained: narrow the broad non-IxNetwork compatibility claim; `_log_in_flight_stats()` remains outside this narrow crash fix. Not claimed corrected. |
| Q1 | External reviewer question / nonblocking observability follow-up | Author explained current CRC limitations; reviewer requests a warning before skipping. Awaiting author change/reply in the existing linked thread. Framework redesign explicitly deferred and not a merge condition from that reviewer. |

Source acceptance, external review, CI and hardware/runtime qualification remain separate. Existing drafts are inactive during this author follow-up; no target action, test, build, CI retry or merge was performed.

## Inactive historical drafts

Do not submit these historical drafts while the existing author follow-up is pending.

<details><summary>Prior draft text retained for history only</summary>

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

</details>

</details>
