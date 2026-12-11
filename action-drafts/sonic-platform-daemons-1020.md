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
