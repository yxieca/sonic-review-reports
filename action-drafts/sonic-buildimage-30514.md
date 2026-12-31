## Current OpenBMC and fixture update — 2026-12-29 UTC

<!-- monitor151-changed-ef2723ee-20261228-2230 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151

HEAD `ef2723eed49361f30b0e207410b27b1b7fc4861d` · observed BASE `a0a238cc538a1352c9a9f061ebdcea0b7fa2a91e` · previous assessed HEAD `c246646c6ea77ef6e241b2690aed68791d0840cd`.

**The new source addresses OpenBMC connectivity handling and refreshes the vendor fixtures. No new blocking defect is established; N5 below is a nonblocking robustness edge case. Needs Report Update / Coverage Incomplete remains controlling, and target action drafts stay inactive.** This is a six-file changed-scope assessment, not whole-rewrite acceptance, current-head hardware qualification, or authorization to submit target feedback.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited BMC socket/deadline recovery correction retained. The new OpenBMC bypass precedes the unchanged remote Redis implementation; local Redis limitations remain separate. |
| N1 / N2 / N3 | Earlier publisher documentation, normal-timeout process-group cleanup and HDEL-connection lifetime corrections retained. This update further clarifies the preserved BMC update messages and individual HDEL operations. |
| N4 | Prior optional parsed-array-slot accounting correction retained; not a precise RSS bound. |
| N5 | **New, nonblocking:** a temporarily missing HwSKU can discard a previously known OpenBMC classification and produce a false remote-Redis connectivity fault. See the conditional source path below. |
| Q1 | Resolver-worker lifetime caveat retained; caller timeout does not cancel DNS/NSS. |
| Q2 / Q3 | Previously credited missing-platform exit and initial readiness-scan corrections retained; affected implementation files are unchanged in this delta. |
| Q4 | Inherited local synchronous Redis timeout/shared-executor limitation remains nonblocking under the recorded external follow-up acceptance; [swss-common issue1364](https://github.com/sonic-net/sonic-swss-common/issues/1364) is tracked, not an implemented timeout fix. |
| Q5 | Inherited transition-only publication-recovery limitation retained, not a new regression in this update. |

### Changed behavior and source grounding

- [`BmcChecker::check`, lines62–95](https://github.com/sonic-net/sonic-buildimage/blob/ef2723eed49361f30b0e207410b27b1b7fc4861d/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L62-L95) still validates the address and link before checking BMC OS. An identified OpenBMC then skips the SONiC Redis read; a failed link still yields a connectivity fault. This implements **link-only** checking, not Redfish service-health validation.
- [`link_status`, lines148–171](https://github.com/sonic-net/sonic-buildimage/blob/ef2723eed49361f30b0e207410b27b1b7fc4861d/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L148-L171) now permits `unknown` to reach the ping, but does not treat `unknown` alone as healthy. Unreachable peers and unusable link states remain failures. This intentionally differs from the pinned Python platform default's `up`-only gate.
- [`DeviceInfo::bmc_os`, lines286–300](https://github.com/sonic-net/sonic-buildimage/blob/ef2723eed49361f30b0e207410b27b1b7fc4861d/src/sonic-rs-common/src/device_info.rs#L286-L300) selects exact lowercase `openbmc`, prefers the container platform directory when present, and defaults to SONiC for missing/invalid metadata or files. All four current device `bmc_os.json` files were checked: the two ACS liquid-cooled SKUs select OpenBMC and the two Mellanox SN6600 SKUs select SONiC. The default behavior is not the same as retaining Python's cached valid HwSKU through reload (N5).
- [`publisher.rs:14–57`](https://github.com/sonic-net/sonic-buildimage/blob/ef2723eed49361f30b0e207410b27b1b7fc4861d/src/sonic-system-health-rs/crates/system-health/src/publisher.rs#L14-L57) changes documentation, not executable publication logic. The two OK BMC update entries keep their messages; removal is one HDEL per field. The previously disclosed nontransactional window remains.
- The vendor fixture refresh resolves the [external inventory nit](https://github.com/sonic-net/sonic-buildimage/pull/30514#pullrequestreview-6445151648): the Nexthop 4240L configuration is added and seven removed platform entries are dropped. A direct Git-tree/data comparison confirms **60 fixture groups covering all191 current platform configuration paths**, no duplicate/missing/extra platform entries, and exact configuration text after resolving67 symlink-backed paths. This comparison does not execute the Rust tests or regenerate Python oracle outputs. The existing test checks embedded expectations, not automatic source-tree enrollment.

Both target commits share actual parent `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`; the direct tree delta changes six files. This is a source update, not a rebase. The observed branch base advanced separately and is not claimed as a fresh full-base review.

### N5 — retain known OpenBMC identity through a transient metadata gap (Low)

[`bmc_os(ctx)`, lines131–140](https://github.com/sonic-net/sonic-buildimage/blob/ef2723eed49361f30b0e207410b27b1b7fc4861d/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L131-L140) rereads `DEVICE_METADATA|localhost.hwsku` every cycle. If a running daemon already identified OpenBMC, then a check overlaps a successful-but-empty metadata read during config reload, it defaults to SONiC and attempts Redis on that OpenBMC after a successful ping. A refused connection can become a false `BMC-Connectivity` fault and affect the cycle's summary/LED until metadata returns. A successful empty table does not set the connection-error flag that suppresses publication in [`healthd/main.rs:262–280`](https://github.com/sonic-net/sonic-buildimage/blob/ef2723eed49361f30b0e207410b27b1b7fc4861d/src/sonic-system-health-rs/crates/healthd/src/main.rs#L262-L280).

Python's [`get_hwsku():161–184`](https://github.com/sonic-net/sonic-buildimage/blob/ef2723eed49361f30b0e207410b27b1b7fc4861d/src/sonic-py-common/sonic_py_common/device_info.py#L161-L184) retains its first valid HwSKU and documents that system-health survives config reload. Therefore this is more than a style/performance difference. It is an incomplete edge of the new OpenBMC improvement, **not a regression from the previous implementation, which always attempted Redis**. No device occurrence or timing frequency was measured; the report retains it as a grounded nonblocking nit, not a release blocker.

Suggested follow-up: retain the last valid HwSKU across temporarily missing reads while accepting a valid replacement, keep the initial SONiC fallback before any valid identity, and cover a same-checker valid→missing→restored sequence. The new tests cover valid/missing/replacement lookups and connectivity independently, but not that persistent-checker sequence. No duplicate existing target discussion was found for this precise edge case, and no target comment was posted.

### Coverage, discussion and remaining gates

One separate independent SME pass is qualified for the inspected delta, with its complete supported final and72 successful paired packet-only read/list calls retained. No source-result masking was detected in that export; canonical raw-byte completeness is not claimed. Coordinator grounding independently traced the new production paths and compared the fixture inventory to the exact Git tree. Unchanged fixture oracle outputs and unrelated full-rewrite/native behavior were not revalidated.

The required **two compliant general passes are missing for this update**. The first configured general attempt was rejected before source execution. Its selected fallback was automatically routed to the same model as the other general; both completed source reports are retained but excluded from compliant coverage because each called a prohibited dispatch wrapper. The fallback also successfully listed the workspace root outside the source packet. The configured read/list allowlist therefore is not being represented as proof of packet containment. No further replacement was launched. Prior findings and dissent are preserved; these exclusions are review-evidence limitations, not defects in the target code.

The excluded reports' technical claims were not adopted blindly: the claimed container/no-platform parity defect is contradicted by Python's unconditional host-path construction before its container-directory check (`device_info.py:403–414`); the proposed removal of the Rust guard is not retained. The claim that per-cycle HwSKU lookup is only a style/performance difference is likewise too broad (N5). The vendor-removal concern was resolved through the exact-tree inventory comparison above. Neither source-favorable general verdict constitutes a qualified approval.

The earlier [external approval6445151648](https://github.com/sonic-net/sonic-buildimage/pull/30514#pullrequestreview-6445151648) and [approval6489138637](https://github.com/sonic-net/sonic-buildimage/pull/30514#pullrequestreview-6489138637) are now **DISMISSED**. Earlier report statements calling them active are historical. Existing inline text is unchanged; its commit-position metadata changed, not the technical replies. No approval was submitted by this workflow, and the old inactive-draft decision was not replayed.

Original first-general final-provenance and earlier bounded-final qualifications remain unresolved, independently of this update's coverage. Prior vendor-period/release scope, multi-ASIC, current-head switch-host/BMC and integration/CI evidence remain separate gates. Author test counts and runtime claims are attributed evidence, not reviewer-executed validation. No native tests/builds, package installation, CI retry, target comment/review/approval/merge, or unrestricted replacement panel was performed.

[Named informational page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html) · target action drafts remain inactive. Full historical findings and reasoning are preserved below.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

> Discussion update; historical target drafts remain inactive. The [external current-head re-approval](https://github.com/sonic-net/sonic-buildimage/pull/30514#pullrequestreview-6445151648) credits the missing-platform exit and initial SYSTEM_READY scan changes, while retaining a nonblocking vendor-fixture inventory refresh request. Its stated Rust test/build results are external evidence, not tests run by this monitor. The author also records [the swss-common read-timeout follow-up](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r5005763361), now tracked in [issue1364](https://github.com/sonic-net/sonic-swss-common/issues/1364). Credit the concrete follow-up without claiming that the timeout is fixed in this PR. No new assistant approval or clearance of retained independent-coverage qualifications is implied.

## Current restart/readiness response reconciliation — 2026-12-18 UTC

<!-- monitor151-rebase-20261218-1130 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151

HEAD `c246646c6ea77ef6e241b2690aed68791d0840cd` · observed BASE `8b98c10c95d38ccf88222cb7d54717b18863d2a5` · previous assessed HEAD `6bd182a7d3f4efa58d9518297785b653a683525b`. The new commit retains actual parent `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`; the upstream branch base advanced separately.

**Credit the first-scan readiness correction. No new blocking source defect is established in this bounded response assessment. Needs Report Update / Coverage Incomplete remains controlling, and target action drafts stay inactive.** The independent original first-general/final-provenance and earlier bounded-final qualifications are unchanged; this narrow review does not replace them or claim whole-PR acceptance. Existing native/release/integration gates remain separate.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited BMC silent-socket/deadline correction retained. This is separate from local Redis and does not establish a deadline for all database calls. |
| N1 / N2 / N3 | Previously credited publication-documentation, normal-timeout process-group cleanup and temporary HDEL-connection lifetime corrections retained. |
| N4 | Optional parsed-array-slot accounting correction retained; not a precise RSS bound. |
| Q1 | Resolver-worker lifetime caveat retained: caller timeout does not cancel DNS/NSS. |
| Q2 | Prior empty-platform correction retained. No reintroduction established in this two-file delta. |
| Q3 | **Source-fixed:** surviving readiness is no longer deleted before the first scan after an unclean restart. Existing [review concern](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4981475777) and [author correction](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4982378740) remain the discussion; no duplicate feedback needed. |
| Q4 | Nonblocking inherited timeout/recovery limitation and comparative-runtime question. Local synchronous Redis calls can stall the shared executor; dependency-internal retries mean socket closure does not necessarily surface promptly to the daemon's exit/restart logic. [Existing author response](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4982378999) and [external reviewer acceptance](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4989098470) retained: the reviewer explicitly accepts a timeout-interface follow-up as sufficient for this PR. This is a nonblocking external deferral, not an implemented timeout fix, proof of prompt exit on every API path, or clearance of this report's independent evidence holds. |
| Q5 | Nonblocking inherited publication-recovery limitation. Failed HSET plus an immediately failing fresh-connection probe can leave in-memory state ahead of persistent state; repairing data later does not itself force same-state republication. Already part of the [restart discussion](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4981475777), not a newly introduced regression. |

### Q3 — correction credited, with exact restart scope

[`sysmonitor.rs:300–328`](https://github.com/sonic-net/sonic-buildimage/blob/c246646c6ea77ef6e241b2690aed68791d0840cd/src/sonic-system-health-rs/crates/system-health/src/sysmonitor.rs#L300-L328) now scans before removing an earlier process's readiness key. Surviving UP remains throughout a healthy first scan; an observed DOWN removes it after the scan unless a connection error was recorded. Do not retain the old delete-before-scan claim as unfixed. Keeping UP while the scan is incomplete is a deliberate freshness tradeoff, not proof of present health.

Clean shutdown still removes readiness, as the Python baseline does; loss of Redis data likewise leaves no readiness to preserve. The CLI reports no data without service rows and otherwise treats a status other than UP as not ready. These are distinct from the corrected unclean-restart case. The new startup tests cover retained UP during a healthy scan, down-scan removal and retention after a recorded Redis error; their source was inspected, but neither the author's reported failure/pass comparison nor tests were executed here. The linked HLD update was reported by the author and was not independently reviewed in this bounded check.

### Q4 — distinguish blocking local calls, internal retries and BMC deadlines

Current [`healthd/main.rs:107–111,127–168`](https://github.com/sonic-net/sonic-buildimage/blob/c246646c6ea77ef6e241b2690aed68791d0840cd/src/sonic-system-health-rs/crates/healthd/src/main.rs#L107-L168) runs checker, sysmonitor and signal handling on the same current-thread runtime. [`db.rs:96–179`](https://github.com/sonic-net/sonic-buildimage/blob/c246646c6ea77ef6e241b2690aed68791d0840cd/src/sonic-system-health-rs/crates/system-health/src/db.rs#L96-L179) invokes synchronous swss wrappers there. A stalled native call is not preempted by a neighboring async select/timer; `Restart=always` is a restart policy, not a hang watchdog. No bounded SIGTERM/cleanup/exit guarantee follows from it.

The exact pinned [swss-common `dbinterface.cpp:172–239,325–359`](https://github.com/sonic-net/sonic-swss-common/blob/7f13f3ffc929e1937859060e4c4c4b82b93c3084/common/dbinterface.cpp#L172-L359) matters: zero-timeout local connections are used, and `blockable()` catches RedisError and internally reconnects/retries even when its `blocking` argument is false. That argument is not a wall-clock deadline or a universal no-reconnect flag. Consequently, the blanket statement that all local reads never reconnect—or that closing a Redis socket necessarily promptly reaches the daemon's error-and-exit path—is too broad. Other direct-write/connector paths have different propagation; no claim that every API retries is made.

Python also uses unbounded local calls, and its sysmonitor uses a separate ordinary thread. Coordinator inspection of the baseline task base confirms it is not configured as a daemon thread; a join timeout does not kill it. The rewrite adds shared-executor coupling rather than introducing the underlying lack of local read deadlines. Exact comparative responsiveness and the benefit/cost of a timeout-interface follow-up need current-head stalled-call/SIGTERM evidence. No native Redis outage or signal timing was measured here. Existing corrected BMC worker/deadline behavior remains separate and credited.

### Q5 — immediate retry classification is not eventual recovery

[`publish_system_status():371–390`](https://github.com/sonic-net/sonic-buildimage/blob/c246646c6ea77ef6e241b2690aed68791d0840cd/src/sonic-system-health-rs/crates/system-health/src/sysmonitor.rs#L371-L390) assigns in-memory state before HSET and suppresses equal-state publication. The Python baseline likewise updates its state before attempting persistent publication. The fresh-connection probe in `db.rs:38–64` classifies an immediately repeated failure as data rather than a lost connection. A wrong-type key can later be repaired without another state transition; the current code does not thereby republish. This qualifies the author's immediate-repeat rationale, but is inherited rather than a new blocker in this correction. A future robustness change could commit state only after successful publication or preserve a retry-pending state; no unsolicited target change is requested here.

### Q4 discussion outcome — 2026-12-19 UTC

<!-- monitor151-q4-discussion-4989098470 -->
At unchanged reviewed HEAD `c246646c6ea77ef6e241b2690aed68791d0840cd`, the [external reviewer explicitly accepted a follow-up issue](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4989098470) for local Redis read timeouts in the swss-common C API. Credit that acceptance; do not describe the original timeout question as still awaiting this reviewer's answer or require duplicate feedback. No follow-up issue URL was supplied in that reply, so issue creation or completion is not asserted.

This records a discussion outcome, not a source correction or a new approval: the accompanying formal review is COMMENTED. Q4 remains a nonblocking inherited limitation, and the previously grounded dependency-internal retry/shared-executor qualifications remain intact. Socket closure alone is not newly established to guarantee prompt daemon exit on every native API path. Q3's credited readiness fix and all other stable issue dispositions are unchanged. Original first-general/final-provenance and earlier bounded-final qualifications still control Needs Report Update / Coverage Incomplete; target action drafts remain inactive. No target feedback, native test, CI retry, merge or new/replacement source panel was performed.

### Contribution, coverage and remaining gates

The direct previous/current source delta changes only `sysmonitor.rs` and its test file. Production BMC and the previously credited corrections are unchanged by this delta; the observed upstream BASE advance is not silently described as a full new-base review. Existing author replies are reconciled in their original threads, not inferred accepted from resolution state or repeated as new target comments.

A separate independent hard read/list-only bounded SME reviewed current/prior affected source, callers/tests, Python baseline, exact pinned swss Redis implementation and CLI consumer. Its complete supported final and32 paired packet-only calls are retained;28 sanitized result bodies were masked, with no prohibited calls or missing results. Complete final text is retained through the supported trajectory export despite the history envelope's cap. Coordinator grounding independently checked first-scan/error ordering, transition/HSET semantics, concrete dependency retry behavior and baseline thread construction. This does not repair missing original role evidence or certify every native timeout path.

Original source/coverage history is preserved below. Vendor-period/release scope, multi-ASIC and real switch-host/BMC evidence, integration order, current required CI and original full-review evidence holds remain distinct. No target comment/review/approval/merge, native test/build, package install, CI dispatch or retry was performed. [Named informational page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html) remains without active submission drafts.



<details><summary>Historical inactive drafts — do not submit</summary>

## Current rebase reconciliation — 2026-12-18 UTC

<!-- monitor151-rebase-20261218-0930 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151

HEAD `6bd182a7d3f4efa58d9518297785b653a683525b` · BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7` · previous assessed HEAD `3f40c64099c4bb02888f497ac689d5682741610c` (actual parent `9ffbe3c0a06be3f5bf3b1d11ee0aa09685ba6459`).

**The rebase contribution is preserved, with the cache recipe baseline refreshed for the new base. Needs Report Update / Coverage Incomplete remains controlling because the original independent first-general/final-provenance and earlier bounded-final qualifications are unchanged. Target action drafts remain inactive.** This is a bounded rebase assessment, not a fresh full-panel acceptance or deployment/release qualification.

| ID | Current disposition |
|---|---|
| R1 | Previously credited silent-socket/deadline recovery correction retained at the unchanged daemon implementation. No reintroduction established in this bounded rebase. |
| N1 / N2 / N3 | Previously credited publisher documentation, normal-timeout process-group cleanup and temporary HDEL-connection lifetime corrections retained. |
| N4 | Optional parsed-array-slot accounting correction retained; not an exact RSS guarantee. |
| Q1 | Conditional resolver-worker lifetime caveat retained unchanged; caller timeout is not DNS/NSS cancellation. |
| Q2 | Prior empty-platform correction retained. Missing platform exits1 before configuration lookup/idle or vendor import; known-platform/no-config idle remains. The existing external question and credited fix are not reopened. |

### Contribution and integration evidence

The new commit has the observed base as its direct parent. Comparing each single-commit contribution against its **actual parent**, the normalized source patch is identical except for the expected `Makefile.cache` baseline identity. This comparison excludes commit prose and hunk offsets, not source changes. The entire `src/sonic-system-health-rs` and `src/sonic-rs-common` trees, system-health service and direct system-health rule files are byte-identical between the previous and current heads. Upstream changes in the image template, `slave.mk` and other files are distinguished from this PR's contribution rather than attributed to the rewrite.

[`Makefile.cache:81–93`](https://github.com/sonic-net/sonic-buildimage/blob/6bd182a7d3f4efa58d9518297785b653a683525b/Makefile.cache#L81-L93) now sets `SONIC_CACHE_RECIPE_VER_BASELINE` to `968ae3d832da96a70fdfdcf4f4a208f6d86b73de`, which matches the **actual current `slave.mk` blob object**. It is not assumed to be a commit ID. Upstream RAM2DISK environment wiring is new base context, not a new healthd feature. The directly inspected [`system-health.service`](https://github.com/sonic-net/sonic-buildimage/blob/6bd182a7d3f4efa58d9518297785b653a683525b/files/image_config/system-health/system-health.service), [`sonic-system-health-rs.mk`](https://github.com/sonic-net/sonic-buildimage/blob/6bd182a7d3f4efa58d9518297785b653a683525b/rules/sonic-system-health-rs.mk), dependency file and image install/service registration still select the Rust package and `/usr/bin/healthd`; no introduced defect was established in this bounded integration slice. This is not a full audit of upstream RAM2DISK or all build infrastructure.

Q2's existing [correction thread](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4967600090) remains credited. [`healthd/src/main.rs:41–74`](https://github.com/sonic-net/sonic-buildimage/blob/6bd182a7d3f4efa58d9518297785b653a683525b/src/sonic-system-health-rs/crates/healthd/src/main.rs#L41-L74) retains the platform guard before the missing-config idle branch. `Restart=always` permits a later service start to retry discovery, but does not guarantee eventual recovery beyond systemd start limits. The existing test's host metadata/CONFIG_DB isolation caveat remains; no regression test was run here.

Prior vendor-period/release202611-versus202705, multi-ASIC, real switch-host/BMC evidence and integration-order considerations remain separate. Earlier source findings and corrected/withdrawn dispositions remain visible in history below. A newly requested external Azure run and its bot acknowledgment are not validation performed by this review and do not establish green CI. No approval or target feedback was replayed.

### Review coverage

One new independent platform-enforced read/list-only SME **bounded rebase pass**, followed by direct coordinator contribution/source grounding. Complete supported final retained; 66 audited read/list calls, 52 sanitized result bodies masked; no prohibited calls or missing paired results. Masked result bodies are disclosed, while cited source is grounded directly. This pass supplements unchanged earlier qualified evidence; it does not replace missing original roles, claim whole-PR coverage, or independently repeat every earlier finding/deployment gate.

No target comment/review/approval/merge, target label, native test/build or CI retry was performed. [Named report page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html).

<details><summary>Historical inactive drafts — do not submit</summary>

## Current empty-platform correction — 2026-12-17 UTC

<!-- monitor151-Q2fix-20261217-1130 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151

HEAD `3f40c64099c4bb02888f497ac689d5682741610c` · observed BASE `c61e075c138b9ebf66a3e6340cbe40bbb2810834` · previous assessed HEAD `6bbab8f06f80dfb5897f6d4271df956abf2bb1ca`.

**Q2 corrected in the reviewed source delta; Needs Report Update / Coverage Incomplete remains controlling. Target action drafts stay inactive.** The [author reply](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4967600090) directly addresses the [existing nonblocking empty-platform nit](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4966645278). Credit the correction; do not ask for duplicate feedback or treat that old question as still unfixed.

| ID | Current disposition |
|---|---|
| R1 | Prior silent-socket/deadline recovery correction retained. No reintroduction established in this narrow delta. |
| N1 / N2 / N3 | Previously credited publisher documentation, normal-timeout process-group cleanup and temporary HDEL-connection lifetime corrections retained. |
| N4 | Optional parsed-array-slot accounting correction retained; not an exact RSS guarantee. |
| Q1 | Conditional resolver-worker lifetime caveat retained unchanged; caller timeout is not DNS/NSS cancellation. |
| Q2 | **Source-fixed at this head.** An unresolved platform now logs an error and exits 1 before configuration lookup/idle or vendor import. Known-platform/no-config idle behavior remains. Original question and correction history preserved below. |

### Q2 source and regression evidence

[`healthd/src/main.rs:41–74`](https://github.com/sonic-net/sonic-buildimage/blob/3f40c64099c4bb02888f497ac689d5682741610c/src/sonic-system-health-rs/crates/healthd/src/main.rs#L41-L74) resolves the platform, rejects an empty result at lines51–57, then tests configuration existence at61; vendor platform opening is later at74. [`config.rs:62–78`](https://github.com/sonic-net/sonic-buildimage/blob/3f40c64099c4bb02888f497ac689d5682741610c/src/sonic-system-health-rs/crates/system-health/src/config.rs#L62-L78) and [`device_info.rs:129–167`](https://github.com/sonic-net/sonic-buildimage/blob/3f40c64099c4bb02888f497ac689d5682741610c/src/sonic-rs-common/src/device_info.rs#L129-L167) establish the environment/machine.conf/CONFIG_DB fallbacks. The unit retains `Restart=always`: exit1 allows a subsequent service start to retry discovery, but is not a guarantee of eventual recovery past systemd start limits.

The [new regression source](https://github.com/sonic-net/sonic-buildimage/blob/3f40c64099c4bb02888f497ac689d5682741610c/src/sonic-system-health-rs/crates/healthd/tests/healthd_test.rs#L62-L124) removes PLATFORM, checks exit1 and verifies no vendor-package import; the existing known-platform/no-config case still checks idle, SIGTERM and exit0. Validation limit: the new test returns successfully if `/host/machine.conf` exists and assumes CONFIG_DB provides no platform; it is not hermetically isolated from host metadata/Redis. Exit1 alone also does not uniquely establish that this guard caused the exit. These are bounded test-evidence limitations, not a newly established production blocker. No test was executed here. The author's reported158 tests/Rust versions and old-head failure/new-head pass are attributed external claims, not reproduced results.

The direct previous-to-current tree diff changes **only two healthd files**; both commits have parent `9ffbe3c0a06be3f5bf3b1d11ee0aa09685ba6459`. The observed branch BASE advanced separately. This is not a rebase, a new full-base assessment or a replacement for original missing full-review evidence. Other unchanged contribution evidence is retained only at its prior qualified scope.

The [external approval6397026159](https://github.com/sonic-net/sonic-buildimage/pull/30514#pullrequestreview-6397026159) is now **DISMISSED at the previous head**, superseding the earlier current-approval snapshot; no current approval by this workflow is claimed. The author reports HLD edits, but that linked document was not independently re-reviewed in this bounded check. Vendor-period/release202611-versus202705, multi-ASIC, real switch-host/BMC qualification and integration order with buildimage31656 remain separate evidence gates. An external CI start/retry is not a retry performed by this monitor, and no new passing CI result is inferred.

### Review coverage

One hard read/list-only independent SME source pass plus its **same-original missing-discussion continuation**, followed by direct coordinator source grounding. The first pass detected an incorrectly staged unrelated target discussion and stopped that portion; its source findings were retained. Only the missing correct-target discussion was supplied to the same original job for recovery, not a replacement panel. Both complete supported finals and exact call audit are retained privately. Across the two runs: 38 read/list calls, 20 sanitized result bodies masked; no prohibited calls or missing results. Masking is disclosed, not treated as fresh full raw evidence.

Original first-general/final-provenance and prior bounded-final retention gaps remain. This correction does not qualify whole-PR coverage, release/hardware readiness, target feedback or merge. Earlier issue dispositions below are historical where superseded by this current table.

No target comment/review/approval/merge, target label, native test/build or CI retry was performed. [Named report page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html).

<details><summary>Historical inactive drafts — do not submit</summary>

## Current target discussion — 2026-12-17 UTC

<!-- monitor151-discussion-20261217-1030 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151

Unchanged HEAD `6bbab8f06f80dfb5897f6d4271df956abf2bb1ca` · BASE `45fdf62d0b358220c2d4cfe3b0acbdbcbf4c81ee`.

**Needs Report Update / Coverage Incomplete remains controlling; target action drafts inactive.** A [new current-head external approval](https://github.com/sonic-net/sonic-buildimage/pull/30514#pullrequestreview-6397026159) credits the already-recorded N4 parsed-element budget and known-platform/no-config idle corrections. The [existing budget-thread confirmation](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4966646288) reports lower allocation growth and successful real-table controls. Its Rust test counts, process/signal measurements, image/KVM results and memory figures are external reviewer claims, not reproduced here. Earlier statements that only a dismissed previous-head approval existed are superseded by this current-head external approval; this is not approval submitted by this workflow.

| ID | Current disposition |
|---|---|
| R1 / N1–N3 | Prior credited corrections retained without a new full-scope qualification. |
| N4 | Optional parsed-array-slot accounting correction remains credited; external probes independently support it. No exact RSS guarantee is inferred. |
| Q1 | Conditional resolver-worker lifetime caveat retained unchanged. |
| Q2 | Existing conditional empty-platform recovery question is now explicitly raised as an external **non-blocking nit** in the [same current-head discussion](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4966645278). Keep this stable ID, not a duplicate new finding. No author reply in the current thread. |

### Q2 — empty platform versus a legitimately missing configuration

At [`healthd/src/main.rs:41–61`](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/healthd/src/main.rs#L41-L61), platform detection precedes a configuration-path existence test. If detection returns an empty string and the resulting path is absent, healthd enters `wait_for_stop()` before vendor import, checks or sysmonitor startup. [`system-health/src/config.rs:64–77`](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/system-health/src/config.rs#L64-L77) defaults the missing platform to an empty string. Unlike the intended known-platform/no-config idle case, this path does not retry detection when metadata later becomes available. The smallest suggested correction is to reject an unresolved platform with an error/nonzero exit before the intentional idle branch (or provide explicit bounded recovery). This is conditional on missing platform metadata and missing derived configuration, not proof of normal-device failure; normal devices normally provide a platform. It is the already-recorded Q2, not a newly invented blocking defect.

The current external review retains wider HLD/vendor-period and multi-ASIC qualification, a real switch-host/BMC check and integration order with buildimage31656. It also asks that the newly requested202611 scope be reconciled with the HLD's202705 vendor schedule. Source acceptance, deployment/release evidence and merge ordering remain separate. Existing original first-general final/provenance and prior bounded-final retention gaps remain; this small source/discussion check does not repair or replace them. No renewed target decision is requested while coverage is incomplete.

Bounded independent SME plus coordinator grounding: 19 read/list calls; 14 sanitized result bodies masked; no prohibited calls or missing results; complete supported final retained. The independent pass did not inspect prior/base source or the platform resolver implementation; the coordinator separately inspected the quoted current `config.rs` fallback and path builder. Historical attribution is carried from the previous source assessment, not independently re-established by this pass. Source/tool-response masking and bounded omissions are explicitly retained, not presented as full raw evidence or whole-PR coverage.


No target comment/review/approval/merge, target label, native test/build or CI retry was performed. [Named report page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-30514.html).

<details><summary>Historical inactive drafts — do not submit</summary>

## Current array-budget and no-configuration correction — 2026-12-16 UTC

<!-- monitor151-corrections-20261216-1130 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30514 · Report: https://github.com/yxieca/sonic-review-reports/pull/151

HEAD `6bbab8f06f80dfb5897f6d4271df956abf2bb1ca`, observed BASE `45fdf62d0b358220c2d4cfe3b0acbdbcbf4c81ee`; preceding assessed HEAD `adf44429ffe4577701f0612094d7c8c428b13820`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The optional parsed-array allocation correction is credited, and the known-platform/no-config restart-loop correction is source-verified. A conditional unresolved-platform recovery question remains in the existing discussion. Original full-review final/provenance, hardware, HLD and integration gates are not cleared by this bounded assessment.

| ID / item | Current disposition |
|---|---|
| R1 | Prior silent-socket/deadline recovery correction retained. No reintroduction established in this delta. |
| N1 / N2 / N3 | Previously credited publisher documentation, normal-timeout process-group cleanup and temporary HDEL-connection lifetime corrections retained. |
| N4 | **Optional element-accounting correction verified.** Shared reply budget now charges each parsed `Reply` array slot as well as encoded bytes. This is approximate bounded accounting, not an exact 16 MiB RSS guarantee. |
| Q1 | Conditional resolver-worker lifetime caveat retained; caller timeout is not DNS/NSS cancellation or a bound on all stalled workers. |
| Q2 | **Conditional unresolved-platform recovery question.** A missing platform plus failed metadata lookup can now enter the permanent idle branch rather than an exit/restart path. Distinguish failure to determine the platform from a known platform legitimately lacking health configuration. Existing discussion already identifies this distinction. |
| Known-platform missing config | Immediate-exit/restart loop source-corrected by waiting for stop signals before opening vendor code or starting checks. Not proof of a real systemd/device test. |
| Coverage / external readiness | Original missing first-general complete-final provenance and wider HLD/vendor/multi-ASIC/post-port BMC/CI/dependency gates remain separately open. Previous-head external approval is dismissed after the head change; author COMMENTED replies are not a current-head approval. |

### N4 — credit parsed-array slot accounting

The [parser and shared budget](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L297-L405) define `ELEMENT = size_of::<Reply>()`. Declared array count is checked against remaining budget divided by that size, and each element is charged with checked subtraction **before** recursive parsing. Nested arrays consume the same budget, including their parent slots; existing depth and bulk-length/CRLF limits remain. No unchecked count multiplication or subtraction underflow is introduced by this correction.

[Updated and new test source](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/system-health/src/bmc.rs#L430-L471) covers exact versus one-byte-short budgets, a declared count too large before reading elements, 1000 empty statuses and a 100,000-field table. These tests were inspected, not run. The [author's correction reply](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4951740738) agrees with the inspected change to the [existing optional concern](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4949348105).

The correction substantially improves accounting for many tiny elements. It does **not** make resident memory exactly equal to the protocol/slot budget: spare vector capacity, allocator overhead, temporary/decoded strings, lossy UTF-8 expansion and later `BTreeMap` construction remain. No numeric RSS measurement was reproduced; this qualification does not turn optional hardening into a practical deployment blocker.

### Known platform without config — correction credited, with Q2 distinguished

The [main entry point and idle helper](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/healthd/src/main.rs#L33-L110) now wait rather than returning immediately when the configuration file is absent. Vendor-platform opening and normal checks occur only after that branch. The [installed signal handler](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/healthd/src/main.rs#L193-L224) ends the wait on SIGTERM/SIGINT and ignores SIGHUP. This addresses the rapid-exit side of [the existing no-config discussion](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4601637104). It does not imply a separately delivered signal can never trigger a service restart under `Restart=always`.

The [revised binary test](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/healthd/tests/healthd_test.rs#L7-L85) waits for SIGTERM-handler installation, checks continued process life, sends SIGTERM, checks successful exit and verifies no vendor-package import. It is not a real unit-manager test, unknown-platform recovery test, SIGINT/SIGHUP test or hot-config discovery test. Nothing was executed here.

**Q2 — condition and consequence:** [`platform_name()`](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/system-health/src/config.rs#L64-L78) falls back to an empty string when neither device information nor the metadata closure supplies a platform. The [caller](https://github.com/sonic-net/sonic-buildimage/blob/6bbab8f06f80dfb5897f6d4271df956abf2bb1ca/src/sonic-system-health-rs/crates/healthd/src/main.rs#L43-L62) discards CONFIG_DB connection/read errors through `.ok()`. If that fallback path also has no configuration file, the new idle branch does not retry platform resolution or start checks after metadata recovers. Empty-name/error conflation existed before; permanent idle instead of exit/restart is changed by this correction. No actually affected device or guaranteed prior retry recovery is asserted.

Can idle be limited to a **known** platform without a file, with an error/retry when platform determination fails, plus a recovery regression? The [author already identified this exact distinction](https://github.com/sonic-net/sonic-buildimage/pull/30514#discussion_r4670478738) under the [existing follow-up](https://github.com/sonic-net/sonic-buildimage/issues/31001). Keep the follow-up/defer decision explicit there rather than silently marking every no-config case solved or posting duplicate feedback. This report does not override the earlier human deferral or assume a new merge gate from a hypothetical deployment.

### Coverage and retained history

A separate independent SME lens and coordinator source grounding cover the old-to-new three-file correction, enclosing production functions, reached configuration/manager source and test intent. Full prior review results remain reused only for their verified unchanged scope; the current upstream BASE is recorded separately, not certified through this narrow delta. This is not a new whole-PR panel or replacement of the missing original first-general final.

Supported sanitized export audits **19 read/list-only calls, zero prohibited/out-of-packet calls and zero missing results**; 15 tool-result projections are masked. The export also masks the final assistant text. Both latest and message-anchored supported history show visible text through its end marker but report `contentTruncated=true`. That exact bounded final-projection qualification remains **open**; visible corroboration and direct coordinator source grounding are used without claiming a fully qualified completed independent pass. The original disabled job is retained for same-original supported evidence recovery, with no rerun or replacement to conceal collection limits. Current main.rs, bmc.rs, configuration/manager source and the 85-line binary regression were inspected; BASE-wide source, external dependency implementations and execution were excluded. No target comment/review/approval/merge, native or hardware test, build, evaluator run, package install or CI retry was performed. Earlier reports, issue IDs and decisions remain as dated history below, superseded only by the explicit current dispositions above.

## Inactive historical drafts — do not submit

<details><summary>Preserved prior drafts and revisions</summary>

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

</details>

</details>

</details>

</details>

</details>

</details>
