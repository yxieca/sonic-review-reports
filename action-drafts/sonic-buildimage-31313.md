# Action Drafts: sonic-net/sonic-buildimage#31313

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31313
- **Reviewed HEAD:** `a052b7700b051ded97bc5f73d795f539856b3fc6`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/184
- **Action page:** https://yxieca.github.io/sonic-review-reports/sonic-buildimage-31313.html

## Approve with comment (`#approve`)

```markdown
Reviewed at `a052b7700b051ded97bc5f73d795f539856b3fc6`. Looks good to merge once `ms_conflict` is resolved and CODEOWNER approval is obtained.

The 4-file change cleanly moves automatic prepared-repository cache creation from `$HOME/.cache/sonic/bazel-repo-contents` under `$(SONIC_BAZEL_CACHE_ABS)/repo-contents`, gated on `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y`, `$(origin SONIC_BAZEL_REPO_CONTENTS_SOURCE) == undefined`, and an active `SONIC_BAZEL_CACHE_QUOTED` parent mount. Default-off builds, CI runners with unwritable `$HOME`, unavailable default cache fallback, explicit overrides, and empty opt-out are all handled cleanly and covered by `tools/bazel/tests/cache_mount_test.py`. All 26 Azure platform builds and Elastictest KVM suites passed on this head.

Minor non-blocking notes:
1. In `Makefile.work:583-601`, because line 599 prepends `mkdir -p -m 0700 -- $(CACHE)/repo-contents` ahead of line 583's `mkdir -p -- $(CACHE)`, a fresh explicit (non-default) `SONIC_BAZEL_CACHE_SOURCE` gets default `umask` permissions while `repo-contents` gets `0700` (matching pre-existing explicit-cache behavior in `n` mode). If explicit cache roots should also be `0700`, running `mkdir -p -m 0700 -- $(SONIC_BAZEL_CACHE_QUOTED)` first would make it uniform.
2. Adjacent `tools/bazel/README.md:356` still omits `/$(USER)` from the documented default `SONIC_BAZEL_CACHE_SOURCE` (`rules/config:202`).
3. Please resolve the failing `ms_conflict` check (likely a rebase against current `master`) and obtain CODEOWNER approval before merge.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/184
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `a052b7700b051ded97bc5f73d795f539856b3fc6`. No blocking defects found in the prepared-repository cache routing and test updates.

Three non-blocking notes:
1. For a fresh explicit `SONIC_BAZEL_CACHE_SOURCE` with `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y`, `Makefile.work:583-601` creates the parent cache with default `umask` and `repo-contents` with `0700` (consistent with pre-existing `n` mode); consider `-m 0700` on the parent if private explicit roots are desired.
2. Adjacent `tools/bazel/README.md:356` omits `/$(USER)` from the documented default `SONIC_BAZEL_CACHE_SOURCE`.
3. Resolve `ms_conflict` (likely rebase onto current `master`) and obtain CODEOWNER approval before merge.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/184
```
