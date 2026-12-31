# Inactive reader drafts — sonic-platform-daemons1020

Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147 · Reviewed HEAD `19bc15afea68a459d10dd713e2df7193e89be4cf`.

Needs Report Update: no duplicate feedback or current source acceptance is requested from these historical drafts. The controlling recommendation is in the report.

<details><summary>Historical drafts — inactive</summary>

> Discussion update; historical target drafts remain inactive. The author explains [first-poll adoption revocation](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r5004941806), preserves [warm-reboot TP1/TP4 precoding validation](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r5004941809), and states that [API eviction uses a nonblocking gate](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r5004941821), with 840 simulated contention trials reported without deadlock. These are substantive author explanations and attributed test evidence, not independent source validation by this monitor. They must be considered before retaining or changing the corresponding concerns; no fix acceptance or new verdict is inferred from thread resolution. Existing missing-source/qualification holds and inactive drafts remain until bounded source-grounded reconciliation.

## Current decoder, insertion and optics-profile reconciliation — 2026-12-18 UTC

<!-- monitor147-expanded-20261218-1430 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147

HEAD `19bc15afea68a459d10dd713e2df7193e89be4cf` · BASE `01c973a24a9f604a5e914638bbfa5f8b43c174c0` · previous assessed HEAD `5469d6e03757254756794254aaa520ef058500c5`.

**Needs Report Update / Coverage Incomplete.** The previous nine concerns received substantive corrections, credited individually below. Two narrower residual paths remain source-grounded; they belong with the existing decoder/profile discussions rather than duplicate target comments. The latest checker lock-order deadlock claim is not supported by the actual nonblocking acquisition. Historical full-review/evidence qualifications remain, so target drafts are inactive; this update is not a whole-PR full-panel PASS or a submission decision.

### Current issue index and correction credit

| ID | Current disposition |
|---|---|
| B1–B8 | Earlier corrections remain credited in their cited paths; startup-context continuity is separately narrowed under B11 below. |
| B9 | **Fixed in cited path:** `_read_module_*` now catches IndexError so an unreadable page-select result follows ordinary cage-proof invalidation rather than bypassing it. Existing [r4979913939](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979913939). |
| B10 | **Fixed in cited paths:** startup cleanup, startup probe, SFP absence and CMIS absence now feed shared observations; inventory/soak handling converts an observed gap into a new lifetime. Existing [r4979914028](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914028). |
| B11 | **Partly fixed / P2 residual:** first-poll/soak mismatch and live mismatch now evict/retry; the new pre-poll startup reconciliation can still leave an already-running CMIS step holding the evicted API. See below and existing [r4979914085](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914085). |
| B12 | **Fixed for returned-None API:** a confirmed insertion remains retryable for up to 130 seconds; expiry is an explicit documented fallback, not adoption proof. Exception behavior is a separate inherited limitation, not an unqualified new blocker. Existing [r4979914163](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914163). |
| B13 | **Startup crash fixed / P2 residual:** tolerated profile-load failure preserves fast-reboot startup and blocks default adoption/Apply, but a later non-retained ConfigSuccess readiness branch can still skip the profile-failure gate. See below and existing [r4979914251](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914251). |
| B14 | **Fixed in cited polling paths:** busy-write eviction is deferred and matured insertions are held without waiting on the cage gate; later cages remain pollable. The pre-poll startup path is separately assessed under B11. Existing [r4979914312](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914312). |
| B15 | **Fixed in cited path:** normalized blank model is rejected before cold profile lookup. Existing [r4979914377](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914377). |
| B16 | **Fixed in cited path:** short-read IndexError/struct.error becomes an unavailable default-datapath check, not an uncaught verification exception. Existing [r4979914413](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914413). |
| B17 | **Fixed in cited path:** all-row adoption-marker cleanup precedes the port-configuration wait. Existing [r4979914584](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914584). |
| Q1–Q5 / N1–N2 | Prior evidence limits, intentional Rx/warm-restart policy, indistinguishable unobserved same-module reseat and credited cleanup history remain; no new unconditional guarantee. |
| Q6 | **Addressed in the new tracker:** callback-free CPO tasks now bypass both new lifetime tracking and held-insertion eviction; inherited ordinary removal semantics are not rewritten. Existing [r4979914482](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914482). |

### B11 — Startup cache eviction does not revoke an in-flight worker context

