<!-- monitor96-build-0c819b67-20261215-1830 -->
# Current report — build/packaging update reconciled; coverage remains incomplete

Target: https://github.com/sonic-net/sonic-swss/pull/4395 · HEAD `0c819b6746728e571d2b307d659580aa4d194c98` · BASE `10dca1e4762d192e3cca3d4aff58108bf5d7c661` · Report: https://github.com/yxieca/sonic-review-reports/pull/96.

**Needs Report Update / Coverage Incomplete. Target-action drafts remain inactive.** The new build/packaging commit was independently inspected and grounded as a changed scope; no new substantiated blocking defect was established. This is not a full current-head acceptance or a replacement for the outstanding original/source-coverage evidence. Existing source findings, conditional integration questions and prior feedback remain separate from package linkage, CI readiness and permission to submit feedback.

## 2026-12-15 — Exact scope and source credit

Compared with `e8e70856e8d0c3f4a373506579a7a7efdeae5640`, one commit changes 11 build/packaging files (+783/−7); BASE is unchanged. The full PR now changes 19 files. `nhgmgr.cpp`, `nhgmgr.h`, `routesync.cpp` and `fpmsyncd.cpp` are byte-unchanged between those heads. This is not an upstream rebase or a newly completed review of the entire original feature.

- **Build linkage:** [MODULE.bazel:55–59](https://github.com/sonic-net/sonic-swss/blob/0c819b6746728e571d2b307d659580aa4d194c98/MODULE.bazel#L55-L59) pins `sonic-fib` as `nexthopgroup`. [The fpmsyncd target](https://github.com/sonic-net/sonic-swss/blob/0c819b6746728e571d2b307d659580aa4d194c98/fpmsyncd/BUILD.bazel#L27-L45) now compiles `nhgmgr.cpp` and adds that provider, matching the existing native Makefile source/link contract. This change does not add FPM message dispatch or establish live NHG/PIC activation.
- **Producer-owned delivery:** [dist/BUILD.bazel](https://github.com/sonic-net/sonic-swss/blob/0c819b6746728e571d2b307d659580aa4d194c98/dist/BUILD.bazel#L126-L184) consumes owner package metadata and exposes separate runtime/debug TARs. The published registry entry and the [pinned owner BUILD file](https://github.com/sonic-net/sonic-buildimage/blob/a5805b16bacea5f73c304cbf287c242186d544b2/src/libraries/sonic-fib/BUILD.bazel) were inspected: the requested `nexthopgroup`, `runtime`, `runtime.debug_symbols` and `runtime_packages.json` targets are declared. The registry patch adapts the standalone module and its schema-renderer dependency. The declared owner targets are present; no missing-target finding is retained. No dependency download, module resolution or build was executed to qualify the resolved graph.
- **Installed-package verifier:** [verify_nexthopgroup_runtime.py](https://github.com/sonic-net/sonic-swss/blob/0c819b6746728e571d2b307d659580aa4d194c98/bazel/verify_nexthopgroup_runtime.py#L164-L242) selects a target Debian loader/system-library set, stages the owner's runtime/debug pair, checks architecture, the expected `DT_NEEDED` edge and reported loaded paths, and reuses build-ID/DWARF/debuglink pairing. [The package entrypoint](https://github.com/sonic-net/sonic-swss/blob/0c819b6746728e571d2b307d659580aa4d194c98/bazel/ci_runtime_package.py#L98-L107) invokes it before writing validation success; exceptions are not converted into success.
- **Build evidence:** `build_definitions_sha256()` now includes tracked `*.BUILD.bazel` inputs and its changed regression explicitly mutates such an input. Native-contract mapping adds the `nexthopgroup` library provider. This credits the source changes, not an executed build or test result.

## Grounding and evidence limits

The new archive staging combines path/type/owner/duplicate/overwrite checks with the existing data extraction filter. No concrete archive escape was established. A proposed symlink-traversal blocker was not retained: it did not demonstrate a permitted escaping member sequence and ignored the extraction filter. A proposed `--as-needed` packaging failure was also not retained: absence of runtime activation does not prove that the linked object has no external references or that this library will be removed. No failing link or missing `DT_NEEDED` receipt was observed.

The loader uses **`--list`**. This supports dependency-file selection checks, **not** complete symbol relocation/ABI, a library API round trip, daemon startup, default installed-image search paths, Redis programming or forwarding. `LD_BIND_NOW` does not turn a listing into those tests. The synthetic archive/loader/debug tests and package-call-order test were inspected, not run; mocked tools are not native integration evidence. Optional test-matrix/readability/provenance suggestions are not acceptance blockers. No new issue ID was invented for an unproven runtime defect.

## Current issue index — unchanged-code observations carried forward

The dispositions below carry the previous bounded source inspection onto identical core blobs. They are **not** a new full independent qualification of those functions, their generated dependency contracts, producer behavior or consumers. Original detailed reasoning and earlier dispositions remain in the history below; fixed mechanisms retain their credit.

| ID | Bounded current disposition | Evidence / qualification |
|---|---|---|
| **R1** | **Primary spurious `DEL 0` fixed in source; rollback subpoint not fully closed.** | `RIBNHGTable::delEntry()` now guards non-shared cleanup with `sonicNHGID.id != 0` (lines 366–388). Entire callers `delNHGFull()` and `addNewNHGFull()` were read. The latter still invokes `delEntry()` followed by `freeID()` after `writeToDB()` failure (lines 133–140); thus do not state that every rollback concern was corrected. `freeID()` currently erases only if present; no new runtime consequence is asserted for the redundant call. |
| **R2** | **Original producer-field/alignment defect corrected in inspected source; runtime resolution remains unvalidated.** | `getNextHopFields()` resolves an empty name via `if_indextoname` and substitutes nonempty `unknown` on failure (lines 802–818); `getNextHopGroupFields()` uses one positional `first` flag for parallel member fields (lines 703–752). The full `setEntry → syncFvVector → getNHGFields` caller chain was inspected. This fixes the reported empty-token mechanism, not proof that kernel namespace lookup or consumer treatment of `unknown` is operationally correct. No new consumer-crash claim is made. |
| **R3** | **Reported intermediate-PIC over-inclusion fixed in source.** | `getResolvedGroupFromNHGFull()` skips `num_direct != 0` PIC members (lines 874–884); full caller `setEntry`, PIC construction, and leaf-only PIC serializer were read. This removes intermediate groups from the resolved leaf set. No test execution or all-topology claim. |
| **R4** | **Partial fix; IFINDEX/AF_UNSPEC remains unresolved against retained producer contract.** | `getNextHopFields()` now dispatches on nexthop type, explicitly rejects BLACKHOLE, and chooses IPv4/IPv6 gateway storage by type (lines 766–801). IFINDEX still returns `-1` unless supplied AF_INET or AF_INET6 (lines 768–778). Retained companion `fpm_nhg_new_msg_encode()` initializes `nh_family = AF_UNSPEC` and changes it only for gateway types. Therefore the original IFINDEX/AF_UNSPEC mismatch is not closed; it is not a new ID. Current companion revision/activation behavior was not refreshed. |
| **R5** | **Both reported local error-handling defects fixed in source.** | `createSonicPICObject()` returns `-1` on null lookup (lines 209–213); `SonicPICContentTable::addEntry()` deletes the entry and returns `-1` for unsupported type (lines 1047–1051). Full symbols and caller `addNewNHGFull()` were read. No failure-injection validation. |
| **R6 / C4** | **Silent partial mixed-group programming fixed by explicit rejection, not mixed-group support.** | The full classification/resolution/caller chain now returns `-1` when a PIC-classified group contains a member without a PIC object (lines 863–873), before insertion/publication of the parent. The source no longer silently filters out the plain-IP member. Mixed SRv6/plain-IP support remains intentionally unavailable; producer and activation policy still need agreement. Distinct from R3. |
| **C1 / N5** | **Local duplicate-ID/reconnect concern persists, conditional end-to-end effects.** | Full `addNHGFull()` still returns success on an existing ID without content comparison (lines 81–87); `RIBNHGTable::cleanUp()` clears memory/maps only (lines 459–465). Do not restore the historical unconditional “immutable IDs verified clean” statement. Current producer ID reuse and reconnect lifecycle were not revalidated. |
| **C2** | **Local non-SRv6 non-sharing behavior persists; scale consequence conditional.** | Full `checkNeedCreateSonicNHGObj()` (lines 943–986) shares only the SRv6 PIC branch and requests a fresh object for eligible ordinary multi-member groups; full allocation caller was read. Exact L-A/L-B 2N ASIC amplification remains dependent on producer topology and consumer behavior, not newly proven here. |
| **C3** | **Legacy decimal-key collision concern persists locally; activation impact conditional.** | Allocator constructor still starts at 1 (`nhgmgr.h:181–184`), full allocator checks only its in-memory map (`nhgmgr.cpp:1309–1332`), and writers use decimal IDs (`writeToDB` in each table). Full legacy `getNextHopGroupKeyAsString`, `updateNextHopGroupDb`, `updatePicContextGroupDb`, and caller `installNextHopGroup` still use decimal zebra IDs (`routesync.cpp:3988–4113`). No current Srv6Orch update-rejection or live transition claim is adopted without inspection. |
| **C5** | **Label-handling concern remains in the inspected serialization path; conditional scope.** | Entire `getNextHopFields`, `getNextHopGroupFields`, `syncFvVector`, `setEntry`, and publication caller were read: the emitted fields do not encode or reject `nh_label_type`. A gateway-type labeled input is serialized through the same plain-IP fields. Whether current producer emits such leaves, its enum/label-stack contract, and MPLS activation support were not refreshed. No new unconditional MPLS data-plane blocker is asserted. |
| **N1** | **Local key-granularity question retained.** | Full `createSonicNormalNHGObjectKey()` still keys multi-member groups by resolved member IDs/weights (lines 1358–1376); singleton key also includes VPN SID. No deduplication acceptance decision. |
| **N2** | **Reported missing segment-count guards fixed in source.** | Both `dumpNHGGroupFull()` and `getNextHopFields()` now require `num_segs > 0` before reading `seg[0]`. |
| **N3** | **Reported wrap-to-zero allocation edge fixed in source.** | Full allocator increments before normalizing zero within collision scanning and after successful allocation (lines 1309–1332). This does not resolve C3 namespace ownership. |
| **N4, N6, C6–C8** | **No blanket closure.** | Diff shows constructor parameter renamed `buffered` (C7) and removal of several previously unused members (part of C6). Full helper/test/header inventory was not rereviewed. Keep other historical hygiene items unverified rather than infer absence from hunks. |


## Actual coverage and remaining gates

Two independent general source jobs, a separate SME job and an additional bounded risk assessment completed. All eleven changed HEAD files were read in full by both general source roles and the SME role; the second general role's initially missing file reads were completed in the same original job. The additional risk assessment is narrower, not another full general pass or a claim of another distinct model family. Coordinator grounding checked the changed source, reached extraction/debug/build helpers, current discussion delta and pinned owner declarations.

**The first general final for this update remains display-capped and its supported export masks that final text.** The second general initial/addendum finals are visible through their terminal markers via supported history even though their export final bodies are masked. SME/risk finals are retained. Masked source-result bodies are disclosed separately; they are not themselves a reason to reject the other qualified evidence. The incomplete first-general final is a review-evidence gap, not a source defect or an author obligation. No replacement was launched to conceal it. The original general-final recovery probe also remained capped/masked. The earlier independent core/current-contract coverage gap is still outstanding; reviewing these new build files does not fill it.

Consequently there is no full current-head consensus, approval or ready-to-merge claim. Retain the old issue IDs, prior fixes and conditional producer/consumer/activation qualifications. No native build, test, loader invocation, hardware action or CI retry was performed by this review. A passing synthetic test definition is not an executed validation result.

## Discussion and reader actions

The new issue-comment tail contains a pipeline command and its bot acknowledgment, not a substantive source resolution. Existing [questions](https://github.com/sonic-net/sonic-swss/pull/4395#issuecomment-7359493991) remain a plain comment, not a formal verdict; the prior authorized submission is not replayed. Resolved/outdated thread metadata is not evidence that the underlying contracts were fixed. Existing external discussion links and the full dated issue history remain below.

**Human-operated target actions: inactive.** [Named current status page](https://yxieca.github.io/sonic-review-reports/sonic-swss-4395.html). Historical drafts are retained only as history and must not be submitted against this head. No target feedback or merge occurred.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- report96-bounded-e8e70856-20261208 -->

# Current report status — incomplete changed-scope coverage

Current target HEAD: `e8e70856e8d0c3f4a373506579a7a7efdeae5640`. Report PR: https://github.com/yxieca/sonic-review-reports/pull/96. **Needs Report Update / Coverage Incomplete; target-action drafts inactive.** The dated current issue table below credits verified local corrections without accepting unresolved integration contracts or clearing incomplete independent coverage. Earlier tables, recommendations and drafts are preserved as historical reasoning only. No target feedback or native validation was performed.

## Historical inactive drafts

<!-- monitor-disposition-sync-20261204-0930-report96 -->
## Current coverage-qualified disposition — 2026-12-04

Target: https://github.com/sonic-net/sonic-swss/pull/4395 · HEAD `5142d1c92d003f2d80a6119f1c9395228acb598e`.

**Needs Report Update / Coverage Incomplete. Target-action drafts remain inactive.** The retained reconciliation addresses all eight external inline comments. Its source-qualified concerns cover duplicate-ID/reconnect semantics, non-SRv6 resource amplification, legacy decimal-key collisions, mixed SRv6/plain-IP leaf omission (R6), and label-type handling, plus cleanup/determinism nits. NHGFIB remains unwired in routesync.cpp: activation, producer behavior and cross-repository/runtime consequences remain expressly conditional. Original R1–R5 and N1–N6 history is preserved.

**Exact remaining evidence gate:** General lens 1 final is display-capped; general lenses 2 and 3 and the SME final were visible in full. Complete canonical retained artifacts are not verified. Terminal independent job statuses and a coordinator assessment are retained; they are not a claim that the full required canonical per-pass artifacts have been collected. No source rerun, native test, target feedback, approval or merge is asserted by this synchronization. The dated reconciliation below is the current bounded source assessment; older dated notices and drafts are historical, not conflicting current guidance.

[Published reconciliation and discussion](https://github.com/yxieca/sonic-review-reports/pull/96#issuecomment-7417878645).

## Historical drafts — inactive, not authorized for submission

<!-- report96-external-discussion-20261204-0830 -->

## 2026-12-04 — Additional external source concerns

**Needs Report Update / Coverage Incomplete for the newly raised scope. Historical target-action drafts are inactive.** Target HEAD `5142d1c92d003f2d80a6119f1c9395228acb598e`. New external review discussion at the unchanged source revision raises replay/duplicate-ID content handling, intermediate-group resource amplification, legacy APP_DB key collisions, mixed SRv6/plain group loss and unsupported MPLS-label handling, with separate cleanup/determinism nits. These are attributed concerns requiring independent source and producer/consumer-contract reconciliation, not newly confirmed report findings. Existing R1–R5 blockers and N1–N6 remain preserved at their reviewed scope; the new discussion does not prove a fix or broaden completed coverage.

[External discussion](https://github.com/sonic-net/sonic-swss/pull/4395#pullrequestreview-6183413894). Original completed panel coverage remains retained; no new native validation or target action was performed.

## Retained prior drafts — historical, not actionable

# Action Drafts — `sonic-net/sonic-swss#4395`

- **Target PR:** https://github.com/sonic-net/sonic-swss/pull/4395
- **Reviewed HEAD:** `5142d1c92d003f2d80a6119f1c9395228acb598e`
- **Reviewed BASE:** `c0dea03e36502f4dfce42c6315970369c91a7de9` (`master`)
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/96
- **Source Recommendation:** Request Changes (5 blocking findings `R1`–`R5`; 6 non-blocking nits/questions `N1`–`N6`; 1 integration/activation gate)
- **Evidence limits:** Static-only multi-model source review (2 general lenses + 1 separate SME lens + 1 escalation lens + coordinator grounding, all restricted to `read,ls`). No native builds, unit tests, or DUT runs were executed.

---

## Option 1: Comment as questions (no verdict)

```markdown
Thanks for the clean immutable-ID refactor and for addressing the earlier review feedback (refcount underflow guard, bit-12 `NEXTHOP_GROUP_RECEIVED_FROM_EXTERNAL` alignment, and removing the mutable-update path). Before finalizing review at HEAD `5142d1c92d00`, a few questions on five items in `fpmsyncd/nhgmgr.cpp`:

1. **Spurious `DEL "0"` in `RIBNHGTable::delEntry()` (`fpmsyncd/nhgmgr.cpp:365-383`) [R1]:**
   - In the non-shared `else` branch, `delEntry()` unconditionally calls `removeFromDB(sonicNHGID)` and `freeID(..., sonicNHGID)` even when `sonicNHGID.id == 0` (every single-hop non-SRv6 entry, received non-SRv6 entry, non-received SRv6 entry, and failed `allocateID()` rollback).
   - Should that branch guard on `sonicNHGID.id != 0` (and avoid the double `freeID` / spurious `removeFromDB` on `writeToDB()` failure at lines 134–138)?

2. **Empty `ifname` resolution and delimiter alignment (`fpmsyncd/nhgmgr.cpp:712-725,762-774`) [R2]:**
   - In the companion `libnexthopgroup` C-API (`nexthopgroup_capi.cpp`), singleton objects are serialized with `ifname = ""` and carry `ifindex`, while `getNextHopFields()` copies `m_nhg.ifname` without resolving `m_nhg.ifindex`.
   - In `getNextHopGroupFields()`, `ifname` delimiters are gated on `!ifnames.empty()`, which can produce fewer `ifname` tokens than `nexthop` tokens (or omit `ifname` entirely), hitting unchecked `alsv[i]` indexing in `NhgOrch::doTask()` (`orchagent/nhgorch.cpp:228-236`). Should `NHGMgr` resolve `ifindex` via the link cache and preserve 1:1 `nexthop`/`ifname` token alignment?

3. **3-level nested SRv6 PIC groups (`fpmsyncd/nhgmgr.cpp:809-820,1097-1101`) [R3]:**
   - In `getResolvedGroupFromNHGFull()`, the SRv6 PIC branch inserts every member with `entry->hasSonicPICObj()` without checking `num_direct == 0`. For a 3-level hierarchy (`A -> B -> {C, D}`), the flattened `nh_grp_full_list` includes both intermediate PIC group `B` and leaves `C, D`, which then fails `syncFvVectorForSRv6PIC()` (`"SonicPICContentObject member is a group"`).
   - Should the SRv6 branch filter to leaf PIC members (`num_direct == 0`) just like the normal NHG branch?

4. **`NEXTHOP_TYPE_IFINDEX` (`AF_UNSPEC`) and `NEXTHOP_TYPE_BLACKHOLE` handling (`fpmsyncd/nhgmgr.cpp:762-775,635-648`) [R4]:**
   - `getNextHopFields()` only checks `m_af == AF_INET`/`AF_INET6` and ignores `m_nhg.type`. Since the companion encoder sends `AF_UNSPEC` for `NEXTHOP_TYPE_IFINDEX` leaves (and `gate` overlaps `bh_type` for `NEXTHOP_TYPE_BLACKHOLE`), `IFINDEX` leaves fail with `unsupported address family 0` and blackhole entries format `bh_type` as an IP. Should `getNextHopFields()` dispatch on `m_nhg.type`?

5. **Error return / leak in PIC creation (`fpmsyncd/nhgmgr.cpp:207-212,981-987`) [R5]:**
   - `createSonicPICObject()` returns `ret` (which is `0`) when `getEntry()` returns `nullptr`, and `SonicPICContentTable::addEntry()`'s `default:` branch leaks `entry` and returns `0`. Can both return `-1` (and delete `entry` in `addEntry`)?

6. **Integration & minor follow-ups:**
   - **FPM wiring & 16 KiB frame limit:** Following up on the open `RTM_NEWNHGFIB` (5000) / `RTM_DELNHGFIB` (5001) + `RouteSync` wiring thread, is the plan to wire `NHGMgr` in this PR or a follow-up, and how should large flattened NHGFIB JSON frames > `FPM_MAX_MSG_LEN` (16 KiB) be bounded?
   - **Minor [N1–N6]:** Multi-hop SRv6 `SonicNHGObjectKey` keying on raw `ribID`s (`nhgmgr.cpp:1294-1311`), `num_segs > 0` guard before `seg[0]` (`nhgmgr.cpp:779-780`), `SonicIDAllocator::allocateID()` wrap-to-0 edge case (`nhgmgr.cpp:1243-1263`), and unchecked `inet_pton(AF_INET6, ...)` in `ut_helpers_fpmsyncd.cpp:659-660`.

Reviewed HEAD: `5142d1c92d003f2d80a6119f1c9395228acb598e` (static source review only; no build/test execution).
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/96
```

---

## Option 2: Request changes with comments

```markdown
Thanks for the immutable-ID refactor and for addressing the earlier review feedback (refcount underflow guard, bit-12 `NEXTHOP_GROUP_RECEIVED_FROM_EXTERNAL` alignment, and `NextHopGroupFull` ownership).

Five source issues in `fpmsyncd/nhgmgr.cpp` need to be addressed before approval at HEAD `5142d1c92d00`:

### Must fix

1. **`RIBNHGTable::delEntry()` emits spurious `DEL "0"` to `APP_DB` for entries without a SONiC NHG object (`fpmsyncd/nhgmgr.cpp:365-383`, `:122-139`) [R1]**
   - **Condition:** For non-shared entries, `delEntry()` unconditionally calls `removeFromDB(sonicNHGID)` and `freeID(..., sonicNHGID)` even when `sonicNHGID.id == 0` (every single-hop non-SRv6 nexthop, received non-SRv6 NHG, non-received SRv6 NHG, and `allocateID()` failure rollback).
   - **Consequence:** Every singleton/non-offloaded delete sends a bogus `DEL NEXTHOP_GROUP_TABLE:0` to `APP_DB`, and `writeToDB()` failure at lines 134–138 double-frees `sonicId`.
   - **Suggested fix:** Guard the non-shared cleanup with `else if (sonicNHGID.id != 0)` and clean up the `writeToDB()` rollback path so `sonicId` is freed once without a redundant `removeFromDB()`.

2. **Unresolved `ifindex` / misaligned `ifname` list can crash `NhgOrch` (`fpmsyncd/nhgmgr.cpp:712-725,762-774,653-656`; `orchagent/nhgorch.cpp:228-236`) [R2]**
   - **Condition:** `getNextHopFields()` copies `m_nhg.ifname` without resolving `m_nhg.ifindex` (even though the companion `libnexthopgroup` C-API emits empty `ifname`), and `getNextHopGroupFields()` gates comma delimiters on `!ifnames.empty()`.
   - **Consequence:** Multi-member normal NHGs can be written to `APP_DB` with missing or fewer `ifname` tokens than `nexthop` tokens, triggering unchecked `alsv[i]` out-of-bounds indexing in `NhgOrch::doTask()`.
   - **Suggested fix:** Resolve `m_nhg.ifindex` via the link cache / an injected resolver, delimit by member index rather than `!ifnames.empty()`, and reject/defer unresolved entries instead of publishing misaligned fields.

3. **3-level nested SRv6 PIC groups fail PIC serialization (`fpmsyncd/nhgmgr.cpp:809-820,1097-1101`) [R3]**
   - **Condition:** In `getResolvedGroupFromNHGFull()`, the `SONIC_NHG_OBJ_TYPE_NHG_WITH_SRV6_PIC_CONTEXT` branch inserts every member with `entry->hasSonicPICObj()` without checking `num_direct == 0`. For a 3-level hierarchy (`A -> B -> {C, D}`), the flattened `nh_grp_full_list` includes both intermediate PIC group `B` and leaves `C, D`.
   - **Consequence:** `m_resolvedGroup` duplicates endpoints/weights and passes intermediate PIC group `B` into `syncFvVectorForSRv6PIC()`, which rejects any member with `obj.groupMember.size() > 0` and fails the parent add.
   - **Suggested fix:** Filter SRv6 resolved members to leaf PIC objects (`num_direct == 0 && entry->hasSonicPICObj()`) and add a 3-level SRv6 PIC unit test.

4. **`getNextHopFields()` ignores `m_nhg.type`, rejecting `NEXTHOP_TYPE_IFINDEX` (`AF_UNSPEC`) and misformatting `BLACKHOLE` (`fpmsyncd/nhgmgr.cpp:762-775,635-648`) [R4]**
   - **Condition:** `getNextHopFields()` dispatches only on `m_af == AF_INET`/`AF_INET6`. The companion encoder sends `AF_UNSPEC` for `NEXTHOP_TYPE_IFINDEX` leaves, and `gate` overlaps `bh_type` for `NEXTHOP_TYPE_BLACKHOLE`.
   - **Consequence:** Valid `IFINDEX` leaves fail with `unsupported address family 0` (blocking parent groups), and `BLACKHOLE` entries format `bh_type` bytes as an IP address.
   - **Suggested fix:** Dispatch on `m_nhg.type` with explicit handling for `NEXTHOP_TYPE_IFINDEX` (including `AF_UNSPEC`) and `NEXTHOP_TYPE_BLACKHOLE`.

5. **False-success return in `createSonicPICObject()` and leak in `SonicPICContentTable::addEntry()` (`fpmsyncd/nhgmgr.cpp:207-212,981-987`) [R5]**
   - **Condition:** `createSonicPICObject()` returns `ret` (`0`) when `getEntry()` returns `nullptr`, and `SonicPICContentTable::addEntry()`'s `default:` branch logs without inserting or deleting `entry` and returns `0`.
   - **Suggested fix:** Return `-1` on `sonicEntry == nullptr` in `createSonicPICObject()`, and `delete entry; return -1;` in `SonicPICContentTable::addEntry()`'s `default:` branch.

### Integration gate & non-blocking follow-ups

- **Production wiring & 16 KiB frame contract:** Confirming the open review thread on `RTM_NEWNHGFIB` (5000) / `RTM_DELNHGFIB` (5001) and `RouteSync::onRouteMsg()` (`m_nh_groups`), `NHGMgr` is not yet wired into `fpmsyncd` and large flattened JSON NHGFIB frames from `sonic-buildimage#29200` can exceed `FPM_MAX_MSG_LEN` (16 KiB in `fpmsyncd/fpm/fpm.h:95`).
- **Non-blocking [N1–N6]:** Multi-hop shared SRv6 key uses raw `ribID`s (`nhgmgr.cpp:1294-1311`); add `num_segs > 0` check before `seg[0]` (`nhgmgr.cpp:284-286,779-780`); fix `SonicIDAllocator::allocateID()` wrap-to-0 check (`nhgmgr.cpp:1243-1263`); zero-initialize and check `inet_pton` in `ut_helpers_fpmsyncd.cpp:659-660` (and drop `#define private public` in `nhgmgr_ut.cpp`); plan reconnect/epoch cleanup (`cleanUp()`).

Reviewed HEAD: `5142d1c92d003f2d80a6119f1c9395228acb598e` (static source review only; no build/test execution).
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/96
```

</details>
