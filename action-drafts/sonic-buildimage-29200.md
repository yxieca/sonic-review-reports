# Current review — sonic-buildimage #29200

- Target: https://github.com/sonic-net/sonic-buildimage/pull/29200
- Report conversation: https://github.com/yxieca/sonic-review-reports/pull/95
- Observed HEAD: `4c1e4830885efc5b400de7d078e0dcd987025191`; BASE: `8c11bdd8c18fcfe43d06d65ee5adcc61389d3274`.
- Updated: 2026-12-20 UTC, after the [new external review](https://github.com/sonic-net/sonic-buildimage/pull/29200#pullrequestreview-6428819445).
- **Disposition: Hold — Needs Report Update / Coverage Incomplete. Target action drafts remain inactive.**
- **R3 correction narrowed:** returning and clearing the stash fixes the prior ownership defect, but the new return path omits the provider wakeup. That remaining completion defect is confirmed in source; it is not a claim that the old stash-clear fix was ignored.

## Current issue index

| ID | Current disposition | Evidence / next action |
|---|---|---|
| R1 | Earlier eligibility correction credited | No new inactive/duplicate-member finding in this bounded check. |
| R2 | Earlier netlink-test offset correction credited | Tests were inspected in the earlier assessment, not executed here. |
| R3 | **Open, P2 completion/wakeup defect** | Reconnect queues the stashed completion but never wakes an idle provider. Already raised in [existing target feedback](https://github.com/sonic-net/sonic-buildimage/pull/29200#discussion_r4991790714); no duplicate submission. |
| N1–N4 | Prior corrections and nonblocking limits preserved | This follow-up does not reopen corrected SRv6-source, multi-owner, ID-guard or build-path observations. |
| N5 | Open, nonblocking diagnostic nit; now already raised externally | [Existing feedback](https://github.com/sonic-net/sonic-buildimage/pull/29200#discussion_r4991853002) exactly matches the retained same-object/two-route display-list regression. No forwarding-loss or UAF claim. |
| N6 | New recorded nonblocking redundancy | [Existing feedback](https://github.com/sonic-net/sonic-buildimage/pull/29200#discussion_r4992198956): the Local-SID SID attribute and RTA_DST are both type1 with identical data; do not infer a functional failure. |
| Q1 | Previous NH-only stale-route hypothesis remains unconfirmed | Normal last-active-member loss was previously traced to FRR's route-delete path; this follow-up does not reverse that correction. |
| Q2 | Replay fanout confirmed; operational severity unqualified | [Existing feedback](https://github.com/sonic-net/sonic-buildimage/pull/29200#discussion_r4991904840): a targeted NH trigger enters the global clear-flag route walker and then MAC replay. Not every route repeats on every event. |
| Q3 | Conditional inherited cross-table transition concern | [Existing feedback](https://github.com/sonic-net/sonic-buildimage/pull/29200#discussion_r4992179663): if an ordinary→Local-SID UPDATE reaches this path, its messages do not withdraw the old ordinary route. Caller reachability and actual ASIC outcome remain unproven; do not label it a newly demonstrated introduced forwarding failure. |
| Activation / readiness | Separate integration, CI and conflict gates remain | Compatible NHGFIB consumer support is not qualified. Current required Azure build fails; Semgrep/EasyCLA pass. The live target has merge conflicts. No CI retry was requested. |

## R3 — Wake the provider after returning the stashed completion

[Reconnect:846–928](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L846-L928) now hands `stashed_ctx` to `dplane_provider_enqueue_out_ctx()` and clears it. Credit that ownership correction. However, the pinned FRR provider API [only queues and counts that result](https://github.com/FRRouting/frr/blob/f8c0b08dcb0c78f9e42b9b86ae70b049e4e617c1/zebra/zebra_dplane.c#L7063-L7085); [dplane_provider_work_ready](https://github.com/FRRouting/frr/blob/f8c0b08dcb0c78f9e42b9b86ae70b049e4e617c1/zebra/zebra_dplane.c#L7219-L7232) is the distinct scheduling operation.

When FPM is disabled with the last outstanding context in the stash and the dataplane thread idle, reconnect returns without scheduling it. A subsequent empty [FPM queue pass:5172–5294](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L5172-L5294) processes zero contexts and therefore also skips its wakeup. The completion can wait for unrelated dataplane activity; indefinite failure under all traffic conditions is not established. The smallest correction is to signal provider work after handing back the stash, and add an idle-last-context disable/reconnect regression scenario. This is a new gap in the current stash-return correction versus the prior head, not an unchanged allegation about stash ownership. It is already in [the target discussion](https://github.com/sonic-net/sonic-buildimage/pull/29200#discussion_r4991790714); author correction or explanation is the next discussion action.

## Other new discussion, grounded without duplicate feedback

- **N5:** [fpm_nhg_release_rib_id:2014–2060](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/fpm_nhg.c#L2014-L2060) decrements a shared `(object, rib_id)` reference from2 to1 but still removes the object's displayed ID. The reverse mapping remains live. The preceding implementation returned while references remained. Keep the existing P3 diagnostic classification; [the new external comment](https://github.com/sonic-net/sonic-buildimage/pull/29200#discussion_r4991853002) now supplies an exact discussion link for the already-retained finding.
- **Q2:** [NH replay:2318–2380](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L2318-L2380) clears affected flags, but schedules [the global RIB walker:4788–4839](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L4788-L4839). That walker sends every selected destination with its sent flag clear, including unrelated routes added through normal processing since the previous walk, then schedules [RMAC reset](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L5149-L5157). The completed RMAC walk also starts [pin/bridge-port/remote-MAC replay](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L5037-L5061). The walker existed before this PR's latest correction; using it for NH-event replay is the new trigger. Reusing an NHG does not suppress the route frame. This confirms extra replay work, not a measured storm, outage or universal retransmission. Consider a bounded affected-route replay path or explicit full-replay policy; no new blocking performance threshold is invented.
- **Q3:** [The route dispatcher:4290–4393](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L4290-L4393) uses current nexthops for both delete and add; [Local-SID conversion:3147–3169](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L3147-L3169) produces custom DEL/NEWSRV6LOCALSID. In both the pinned and paired consumer snapshots, those custom messages operate on MY_SID_TABLE, not the ordinary ROUTE_TABLE: [paired dispatch](https://github.com/sonic-net/sonic-swss/blob/0c819b6746728e571d2b307d659580aa4d194c98/fpmsyncd/routesync.cpp#L2643-L2649), [pinned Local-SID delete](https://github.com/sonic-net/sonic-swss/blob/fd85d2c4f1a82ffc23496aea8762ec480e309ebd/fpmsyncd/routesync.cpp#L1785-L1793). The producer nevertheless [releases the old NHG binding after enqueue](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L4635-L4643). The current-nexthop deletion choice is inherited from the base; NHG release introduces an additional integration risk. Explicit withdrawal of the old ordinary namespace before release needs verification if this transition is supported. A real caller transition and end-to-end ASIC lifetime were not validated, so this remains conditional, not a newly established unconditional blocker.
- **N6:** [Local-SID encoding:2535–2550](https://github.com/sonic-net/sonic-buildimage/blob/4c1e4830885efc5b400de7d078e0dcd987025191/src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c#L2535-L2550) appends identical SID bytes under two symbolic attribute names with numeric type1. One attribute can serve both roles; the duplication is minor and already present in the prior reviewed contribution, not a new current-head regression. No ACK-transport or functional failure is inferred from this redundancy.

## Coverage, discussion and current gates

This update is a **bounded independent SME cross-check plus coordinator source grounding** of five newly published comments at an unchanged target head. The restricted job completed successfully with45 paired packet-only read/list calls and a complete retained final; the supported export masks42 tool-result bodies, so the cited source was checked directly as well. This is not a new full panel, not full-file coverage, and **does not clear any original missing general/SME/final-evidence qualification**. The focal functions/callers were inspected; other ranges, NHGFIB manager and ACK-transport contracts, end-to-end transition reachability, and real deployment remain outside the bounded check. Pinned FRR and consumer revisions are source snapshots, not evidence that compatible support is deployed.

All five comments are already present on the target; no author replies appear in those new threads at this observation. Do not duplicate them or replay the historical old-head questions. The earlier completed review and its decisions remain retained. No target review/comment/label/thread change, native test/build, hardware action, CI retry or merge was performed. Existing source/readiness holds remain separate from any permission to submit feedback. Coverage Incomplete keeps **Needs Report Update**, rather than a reviewer-decision menu, even though the next action on the already-raised concerns is an author response or fix.

## Reader actions

[Named status page — target actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-29200.html). No current-head approval or blocking-feedback draft is offered while original coverage remains incomplete. Source findings, CI completion, external approval, compatible-consumer activation and merge authority are separate gates.

## Dated reconciliation

2026-12-20: retained R1/R2 and other credited corrections; narrowed R3's prior fixed disposition to distinguish ownership from missing completion wakeup; mapped N5 to the exact new external discussion; recorded Q2 replay fanout, conditional/inherited Q3 and minor N6 without escalating unproven consequences. Existing prior findings and decisions follow as historical material.

<!-- monitor95-external-review-6428819445 -->

<details><summary>Historical inactive draft notice — not submit instructions</summary>

# Inactive feedback drafts — sonic-buildimage #29200

Report: https://github.com/yxieca/sonic-review-reports/pull/95
Observed HEAD: `4c1e4830885efc5b400de7d078e0dcd987025191`
BASE: `8c11bdd8c18fcfe43d06d65ee5adcc61389d3274`

Needs Report Update / Coverage Incomplete. Historical R1–R3 corrections are credited; new N5 is diagnostic-only, not a forwarding/UAF blocker. Q1 remains unconfirmed. Compatible-consumer activation remains gated; current external approval qualification is unverified.

Required current-revision independent coverage and retained-final evidence are incomplete. One general assessment overclaimed its source reads and still left required ranges unverified after its missing-only follow-up; another original final is capped in supported history and unavailable in full in the sanitized export. The separate SME read all changed HEAD files but explicitly left diff/discussion and NH-replay contract work incomplete. Original assessments, dissent, corrections and the completed earlier review remain retained; none of these gaps is represented as a successful full current-head review. No replacement panel or native execution was used.

No new approval/request-changes/questions draft is prepared. Existing old-head questions must not be reposted. See the formatted report for source anchors and retained history.

</details>
