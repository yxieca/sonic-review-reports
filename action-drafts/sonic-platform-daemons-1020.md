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
