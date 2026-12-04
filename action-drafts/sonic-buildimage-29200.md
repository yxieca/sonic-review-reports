# Action Drafts — `sonic-net/sonic-buildimage#29200`

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/29200
- **Reviewed HEAD:** `931019f8f0cd7d6ad7cad5860238b686cfd1b353`
- **Reviewed BASE:** `a636032e8c490cc167d18c68ae974f3740905600` (`master`)
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/95
- **Source Recommendation:** Request Changes (3 blocking findings `R1`–`R3`; 4 non-blocking nits/questions `N1`–`N4`; 1 SWSS consumer integration gate)
- **Evidence limits:** Static-only multi-model source review (2 general lenses + 1 separate SME lens + 1 escalation lens + coordinator grounding, all restricted to `read,ls`). No native builds, unit tests, or DUT runs were executed.

---

## Option 1: Comment as questions (no verdict)

```markdown
Thanks for the thorough work on the NHG-FIB design and for addressing the earlier review feedback (SRv6 `XCALLOC`/`XMALLOC` fail-closed allocation, localsid gating and release-after-enqueue, snapshot-outside-lock `show` output, and no-op `by_rib_id` accounting). Before finalizing review at HEAD `931019f8f0cd`, a few questions on three items:

1. **Inactive / duplicate nexthop filtering in `fpm_nhg_collect_children()` (`src/sonic-frr/dplane_fpm_sonic/fpm_nhg.c:1252-1346`) [R1]:**
   - `fpm_nl_enqueue_route_nhg_fib()` passes the full `dplane_ctx_get_ng(ctx)->nexthop` list to `fpm_nhg_build()`, and `fpm_nhg_collect_children()` walks the chain without checking `NEXTHOP_IS_ACTIVE(nh->flags)` or `NEXTHOP_FLAG_DUPLICATE`.
   - Since FRR retains inactive (e.g., interface-down or multipath-overflow) and duplicate nexthops in the copied route context and legacy netlink encoders skip them, shouldn't `fpm_nhg_collect_children()` apply equivalent eligibility filtering (with a gtest case covering active/inactive/duplicate members)?

2. **Netlink header offset in `msg_nha_id()` (`src/sonic-frr/dplane_fpm_sonic/tests/test_fpm_nhg_gtest.cpp:152-159`) [R2]:**
   - `msg_nha_id()` computes `(const char *)n + NLMSG_ALIGN(sizeof(struct nhmsg))`, omitting `NLMSG_HDRLEN`. With Linux `nlmsghdr` (16B) + `nhmsg` (8B), `RTA_DATA(a)` reads byte offset 12 (`nlmsg_pid`, always 0) instead of the `NHA_ID` attribute payload at offset 28.
   - Wouldn't this cause `TEST_F(NhgTables, assembly)` to fail whenever the native `src/sonic-frr/Makefile` recipe runs `/tmp/test_fpm_nhg` on a cache miss, and make the `id_reuse` overlap check compare `0 == 0`? Should `msg_nha_id()` advance by `NLMSG_LENGTH(sizeof(struct nhmsg))` and validate `rta_type == NHA_ID`?

3. **`stashed_ctx` handling across mode toggle / reconnect (`src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c:4536-4582`, `:4662-4677`, `:827-888`) [R3]:**
   - Following up on the open thread on `stashed_ctx`: `fpm_process_queue()` only drains `stashed_ctx` when `use_nhg_fib` is true, and `fpm_reconnect()` flushes `nhg_tables`/`pending_dels` without retiring `stashed_ctx`.
   - Could `fpm_reconnect()` explicitly complete and clear any stashed context back through `dplane_provider_enqueue_out_ctx()` so toggling `nhg-fib` off (or reconnecting) neither strands a `zebra_dplane_ctx` nor replays a stale route upon re-enable?

4. **Integration & minor follow-ups:**
   - **SWSS consumer pairing:** Following up on the open `RouteSync` / `RTA_NH_ID` thread (`dplane_fpm_sonic.c:5275`), is the plan to keep `nhg_fib` dormant until the paired `sonic-swss` `RTM_NEWNHGFIB`/`RTM_DELNHGFIB` dispatcher lands?
   - **SRv6 `encap_src_addr` refresh (`fpm_nhg.c:2215`) [N1]:** Should `DPLANE_OP_SRV6_ENCAP_SRCADDR_SET` trigger an FPM reconnect (or include `encap_src_addr` in the SRv6 leaf key) so existing SRv6 NHGs do not stay stale?
   - **Minor [N2–N4]:** Confirming whether the diagnostic `by_rib_id` multi-owner hole (`fpm_nhg.c:1904-1935`), `fpm_nhg_id_alloc()` wrap-around check (`fpm_nhg.c:266-274`), and moving `/tmp/test_fpm_nhg*` into `build/` (`Makefile:92-100`) can be cleaned up as well.

Reviewed HEAD: `931019f8f0cd7d6ad7cad5860238b686cfd1b353` (static source review only; no native build/test execution).
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/95
```

---

## Option 2: Request changes with comments

