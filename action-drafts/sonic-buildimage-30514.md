<!-- monitor151-allocation-grounded-20261216-0830 -->
### Bounded source reconciliation completed — optional N4 allocation caveat

At unchanged HEAD `adf44429ffe4577701f0612094d7c8c428b13820`, a separate bounded SME source cross-check and coordinator grounding confirm the external allocation-amplification observation as **optional N4 hardening, not a new established practical blocker**. This supersedes only the earlier statement that bounded reconciliation was pending; existing findings, corrected-source credit, full-review evidence hold and inactive target drafts are otherwise unchanged.

The [RESP parser and budget accounting](https://github.com/sonic-net/sonic-buildimage/blob/adf44429ffe4577701f0612094d7c8c428b13820/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L286-L394) charge encoded reply bytes but retain array elements as `Vec<Reply>` without charging slot/allocation overhead. Numerous small simple-string elements therefore cost substantially more parsed storage than their wire bytes; [SELECT/HGETALL type checks](https://github.com/sonic-net/sonic-buildimage/blob/adf44429ffe4577701f0612094d7c8c428b13820/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L233-L253) occur after parsing. The code bounds wire input and nesting, not exact process RSS, and current comments already acknowledge that boundary. This behavior is part of the BMC implementation versus BASE, but unchanged from the prior assessed implementation, not introduced by the latest documentation correction.

An optional correction is to checked-charge per-element `size_of::<Reply>()` before recursive parsing, or use a separate slot budget; update the exact-budget test and add many-small-element coverage. The tradeoff is rejecting some replies that previously fit the wire budget. Neither approach alone proves a strict heap ceiling because vector capacity, temporary/decoded strings, allocator and map overhead remain. The external reviewer's measured RSS and numeric layout are attributed results, not independently reproduced here.

Coverage was bounded to the complete current BMC implementation, relevant Redis test source and selected discussion/diff ranges; unrelated files and full original-panel requalification were excluded. The restricted source job used22 read/list-only calls with no out-of-packet access; its complete final was retained through the supported sanitized export. Nineteen source-result projections were masked and retained as an explicit evidence limitation. No tests, builds, hardware actions, CI retries or target feedback were executed. Existing original-general final provenance, HLD, post-port BMC/multi-ASIC and CI prerequisites remain unresolved. **Needs Report Update / Coverage Incomplete** remains controlling.

<!-- monitor151-reconcile-20261216-0830 -->
### Discussion reconciliation — 2026-12-16 UTC

The [external approval at the unchanged current head](https://github.com/sonic-net/sonic-buildimage/pull/30514#pullrequestreview-6375541084) credits the BMC port, RESP/wire-budget/deadline behavior and Renovate correction. It reports Redis/stand-in-server checks, Rust formatting/clippy and unit-test results. These are attributed reviewer results, not newly executed or independently reproduced validation by this review. The approval is external; it neither supplies this review's missing original general-pass final provenance nor authorizes target feedback.

Remaining external prerequisites are explicit: HLD vendor-review and multi-ASIC qualification; HLD PyO3, write-atomicity and BMC-behavior documentation; a post-port BMC run on a switch host; and merge-order coordination with the linked concurrent changes. The reviewer still describes required image/CI jobs as unfinished or failing. No readiness or current CI clearance is inferred from approval alone.

An [optional inline allocation-budget suggestion](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4949348105) distinguishes RESP wire bytes from parsed `Reply` allocation memory. The reviewer reports amplification for a many-element reply and proposes charging per-element allocation overhead; the reviewer explicitly calls this a nit, not a merge gate. This is retained as external evidence pending bounded source reconciliation, not promoted to a new confirmed blocker or silently treated as fixed. [Renovate correction](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4949349082) is acknowledged, and [the Bazel follow-up](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4949349852) remains tracked in issue31195 rather than a new gate.

Current R1/N1–N4/Q1 dispositions and historical feedback remain as previously recorded. **Needs Report Update / Coverage Incomplete** and inactive target drafts remain controlling until the exact retained source/final qualifications are resolved. No target review, approval, comment, merge, CI retry or native test was performed.

<!-- monitor151-changed-adf44429-20261215-2230 -->
## Documentation and Renovate correction follow-up — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151  
Inspected HEAD `adf44429ffe4577701f0612094d7c8c428b13820` · BASE `9ffbe3c0a06be3f5bf3b1d11ee0aa09685ba6459` · prior inspected HEAD `1107840d398b552580f6949918e22d278217d7f6`.

**N4/Q1 documentation is corrected; the Renovate submodule dependency fix is credited. Needs Report Update / Coverage Incomplete — target action drafts inactive.** No new blocking source defect was established in this narrow follow-up. The original first-general complete-final/provenance gap remains unresolved; these corrections do not substitute for that missing evidence or qualify the entire large PR.

### Current issue index and correction credit

| ID / item | Current disposition |
|---|---|
| R1 | Prior fresh-connection/socket-deadline silent-peer recovery fix retained; this delta does not reintroduce the old four-slot saturation path. |
| N1 | Prior documentation remedy for the non-atomic publisher HSET/HDEL observation window retained; atomicity is not newly required. |
| N2 / N3 | Previously credited normal-timeout process-group cleanup and temporary HDEL-connection lifetime fixes retained. Arbitrary future cancellation is not claimed solved. |
| N4 | Wire-budget versus actual heap wording corrected. The parser bounds protocol bytes; decoded values, vectors and allocation overhead are not falsely described as an exact 16 MiB resident-memory ceiling. |
| Q1 | Resolver-worker lifetime wording corrected. Caller wait remains bounded by the configured limit plus a 500 ms margin, but DNS/NSS itself is not cancelled; the detached worker can live until the resolver returns. Repeated indefinitely stalled hostname resolutions remain a conditional resource-lifetime caveat, not an established numeric-address deployment blocker. |
| Renovate | Missing `src/sonic-platform-common` clone entry corrected, consistent with the Rust workspace's local platform path dependencies. This is separate from unchanged Bazel integration follow-ups. |
| Coverage | Original first-general final/provenance hold retained; no new full-panel acceptance or whole-current-base integration qualification. |

### Exact changed scope

Within `src/sonic-system-health-rs`, only [`bmc.rs` comments](https://github.com/sonic-net/sonic-buildimage/blob/adf44429ffe4577701f0612094d7c8c428b13820/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L155-L205) and the [reply-budget description](https://github.com/sonic-net/sonic-buildimage/blob/adf44429ffe4577701f0612094d7c8c428b13820/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L297-L305) change versus the previously inspected head. Runtime parser/resolver code and the previously inspected Redis regression-test source are unchanged. The earlier N4/Q1 source fixes are preserved; no regression tests were rerun.

The [current Renovate clone list](https://github.com/sonic-net/sonic-buildimage/blob/adf44429ffe4577701f0612094d7c8c428b13820/renovate.json#L4-L5) now contains both `src/sonic-platform-common` and `src/sonic-swss-common`. The captured current-base-to-head Renovate diff contains only the added platform-common entry; unrelated upstream uv/automerge evolution in the larger old-to-new history is not attributed to this patch. The workspace declares platform API/provider path dependencies in the cloned platform-common tree. The [author's cargo-update comparison](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4941333600) is credited as author-supplied evidence, not an independently rerun command.

The [Bazel plan-hash/target response](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4941333758) explicitly leaves that opt-in installer follow-up with the existing issue and its owners. It is not marked fixed by the Renovate correction or by Make/Azure status. Existing vendor/multi-ASIC/platform and merge-order discussion remains separate. The earlier external approval is dismissed after the head update; the new author reply reviews are comments, not a new qualified approval.

### Coverage, discussion and limits

A bounded independent read/list-only SME and coordinator source grounding cover these corrections and their reached workspace/Bazel declarations. This is not a new 49-file upstream review, a replacement original panel, a hardware or current-base integration qualification, or permission to submit earlier drafts. Full earlier source history, N4/Q1 qualifications, external discussion and decision receipts remain preserved. The already-processed question signal is not replayed against changed text.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html). No target comment/review/approval/merge, test/evaluator/native/DUT operation, build, cargo update or CI retry was performed by this follow-up.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

## N4/Q1 corrective follow-up — 2026-12-16 UTC

<!-- monitor151-n4-q1-1107840d-20261215-1730 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151  
Inspected HEAD `1107840d398b552580f6949918e22d278217d7f6` · observed BASE `79198ff494f5a1a4c5c69cb17e30dc09a74d2010` · prior inspected HEAD `3ea147781c25007e5e6b83239315a6c0911c8d63`.

**N4's missing parser bounds and Q1's unbounded caller wait are addressed in source. The original review-evidence hold remains: Needs Report Update / Coverage Incomplete; target action drafts inactive.** The [author's corrective explanation](https://github.com/sonic-net/sonic-buildimage/pull/30514#issuecomment-7754798187) is credited. No additional code change or test run is requested merely to solve the review's missing original evidence.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | **Prior silent-socket recovery fix retained.** Fresh connections and socket deadlines remain; this delta does not restore the former permanently saturated four-worker path. The earlier recovery test source remains present. Tests were not executed. |
| N1 | **Documentation remedy retained; nonblocking.** Publisher HSET/HDEL remains non-atomic as already documented. No new atomicity condition. |
| N2 | **Prior normal-timeout fix retained.** Process-group timeout cleanup remains; separate inherited future-cancellation limits are not claimed fixed. |
| N3 | **Prior connection-lifetime fix retained.** HDEL still uses an on-demand temporary connection. |
| N4 | **Original missing line/aggregate protocol bounds addressed; nonblocking hardening.** RESP lines are limited to 64 KiB including CRLF; one reply shares a 16 MiB wire-byte budget across nested elements and bulk payloads. Declared bulk length plus CRLF is checked before allocating that payload. This is not a literal 16 MiB process-heap ceiling: decoded strings, vector/enum overhead, copies and allocator capacity are separate. Clarify the source comment as a wire-byte budget; separately charge decoded/container allocations only if a strict heap ceiling is intended. No current-platform blocker is established. |
| Q1 | **Original unbounded caller wait addressed; conditional resolver-lifetime caveat remains nonblocking.** The Redis caller has a nominal timeout at the configured read limit plus 500 ms (normally 10.5 seconds, not exactly 10 seconds); preceding ping and scheduler delay are outside that duration. Time already spent resolving is deducted before connect. DNS/NSS itself is not cancelled; its detached worker remains until the resolver returns. Repeated polls with indefinitely stalled hostname resolution can leave overlapping resolver workers. Bound in-flight resolution until workers exit, or explicitly require numeric addresses, if hostname failure must also have a strict resource bound. Checked-in BMC configurations use numeric addresses; no affected hostname deployment is established. |
| Coverage | **Unresolved original first-general complete-final/provenance gap.** This bounded corrective cross-check does not replace that missing original evidence or qualify all 99 files, current-base integration, hardware behavior or CI. |

### Source evidence and regression scope

- [`bmc.rs:190–239`](https://github.com/sonic-net/sonic-buildimage/blob/1107840d398b552580f6949918e22d278217d7f6/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L190-L239): `tokio::time::timeout(limit + RESOLVE_MARGIN, rx)` bounds the wait, while `read_system_health` computes its deadline before resolving and uses remaining time for connect. A timeout does not kill or join the worker. The former serial caller stall is corrected; this must not be described as cancelling name resolution or bounding the number of stuck resolver workers.
- [`bmc.rs:296–394`](https://github.com/sonic-net/sonic-buildimage/blob/1107840d398b552580f6949918e22d278217d7f6/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L296-L394): `MAX_LINE`, `MAX_REPLY`, bounded `read_until`, shared recursive budget and the preallocation bulk-size check address the prior N4 mechanisms. The bounds limit accepted protocol bytes and bound rather than exactly equal total allocation. They should not be advertised as an exact resident-memory cap.
- [`bmc.rs:407–432`](https://github.com/sonic-net/sonic-buildimage/blob/1107840d398b552580f6949918e22d278217d7f6/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L407-L432): new test source covers line-bound edges, missing line terminator, exact aggregate budget, one-byte-short budget and declared payload overflow of the remaining budget.
- [`bmc_redis_test.rs:322–342`](https://github.com/sonic-net/sonic-buildimage/blob/1107840d398b552580f6949918e22d278217d7f6/src/sonic-system-health-rs/crates/system-health/tests/bmc_redis_test.rs#L322-L342): injected three-second resolver versus a 300 ms configured limit exercises caller return before resolution finishes. It does not test cancellation, infinite stalls, repeated-poll worker bounds or a real DNS service. Test source inspected only.

### Coverage, discussion and current action state

The exact old-to-new target tree delta is two files (`+124/-26`). A bounded independent SME source cross-check and coordinator grounding address these narrow corrections only; previous qualified unchanged scope is carried forward, and earlier raw role evidence and limitations are retained. The independent pass read both changed current files fully, prior changed functions, relevant callers and retained threads; it did not reread older issue-comment ranges, all prior files or unrelated source. Coordinator reconciliation read the paginated new author response, reviews and discussion delta. Visible final text through its end marker was retained with the supported history projection's truncation flags; no uncapped raw-byte claim is made. The observed upstream base separately advanced across 40 files; no new final-base integration or build qualification is inferred. No full replacement panel was run.

The original missing complete-final evidence remains a review-side retention issue, not a new source defect or an author obligation. Historical R1/N1/N2/N3 and N4/Q1 reasoning stays below as dated history, superseded only by the explicit current dispositions above. The existing target discussion already contains the correction and its rationale; no duplicate target feedback is warranted. Current editable submission drafts remain inactive while complete overall review evidence is unresolved. The [named status page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html) carries the same disposition.

No target comment/review/approval/merge, native build, test execution, hardware action or CI retry was performed. An author-initiated Azure run is observed separately and is not validation executed by this review.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

## BMC recovery correction and changed-scope reconciliation — 2026-12-15 UTC

<!-- monitor151-bmc-3ea14778-20261215-1530 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151  
Inspected HEAD `3ea147781c25007e5e6b83239315a6c0911c8d63` · BASE `22df1b5dd37bd53d0d75f6c7ef0ee83ee0c804ec` · previous inspected HEAD `abe958ade80026420938be6cf1bee1fd1acac95c`.

**R1 source-corrected; original review-evidence hold remains. Needs Report Update / Coverage Incomplete — target action drafts inactive.** The current delta addresses the previously reported BMC recovery regression and two nits; the documentation remedy for the publisher observation window is also implemented. No new blocking defect is established for the checked-in literal-IP BMC configurations by coordinator grounding. This is not a full-review acceptance, CI/hardware qualification, approval, or permission to submit earlier feedback.

### Current issue index

| ID | Current disposition and evidence |
|---|---|
| R1 | **Fixed in source for the reported silent-socket/recovery trigger.** [RedisBmcDb and deadline-backed I/O](https://github.com/sonic-net/sonic-buildimage/blob/3ea147781c25007e5e6b83239315a6c0911c8d63/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L146-L252) replace the timeout-free swss-common read and remove permanent four-slot saturation. SELECT and HGETALL reads now terminate through socket deadlines; each serial check attempts a fresh connection. [New regression source](https://github.com/sonic-net/sonic-buildimage/blob/3ea147781c25007e5e6b83239315a6c0911c8d63/src/sonic-system-health-rs/crates/system-health/tests/bmc_redis_test.rs#L249-L298) covers silent SELECT/HGETALL, slow replies, and recovery while five earlier server-held sockets remain open. Tests were inspected, not run. Conditional hostname resolution is Q1 below, not silently folded into this fix credit. |
| N1 | **Documentation remedy implemented; non-atomic behavior retained, nonblocking.** [Publisher documentation](https://github.com/sonic-net/sonic-buildimage/blob/3ea147781c25007e5e6b83239315a6c0911c8d63/src/sonic-system-health-rs/crates/system-health/src/publisher.rs#L34-L56) explicitly describes the new-fields/old-fault window between HSET and HDEL. This is not an atomic transaction fix. The [existing author explanation](https://github.com/sonic-net/sonic-buildimage/pull/30514#issuecomment-7750031912) is credited; no duplicate feedback needed. |
| N2 | **Fixed for the originally reported normal-timeout path.** [succeeds(), in_session(), and kill_group()](https://github.com/sonic-net/sonic-buildimage/blob/3ea147781c25007e5e6b83239315a6c0911c8d63/src/sonic-system-health-rs/crates/system-health/src/command.rs#L73-L118) now use a separate session and timeout process-group kill, with a descendant-marker test. Cancellation of an arbitrary command future is a separate inherited limitation, not claimed fixed. |
| N3 | **Fixed in source.** [SwssStateDb](https://github.com/sonic-net/sonic-buildimage/blob/3ea147781c25007e5e6b83239315a6c0911c8d63/src/sonic-system-health-rs/crates/system-health/src/db.rs#L67-L126) no longer retains the second idle connection; HDEL opens a temporary connection only when needed. One connection serves the whole deletion call, not a new connection per field. |
| N4 | **Optional protocol hardening, not a confirmed current-deployment blocker.** [read_line/read_reply](https://github.com/sonic-net/sonic-buildimage/blob/3ea147781c25007e5e6b83239315a6c0911c8d63/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L283-L345) cap individual declared lengths and recursion, but not header bytes before LF or cumulative reply allocation. A faulty/hostile peer could force excess allocation. Consider explicit header and aggregate-byte/element budgets; existing malformed-reply tests do not establish those budgets. A newly introduced real-platform failure versus the former native parser was not established, so this is not promoted to blocking severity. |
| Q1 | **Conditional nonblocking timeout-contract question.** [to_socket_addrs and rx.await](https://github.com/sonic-net/sonic-buildimage/blob/3ea147781c25007e5e6b83239315a6c0911c8d63/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L170-L197) do not bound DNS/NSS resolution. All five checked-in platform bmc_addr values at this head are IP literals; no deployed hostname case was established. If hostname configuration is supported, bound resolution and caller wait, or require/validate a numeric address. Do not claim a universal 10-second limit for arbitrary hostnames. |
| Coverage | **Unresolved:** the originating first-general complete final/provenance remains unavailable through supported retained interfaces. This changed-scope assessment does not recover or replace it, and current evidence is not relabeled a complete review of all 99 files. |

### Scope, disagreements and grounding

The exact old-to-new tree delta changes seven Rust files (`+501/-153`); current-base evolution is separate (six PMON schema/docs/test files). Merge-base comparison after the squash/rebase would misleadingly list 99 changed files and is not the seven-file delta. Previously qualified unchanged coverage is retained; no broader final-base/runtime qualification is inferred.

Two independent general roles and a separate SME assessed the new scope with platform-enforced read/list-only tools, followed by an additional restricted parser/recovery risk check and coordinator source grounding. The risk job's observed runtime fell back to an already-used general model, so it is not counted as a distinct fourth-model lens; its narrower read omissions and unsupported statements were not adopted. Actual omissions are retained: one general initially read diff-only, then completed missing source via the same original job in two bounded continuations; it retracted its unsupported overlapping-thread claim. Call audits retain the actual changed-file ranges across those continuations (one terminal test closing-brace line was covered in the complete exact diff rather than a separate HEAD-file read). Server-held sockets in the test do not establish concurrent client threads: the production checker awaits each BMC read before starting the next cycle. The SME proposed blocking DNS/parser concerns; coordinator retained their accurate conditional facts but did not accept blocking severity without a checked-in hostname deployment or an established introduced failure versus the former parser. A general's claim that MAX_LENGTH alone bounds every allocation was also rejected. Cancellation concerns are inherited and do not negate the narrower normal-timeout N2 correction.

Per-role exact run receipts, allowed-tool/packet-boundary audits, visible finals and limitations are retained. Supported exports mask many source-result bodies; that fact alone does not invalidate independently grounded source assessment. Where a final is masked in export, the visible history text and its projection flags are retained separately; no canonical raw-byte completeness claim is made. Original first-general final retention remains a separate unresolved hold.

The earlier question decision was bound to the previous report/draft and target revision. It was not replayed after these material source/draft changes; historical blocking drafts are not current instructions. Current source fixes do not supply a missing original final or authorize a different target action. No target comment/review/approval/merge, test execution, native build, DUT/hardware action, evaluator, or CI retry was performed. [Named status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html).

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

## Current evidence-retention qualification — 2026-12-15 UTC

<!-- monitor151-original-final-qualification-20261215-1330 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151  
Inspected HEAD `abe958ade80026420938be6cf1bee1fd1acac95c` · BASE `1440649b7747788e2d966e55e8e50f684064568f` (unchanged).

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The originating review's source findings and successful restricted role runs are retained, but its complete original first-general final text cannot currently be independently verified from supported retained interfaces. This is a scoped evidence-retention qualification, not a new code defect, source fix, failed role execution or replacement-panel request.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Retained P2 blocking BMC Redis read-timeout/recovery concern; unchanged source and exact separate-SME reasoning preserved. |
| N1 | Nonblocking publisher mixed-generation observation nit retained. |
| N2 | Nonblocking succeeds/process-group cleanup nit retained. |
| N3 | Optional extra Redis connection improvement retained. |
| Coverage | Complete original first-general final/provenance needs reconciliation; no complete-panel acceptance is asserted while this is missing. |

### What was retained, and what is missing

Both general roles and the separate SME finished successfully with verified platform-enforced read/list-only tool restrictions and packet-only call audits. Exact complete visible original second-general and SME finals were recovered from their supported sanitized exports; their actual omissions, independent verdicts and disagreement with the coordinator's blocker severity remain preserved privately. The original first-general final is masked in its supported export. Its source-tool-result masking is a separate fact and is not, by itself, the reason for this hold.

The originating review retained coordinator-formatted per-role artifacts and declared full final capture. Those artifacts are not treated as exact original final text: the second-general artifact is condensed relative to its independently recovered original. The first-general original session is no longer available through supported history after temporary-job cleanup; the originating conversation's supported export exceeds its size limit, and the available anchored nested history projection is display-capped before that final. Thus a coordinator-written artifact alone cannot currently establish complete first-general final retention. Recover the already-completed original evidence under the existing review owner; do not silently rerun or substitute a new general pass to conceal the gap.

R1 remains grounded in the retained separate SME/source assessment: timed-out detached BMC reads can retain all four concurrency slots until old connections return, preventing fresh recovery attempts despite the outer asynchronous timeout. The detailed prior report supplies exact anchors, trigger/consequence and smallest correction. N1–N3 remain nonblocking. Earlier favorable general verdicts are not recast as unanimous Changes Requested, and CI/build/hardware qualification remains separate from static source assessment.

The current actionable recommendation is **hold target submission until original-final evidence is reconciled**. Earlier Request changes/Questions drafts and reader links below are preserved history, not current submission instructions. No target comment/review/approval/merge, test execution, evaluator/build, CI retry or replacement panel was performed by this reconciliation. [Named status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html).

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-buildimage/pull/30514
Reviewed HEAD: `abe958ade80026420938be6cf1bee1fd1acac95c`
Report: https://github.com/yxieca/sonic-review-reports/pull/151
Updated: 2026-12-15

## Request changes with comments (`#request-changes`)

```markdown
Reviewed at `abe958ad` (static source review only; no local cargo/dpkg/hardware run executed).

The core Rust `healthd`/`healthcheck`/`sonic-rs-common` rewrite and Make/Debian packaging look solid, but there is one blocking regression introduced in the `abe958ad` BMC checker port (`#30410`):

### Blocking finding

1. **Timed-out BMC Redis reads can permanently exhaust recovery capacity (`src/sonic-system-health-rs/crates/system-health/src/bmc.rs:177-218`)**
   - **Condition:** `read_system_health` opens `DbConnector::new_tcp(...)` and calls `db.hgetall("SYSTEM_HEALTH_INFO")` on a detached `std::thread` without setting a socket read timeout. When `tokio::time::timeout(self.wait, rx)` expires after 10s, only the oneshot receiver is dropped; the worker thread remains blocked in `hgetall` and keeps its `waiting` slot occupied.
   - **Consequence:** After `MAX_WAITING_READS` (4) stalled reads, every subsequent poll immediately fails with `"the BMC did not answer the last 4 reads"` without opening a new connection. Even if the BMC recovers and fresh connections would succeed, `healthd` will never discover recovery until those old sockets close or `healthd` is restarted. BASE Python `src/system-health/health_checker/bmc_checker.py:42` calls `db.setTimeout(READ_TIMEOUT_MSECS)` (5000 ms), allowing stalled reads to close cleanly and subsequent cycles to recover. Note that `bmc_redis_test.rs::a_bmc_that_does_not_answer` only tests recovery after closing the original 4 sockets (`drop(silent)`).
   - **Requested fix:** Enforce a transport-level read timeout that closes/releases stalled BMC Redis connections (expose `DbConnector::set_timeout` in `sonic-swss-common`, or use a timeout-bounded/cancellable TCP Redis client for the BMC read), and add a recovery test where the original 4 sockets remain open while new connections succeed. (Do not simply release counter slots while leaving blocked threads running.)

### Non-blocking nits

- **Non-atomic `SYSTEM_HEALTH_INFO` HSET → HDEL window (`src/sonic-system-health-rs/crates/system-health/src/publisher.rs:38-55`):** `publish()` runs `get_all` → `hmset` → `hdel` instead of BASE `MULTI`/`EXEC`. Between `hmset` and `hdel`, a reader (such as a switch-host BMC reader) can observe a fresh `OK` summary / `last_updated` alongside stale fault fields from the previous cycle. Prefer an atomic transaction when available, or clarify the doc comment so it doesn't claim a reader never sees a half-written table.
- **`TokioCommandRunner::succeeds` (`src/sonic-system-health-rs/crates/system-health/src/command.rs:88-104`):** Omits `pre_exec(setsid)` and `killpg` used in `run()`. Benign for `ping`, worth aligning if reused for commands that spawn child processes.
- **Extra Unix-socket `DbConnector` (`src/sonic-system-health-rs/crates/system-health/src/db.rs:67-87`):** `SwssStateDb` opens a second `DbConnector` solely for `HDEL`; benign on local Redis, optional follow-up to expose `hdel` on `SonicV2Connector`.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/151
```

## Comment as questions without a verdict (`#questions`)

```markdown
Reviewed at `abe958ad` (static source review only; no local cargo/dpkg/hardware run executed). A few questions on the newly ported BMC checker (`#30410`) and publisher changes:

1. **BMC Redis read timeout & permanent `MAX_WAITING_READS` exhaustion (`src/sonic-system-health-rs/crates/system-health/src/bmc.rs:177-218`):** `read_system_health` uses `DbConnector::new_tcp` + `hgetall` on a detached `std::thread` without a socket read timeout, whereas BASE Python `bmc_checker.py:42` sets `db.setTimeout(5000)`. If 4 connections stall awaiting Redis replies, `tokio::time::timeout` only drops the receiver while the 4 threads keep holding `waiting` slots — after that, every poll fails immediately with `"the BMC did not answer the last 4 reads"` and never retries a fresh connection even if the BMC recovers. Can we enforce a transport-level read timeout (e.g. exposing `set_timeout` on `DbConnector` or using a cancellable/timeout-bounded TCP read) and add a test that recovers while the original 4 sockets stay open?
2. **`SYSTEM_HEALTH_INFO` HSET → HDEL window (`src/sonic-system-health-rs/crates/system-health/src/publisher.rs:38-55`):** Between `hmset` and `hdel`, a reader (including a switch-host BMC reader) can see a fresh `OK` summary / `last_updated` alongside stale fault fields from the prior cycle (BASE used `MULTI`/`EXEC`). Should we at least update the doc comment to document that mixed-generation window if atomic replacement isn't available in `swss-common` yet?
3. **Minor (`command.rs:88-104`):** `TokioCommandRunner::succeeds` skips `pre_exec(setsid)` / `killpg` used in `run()` — fine for `ping`, just checking if it's intended to stay single-process only.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/151
```

</details>

</details>

</details>

</details>
