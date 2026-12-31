# Action Drafts: sonic-net/sonic-buildimage#29941

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/29941
- **Reviewed HEAD:** `9ffeda47cac956b8f5c63a2d568ff812dda4f9f1`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/174

## Request changes with comments (`#request-changes`)

```markdown
Reviewed at `9ffeda47cac956b8f5c63a2d568ff812dda4f9f1`. The goal of moving the default Bazel cache out of `SONIC_DPKG_CACHE_SOURCE` is still relevant on `master` (which still defaults to `$(SONIC_DPKG_CACHE_SOURCE)/bazel/$(USER)`), but this PR needs a rebase and adaptation to `master`'s current cache contract before merge:

### Must-fix items
1. **Merge conflicts and structural drift against current `master` (`Makefile.work:252-262,520-531`, `rules/config:172`):**
   - The PR is currently `CONFLICTING`/`DIRTY`. On `master`, the early `SONIC_BAZEL_USER_CACHE_SOURCE` block in `Makefile.work` was removed, the Docker mount block was rewritten (`Makefile.work:575-591`), and `rules/config:202` now sets `SONIC_BAZEL_CACHE_SOURCE ?= $(SONIC_DPKG_CACHE_SOURCE)/bazel/$(USER)` with `Makefile.work:578-583` specifically matching that default path to create the `1777` parent and `0700` per-user directory.
   - **Fix:** Rebase onto `master`, update `rules/config:202` to `SONIC_BAZEL_CACHE_SOURCE ?= /var/cache/sonic/bazel/$(USER)` (keeping `$(USER)`), and update the matching default-path check, `sonic_bazel_shared_parent`, and comments in `Makefile.work:94-97,578-583` together.
2. **Gating the cache mount solely on `BAZEL_MIN_READINESS` breaks `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` (`Makefile.work:252,520`):**
   - `BAZEL_ENABLED := $(if $(filter-out bazel_disabled,$(BAZEL_MIN_READINESS)),y,n)` ignores `BUILD_WITH_BAZEL_WHEN_AVAILABLE ?= n` (`rules/config:188`), which `master` now uses independently of `BAZEL_MIN_READINESS`. Carrying a readiness-only gate onto `master` would silently disable `/bazel_cache`, `BAZELISK_HOME`, and `/etc/bazel.bazelrc` for `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` builds.
   - **Fix:** Either retain `master`'s explicit `SONIC_BAZEL_CACHE_SOURCE=` opt-out contract (moving only the default path out of `SONIC_DPKG_CACHE_SOURCE`), or if gating `/etc/bazel.bazelrc` for default `p4rt` builds is still needed, gate on both `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` and `BAZEL_MIN_READINESS != bazel_disabled` consistently.
3. **Unresolved CI failure (`Azure.sonic-buildimage`):**
   - Top-level `Azure.sonic-buildimage` and `Test impacted-area-kvmtest-dualtor-aa-vpp by Elastictest` failed on `9ffeda47` (2026-10-03) and have not been re-run green. Please re-run CI after rebasing onto `master`.

### Optional notes
- As noted in existing review discussion, Bazel does not auto-prune `--disk_cache` and `/var/cache/sonic/bazel` may require host provisioning on CI agents where `/var/cache/sonic` is root-owned (`0755`). Worth documenting cache cleanup/opt-out (`SONIC_BAZEL_CACHE_SOURCE=`) when rebasing.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/174
```

## Comment as questions, no verdict (`#questions`)

```markdown
Reviewed at `9ffeda47cac956b8f5c63a2d568ff812dda4f9f1`. Before this can move forward, could you clarify a few points against current `master`?

1. **Rebase onto `master`'s refactored Bazel cache layout (`Makefile.work:575-591`, `rules/config:202`):** This PR is currently `CONFLICTING`/`DIRTY`. On `master`, `SONIC_BAZEL_CACHE_SOURCE` now includes `$(USER)` (`$(SONIC_DPKG_CACHE_SOURCE)/bazel/$(USER)`) and `Makefile.work:578-583` matches that exact default to create the `1777` parent / `0700` user dir. Should we rebase and move the default to `/var/cache/sonic/bazel/$(USER)` while updating `Makefile.work:578-583` in lockstep?
2. **Interaction with `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` (`Makefile.work:252,520`):** On `master`, `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` can run Bazel while `BAZEL_MIN_READINESS` remains `bazel_disabled`, and `SONIC_BAZEL_CACHE_SOURCE=` is the documented way to disable the cache mount. Should the rebased PR keep `master`'s independent cache contract (moving only the default path out of `SONIC_DPKG_CACHE_SOURCE`), or gate on both `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` and `BAZEL_MIN_READINESS != bazel_disabled`?
3. **CI status:** `Azure.sonic-buildimage` (`impacted-area-kvmtest-dualtor-aa-vpp`) failed on the 2026-10-03 run; can we re-trigger CI after rebasing?

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/174
```