```markdown
Thanks for the well-structured NHG-FIB batching design (child-first `RTM_NEWNHGFIB`, deferred parent-first `RTM_DELNHGFIB`, exact-length `obuf` reservation, and rollback on encode failure) and for addressing the earlier review items (SRv6 fail-closed allocation, localsid gating and release-after-enqueue, snapshot-outside-lock `show` path, and no-op `by_rib_id` accounting).

Three source issues need to be addressed before approval at HEAD `931019f8f0cd`:

### Must fix

1. **Inactive and duplicate nexthops are admitted into NHGFIB objects (`src/sonic-frr/dplane_fpm_sonic/fpm_nhg.c:1252-1346`, `dplane_fpm_sonic.c:5218-5225`) [R1]**
   - **Condition:** `fpm_nhg_collect_children()` walks the full `dplane_ctx_get_ng(ctx)->nexthop` chain without checking `NEXTHOP_IS_ACTIVE(nh->flags)` or `NEXTHOP_FLAG_DUPLICATE`. In FRR, `dplane_ctx_route_init()` / `copy_nexthops()` retains inactive members (e.g., interface down or multipath-overflow entries with `NEXTHOP_FLAG_ACTIVE` cleared) and duplicates; legacy netlink encoders skip them.
   - **Consequence:** Partially failed ECMP sets, duplicates, or multipath-overflow routes emit `RTM_NEWNHGFIB` objects containing nexthops excluded from legacy forwarding, and inactive entries can deduplicate with active ones.
   - **Suggested fix:** Skip `!CHECK_FLAG(nh->flags, NEXTHOP_FLAG_ACTIVE)` and `CHECK_FLAG(nh->flags, NEXTHOP_FLAG_DUPLICATE)` at the top of the loop in `fpm_nhg_collect_children()` (preserving recursive/SRv6 semantics) and add a unit test covering active, inactive, and duplicate nexthops.

2. **Unit test decoder `msg_nha_id()` omits `NLMSG_HDRLEN` and reads `nlmsg_pid` instead of `NHA_ID` (`src/sonic-frr/dplane_fpm_sonic/tests/test_fpm_nhg_gtest.cpp:152-159`, `:435-499`, `src/sonic-frr/Makefile:86-100`) [R2]**
   - **Condition:** `msg_nha_id()` starts attributes at `(const char *)n + NLMSG_ALIGN(sizeof(struct nhmsg))` instead of `NLMSG_LENGTH(sizeof(struct nhmsg))`. With Linux `nlmsghdr` (16B) + `nhmsg` (8B), `RTA_DATA(a)` reads byte offset 12 (`nlmsg_pid`, zeroed by both NHGFIB encoders) rather than `NHA_ID` at offset 28.
   - **Consequence:** `TEST_F(NhgTables, assembly)` compares nonzero allocated IDs against `0` and will fail native package builds (`src/sonic-frr/Makefile` runs `/tmp/test_fpm_nhg` under `bash -e`), while `id_reuse` overlap becomes vacuous (`0 == 0`).
   - **Suggested fix:** Advance by `NLMSG_LENGTH(sizeof(struct nhmsg))`, validate `rta_type == NHA_ID` and payload length `sizeof(uint32_t)`, and assert nonzero IDs.

3. **`stashed_ctx` is stranded on mode toggle or reconnect (`src/sonic-frr/dplane_fpm_sonic/dplane_fpm_sonic.c:4536-4582`, `:4662-4677`, `:827-888`) [R3]**
   - **Condition:** `fpm_process_queue()` only consumes `fnc->stashed_ctx` while `use_nhg_fib` is true, and `fpm_reconnect()` flushes `nhg_tables` and `pending_dels` without retiring `stashed_ctx`. (Confirming the open review thread at `dplane_fpm_sonic.c:4536`.)
   - **Consequence:** Disabling `nhg-fib` while a route context is stashed under backpressure leaves that `zebra_dplane_ctx` uncompleted while newer updates drain past it, and re-enabling `nhg-fib` later can replay the stale route after newer withdrawals.
   - **Suggested fix:** In `fpm_reconnect()` (on the FPM pthread), explicitly complete and return any non-NULL `fnc->stashed_ctx` via `dplane_provider_enqueue_out_ctx()` + `dplane_provider_work_ready()` and set `fnc->stashed_ctx = NULL`.

### Integration gate & non-blocking follow-ups

- **SWSS consumer gate (`dplane_fpm_sonic.c:5275`, `fpm_nhg.h:351-357`):** Current `sonic-swss` does not dispatch `RTM_NEWNHGFIB` (5000) / `RTM_DELNHGFIB` (5001) and drops routes with unknown nonzero `RTA_NH_ID`. Since `nhg_fib` is off by default, keep it gated until the paired consumer lands and is verified end-to-end.
- **SRv6 `encap_src_addr` staleness (`fpm_nhg.c:2215`, `dplane_fpm_sonic.c:4071`) [N1]:** Global `encap_src_addr` is sampled at encode time without being part of the SRv6 leaf key or handled on `DPLANE_OP_SRV6_ENCAP_SRCADDR_SET`; consider triggering reconnect or keying on `encap_src_addr`.
- **Minor [N2–N4]:** Diagnostic `by_rib_id` multi-owner loss (`fpm_nhg.c:1904-1935`), `fpm_nhg_id_alloc()` wrap-around occupancy check (`fpm_nhg.c:266-274`), and placing `test_fpm_nhg` artifacts under `build/` instead of `/tmp` (`Makefile:92-100`).
- **Branch state:** PR currently has merge conflicts (`CONFLICTING`) against `master` and needs rebase.

Reviewed HEAD: `931019f8f0cd7d6ad7cad5860238b686cfd1b353` (static source review only; no native build/test execution).
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/95
```