[CMIS startup reconciliation, lines 279–300](https://github.com/sonic-net/sonic-platform-daemons/blob/19bc15afea68a459d10dd713e2df7193e89be4cf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L279-L300) acquires the cage gate, drops the cached API, releases the gate, then revokes startup proof and queues a no-status restart. Unlike the polling lifetime-end path, it does not latch the cage against subsequent `_write` calls. The [CMIS manager starts before the SFP task](https://github.com/sonic-net/sonic-platform-daemons/blob/19bc15afea68a459d10dd713e2df7193e89be4cf/sonic-xcvrd/xcvrd/xcvrd.py#L1283-L1339), and [SFP init invokes this reconciliation](https://github.com/sonic-net/sonic-platform-daemons/blob/19bc15afea68a459d10dd713e2df7193e89be4cf/sonic-xcvrd/xcvrd/xcvrd.py#L555-L570).

An already-running CMIS step can have captured optic A's API before the SFP task detects optic B. After the cache is evicted and the gate released, that step can still call `_write` with the old bound API method: [the write guard checks the lifetime-end map, not the API generation](https://github.com/sonic-net/sonic-platform-daemons/blob/19bc15afea68a459d10dd713e2df7193e89be4cf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L337-L364). [The pinned SfpBase cache removal only clears its cached reference](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sfp_base.py#L457-L478); it does not invalidate references already held by the worker. A queued restart is processed on the next worker iteration, not between every current-step hardware call. The normal/admin-down path at lines 1417–1427 is one concrete gated-write caller.

Invalidate the current worker context before eviction and require matching API reacquisition/reinitialization before releasing writes. Preserve the nonblocking normal poller behavior. The new busy-cage/soak regressions mock `SfpStateUpdateTask.init`, so they do not establish this startup interleaving is protected. This is a narrowed residual of B11 in the newly added startup-reconciliation path, not rejection of the corrected recognized-insertion/live-mismatch paths. Keep the existing decoder discussion; no duplicate feedback was submitted.

### B13 — Failed profile load can still be treated as empty on later ConfigSuccess

[The tolerant loader](https://github.com/sonic-net/sonic-platform-daemons/blob/19bc15afea68a459d10dd713e2df7193e89be4cf/sonic-xcvrd/xcvrd/xcvrd_utilities/optics_si_parser.py#L232-L264) deliberately clears the profile dictionary and records load failure. The default-adoption and Apply paths now check that flag, correctly fixing the prior startup-crash remedy. However, [the ConfigSuccess pre-init branch, lines 1489–1539](https://github.com/sonic-net/sonic-platform-daemons/blob/19bc15afea68a459d10dd713e2df7193e89be4cf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1489-L1539), does not run default-datapath rejection. Its precoding check [returns false for an empty profile](https://github.com/sonic-net/sonic-platform-daemons/blob/19bc15afea68a459d10dd713e2df7193e89be4cf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L979-L1017).

After a tolerated fast-reboot load failure, a later replacement with an active matching ConfigSuccess datapath can therefore reach READY without verifying required configured precoding; it never reaches the Apply failure guard. This concerns a non-retained module/profile-dependent readiness decision, not a demand to disturb verified retained fast-restored links. Gate that branch on successful profile knowledge, preserving genuine fast-restore exemptions, and add an end-to-end failed-load + later-insertion regression. The primitive loader/default-rejection tests do not exercise this branch. This residual is newly reachable through the load-tolerance change; keep it under the existing B13 profile discussion.

### Checker reconciliation and rejected overclaims

The new [r4983962232](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4983962232) says eviction blocks on a cage gate while holding the adoption lock. Actual `evict_xcvr_api` uses `gate.acquire(blocking=False)` and returns/defer-records on failure. That specific two-lock deadlock argument is **not retained**. This does not claim arbitrary platform calls, Redis operations or the complete daemon are bounded. No thread was resolved or comment edited by this update.

Warm reboot deliberately still corrects precoding mismatches; the old request to defer those writes is not promoted into a new defect. A generic dictionary-locking preference, speculative redundant pending-eviction bookkeeping and a lost-held-insert claim on a failed/empty poll do not establish a current introduced blocker: the held set remains available for a later successful poll. Returned-None and thrown API errors are distinct; existing generic FAILED handling for a factory exception remains a robustness limit, not proof the newly added returned-None retry is absent.

### Validation, source coverage and remaining gates

[Author validation in the current target description](https://github.com/sonic-net/sonic-platform-daemons/pull/1020) is still explicitly attributed to **5469d6e**, not the new 19bc15a head: 249 selected / 609 full software tests and 78 isolated PMON checks, with source-replaced PMON on Arista7050CX3, two vendors/24 modules/96 selected lanes. Prior reports preserve the detailed outcomes and limitations. No packet-loss measurement or physical swap was claimed. Those results are carried as prior-revision evidence only; they do not qualify the new five-file correction. Companion-checker rollout and hitless rollback/backport or link-drain sequencing remain separate deployment gates. External CI-trigger/bot comments were observed without retrying CI.

The two default independent general roles and separate SME completed source work with verified platform read/list-only toolsets. Only missing original-role context was supplemented: the first general initially had no direct changed-test reads; the second general had sparse source reads, then six wrong flat-path attempts and two unfilled branch tails despite its full-range claim. The actual missing tests/branches were supplied to the same original roles, and the overclaims, failed path receipts and corrections remain recorded. This was not a replacement panel or a repeated completed source review. Across original roles, their own supplements and a bounded risk cross-check, supported exports retain **162 tool calls / 106 masked paired-result projections**, zero prohibited/out-of-scope calls and zero missing results. Six wrong-path reads are failed attempts, not source coverage. Masked result projections are not by themselves a missing-source verdict.

**Current final-evidence gap:** the initial first-general final is redacted by the supported export and display-capped in both ordinary and exact-session/message-anchored history. Its complete original runtime final was not separately retained, so the existing false-redaction exception cannot be asserted. The complete same-original missing-test supplement is retained but does not reconstruct the lost original final. Other complete role/supplement finals remain qualified independently; **6 of 7 final text blocks** are completely retained. This new current-head collection gap stays explicit alongside the historical qualifications, rather than rerunning completed source work to hide it.

**Dissent and grounding:** one general lens found no introduced defect in its reassessed visible concerns. The second general treated an empty profile as a documented no-op; its completed branch-tail read nevertheless confirms the READY early exit. A known-empty profile is not the same as a failed load that cleared the dictionary: the coordinator retains B13 only for the latter and for a non-retained module needing configured precoding. It is not a claim that the alternative jumps directly to Apply; that route goes through DP_DEINIT and later AP_CONF. The startup B11 residual concerns cache lifetime versus an already-held method reference, not the rejected two-lock deadlock. A risk-triggered bounded cross-check confirmed lazy-cache/nonblocking-lock facts but left both acceptance boundaries open and did not read all requested regression/base/diff ranges. Its runtime used the same model family as the second general rather than the requested distinct escalation model; it is **not counted as a third distinct-model general lens or a complete additional panel**. No majority/unanimous verdict is claimed. The conditional B11/B13 dispositions above reflect exact source/caller/cache-contract grounding and the separate SME, with dissent preserved.

Historical whole-PR ordered-source/test-context/final-evidence qualifications remain separate from this expanded changed-scope work. Target drafts stay inactive and Needs Report Update takes precedence over Waiting Author Response until required coverage is qualified. Earlier report text, stable issue IDs, target decisions and dated conversation remain preserved below. No target comment/review/approval/merge, native/DUT/hardware test, build/install or CI retry was performed.

## Inactive historical drafts — do not submit

<details><summary>Preserved prior drafts and revisions</summary>

## Current correction, decoder and startup-lifetime assessment — 2026-12-18 UTC

<!-- monitor147-expanded-20261218-0830 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147

HEAD `5469d6e03757254756794254aaa520ef058500c5` · BASE `01c973a24a9f604a5e914638bbfa5f8b43c174c0` · previous assessed HEAD `ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf`.

**Needs Report Update / Coverage Incomplete.** Four prior correction paths are credited below. Remaining decoder/startup/failure-handling concerns already have target discussion threads; no duplicate feedback is needed. This is a source-grounded expanded-update assessment, not unanimous acceptance or a new whole-PR full-panel PASS. Historical source/evidence qualifications remain, and target drafts stay inactive.

### Current issue index and correction credit

| ID | Current disposition |
|---|---|
| B1 / B2 | Earlier startup-policy / delivered-removal proof-publication corrections remain credited. |
| B3 / B4 | Prior per-cage factory error isolation and adopted-sibling recovery remain credited; B9 identifies a separate uncaught live-read exception. |
| B5 | **Fixed in cited path:** fast-restore exemptions now require a live startup-module match, including admin-down and precoding decisions. Existing r4971601535. |
| B6 | **Fixed in cited path:** synchronous generation latch and per-cage admitted-write gate prevent subsequent state-machine writes, and stale insertions cannot release a newer removal. New poller-liveness consequence is B14. Existing r4971601573. |
| B7 | **Fixed in cited SFP paths:** first absence revokes before its status write/next cage. Cross-observer first-poll integration is separately B10. Existing r4971601638. |
| B8 | **Fixed for recognized replacements:** decoder is evicted before matured insertion reaches CMIS/inventory. Unrecognized first-poll replacement remains B11. Existing r4971601677. |
| N1 / N2 | Earlier optional TX-power follow-up / retired correction unchanged. |
| Q1 | New author validation is credited with explicit source-replacement, no-packet-loss-measurement/no-physical-swap limits below. |
| Q2 / Q3 | Readable-Rx policy and documented indistinguishable same-module reseat before the first observation remain; no new unconditional guarantee. |
| Q4 / Q5 | Prior cage-wide reset proof cleanup and all-row cleanup remain credited; B17 addresses cleanup timing, not its eventual row coverage. |
| B9 | **P2 current:** Missing page-select byte can bypass cage-wide invalidation. Existing [r4979913939](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979913939). |
| B10 | **P2 current:** First-poll lifetime tracking is not shared across absence observers. Existing [r4979914028](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914028). |
| B11 | **P2 current:** First-poll replacement can keep the earlier module decoder. Existing [r4979914085](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914085). |
| B12 | **P2 current:** Confirmed insertion can become terminal before its API is readable. Existing [r4979914163](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914163). |
| B13 | **P2 current:** Malformed optics profile now aborts fast-reboot daemon startup. Existing [r4979914251](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914251). |
| B14 | **P2 current:** In-flight write completion blocks the sole SFP poller. Existing [r4979914312](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914312). |
| B15 | **P2 current:** Blank model can bypass cold optics-profile exclusion. Existing [r4979914377](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914377). |
| B16 | **P2 current:** Short optics-field decode fails the port instead of declining adoption. Existing [r4979914413](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914413). |
| B17 | **P2 current:** Retained same-boot evidence survives the preconfiguration wait. Existing [r4979914584](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914584). |

The changed tests directly inspect fast-restore module mismatch, immediate per-cage SFP absence, generation ordering, batch latches, admitted-write completion and eviction-before-insertion. These assertions are stronger than the previous revision; they were read statically, not executed here. The intentional in-flight-write acknowledgement sequence is not itself called a lock failure. No runtime leak or standalone dictionary-race blocker is established. Likewise, CPO sibling writes use the leading logical port’s gate, but no CPO presence callback is wired; that is not retained as a demonstrated current removal-gate defect.

### Remaining source-grounded concerns

#### B9 — Missing page-select byte can bypass cage-wide invalidation

[xcvrd/cmis/cmis_manager_task.py:150-208](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L150-L208). The [pinned optoe reader](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sonic_xcvr/optoe_eeprom_rw.py#L47-L62) indexes the one-byte page-select read; an empty read raises IndexError. The live continuity helper omits that exception although its startup caller catches it. During live revalidation the exception escapes before the cage-end helper; the outer state-machine handler fails only the current logical port, leaving adopted breakout siblings eligible/marked. Return unavailable on IndexError and exercise sibling invalidation. The continuity feature is a PR contribution; this exception omission predates this latest correction. Already raised in [r4979913939](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979913939); no duplicate submission.

#### B10 — First-poll lifetime tracking is not shared across absence observers

[xcvrd/xcvrd.py:361-393](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd.py#L361-L393); [xcvrd/cmis/cmis_manager_task.py:1711-1722](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1711-L1722). The new inventory-gap set records only SFP-task absence. Daemon stale-inventory cleanup and CMIS presence checks do not feed it. In particular CMIS can mark a port REMOVED on an observed absence, but an inventory-like first insertion with no lifetime-end generation does not explicitly restart that port; duplicate inventory need not deliver another observer callback. Share absence/lifetime observations across those paths and test a first-poll reinsertion with unchanged inventory. This is a residual startup-lifetime integration gap, distinct from the fixed delayed SFP callback B7. Already raised in [r4979914028](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914028); no duplicate submission.

#### B11 — First-poll replacement can keep the earlier module decoder

[xcvrd/cmis/cmis_manager_task.py:135-208](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L135-L208); [xcvrd/xcvrd.py:661-670](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd.py#L661-L670). The startup probe caches optic A’s API. If optic B replaces A before first-poll inventory without an observed gap, the inventory exception does not put the cage in ended-lifetimes, so the matured path skips eviction. Live continuity rejection revokes adoption but does not rebuild that cached API before ordinary initialization. The [pinned SfpBase cache contract](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sfp_base.py#L455-L478) then returns A’s decoder/capabilities for B. Rebuild on confirmed module change before inventory/configuration. Earlier cache behavior is inherited; the PR introduces earlier probing/adoption and its incomplete lifetime integration. The recognized replacement path covered by B8 is nevertheless corrected. Already raised in [r4979914085](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914085); no duplicate submission.

#### B12 — Confirmed insertion can become terminal before its API is readable

[xcvrd/xcvrd.py:664-670](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd.py#L664-L670); [xcvrd/cmis/cmis_manager_task.py:1685-1735](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1685-L1735). The matured insertion is released before EEPROM/inventory work establishes a usable API. A transient get_xcvr_api() == None causes READY, which is terminal for process_single_lport. On an insert-only same-inventory reseat, the [observer](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd_utilities/port_event_helper.py#L164-L208) may suppress the eventual identical SET, so no event restarts CMIS. Keep a confirmed insertion retryable until its API is available, or guarantee an explicit subsequent reinit. The old None-to-READY policy is inherited; the new insertion-only release exposes the missing retry contract. Already raised in [r4979914163](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914163); no duplicate submission.

#### B13 — Malformed optics profile now aborts fast-reboot daemon startup

[xcvrd/xcvrd.py:1139-1144](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd.py#L1139-L1144); [xcvrd/xcvrd_utilities/optics_si_parser.py:230-247](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd_utilities/optics_si_parser.py#L230-L247). All-fast startup now unconditionally opens/parses optics_si_settings.json. Existing unreadable or malformed files raise before any worker starts, whereas fast reboot previously skipped this file. Isolate/report load failure and withhold profile-dependent programming while retaining monitoring/restoration; do not silently treat an unsuccessful load as a verified empty profile. This is introduced by this PR’s fast-reboot profile-loading expansion, unchanged in this latest correction. Already raised in [r4979914251](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914251); no duplicate submission.

#### B14 — In-flight write completion blocks the sole SFP poller

[xcvrd/cmis/cmis_manager_task.py:220-236](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L220-L236); [xcvrd/xcvrd.py:613-620](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd.py#L613-L620). After revoking the current batch, the callback synchronously waits on each cage’s write gate in the production SFP polling thread. A slow/hung admitted platform write therefore prevents later polls and later cages’ observed removals/proof cleanup. Current-batch revocation is immediate and intentional; the new test’s separate producer thread does not establish responsiveness of the one actual poller. Defer cage-local decoder cleanup/release until the admitted write completes without blocking global polling. This wait is new in the latest correction, not a claim that the admission lock itself is defective. Already raised in [r4979914312](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914312); no duplicate submission.

#### B15 — Blank model can bypass cold optics-profile exclusion

[xcvrd/cmis/cmis_manager_task.py:791-800](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L791-L800); [xcvrd/xcvrd_utilities/optics_si_parser.py:197-213](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd_utilities/optics_si_parser.py#L197-L213). A nonblank manufacturer and blank/whitespace model produce two truthy lookup strings such as VENDOR- and VENDOR. A part-specific profile can miss, yielding {} and permitting adoption as though no setting applied. Reject unavailable normalized manufacturer/model before treating no match as verified. Parser permissiveness is inherited; its unsafe cold-adoption consequence comes from this PR’s new exclusion check. Already raised in [r4979914377](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914377); no duplicate submission.

#### B16 — Short optics-field decode fails the port instead of declining adoption

[xcvrd/cmis/cmis_manager_task.py:791-838](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L791-L838). [Pinned CMIS manufacturer/model getters](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sonic_xcvr/api/public/cmis.py#L245-L258) use [StringRegField’s fixed-size struct.unpack decoder](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sonic_xcvr/fields/xcvr_field.py#L220-L230). A short read raises struct.error, which is not caught by the default-verification exception list. The outer handler marks the port FAILED rather than selecting normal initialization. Treat this decode failure as unavailable verification, with a short-read regression. This is an exception gap in the new adoption path; no hardware reproduction is claimed. Already raised in [r4979914413](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914413); no duplicate submission.

#### B17 — Retained same-boot evidence survives the preconfiguration wait

[xcvrd/xcvrd.py:1146-1167](https://github.com/sonic-net/sonic-platform-daemons/blob/5469d6e03757254756794254aaa520ef058500c5/sonic-xcvrd/xcvrd/xcvrd.py#L1146-L1167). After an unclean restart, retained READY/current-boot marker rows survive until after all PortConfigDone waits and helper construction. If port configuration is delayed, evidence can be consumed before it is revalidated, including rows for a module changed while the daemon was down. Clear all per-ASIC retained markers as soon as STATE_DB is available, before waiting for port configuration; preserve ordinary READY separately. This concerns the new proof’s restart lifecycle, not a claim that target closure or thread resolution proves a fix. Already raised in [r4979914584](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914584); no duplicate submission.

### Q6 — CPO cache scope is a nonblocking question; dissent is grounded

The new insertion-only tracker also runs in CpoStateUpdateTask without a CMIS callback, and CpoBase.remove_xcvr_api clears both OE and ELSFP cached APIs. This was independently traced through the previously unstaged CPO state-task source. However, an ELSFP change does not itself establish that the optical engine changed or that harmful programming occurs. [r4979914482](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4979914482) is therefore retained as **a nonblocking cache-scope/synchronization question**, not a confirmed implementation blocker. A general lens initially dismissed the inherited eviction merely because the callback was absent; the callback is irrelevant to populating the inherited SFP tracker, so that reasoning is corrected without inventing a harmful outcome.

A general lens also reopened warm-restart precoding deferral as a blocker. It is **not retained**: the author explicitly states that warm reboot still corrects precoding mismatches, the base/previous behavior and regression assertions preserve that policy, and a requested different policy is not proof of a new defect. Optional future CPO sibling-gate refactoring and a generic dictionary-locking preference likewise do not become acceptance conditions.

### Validation and discussion reconciliation

The current author description attributes **249 selected / 609 full software tests** and **78 isolated PMON checks** to `5469d6e`; it says 47 isolated checks failed on the previous revision. Arista7050CX3, SONiC20260510.25, PMON source replacement, two vendors/24 modules/96 selected lanes: the author reports 25 links recovered and20 defaults retained on cold/warm runs, four ConfigSuccess controls skipped, warm flap counters/last-up times unchanged and20 fresh boot markers. These are author-attributed results, not independently run tests or clean-image/release qualification. **No packet-loss measurement or physical swap was performed.** Earlier intermittent unmarked-link/admin-cycle behavior reproduced on base and the pre-xcvrd orchagent timeout remain historical limitations; the author reports neither on this revision. Companion-checker rollout and hitless rollback/backport or link-drain sequencing remain separate deployment gates.

Current review annotations are inputs, not verified severity labels. Each retained item above was checked against enclosing source/callers and its applicable pinned public dependency or event-observer contract; several are inherited mechanisms with a new consequence in the PR, rather than newly introduced in this latest four-file correction. Thread resolution alone is not proof of a fix. All retained concerns already have target threads, so the next technical action is author correction/response, not another reviewer submitting the same feedback.

### Actual coverage and remaining gate

Two independent general source roles and a separate SME were dispatched with verified read/list-only tool allowlists. The original second-general attempted a prohibited discovery-wrapper call returning an empty result; its report and all-call receipt are preserved but **excluded from clean independent coverage**. Only that failed general slot was recovered with a new restricted independent general job; unaffected roles were not repeated, and no unrestricted replacement panel was used. The first general initially omitted direct changed regression-test reads; only those missing ranges were supplied to the same original role. The SME initially lacked three reached dependency/caller sources; its same-original supplement received only those frozen public contracts plus its own retained final. Initial omissions remain recorded. For the accepted roles/supplements, supported all-call exports cover **135 distinct calls / 95 masked paired-result projections**, zero prohibited/out-of-packet calls and zero missing results. **5 of 5 final text blocks are completely retained**: four from supported exports, and the first-general test supplement from the fully visible supported-history final block ending END REVIEW. That supplement’s export masks its final; the history envelope reports display-cap truncation in its separate thinking block, not in the retained final text. Export masking/envelope flags remain recorded instead of being called an uncapped export. No completed role was rerun to conceal collection limits. Masked tool-result projections are distinguished from missing final text and do not alone invalidate those completed roles. Actual read ranges and bounded omissions are retained; no blanket claim that every large test/discussion file was fully read is made.

This completes the described changed-scope assessment only. It does **not** substitute for the original whole-PR ordered-source/test-context/final-evidence qualifications or erase historical incomplete-role holds. The existing report’s missing original coverage remains a separate gate; no new whole-PR acceptance or submission permission is inferred from this update. Target drafts remain inactive and Needs Report Update takes precedence over Waiting Author Response until required original coverage is qualified. Prior issue IDs/reasoning/decisions stay visible below. No target comment/review/approval/merge, thread resolution, native/DUT/hardware test, build or CI retry was performed.

## Inactive historical drafts — do not submit

<details><summary>Preserved prior drafts and revisions</summary>

## Current correction and replacement-lifetime assessment — 2026-12-18 UTC

<!-- monitor147-expanded-20261217-1730 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147

HEAD `ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf` · BASE `01c973a24a9f604a5e914638bbfa5f8b43c174c0` · prior assessed HEAD `0471e06905a790cdba340b90c91af9ead3ac60e5`.

**Needs Report Update / Coverage Incomplete.** Both previously retained current concerns, B3 and B4, are corrected in source. Cage-wide reset recovery, orphan-row cleanup and fast-reboot profile loading also improve. Four remaining replacement/lifetime concerns below are already present in target discussion; no duplicate feedback is needed. Independent lenses disagreed, so this is a source-grounded assessment, not unanimous acceptance. Historical and current evidence qualifications remain explicit, with target drafts inactive.

### Current issue index

| ID | Kind / current disposition |
|---|---|
| B1 / B2 | Earlier startup-policy / delivered-removal proof-publication corrections remain credited. |
| B3 | **Fixed:** per-cage startup API factory decode/parse/short-read exceptions are isolated. |
| B4 | **Fixed:** continuity-read failure now revokes and requeues adopted breakout siblings. |
| B5 | **P2 current:** fast-restore exemption checks startup cage membership, not live module equality; a first-poll replacement can retain an inappropriate exemption. Existing r4971601535. |
| B6 | **P2 current:** proof revocation is immediate but hardware-I/O blocking remains queued; an in-progress sweep can act before insertion soak completes. Existing r4971601573. |
| B7 | **P2 current:** initial absence callback waits until all cages finish polling, leaving a reseat/proof window. Existing r4971601638. |
| B8 | **P2 current:** insertion-only replacement does not clear the old cached transceiver API before CMIS restart. Existing r4971601677. |
| Q2 | Readable-Rx / valid-Tx documentation correction remains credited; silent-peer policy not reopened. |
| Q3 | Post-inventory insertion-only proof revocation added; same-module reseat before first sample explicitly documented as unobservable. B5/B6/B8 are distinct remaining paths. |
| Q4 | **Corrected in source:** common cage-end recovery is called before low-power and CPO all-lane reset; no independently reproduced hardware guarantee. |
| Q5 | **Corrected in source:** every existing namespace status row is swept at daemon init, not only currently mapped rows. |
| N1 / N2 | Earlier optional TX-power follow-up / retired correction unchanged. |
| Q1 | New author validation credited below with failure/retry, source-replacement and physical-swap limits retained. |

### Correction credit and direct regressions

The [startup factory handler](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L129-L141) now includes IndexError, KeyError, TypeError and ValueError (including UnicodeDecodeError); one cage failing no longer aborts scanning the others. [New constructor tests](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/tests/test_xcvrd.py#L4409-L4423) cover decode/parse/short-read failures. This resolves B3's cited path; it is not a claim that arbitrary programmer exceptions should all be swallowed.

The [_end_startup_module helper](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L188-L217) revokes cage proof then forces previously adopted siblings out of READY and permanently ends discovery. Its call sites now cover failed live continuity reads, application decommission, observed absence and [ModuleLowPwr](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1416-L1425). The [CPO sibling reset](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cpo/cpo_manager_task.py#L39-L47) invokes it before hardware deinit. [Breakout/absence regressions](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/tests/test_xcvrd.py#L4425-L4487) and [CPO assertions](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/tests/test_cpo.py#L266-L283) directly inspect marker clearing/requeue. B4 and Q4's reset-proof interaction are credited, without claiming physical qualification.

[Daemon initialization](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/xcvrd.py#L1123-L1152) now loads optics profiles even on fast reboot and clears markers from every existing status-table key. The [parameterized helper-selection test](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/tests/test_xcvrd.py#L7689-L7726) includes an unmapped Ethernet999 row. This addresses Q5 and the earlier inherited fast-reboot profile-loading concern. It does not show that every later insertion uses the correct cached API.

### B5 — validate the module before a fast-restore exemption

[_is_fast_restore](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L888-L890) only combines the boot flag with membership in the startup map. [handle_cmis_inserted_state](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1201-L1207) caches that result and [uses it on admin/host-down active datapaths](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1268-L1290), without passing through the later ConfigUndefined live-match check. If a different module is first announced on the initial poll in an originally occupied cage, membership can survive and an admin-down active replacement can skip deinit/TX disable. This is an incomplete new startup-module guard on an inherited fast-reboot exemption, not a claim the exemption itself was introduced here. Require a live startup-module match before granting this exception, with a different-module/admin-down regression. Already raised in [r4971601535](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4971601535); no duplicate comment.

### B6 — order hardware blocking with raw lifetime end

The [producer callback](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L219-L243) synchronously revokes adoption eligibility but only queues the removal transition; `_removed_pports` is updated when the CMIS worker drains it. [The worker drains once before a sweep](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1735-L1755), while [process_single_lport](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1679-L1689) checks the latch later. A raw insertion-only swap after that drain can leave the replacement present and the latch unset while the current sweep reaches deinit/Apply before the soaked insertion is released. Proof-publication locking prevents a stale adoption marker but is not a hardware-I/O gate. Introduce a synchronous cage block ordered with hardware operations, cleared only by its matching matured insertion. [The soak regression](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/tests/test_xcvrd.py#L8112-L8170) checks marker/callback timing, not this in-flight CMIS interleaving. Existing [r4971601573](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4971601573); queue weakness predates this delta, now exposed by its insertion-only path.

### B7 — revoke at the first absent observation

[_init_port_sfp_status_sw_tbl](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/xcvrd.py#L459-L495) accumulates absent cages and calls `cmis_absence_callback` only after all logical/physical reads and status updates finish. CMIS is already running when the SFP task initializes. An early cage can be observed empty, then reseated with the same module while a later presence/DB operation blocks; startup eligibility remains until the batched callback, so direct OUI/serial revalidation alone cannot observe that absence. Notify/revoke each cage immediately upon its first absent read, before subsequent platform/DB work, while preserving owning-thread Redis connections. Existing [r4971601638](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4971601638). The new test asserts a callback after a two-cage scan, not the concurrent ordering needed to close this window.

### B8 — clear the previous module's API before insertion-only release

[_notify_cmis_lifetime_ends](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/xcvrd.py#L359-L372) sends a synthetic removal to CMIS for later insertion events. However, [matured insertion is announced](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/xcvrd.py#L647-L650) before per-port I/O and [remove_xcvr_api remains only in the actual removal branch](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/xcvrd.py#L697-L703). On insertion-only replacement, that branch never runs. The [pinned SfpBase cache contract](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sfp_base.py#L455-L477) returns the cached API until explicitly invalidated; [CMIS then uses it](https://github.com/sonic-net/sonic-platform-daemons/blob/ab4b227ab5ededa45bc9c0dbecbfd41a2a89cecf/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1689-L1712). A replacement can be decoded with the previous type/map or incorrectly skipped as non-CMIS. Clear the API before releasing the corresponding matured insertion, distinguishing it from first-poll inventory, and add different-type replacement coverage. Existing [r4971601677](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4971601677). Legacy caching existed before; the new insertion-only lifecycle path omits its required invalidation.

### Grounded dissent and validation limits

One general lens reported no new defects; another retained the delayed-absence and cached-API concerns but also suggested a first-sample/system-key HIGH failure. That additional claim is **not retained**: the wrapper extracts the SFP dictionary, false status skips the new callback, and consuming a successful empty sample is explicitly represented in the new insertion-only test. No concrete admitted nonnumeric-key or new None-result regression was established. The SME independently upheld B6–B8 and identified the incomplete B5 guard. After reading its missing production/test/thread context, the second general also recognized the four existing concerns; its claim that the threads postdated its initial cutoff is inaccurate because they were already staged, and its blanket introduced-versus-inherited wording is narrowed in each issue above. A final same-original missing-source supplement and coordinator grounding are accounted for in coverage below; no majority vote or checker severity substitutes for source evidence. Warm precoding mismatch preserves the documented upstream policy; it is not promoted to a new bug.

The current author description reports **237 selected / 596 full software tests** at `ab4b227`; Arista7050CX3 on SONiC20260510.25 using PMON source replacement; two vendors/24 modules,25 recovered cold links and20 preserved defaults; one ordinary port reinitialized after host readiness was false. It explicitly reports an initial warm run failing in orchagent/syncd before xcvrd, then a retry with25 unchanged flap counters/nine fresh defaults;49 isolated PMON checks (19 previously failing), **no packet-loss measurement and no physical swap**. Earlier admin-cycle behavior and the intermittent unmarked link reproduced on unmodified base remain disclosed. These are author-attributed results, not independently run tests, a clean first-attempt warm pass or fleet/release certification. Checker deployment and rollback/backport/drain sequencing remain separate gates.

### Actual review coverage and current gate

Two independent general source roles and a separate SME executed as platform-enforced packet-only read/list jobs. Supported all-call exports show **100 distinct calls / 79 masked paired-result projections**, zero prohibited/out-of-packet calls and zero missing results. **3 of 4 retained final projections are complete**; the first general's original final is masked in export and truncated in supported history, including an anchored retry. That exact collection hold remains open; it was not rerun or replaced to conceal the limit. The second general's original review omitted direct changed test reads and several enclosing callers; only those missing contexts were requested from its same original job. Its completed supplement is separately retained, with actual read extents rather than full-file claims. A target.diff-tail request beyond EOF was unnecessary because the frozen diff has1804lines; that is not missing source.

This is bounded expanded-update work, **not a fresh whole-PR full-panel PASS**. Previous ordered-source/result, general-context and final-projection qualifications remain parked; they are not erased by current correction credit or external review state. Target feedback drafts stay inactive and Needs Report Update takes precedence over Waiting Author Response while coverage is unfinished. All four current concerns already have target threads, so the next technical action is author correction/response, not duplicate submission. No target review/comment/approval/merge, thread resolution, native/DUT/hardware test, build or CI retry was performed. Prior reasoning, stable IDs and inactive drafts remain preserved as historical content below.

## Inactive historical drafts — do not submit

<details><summary>Preserved prior drafts and revisions</summary>

## Current expanded-source assessment — 2026-12-18 UTC

<!-- monitor147-expanded-20261217-1630 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147

HEAD `0471e06905a790cdba340b90c91af9ead3ac60e5` · BASE `01c973a24a9f604a5e914638bbfa5f8b43c174c0` · prior assessed HEAD `126f4016b66f6ee7d41ed4132b9980bf48317816`.

**Needs Report Update / Coverage Incomplete.** The delivered-removal proof correction, startup module comparison, decommission sibling recovery and centralized discovery invalidation are credited. Two current source concerns remain, both already raised in existing target discussion; no duplicate target feedback is needed. Historical full-review evidence qualifications remain separately parked and target drafts stay inactive. This update is not whole-PR acceptance, runtime certification or permission to submit feedback.

### Current issue index

| ID | Current disposition |
|---|---|
| B1 | Original startup-policy correction remains credited; not reopened. |
| B2 | **Corrected for delivered removal events.** Published proof is now revoked in the producer callback under the publication lock, before per-port I/O/queue draining. Prior batching correction remains credited. |
| B3 | **P2, current:** a platform API-construction exception can escape the new startup scan and abort daemon startup. Existing discussion; author correction needed. |
| B4 | **P2, current:** continuity-read failure revokes an adopted sibling's proof without moving it out of terminal READY. Existing discussion; recovery needed. |
| Q2 | False-Rx behavior and description now aligned: cold discovery requires readable Rx and valid Tx. Prior wording correction credited. |
| Q3 | Direct EEPROM module comparison and final revalidation credited. Same-module reseat/event-source continuity remains an explicitly unverified platform question, not a proven replacement acceptance. |
| Q4 | Application-decommission sibling revocation/requeue credited. Separate all-lane low-power/CPO interactions remain conditional discussion items, not automatically upgraded to blocking from a bot summary. |
| Q5 | Retained same-boot rows absent from the startup mapping: conditional stale-proof cleanup question already raised externally. Not newly introduced by this update; complete checker/recreation path is not qualified here. |
| N1 / N2 | Prior nonblocking TX-power follow-up / retired correction unchanged. |
| Q1 | New author-reported software/hardware evidence credited below with its exact limits; checker/rollout/rollback and original coverage gates remain distinct. |

### Credited corrections

The [new revocation helper and callback](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L172-L206) remove eligibility and clear existing adoption markers across original and current logical rows using the caller's Redis connections, under the same lock as [adopted READY publication](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L229-L257). The [producer](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/xcvrd.py#L347-L358) supplies its mapping/tables before per-port processing. The [updated batch regression](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/tests/test_xcvrd.py#L8017-L8070) checks pre-drain revocation across namespaces and rejects a concurrent later proof write. This resolves B2's delivered-event stale-proof window, without claiming physical-event atomicity or uninterrupted presence.

The [startup scan and raw EEPROM comparison](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L129-L196) compare vendor OUI/serial rather than cached vendor getters and revalidate after inventory refresh before publication. [New regressions](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/tests/test_xcvrd.py#L4322-L4409) cover changed/missing module data, final-validation timing, CMIS-only raw reads and sibling requeue before application decommission. [_DISCOVERY_ENDING_STATES and _end_discovery](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L860-L871), state publication, retries and the [explicit host Apply path](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1536-L1552) preserve the requirement for ConfigSuccess after host control. These are inspected source/assertions, not executed tests.

### B3 — isolate platform API construction failures per cage

The complete [_get_startup_modules](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L129-L139) calls `device.get_xcvr_api()` inside an outer handler limited to AttributeError, NotImplementedError, OSError and RuntimeError. A ValueError/UnicodeDecodeError from that API construction does not enter the inner EEPROM-reader handler. The constructor calls this scan before worker setup, and [daemon run constructs the manager synchronously](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/xcvrd.py#L1194-L1202); the later per-port worker's broad exception handling cannot isolate this startup failure.

This is new startup-probe exposure in the current update, rather than a claim that every EEPROM read fails. The [pinned platform factory](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sonic_xcvr/xcvr_api_factory.py#L83-L89) reads vendor fields whose [decoder](https://github.com/sonic-net/sonic-platform-common/blob/e314079dc0d8d5d572cd9bc5646088b00af450f7/sonic_platform_base/sonic_xcvr/eeprom_rw.py#L45-L56) can raise a decoding exception; this is a concrete dependency-source example, not certification of every deployed platform version. Guard platform/API probing per cage, log the failure and leave adoption disabled there; add constructor-failure coverage. Already raised in [r4970932569](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4970932569); use that thread, not another request.

### B4 — revoked sibling proof needs a recovery transition

When one breakout logical port's live continuity read fails, [_matches_startup_module](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L186-L196) calls cage-wide revocation. An already-adopted sibling loses its current-boot marker, but this path neither ends that sibling's discovery state nor requeues it. The [terminal-state shortcut](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1634-L1640) skips READY ports, so normal worker polling does not restore proof or initialize that sibling absent another event. This establishes stale software state/lost proof, not an observed link drop or independently run companion-checker failure.

This is introduced by the new cage-wide read-failure revocation. Reuse an appropriately scoped recovery transition for affected adopted siblings, like the new [application-decommission path](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L490-L510), and add a transient-read-failure/breakout-sibling regression. Already raised in [r4970932722](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4970932722); no duplicate feedback.

### Other discussion and grounded dissent

- **Q3:** [insertion-only/same-module reseat](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4970932607) is not proven safe by OUI/serial equality, but a different serial cannot simply be assumed to match. Platform initial-sample/event guarantees and physical reseat were not independently verified. Keep this as a conditional continuity question.
- **Q4:** [ModuleLowPwr/all-lane and CPO interactions](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4970932645) are distinct from the fixed application-decommission path. The widened reset existed on BASE; the new proof's interaction remains relevant. CPO override source was read during coordinator grounding, not shared full-panel coverage; no broad hardware-failure claim is made.
- **Q5:** [all-row startup cleanup](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4970932689) remains conditional. [Startup](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/xcvrd.py#L1123-L1125) clears mapped rows only. A crash/retained same-boot orphan row plus later disabled-CMIS recreation requires separate end-to-end qualification; do not describe target closure or an unrun test as proof.
- **Warm precoding:** the [current policy](https://github.com/sonic-net/sonic-platform-daemons/blob/0471e06905a790cdba340b90c91af9ead3ac60e5/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1350-L1355) and updated description deliberately preserve BASE's warm-upgrade precoding-update requirement, deferring only fast restore. The [external proposal](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4970932774) to defer on warm adoption is a policy disagreement, not a newly demonstrated regression. One general lens initially treated it as an unfixed gap; that claim was not retained as a blocker after BASE/description grounding. [Fast-reboot profile loading](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4970932748) is inherited, not a new unconditional blocker. DOM gating and CI/build changes visible only in old-to-new history belong to the upstream rebase.
- A suggested HIGH missing-None-table failure was not retained: the helper initializes namespace table objects and directly indexes that map; no concrete valid admitted mapping returning None was established. Defensive hardening is not a proven new failure. Preserve this rejected candidate in review history rather than adding an unsupported condition.

### Attributed validation and limits

The current PR description reports **226 selected tests / 584 full xcvrd tests** at `0471e06`; an Arista7050CX3 on SONiC20260510.25 with source replacement, two vendors and24 modules;20 preserved cold defaults and four ConfigSuccess controls;25 recovered warm links with unchanged flap counters; daemon restarts, admin cycling and101 isolated PMON checks. It also reports a ConfigSuccess link-down observation reproduced on an unmodified boot, no isolated cause, no packet-loss measurement and **no physical swap**. These are author-attributed results, not independently reproduced validation, fleet-wide behavior or release qualification. Companion-checker sequencing and rollback drain/backport guidance remain documented requirements, not resolved merely by source acceptance.

### Actual expanded-update coverage

Two independent general source roles and a separate independent SME ran through platform-enforced read/list-only jobs. Only their own missing direct regression/enclosing-source ranges were recovered in same-original restricted continuations; no completed historical role was replaced. Supported exports audit **117 distinct calls, 90 masked paired-result projections, zero prohibited or out-of-allowed-scope calls and zero missing results**. Two wrong-path reads were retried successfully at the pinned full path; failed reads are not counted as source coverage. All six original/supplement final reports are complete and visibly end normally. Supported history responses are capped and are not represented as uncapped canonical raw transcripts. SME guidance used the documented buildimage fallback. Shared production coverage is bounded to affected complete state-machine symbols, startup/event callers and selected direct regression ranges; unrelated large-file tests, whole-repository source, external CPO/platform/checker implementations and hardware/spec qualification are not shared full-panel coverage.

Coverage statement correction, 2026-12-18 UTC: direct test reads were selected ranges3380–3450,4150–4740 and8000–8070, not the second general supplement's claimed contiguous3380–8070 span. Its missing target-diff tail was subsequently read in one final same-original restricted continuation; the entire1499-line contribution diff is now covered by that role's retained reads. The earlier assertion that its discussion read missed the raw thread-file tail was incorrect and is withdrawn: the file has640lines/22threads and its1–2000read covered it. The role's20-thread count was also corrected. Original overclaims and corrections remain in the private evidence/history; none is silently converted into whole-file coverage. Original ordered-source/result, general-context and historical final-projection qualifications remain independently parked. Expanded-update review does not clear them. Earlier stable findings, dispositions, discussion and inactive drafts remain preserved below. Both current retained concerns already have target threads; author correction/response is next, with Needs Report Update taking precedence while coverage is incomplete. No target review/comment/approval, thread resolution, merge, CI retry, build or native/DUT test was performed.

## Inactive historical drafts — do not submit

<details><summary>Preserved prior drafts and revisions</summary>

## Current corrective-source assessment — 2026-12-16 UTC

<!-- monitor147-corrections-20261216-1130 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147

HEAD `126f4016b66f6ee7d41ed4132b9980bf48317816`, BASE `3e893ff2e25c005389b20ac81ae0c92cbfc8a21c`; previous assessment `fbfe3fe29baee6b48f06be58d547ca52feee3541`.

**Needs Report Update / Coverage Incomplete.** Two requested corrections are source-verified. Existing current-boot proof lifetime concerns and original full-review evidence gaps remain; target action drafts stay inactive. This is a bounded corrective-source review, not a new whole-PR panel or approval.

| ID | Current disposition |
|---|---|
| B1 | Prior startup-policy correction remains credited; no reopening of that original finding. New startup-continuity discussion is tracked separately below. |
| B2 | **Batch-ordering correction credited; published-proof revocation still open.** No longer claim that later cages wait behind earlier per-port I/O. The distinct already-published-marker window remains current-scope correctness work. |
| Q2 | **Rx behavioral correction credited.** Boolean false Rx no longer forces reinitialization by itself at cold discovery. Missing/malformed Rx still rejects adoption; cold Tx must remain true. Description wording still needs alignment. |
| N1 / N2 | Existing nonblocking TX-power follow-up / retired correction remain unchanged. |
| Q1 | Prior platform, checker/rollback and deployment evidence gates remain; reported hardware/software outcomes are attributed, not independently reproduced. |
| Q3 | New external startup-continuity question retained for author response, not promoted to a new independently proven hardware failure. |
| Q4 | New external cage-wide sibling-proof concern retained for author response and complete path qualification; not a new verified blocker from this bounded correction. |

### B2 — credit batch invalidation, retain the distinct stale-proof window

The [new producer helper](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/xcvrd.py#L346-L358) filters all owned insertion/removal events into one list. Its [call before the per-port loop](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/xcvrd.py#L626-L637) precedes device API/Redis work. The [CMIS callback](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L148-L156) revokes every removed cage under the same lock as [adopted READY publication](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L180-L209). Callback wiring uses the plural batch interface. This verifies the [author's correction reply](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4951471711) to the prior batching request.

The [new two-cage regression](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/tests/test_xcvrd.py#L7889-L7923) attempts cage-B adoption during cage-A cleanup and checks rejection before event draining, then eventual REMOVED state. This is inspected regression intent, not an executed pass or hardware-atomic guarantee.

**Remaining B2 condition:** if adopted READY/current-boot proof was published *before* removal, the callback only revokes future eligibility and enqueues the event; it does not clear that existing proof. The [later queue drain](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L158-L178) clears it through the ordinary state publisher. The [worker drains once before iterating ports](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1647-L1669), so blocking work on another cage can leave old proof readable after notification. This is a temporary stale-proof window in the introduced adoption-evidence contract, inherited from the preceding PR head rather than introduced by the latest correction. No persistent outage or measured replacement acceptance is claimed. Revoke existing logical-port proof in ordering shared with publication, while deferring slower cleanup; cover an already-adopted port and delayed event drain. The concern is already in [the target thread](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4951539333); no duplicate feedback is needed.

### Q2 — false Rx accepted intentionally; description still says otherwise

The [complete rejection predicate](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L668-L734) still verifies selected-lane boolean readability on both sides. Only false **Tx** rejects first cold adoption; restore and same-configuration recheck retain their narrower behavior. [Updated regressions](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/tests/test_xcvrd.py#L4511-L4549) cover missing/malformed status, false cold Tx, false Rx acceptance and no repeated output reads. This matches the [author reply](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4951471695). The original external module measurement/spec quotes remain attributed, not universally validated.

The currently collected PR description still says cold adoption requires “valid host RX and media TX outputs.” Align that sentence with readable Rx plus valid Tx if silent-peer adoption is intended; do not revert the deliberate behavioral correction solely to satisfy the old wording. This is already [raised externally](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4951539399).

### New external discussion — questions, not automatically accepted bot findings

- **Q3:** [startup continuity](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4951539233). The [snapshot](https://github.com/sonic-net/sonic-platform-daemons/blob/126f4016b66f6ee7d41ed4132b9980bf48317816/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L130-L139) records occupancy, not module identity, before SFP event consumption begins. A swap before an event is consumed is not ruled out merely by the later publication lock. Clarify/reconcile event-source continuity or decline adoption when it cannot be established. Exact platform event retention and practical replacement readback are not independently established here.
- **Q4:** [sibling marker revocation during cage decommission](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4951539499). The lead uses full-cage lane masks while readiness/proof is per logical port. Author response and complete sibling/checker-path qualification remain needed; a bot's severity is not confirmation of a new blocking issue.

### Actual evidence and limits

A separate restricted SME completed this bounded cross-check on the configured SME model, with coordinator grounding of the cited symbols, callers, new tests and description. Supported sanitized export retains its complete visible final and audits **20 read/list-only calls, zero out-of-packet/prohibited calls, zero missing results**. Fourteen tool-result projections are masked; this is disclosed, not treated by itself as missing independent coverage. Supported history returned a capped response; the complete final was instead retained from the supported export. SME guidance used the documented buildimage fallback for this repository. Large-file coverage used full production files and selected relevant test ranges; unrelated tests, external dependencies, BASE-wide integration, hardware and specification validation were excluded.

Original ordered-source/final and missing-general-context qualifications remain separately open; this bounded correction does not replace them. Earlier reasoning, stable IDs, dated dispositions and drafts are preserved as history below. No target feedback, approval, thread resolution, merge, CI retry, build or native/DUT test was performed.

## Inactive historical drafts — do not submit

<details><summary>Preserved prior drafts and revisions</summary>

## Current cold-discovery Rx discussion — 2026-12-15 UTC

<!-- monitor147-bounded-followup-20261215-0030 -->
**Needs Report Update / Coverage Incomplete.** Target remains OPEN at unchanged HEAD `fbfe3fe29baee6b48f06be58d547ca52feee3541` and BASE `3e893ff2e25c005389b20ac81ae0c92cbfc8a21c`. New [external discussion](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4925038627) questions whether Rx output validity should gate first cold-discovery adoption. This is separate from the retained removal-batch race; it does not resolve or replace that concern.

| ID / scope | Current disposition |
|---|---|
| Q2 — cold-discovery Rx signal gate | New conditional concern already raised externally. In [`_default_datapath_rejection()`](https://github.com/sonic-net/sonic-platform-daemons/blob/fbfe3fe29baee6b48f06be58d547ca52feee3541/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L715-L730), when `discovery_config` is absent and `restoring` is false, any invalid selected Rx output rejects default adoption, even if preceding desired application, activated datapath, pending-init and staged/active control checks pass. Peer absence can therefore prevent the fast path when it yields invalid Rx output; reinitializing the local module does not establish a missing peer signal. The discussion asks whether only Tx should supply this first-discovery signal check. Await author explanation or a source correction in that existing thread; no duplicate target action. |
| Measurement / standard claims | The commenter reports Hisense CMIS5.2 800G far-end-off/on observations and cites CMIS5.2 §8.10.2/Table8-78. Those are attributed inputs, not an independently reproduced hardware result or externally verified specification. Do not generalize to every module or infer a persistent outage from a fast-path rejection. |
| Existing removal-batch finding and prior Q1 | Preserved with their previous dispositions. Current Rx discussion is not a fix for the batch callback ordering race and does not qualify previously incomplete source evidence. |
| Coverage | Original full-review history and all existing missing-role/source-result qualifications remain. This is only a bounded independent discussion/source check, not a replacement panel or full current-head acceptance. |

A separate independent **SME lens** completed the bounded check with coordinator grounding of the relevant predicate and existing discussion. The visible final is retained; supported export masks **40 of 56** tool-response contents, so this bounded evidence qualification also remains explicit. Keep this as Q2 pending the author's response and evidence, not an unsupported universal blocker. Historical target drafts remain inactive. No target feedback, runtime/hardware test, build, CI retry, approval or merge was performed.

## Inactive historical drafts

Do not submit historical drafts.

<details><summary>Prior draft text retained for history only</summary>

# Removal/publication fix reviewed — bounded credit, remaining batch-ordering concern

<!-- monitor-report147-fix-20261214-1630 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147

Current HEAD `fbfe3fe29baee6b48f06be58d547ca52feee3541`, BASE `3e893ff2e25c005389b20ac81ae0c92cbfc8a21c`; previous assessment HEAD `785afbbaec5cf5faf8ad81800b48b1ab1e64de7f`.

## Current issue index

| ID | Kind / priority | Current disposition |
|---|---|---|
| B1 | Original startup/adoption scope concern | Prior correction credited; not reopened. |
| B2 | P2 removal/publication correctness | **Partially corrected; related batched-event ordering remains open.** Final eligibility/proof write now serializes with a cage's removal callback; callbacks for later cages in one already-received batch still wait behind earlier per-port I/O. |
| N1 | Nonblocking coherent-module TX-power ordering | Retained follow-up, not a new veto. |
| N2 | Retired requested correction | Remains retired; prior conservative-presence reasoning preserved. |
| Q1 | Platform/scenario and rollout evidence | Partially answered in prior replies; hardware and test counts remain author-attributed. Existing external objection/evidence request is not cleared by this code change. |

## B2 correction credited and remaining condition

The new [`on_physical_presence_event`](https://github.com/sonic-net/sonic-platform-daemons/blob/fbfe3fe29baee6b48f06be58d547ca52feee3541/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L144-L209) revokes startup membership immediately on an observed removal and queues the event while holding `_startup_pports_lock`. The adopted READY/current-boot proof write checks membership under that same lock. Insertions do not restore startup eligibility; hardware/inventory refresh stays outside the lock. `handle_cmis_dp_pre_init_check_state` clears `discovery_config` before refresh and records it only after successful publication ([lines1206–1311](https://github.com/sonic-net/sonic-platform-daemons/blob/fbfe3fe29baee6b48f06be58d547ca52feee3541/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1206-L1311)). This corrects the previously demonstrated single-cage callback-during-refresh schedule; the fix need not use the earlier proposed literal generation counter when startup eligibility is permanently revoked for that lifetime.

The new regression ([test_xcvrd.py4283–4323](https://github.com/sonic-net/sonic-platform-daemons/blob/fbfe3fe29baee6b48f06be58d547ca52feee3541/sonic-xcvrd/tests/test_xcvrd.py#L4283-L4323)) invokes removal, removal/reinsertion and unrelated-cage callbacks from a producer thread during inventory refresh. It inspects every write **before** draining queued events, rejects adopted READY/proof on affected cages and retains the unrelated-cage control. This is source inspection of test intent, not execution or a claim that the test suite passed.

**Remaining batch-ordering condition:** [`SfpStateUpdateTask.task_worker`612–680](https://github.com/sonic-net/sonic-platform-daemons/blob/fbfe3fe29baee6b48f06be58d547ca52feee3541/sonic-xcvrd/xcvrd/xcvrd.py#L612-L680) calls a cage's callback inside the per-port loop, then performs API/Redis work for that cage before the next callback. With removals for cages A and B already present in one returned batch, I/O on A can let CMIS finish B's in-flight adoption before B's startup membership is revoked. The final lock cannot reject a cage whose callback has not run. A later-present replacement plus eligible readbacks can therefore still acquire transient adopted READY/current-boot proof. This is a remaining reach of B2's new adoption-proof contract, not a claim that all hardware removals are observable instantaneously or that ordinary inherited READY is newly broken.

Smallest correction: dispatch presence callbacks for **all owned inserted/removed ports in the batch before per-port I/O**, preserving the ownership filter and event order; add a two-cage regression that blocks first-cage I/O and checks the second cage cannot publish adopted READY/proof before event drain. The exact concern is already present in [the current target review thread](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4922083840); no duplicate target feedback or new reviewer decision is requested. The external review also credits the original removal-proof correction. Existing author/design replies remain historical evidence, not proof this remaining batch condition was fixed.

## Coverage and reader actions

**HELD / Needs Report Update / Coverage Incomplete.** This is a bounded current-delta reconciliation, not a newly completed full panel or qualification of missing original independent evidence. Original first/general/SME source, ordering/source-response qualifications, dissent and prior finding history remain preserved. A separate restricted SME checked this delta; its actual supported collection qualification is recorded below. No source panel was rerun to conceal an export limit. Target drafts stay inactive; the named page is a status page, not an instruction to submit obsolete feedback.

No target comment/review/merge, native test/import, DUT action or CI retry was executed. External bot review and CI commands are inputs, not actions or validation performed by this review. Module-event ordering is assessed statically; physical-event latency, Redis fault behavior and hardware benefit are not certified.

### Actual bounded-role evidence

The separate SME job finished successfully with platform-enforced read/list-only tools. Supported sanitized export audit inspected 125 tool calls; 72 paired source results were masked, 0 source results capped, and 0 lacked paired results. Complete visible final: True. No prohibited tool/out-of-packet calls were retained. This limited evidence is not a qualified full independent pass and does not restore missing original panel coverage. Coordinator directly grounded the source correction and remaining batching condition; qualification remains held.

## Historical drafts — inactive

# Author-response reconciliation — 2026-12-14 UTC

<!-- monitor-report147-author-response-20261214-1530 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147  
Unchanged target HEAD `785afbbaec5cf5faf8ad81800b48b1ab1e64de7f`; BASE `3e893ff2e25c005389b20ac81ae0c92cbfc8a21c`.

**Current recommendation: HELD / Needs Report Update / Coverage Incomplete.** The author has now answered the scenario, design and testing questions below and explicitly acknowledges that B2 remains open. Credit those responses rather than continuing to say no author reply exists. No implementation change or verified fix is inferred from a reply. Existing target discussions already contain these concerns; no duplicate target feedback or additional reviewer decision is requested.

## Current issue index

| ID | Current disposition | Evidence / next action |
|---|---|---|
| B1 | Prior startup-policy correction credited | Startup-present defaults and later insertion remain deliberately distinct. The author explains why first insertion/swap is outside the proposed hit-preservation scope; matching `ConfigSuccess` insertion can still skip initialization. No B1 reopening. |
| B2 | P2 blocking correction, author acknowledged open | A removal observed during pre-READY `post_*` calls is still not synchronized with adoption-marker publication. The author proposes a per-cage generation and serialized final check/write, plus an interleaved-removal regression. No fix is present at this unchanged head. |
| N1 | Nonblocking retained | The pre-rejection coherent-module TX-power write remains a follow-up; no newly reproduced harmful consequence is asserted. |
| N2 | Retired as a requested correction | Conservative literal-boolean presence qualification remains appropriate. |
| Q1 | Partially answered; external integration/validation gate remains | Concrete cold-discovery scenario, `ConfigSuccess` controls, reported exact-head software counts, companion link and rollback guidance are now supplied. Hardware/test results are author-attributed, not independently executed or certified; broad multi-vendor speedup and deployment/rollback qualification are not established. |

## Q1 — credit the concrete scenario and the evidence limits

In the [scenario response](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#issuecomment-7717241236), the author reports a cold boot on an Arista 7050CX3 with 20 four-lane CMIS 5.2 modules already `ModuleReady` / `DataPathActivated`, with matching desired active/staged AppSel and `ConfigUndefined`. Nineteen reportedly retained their datapaths; one correctly reinitialized because host TX was not ready. The observation concerns module registers, **not an LPMode-pin measurement or proof of how the platform reached that state**. The described benefit is avoiding an unnecessary interruption, not a measured cross-vendor boot-to-link-up speedup. Two vendors on one platform do not establish universal platform coverage.

The [test response](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#issuecomment-7717271326) reports four second-vendor `ConfigSuccess` controls that skipped reinitialization twice without receiving adoption markers, plus 205 focused and 558 full-suite tests at `785afbba`. These are exact-head author claims, not reviewer-executed results; no fresh DUT, build or native-test run was performed for this report update.

The source [checks activated lanes and uniform status](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L623-L641), then applies readiness/default-adoption gates to `ConfigUndefined`. A matching `ConfigSuccess` path remains distinct in [the pre-init decision](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1225-L1278). A module held low-power or otherwise failing those prerequisites is not evidence that every platform's already-activated startup encounter is unreachable. The earlier external reachability objection remains an attributed review question, not a newly confirmed dead-code finding.

The [companion/rollback reply](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4921854143) links the open [checker PR](https://github.com/sonic-net/sonic-mgmt/pull/29850), describes current-boot proof for the exact logical port, and reports rollback reinitialization of five adopted ports. Companion publication is not landing or deployment. The description now says deploy the checker before or alongside the daemon and, for downgrade, backport/verify a hitless rollback image or drain links. That clarifies rollout intent and the declared limitation; it does not demonstrate compatibility or settle another reviewer's outstanding objection.

## B2 and design replies — explanation is not implementation

- [The author agrees B2 remains open](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4921866974): a single Redis update prevents partial state/marker writes but does not synchronize physical removal with final proof publication. The proposed cage-generation capture, serialized final generation check/write and removal injected during `post_*` directly address the previously retained condition. The present [pre-READY calls and publication](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1259-L1278) and [later event drain](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L143-L178) do not yet implement that serialization. The claim remains a temporary false-proof window, not a measured persistent outage.
- [Discovery state](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4921809192) distinguishes rechecking an untouched default from taking control with Apply. A duplicate SET resets the retry counter, so old matching register values alone do not prove Apply succeeded. The existing [post-Apply regression source](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/tests/test_xcvrd.py#L4522-L4547) exercises that contract; it was inspected, not run.
- [Runtime insertion](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4921819905) remains a separate policy question, not an accepted expansion of this startup-only change.
- [A smaller presence mechanism](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4921828509) may use a per-cage generation driven by physical events. Redis inventory DEL/SET can also mean breakout and polling can miss remove/reinsert, so neither is automatically equivalent to physical lifetime. This is a proposed design, not a committed fix.
- [READY versus adoption proof](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4921835020): READY can occur without verified adoption; the current-boot, logical-port marker identifies the narrower claim and rejects retained proof after reboot/rollback. This explains the current protocol without independently qualifying its deployment or the unresolved B2 race.

## Coverage and reader actions

This update reconciles new author responses with coordinator source inspection and a bounded independent read/list-only SME cross-check. The bounded role finished, but its supported final projection is capped and many source-read results are masked; only visible corroboration is used, not a fully qualified completed independent pass. No missing content is reconstructed and no completed role is rerun to conceal those limits. This is not a new full review and does not replace missing original general-source or ordered-call evidence. The original full-review coverage hold, stable issue IDs, prior reasoning, dissent and owner remain preserved. The bounded source/final evidence limitation remains explicit and does not clear Coverage Incomplete. No target review, comment, thread resolution, merge, CI retry, hardware action or native test was performed.

The [named status page](https://yxieca.github.io/sonic-review-reports/sonic-platform-daemons-1020.html) remains inactive. Earlier recommendations, no-reply snapshots and draft links below are **dated history**, superseded by this current issue index and response reconciliation; they are not submission instructions.

## Historical drafts and prior assessments — inactive, not for submission

## External review update — 2026-12-14 UTC

<!-- monitor-report147-20261214-0930 -->
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020 · Report: https://github.com/yxieca/sonic-review-reports/pull/147  
Unchanged target HEAD `785afbbaec5cf5faf8ad81800b48b1ab1e64de7f`.

A new external [CHANGES_REQUESTED review](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#pullrequestreview-6335051346) questions the practical reachability and demonstrated benefit of the `ConfigUndefined` adoption path. The reviewer reasons that cold-boot low-power modules may fail the activated-lane prerequisite and take normal initialization, that config reload/restart and warm/fast reboot typically use the existing `ConfigSuccess` path, and that runtime insertion deliberately performs full initialization. The review asks which platforms benefit and requests cross-vendor boot-to-link-up measurements.

This is an attributed external objection and evidence request, **not an independently confirmed unreachable-code finding or a new source qualification**. No target head changed and no author response to this new review is present in the collected conversation. It extends **Q1's platform/scenario-validation gate**; a concrete author explanation and exact-revision evidence are the next useful response. Existing **B2/P2** removal/publication finding, credited **B1** correction, **N1** nonblocking and **N2** retired dispositions remain unchanged. The earlier design alternatives remain proposals, not accepted fixes. Current recommendation remains **HELD / Needs Report Update / Coverage Incomplete**, with the original full-scope source/ordered-receipt evidence gaps and ownership preserved. No additional decision or duplicate target feedback is requested. This factual discussion update does not rerun or replace the original source panel, and does not claim hardware, CI or native-test execution.

## Inactive drafts and preserved assessment

<!-- removal-proof-report147-20261210-1830 -->
# Current removal/publication assessment — 2026-12-11 UTC

Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020  
Report: https://github.com/yxieca/sonic-review-reports/pull/147  
HEAD `785afbbaec5cf5faf8ad81800b48b1ab1e64de7f` · BASE `3e893ff2e25c005389b20ac81ae0c92cbfc8a21c` (unchanged since preceding startup assessment)

## Current recommendation and gates

**B2 is a confirmed P2 current-scope correction: already-observed removal is not synchronized with publication of current-boot default-adoption proof.** The earlier “no new blocking source defect established” snapshot is superseded for this specific interleaving, not silently deleted. Full-review acceptance remains HELD / Needs Report Update / Coverage Incomplete under the original source/final-receipt qualification. The new concern is already in [the target discussion](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4882131229), so no duplicate target feedback or additional reviewer decision is requested.

## Current issue index

| ID | Current disposition | Scope / next action |
|---|---|---|
| B1 | Prior startup-policy correction credited, with B2 lifetime boundary explicit | Empty-cage insertion and swaps use normal initialization. Drained removal revokes startup eligibility; this does not prove atomic handling of removal arriving during candidate publication. |
| B2 | P2 blocking correction, already raised in target discussion | Synchronize producer-observed physical-port lifetime invalidation with adoption-proof publication; add an interleaved-removal regression. |
| N1 | Nonblocking retained | Coherent-module TX-power write still precedes default-rejection decision; no newly reproduced harmful consequence is asserted. |
| N2 | Retired as a requested correction | Conservative literal-boolean presence qualification remains appropriate. |
| Q1 | Existing external checker/rollback and hardware gates retained | Current ConfigSuccess/default-state and PR-scenario physical validation was requested; no exact-head result is yet verified. |

## B2 — current-boot proof can be published after an already-observed removal

**Condition and consequence.** An eligible startup-present module passes the `ConfigUndefined` adoption checks. While the CMIS manager performs its pre-READY `post_*` calls, the separate platform-event task observes a physical removal and queues it. The manager then writes `cmis_state=READY` together with the current boot-ID adoption marker without checking whether the physical module lifetime was invalidated. For the interval until a later queue drain, the new marker can therefore present a startup-adoption proof whose same-module continuity is no longer valid. This is a temporary false-proof window; persistent outage, actual replacement adoption and measured hardware impact are **not** established.

**Source trace and introduced scope.**

1. [The worker](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1608-L1639) drains physical events before iterating logical ports, not atomically with a port's final publication. [The presence check](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1556-L1569) occurs before the state machine's subsequent hardware/DB calls.
2. [Startup eligibility and adoption decision](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1225-L1278) are computed before `post_port_active_apsel_to_db()` and `post_port_info_after_power_up_to_db()`. The [post-call implementations](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L943-L1022) can return normally on missing inventory or optional read failures; they provide no synchronized lifetime guard.
3. [The independent event producer](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/xcvrd.py#L611-L675) queues removal. Its [generic status helper](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/xcvrd_utilities/common.py#L121-L124) updates `status/error`, not the adoption marker. The [CMIS publisher](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L167-L178) computes proof solely from `default_adopted`, READY and the boot ID; a single Redis state/proof write does not synchronize with physical-lifetime invalidation.
4. [A later physical-event drain](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L140-L165) clears proof and permanently removes startup eligibility, bounding the claim to the intervening window rather than proving a permanent stale state. Generic READY concurrency can be inherited; the newly introduced current-boot adoption proof and startup-continuity semantics are the blocking scope here, not unrelated old READY behavior.

**Smallest robust correction.** Capture a per-physical-port lifetime generation before adoption probes and synchronize the producer's removal invalidation with the final generation-check/proof publication. Abort or clear the candidate if a removal was already observed. The exact design may differ, but merely checking presence or draining the queue once more before an unguarded write leaves a check/write race. Handle all logical aliases of the physical port consistently without holding a lock across slow hardware probes.

**Regression evidence needed, not executed here.** Inject removal during each mocked `post_*` callback and assert that the invalidated lifetime cannot publish current-boot adoption proof; also cover remove/reinsert while presence returns true and verify eventual REMOVED/normal reinitialization. The inspected [runtime-insertion test](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/tests/test_xcvrd.py#L4379-L4422) explicitly drains removal before subsequent adoption processing, so it does not demonstrate this interleaving. This does not claim that every uninspected test in the repository lacks coverage.

## Discussion update — 2026-12-12 UTC

<!-- design-discussion147-20261211-1630 -->
At unchanged reviewed HEAD `785afbbaec5cf5faf8ad81800b48b1ab1e64de7f`, an external [COMMENTED review](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#pullrequestreview-6308493460) proposes a simpler adoption policy, rather than a code fix or formal approval:

- [Remove the discovery cache](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4895389280), relying on stateless hardware checks to qualify repeated adoption.
- [Allow adoption after runtime insertion](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4895469837), relaxing the startup-only policy.
- [Remove the physical-presence queue](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4895521805) if those policy/cache changes are accepted.
- [Consider checker-side acceptance without a boot-ID marker](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4895545732), using `ConfigUndefined`, activated lanes and READY instead.

All four threads are unresolved with no author reply in the observed snapshot. These are unaccepted design alternatives, not independently qualified corrections or new blocking findings. No source revision changed, so no additional source panel was launched merely to repeat the existing assessment. Their safety, intended adoption/rollback contract and companion-checker compatibility require an explicit design response and, if implemented, changed-scope verification. The existing B2/P2 finding applies to the present marker/lifetime implementation; the proposals do not establish it fixed or withdrawn. B1's credited startup-policy correction, N1 nonblocking, N2 retired and Q1's checker/rollback/hardware limits remain unchanged. The issue index, source recommendation and full-scope coverage qualifications above remain controlling. No target feedback or duplicate request was submitted; current actions stay inactive under Needs Report Update / Coverage Incomplete.

## Discussion reconciliation

The concern was first raised in [discussion_r4882131229](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4882131229); independent bounded source inspection and coordinator grounding support the narrow P2 condition above. The bot's High-severity presentation is not adopted as evidence of persistent or measured outage. No author fix/reply to that thread is present in the inspected snapshot. The [request for ConfigSuccess-module and updated PR-scenario testing](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#issuecomment-7607292531) remains outstanding. The earlier checker/rollback thread and companion rollout gates remain separate. Existing concerns already have target discussion; a duplicate comment, review or thread-resolution action would add no distinct value.

## Actual coverage and limits

Two independent general source roles and a separate SME lens ran with platform-enforced read/list-only tools on this bounded interleaving. All actual calls and paired results in supported sanitized exports are audited for exact tool/path compliance. No peer/coordinator reports were supplied; the SME used the disclosed staged buildimage-guidance fallback. The second general initially omitted regression source and wiring context; one same-original missing-only supplement inspected those ranges. Wrong line anchors and an unsupported unrelated discussion ID were discarded. Both general lenses recognize a transient race (low-to-medium / medium), and the SME supports medium; coordinator grounding retains P2. Pure queue-drain/presence-only fixes proposed by general lenses leave a check/write gap and are not the retained correction. Coordinator grounding inspected both producer/consumer call paths, the marker publisher, relevant regression source and current BASE. This is not a new unrestricted replacement panel or restoration of missing original full-scope evidence.

Supported history projections retain truncation flags, and missing/uninspected mock or event-interleaving context is not silently treated as complete. Sanitized exported finals are retained without canonical raw-byte certification. **Original ordered-call/listing receipts, original second-general surrounding-source qualification and final full-scope evidence reconciliation remain held with their existing owner.** The bounded finding is grounded; full-panel acceptance is not claimed. Current drafts remain inactive. If coverage were complete, the already-raised B2 concern would wait for author response rather than asking a reviewer to repost it.

Hosted check results and author-attributed software/hardware claims are not a reviewer-executed run, nor proof of companion landing/deployment, hitless rollback or the newly requested ConfigSuccess behavior. No target test/import/evaluator, install/build, firmware/service/hardware operation, target feedback/merge or CI retry was performed.

## Reader actions

[Named inactive status page](https://yxieca.github.io/sonic-review-reports/sonic-platform-daemons-1020.html). Read the existing target thread; no submission-ready draft or duplicate-feedback decision is offered. Earlier verdicts/drafts remain historical below.

## Historical inactive drafts — do not submit

<!-- startup-contract-report147-20261210-1730 -->
# Current startup-adoption assessment — 2026-12-11 UTC

Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020  
Report: https://github.com/yxieca/sonic-review-reports/pull/147  
HEAD `785afbbaec5cf5faf8ad81800b48b1ab1e64de7f` · BASE `3e893ff2e25c005389b20ac81ae0c92cbfc8a21c`  
Previous assessed HEAD `9bfec9bbd2d683790020aea61baa5755d0f95530`

## Recommendation and current gate

**No new blocking source defect established in this bounded update. Full-review acceptance remains HELD: Needs Report Update / Coverage Incomplete.** The previous B1 lifecycle concern is addressed by startup-only eligibility and an explicit normal-initialization policy for later insertions. That is not a claim that the original full-review evidence is now complete. Current target drafts remain inactive; no target feedback or approval is submitted.

## Current issue index

| ID | Current disposition | Evidence / next action |
|---|---|---|
| B1 | Addressed in the new source contract; previous cold-insertion severity/expectation superseded | Startup-present ports alone can adopt. First insertion into an initially empty cage and swaps deliberately use normal host management. The prior assertion that such normal initialization itself must be avoided no longer matches the declared contract. Warm/fast restore eligibility is now explicitly revoked on removal. |
| N1 | Retained nonblocking TX-power-ordering question | The coherent-module TX-power write still precedes default-adoption rejection. This follow-up does not establish a newly introduced harmful consequence; it is not an approval condition. |
| N2 | Retired as a requested correction; conservative validation retained | Literal-boolean presence is now used to qualify startup evidence, while ordinary truthy presence may still use the normal path. Unsupported non-boolean platform returns are not grounds for weakening an adoption proof or asserting a blocker. |
| Q1 | Existing external integration/rollback discussion; no duplicate feedback | The current description documents the companion checker and non-hitless rollback risk. Deployment and platform-owner acceptance remain unverified; the human thread remains unresolved. |

## Grounded correction and contract details

- **B1 / first insertion and swap:** [constructor/startup inventory and event handling](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L53-L165) snapshot verified startup presence, revoke membership permanently after a delivered removal, invalidate discovery and stale per-module cached state, and reinitialize on subsequent insertion. [The pre-init gate](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1225-L1280) rejects `ConfigUndefined` when the port was not continuously startup-present; a matching `ConfigSuccess` module may still become READY without an unnecessary reset. [Presence processing](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1540-L1630) also revokes eligibility on non-true presence. The new [runtime-insertion test](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/tests/test_xcvrd.py#L4379-L4422) covers both swaps and initially empty cages, alongside ordinary-success and host-TX-off cases. This credits the correction rather than repeating the old demand to preserve defaults after hotplug.
- **New current-boot adoption proof:** [boot-ID validation and one-write state publication](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L117-L178) require a canonical nonzero kernel UUID and publish READY plus `cmis_default_adopted_boot_id` together. Other state transitions and ordinary READY empty the marker. [Daemon init and warm/fast deinit](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/xcvrd.py#L1108-L1152) invalidate retained proof, including when CMIS management is disabled; [manager startup](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1640-L1673) clears it before waiting. [Marker/invalid-UUID tests](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/tests/test_xcvrd.py#L3367-L3412), [duplicate/replay tests](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/tests/test_xcvrd.py#L4254-L4279) and [daemon cleanup tests](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/tests/test_xcvrd.py#L7423-L7500) supply static regression source, not a reviewer-executed run.
- **Retries remain host-owned:** [force-reinit](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L768-L776), the Apply transition, and [post-Apply regression source](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/tests/test_xcvrd.py#L4521-L4547) preserve rejection of readoption after host initialization/retry even when DB events reset the retry count. A source lens's optional request for another startup-ordering assertion was not retained as a code nit: it established no incorrect behavior.
- **N1 detail:** [pre-init TX-power handling](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L1204-L1221) may write a coherent module's requested power before [the rejection helper](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py#L635-L650) compares it. Whether live power mutation is intended remains a nonblocking question; this update does not manufacture a newly reproduced reset/link defect.
- [README contract](https://github.com/sonic-net/sonic-platform-daemons/blob/785afbbaec5cf5faf8ad81800b48b1ab1e64de7f/README.md#L10-L22) correctly distinguishes current-boot READY proof from successful host Apply and documents companion deployment and rollback/drain sequencing.

## Discussion reconciliation

The existing [swap-policy thread](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4866158416) is now resolved/outdated and the new normal-insertion policy addresses its substance. The earlier stale-removal and unsupported-frequency automated threads remain resolved and their fixes are retained; they are not newly discovered findings. The [human checker/rollback thread](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#discussion_r4865954988) remains formally unresolved. Its requested integration explanation is now present in the PR body, together with a linked [checker correction](https://github.com/az-pz/sonic-mgmt/commit/b535aa8fa0cd7c62b738388067e327b7cc9f10c6). That commit's changed-source inventory and patch were inspected by the coordinator: it reads the same logical-port READY/current-boot marker while retaining strict post-Apply checks. This is not a full independent review of the companion, proof it landed upstream or proof it was deployed. The latest [external review](https://github.com/sonic-net/sonic-platform-daemons/pull/1020#pullrequestreview-6290985693) also distinguishes missing platform validation from a new code defect. No duplicate comment or thread resolution is warranted.

## Actual coverage and validation limits

Two independent general source roles and a separate SME lens ran with platform-enforced read/list-only tool availability on the pinned changed scope; coordinator grounding followed. All actual calls in supported sanitized terminal exports were audited: original roles made 38,20,46 calls, with no tool outside read/list and no path outside the source packet. The second general role initially omitted daemon init/deinit and enclosing test source; **one same-original missing-range continuation** read those contexts (12 calls, packet plus its own retained report only). Its initial omission and wording are preserved, not silently counted as an initially complete pass. No peer conclusions were supplied. The SME used the disclosed buildimage-guidance fallback because no matching platform-daemons corpus was available.

These are bounded source assessments, **not an unrestricted replacement panel or restoration of missing original full-review evidence**. The second general's initial diff read stopped before its tail, while later source reads covered the changed manager/daemon/tests; some old-baseline, mapping/fixture and event-interleaving context was not independently closed by every role. The original ordered-call/listing receipts, original second-general surrounding-source qualification and final full-scope reconciliation remain pending with their existing owner. Original findings, saved full finals and severity dissent remain preserved below. Supported sanitized exports and visible history do not certify canonical raw-byte completeness; no such claim is made.

All six currently observed hosted checks are SUCCESS, including Azure, AMD64 source/installation, Semgrep, DCO and CLA. These are observed hosted results, not tests run or retried by this review. The author reports 205 selected and558 full software tests; latest proof/insertion changes have no new DUT swap/reboot validation. Earlier hardware cold-boot evidence predates this revision. Startup eligibility still relies on platform presence/event delivery; the tests use mocks and do not qualify real event interleavings. External checker rollout, hitless reboot/rollback acceptance and full original coverage remain separate gates. Green CI does not release them.

No target tests/imports/evaluators, installs, builds, hardware/service operations, target merge, target feedback, or CI retry were performed.

## Reader actions

[Named inactive status page](https://yxieca.github.io/sonic-review-reports/sonic-platform-daemons-1020.html). No submission-ready draft is offered while coverage remains incomplete. Earlier request-changes drafts below are historical and must not be copied as current feedback.

## Historical inactive drafts — do not submit

# Inactive current target drafts — coverage qualification pending

Report: https://github.com/yxieca/sonic-review-reports/pull/147
Target: https://github.com/sonic-net/sonic-platform-daemons/pull/1020
HEAD `9bfec9bbd2d683790020aea61baa5755d0f95530` · BASE `3e893ff2e25c005389b20ac81ae0c92cbfc8a21c`

Needs Report Update / Coverage Incomplete. Prior coordinator P1 B1 insertion-lifecycle concern and nonblocking N1/N2 are retained at the unchanged target revision, not newly adjudicated or submitted. The SME found the lifecycle issue but rated it P2/nonblocking and recommended approval with nits; the earlier statement of unanimous blocking severity is superseded. No full-consensus or current submit-ready decision is claimed.

All three complete saved role finals are retained; this is not a missing/truncated-final finding. However, the available aggregate receipts omit original ordered tool calls/results, exact source-read offsets and listing scopes, and supported original session-history lookups are unavailable. Full actual-call compliance and independence therefore cannot be independently reverified from those summaries alone. The second general pass explicitly reviewed tests only through the diff despite the requested surrounding test-file context; that source-context gap is not supplied by this publication audit. Original findings and source ownership are preserved; no replacement panel, test or target action was run.

No current submit-ready request-changes/comment/approval draft is offered.

---

## Preserved historical drafts — superseded; do not repost

# Action Drafts: sonic-net/sonic-platform-daemons#1020

- **Target PR:** https://github.com/sonic-net/sonic-platform-daemons/pull/1020
- **Reviewed HEAD:** `9bfec9bbd2d683790020aea61baa5755d0f95530`
- **Status:** Active (HELD — human-operated target actions only)

## Request changes (`#request-changes`)

The core CMIS 5.x default-datapath validation (`ConfigUndefined`, full staged/active `DPConfigLane` bytes, `DPInitPending`, and first-cold-discovery RX/TX output checks) looks solid, and the prior removal and unsupported-frequency fixes are clean.

### Blocking
1. **First physical insertion into an initially empty port is ignored (`sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py:113-136, 1063-1064, 1203-1207, 1530-1542`):**
   - When a port is physically empty at `xcvrd` startup, `process_single_lport()` sees `not present` and sets `port_dict[lport]['discovery_config'] = None` (`:1532`), but does not record `self._hotplug_presence[pport] = False`.
   - When a transceiver is later inserted into that empty cage, `SfpStateUpdateTask` enqueues `(pport, SFP_STATUS_INSERTED)` with no prior `SFP_STATUS_REMOVED`. `_handle_physical_presence_events()` gates `SFP_STATUS_INSERTED` on `self._hotplug_presence.get(pport) is False` (`:127`), so this first insertion is ignored:
     - `replacement_pport` is never set and the stale `discovery_config = None` remains, rejecting a valid CMIS 5.x default datapath with `"not initial discovery of the same datapath"` (`:1204-1205`) and forcing `DP_DEINIT`.
     - `pport` is never added to `_hotplug_presence`, so `_is_reboot_restore()` (`:113-115`) and `is_fast_reboot` (`:1063-1064`) stay `True` during warm/fast-reboot windows, allowing a newly inserted module to bypass cold-discovery optics SI/precoding and RX/TX output checks (or fast-reboot deinit).
   - Please record verified initial absence (e.g., `self._hotplug_presence[pport] = False` when `not present` is observed in `process_single_lport()`, or seed initial physical presence at startup) while still ignoring duplicate `INSERTED` events for an already-present module, and add regression coverage for initially-empty → first insertion under cold, warm, and fast boot (without a preceding `REMOVED` event).

### Nonblocking
1. **TX power mutation ordering (`cmis_manager_task.py:1186-1193` vs `:628-629`):** `configure_tx_output_power()` mutates hardware TX power before `_default_datapath_rejection()` checks `port['tx_power'] != api.get_tx_config_power()`. Please clarify whether live TX-power configuration before adoption is intended or evaluate `_default_datapath_rejection()` first.
2. **Strict bool check (`cmis_manager_task.py:1539`):** After `if not present ...: return`, `if present is True:` will fall into `else` for non-`bool` truthy driver return values (e.g., `1`); `bool(present)` is safer.

## Comment without formal state (`#comment`)

Reviewed at `9bfec9bbd2d6` — the CMIS 5.x default-datapath validation and the prior removal/frequency fixes look clean, with one lifecycle issue to address before merge:

1. **First insertion into an initially empty port (`cmis_manager_task.py:113-136, 1063-1064, 1530-1542`):** Because `process_single_lport()` sets `discovery_config = None` on `not present` without setting `_hotplug_presence[pport] = False`, a first `SFP_STATUS_INSERTED` on an initially empty port (no prior `REMOVED`) is ignored by `_handle_physical_presence_events()`. That leaves stale `discovery_config = None` (forcing `DP_DEINIT` on cold boot) and keeps `_is_reboot_restore()` / `is_fast_reboot` `True` during warm/fast-reboot windows. Recording verified initial absence and adding an initially-empty → `INSERTED` regression test (cold/warm/fast) would close this gap.
2. **Nonblocking:** `configure_tx_output_power()` (`:1186-1193`) writes TX power before `_default_datapath_rejection()` (`:628-629`) checks it, and `:1539` uses strict `present is True` instead of `bool(present)`.

</details>

</details>

</details>

</details>

</details>

</details>

</details>
