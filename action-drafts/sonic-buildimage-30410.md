# Archived source review — target MERGED

<!-- terminal-archive-report99-20261214-1830 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/30410 · Report: https://github.com/yxieca/sonic-review-reports/pull/99

The target merged at `2026-12-15T02:03:08Z` with merge commit `2dc699ed202eba2736bc9ba5c9e820ba3d60a91c` and terminal target HEAD `c7c5e76489e768e38397f79e7243938f9369fa17`, unchanged from the completed original two-general plus separate-SME source assessment. This is report archival, not source approval or acceptance of a proposed deferral. No approval was submitted by this review; the [previously submitted questions](https://github.com/sonic-net/sonic-buildimage/pull/30410#issuecomment-7416655002) are preserved without replay.

## Terminal finding outcomes

| ID | Outcome at archival |
|---|---|
| R1 | Original dependency/constructor-time timeout concern retained. Target merge does not establish prerequisite pinning or constructor-time timeout correctness. No new dependency assessment is claimed. |
| R2 | Freshness concern retained; the author proposed a separate fix in [issue #31444](https://github.com/sonic-net/sonic-buildimage/issues/31444). That is not an implemented fix or reviewer acceptance of deferral. |
| R3 | Nonblocking flat-hash metadata concern retained; healthy object rows are intentional and are distinct from nonempty freshness-metadata messages. |
| N1 / N2 | Historical nonblocking guard/address-refresh suggestions retained, not proven fixed by merge. |
| Coverage | Original completed two-general, separate SME and coordinator grounding remain preserved. A later supplemental intake requested an additional general pass; that separate obligation remains incomplete and is not represented as fulfilled by archival. |

Author-supplied healthy branch snapshots and test labels remain attributed, not independently qualified image/failure-path evidence. No new source pass, native test, target feedback, target merge, build or CI retry was performed. Earlier readiness and action links below are historical only; all action drafts are retired.

## Historical drafts — not actionable

> Historical drafts: prior questions already submitted; do not repeat feedback. Latest attributed validation evidence below does not change issue dispositions.

## 2026-12-08 — additional author-reported branch evidence

At unchanged target HEAD `c7c5e76489e768e38397f79e7243938f9369fa17`, the [target description](https://github.com/sonic-net/sonic-buildimage/pull/30410) now includes a **202605** Switch-Host `SYSTEM_HEALTH_INFO` sample with `summary: OK`, BMC component rows, and freshness-display metadata, alongside the retained 202608 sample. The [branch-label notice](https://github.com/sonic-net/sonic-buildimage/pull/30410#issuecomment-7512088020) records Tested/Request for 202605 Branch labels. These are author-supplied output and bot metadata, not independently executed or revision/image-pinned branch qualification; no exact tested image version is supplied in the added 202605 section.

This healthy snapshot does not exercise BMC producer failure, stale-data expiry/recovery, constructor-time Redis timeout, or prerequisite propagation. It therefore does not close R1/R2, accept the proposed R2 deferral, or resolve R3's distinct metadata-schema concern. The prior questions were already submitted and must not be repeated. **Waiting Author Response** remains the current finding-disposition gate. Original completed source coverage and the later intake's separate additional-general obligation remain unchanged; no new source pass, native test, target feedback, backport or CI retry is claimed.

# Action Drafts — sonic-buildimage #30410

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/30410
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/99
- **Reviewed HEAD:** `c7c5e76489e768e38397f79e7243938f9369fa17`
- **Source Recommendation:** REQUEST CHANGES (2 P1 blocking findings `R1`–`R2`; 1 P2 schema concern `R3`; 2 minor nits `N1`–`N2`)

---

## Request changes with comments (`#request-changes`)

```markdown
Requesting changes on `c7c5e76489e7` — two blocking issues remain:

### Must-fix (Blocking)

1. **`db.setTimeout()` does not exist in `sonic-swss-common` (`sonic-swss-common#1294` is still open), and does not bound constructor-time `SELECT`** (`src/system-health/health_checker/bmc_checker.py:39-45`)
   - `bmc_checker.py:41` calls `db.setTimeout(READ_TIMEOUT_MSECS)` on `swsscommon.DBConnector`. Neither the pinned `src/sonic-swss-common` (`edfe02a91a52`) nor `sonic-swss-common` `master` exposes `DBConnector.setTimeout()` yet (`sonic-net/sonic-swss-common#1294` is still open).
   - On a live switch-host with a configured BMC and healthy link, this raises `AttributeError` inside the `try/except` and permanently reports `BMC-Connectivity: Not OK` on every poll (unit tests pass only because `swsscommon.DBConnector` is a `MagicMock`).
   - Additionally, `swss::DBConnector::DBConnector(int, const string&, int, unsigned int)` executes `select(this)` (`SELECT 6`) inside the constructor before `setTimeout()` can be called, so a BMC Redis that accepts TCP and stalls before replying to `SELECT` can still block `healthd`.
   - **Fix:** Merge and pin `sonic-net/sonic-swss-common#1294` (and ensure the read timeout is also applied before constructor-time `SELECT`), or use a bounded-timeout Redis client path already present in the pinned `sonic-swss-common`.

2. **Stale BMC health data is never detected** (`src/system-health/health_checker/bmc_checker.py:58-76`)
   - `BmcChecker.check()` reads `last_updated` and `polling_interval` and records them as `STATUS_OK` informational entries, but never validates freshness.
   - If BMC `healthd` crashes or hangs while BMC Redis remains reachable, `SYSTEM_HEALTH_INFO` in BMC Redis retains its last healthy snapshot and the switch-host reports `BMC: OK` indefinitely.
   - **Fix:** Enforce a staleness check in `BmcChecker.check()` (e.g., comparing parsed UTC `last_updated` against current UTC time vs. a multiple of `polling_interval`, or tracking unchanged `last_updated` over host monotonic time, with explicit handling for `unknown` on legacy BMC images) and add unit tests for stale detection and recovery.

### Non-blocking follow-ups

3. **Flat-hash schema convention (`src/system-health/health_checker/bmc_checker.py:60-68`, `src/system-health/scripts/healthd:121-127`):** `BMC:BMC-LastUpdate` and `BMC:BMC-RefreshInterval` store non-empty strings in `SYSTEM_HEALTH_INFO` for `OK` entries, whereas all other `OK` objects store `''` (and `BmcChecker` itself treats non-empty non-meta values as `Not OK`). Consider storing these under dedicated metadata fields or excluding them from the flat object error map while keeping `show system-health` output intact.
4. **Minor nits:** guard `if chassis is None:` before `chassis.get_bmc_if_link_status()` (`bmc_checker.py:33`), and consider re-querying `device_info.get_bmc_address()` in `check()` if `self._bmc_addr` was empty at `__init__` (`bmc_checker.py:18`).

*(Static source review only; no local pytest or hardware BMC tests executed. Full review notes: https://github.com/yxieca/sonic-review-reports/pull/99)*
```

---

## Comment as questions without a verdict (`#questions`)

```markdown
Completed a static source review of `c7c5e76489e7` and have two blocking questions/concerns before approval:

1. **`DBConnector.setTimeout()` availability and constructor-time `SELECT` (`src/system-health/health_checker/bmc_checker.py:39-45`):**
   - `bmc_checker.py:41` calls `db.setTimeout(READ_TIMEOUT_MSECS)`, but `DBConnector.setTimeout` is not in the pinned `src/sonic-swss-common` (`edfe02a91a52`) or `master` yet (`sonic-net/sonic-swss-common#1294` is still open). Won't this raise `AttributeError` on every live switch-host poll (hidden in unit tests because `DBConnector` is mocked) until `#1294` is merged and pinned?
   - Also, `swss::DBConnector`'s constructor executes `SELECT 6` before `setTimeout()` can be called — should `#1294` (or a different client path) also bound the read timeout before constructor-time `SELECT`?

2. **Stale BMC health data detection (`src/system-health/health_checker/bmc_checker.py:58-76`):**
   - `last_updated` and `polling_interval` are currently recorded as `STATUS_OK` display strings without any staleness check, so if BMC `healthd` crashes or hangs while BMC Redis stays up, the host will keep reporting `BMC: OK` indefinitely. Are you planning to push the staleness check (and unit tests for stale detection/recovery) to this PR?

3. **Optional schema / minor notes:**
   - `BMC:BMC-LastUpdate` and `BMC:BMC-RefreshInterval` write non-empty strings into `SYSTEM_HEALTH_INFO` for `OK` entries (`healthd:121-127`), unlike other `OK` objects which write `''`. Would dedicated metadata fields avoid breaking Redis consumers that treat non-empty values as errors?
   - `bmc_checker.py:33` calls `chassis.get_bmc_if_link_status()` even though `chassis=None` is the default parameter; a `None` guard and retrying `device_info.get_bmc_address()` when empty at `__init__` would be safer.

*(Static source review only; no local pytest or hardware BMC tests executed. Full review notes: https://github.com/yxieca/sonic-review-reports/pull/99)*
```
