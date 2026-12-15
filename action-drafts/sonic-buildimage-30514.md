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
