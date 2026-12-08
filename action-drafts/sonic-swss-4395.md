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
