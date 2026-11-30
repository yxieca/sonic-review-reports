# Archived source review — target MERGED

<!-- terminal-archive-report55-20261129 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/944 · Report: https://github.com/yxieca/sonic-review-reports/pull/55

The target merged at `2026-11-30T00:23:03Z` with merge commit `090b189ad119c67041c1066b7a419ed673756bdc`. Reviewed terminal HEAD: `570200a7ba4b5063db8a827f464e4275de948294`. No verified assistant-submitted source approval preceded the target merge. External approval explicitly describes its two inline observations as nonblocking follow-ups. This does not prove the remaining recorded source concerns were fixed, or that the report was unused or ignored.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 / R2 / R5 / R6 / R7 / R9 / R11 / R12 | Previously verified source corrections retained. |
| R3 / R8 / R13 / R14 | Recorded conditional source concerns unresolved in this assessment; target merge is not fix evidence. |
| R10 | Partly corrected; residual completion race explicitly tracked as a nonblocking external follow-up: [discussion](https://github.com/sonic-net/sonic-platform-daemons/pull/944#discussion_r4733863963). Acquisition concerns are not inferred fixed. |
| R4 | Declared late-configuration limitation retained. |
| N1 / N2 / N4 | Previously fixed nonblocking concerns retained. |
| N3 / N5 | Qualified nonblocking notes retained; merge does not establish correction. |
| Q1 / Q3 / Q4 | Prior retired/addressed dispositions retained. |
| External download duplicate-delivery observation | [Nonblocking follow-up](https://github.com/sonic-net/sonic-platform-daemons/pull/944#discussion_r4733863970) retained as external static-review evidence, not a newly independently validated finding. |

Temporary actions are retired. Earlier readiness states and reader drafts below are historical, not current submission instructions. Original full independent coverage and subsequent changed-scope checks, dissent, source history and validation limits are preserved. Installed-image qualification is not inferred from merge or external CI. No target merge, feedback, native test, build or CI retry was performed during archival.

## Historical drafts — not actionable

# Feedback drafts for daemons #944

Report: https://github.com/yxieca/sonic-review-reports/pull/55
Revision: `570200a7ba4b5063db8a827f464e4275de948294`

## Questions

Could you address or clarify the distinct ownership-read recovery gap and carried source concerns?

Ownership-read recovery: https://github.com/sonic-net/sonic-platform-daemons/blob/570200a7ba4b5063db8a827f464e4275de948294/crates/ycabled/src/cli.rs#L1333-L1369 and https://github.com/sonic-net/sonic-platform-daemons/blob/570200a7ba4b5063db8a827f464e4275de948294/crates/ycabled/src/db.rs#L643-L656. Current-command/result/response checks use a DB read that logs HGETALL failures and returns None. A valid delivered or executed command can therefore be treated as withdrawn after an isolated read failure, with no completion retry or new notification; a result check can fail while a later response succeeds. Please use fallible ownership reads and distinguish failed observation from real absence/mismatch. Preserve already-completed hardware work for bounded publication retry or explicit recovery rather than blindly rerunning non-idempotent effects. Add controls failing only a later validation read after successful delivery.

Carried configuration-removal and mailbox concerns remain: cached actor classification still allows later hardware operations after MUX_CABLE deletion without a transceiver event, and a persistently held port can accumulate unlimited queued probes/toggles. Please revalidate membership/deliver ordered invalidation and provide bounded ordered mailbox reconciliation preserving lifecycle/latest state; verify no later driver/RPC action after configuration deletion and healthy-port progress under held-port load.

Command/argument acquisition/publication ownership and failed response writes followed by command consumption are already raised in target discussion; address them there rather than duplicating feedback. Credit the telemetry publication lock, shared namespace limits, captured arguments and conditional command-row consumption, while checking the remaining boundaries.

Reviewed 570200a7ba4b5063db8a827f464e4275de948294; source-only material review plus verified unchanged full coverage. No native tests/builds or hardware/service validation performed. Report: https://github.com/yxieca/sonic-review-reports/pull/55. Check current head/replies before submission.

## Request changes

Please resolve the ownership-read recovery gap and carried source concerns before accepting this implementation:

Ownership-read recovery: https://github.com/sonic-net/sonic-platform-daemons/blob/570200a7ba4b5063db8a827f464e4275de948294/crates/ycabled/src/cli.rs#L1333-L1369 and https://github.com/sonic-net/sonic-platform-daemons/blob/570200a7ba4b5063db8a827f464e4275de948294/crates/ycabled/src/db.rs#L643-L656. Current-command/result/response checks use a DB read that logs HGETALL failures and returns None. A valid delivered or executed command can therefore be treated as withdrawn after an isolated read failure, with no completion retry or new notification; a result check can fail while a later response succeeds. Please use fallible ownership reads and distinguish failed observation from real absence/mismatch. Preserve already-completed hardware work for bounded publication retry or explicit recovery rather than blindly rerunning non-idempotent effects. Add controls failing only a later validation read after successful delivery.

Carried configuration-removal and mailbox concerns remain: cached actor classification still allows later hardware operations after MUX_CABLE deletion without a transceiver event, and a persistently held port can accumulate unlimited queued probes/toggles. Please revalidate membership/deliver ordered invalidation and provide bounded ordered mailbox reconciliation preserving lifecycle/latest state; verify no later driver/RPC action after configuration deletion and healthy-port progress under held-port load.

Command/argument acquisition/publication ownership and failed response writes followed by command consumption are already raised in target discussion; address them there rather than duplicating feedback. Credit the telemetry publication lock, shared namespace limits, captured arguments and conditional command-row consumption, while checking the remaining boundaries.

Reviewed 570200a7ba4b5063db8a827f464e4275de948294; source-only material review plus verified unchanged full coverage. No native tests/builds or hardware/service validation performed. Report: https://github.com/yxieca/sonic-review-reports/pull/55. Check current head/replies before submission.
