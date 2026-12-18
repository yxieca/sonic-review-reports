## Draft: Approve with comment

Reviewed at `1df3513802450dd7381d15e7ee94cd4771c1466f`. Moving `rules_distroless` ARM64 test execution from the QEMU kernel guest to native `ubuntu-24.04-arm` (inside the digest-pinned Trixie container) while keeping cross-compilation on AMD64 is cleanly scoped and well-hardened.

Verified the full CI gating chain (`registry-ci.yml` -> `registry-module.yml` -> `ci/registry_ci.py` -> `ci/native_test_bundle.py`), skipped optional `p4_sources` handling, SHA-256 + revision/module/version verification, tar `filter="data"` + explicit `is_relative_to()` path checks, anti-replay (`--nocache_test_results`), clean removal of `ci/arm_kernel_test/*`, and unit test coverage. `Registry CI` is green.

Optional non-blocking nits:
- `ci/README.md:886-889,1003-1007,1029-1035,1080-1085` still describe all ARM64 module checks running on AMD64 and `rules_distroless` using the QEMU kernel guest; updating those paragraphs (or marking QEMU historical) would keep the guide aligned.
- In `ci/native_test_bundle.py:212-233`, preserving/combining the first failure message when both a failure marker and missing `TEST_SHARD_STATUS_FILE` occur avoids overwriting the initial error.

Static source review only (no local Bazel build/test executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/188

## Draft: Comment (no approval)

Reviewed at `1df3513802450dd7381d15e7ee94cd4771c1466f`. No blocking defects found — the cross-capture + native ARM64 execution handoff, CI gate integration, bundle integrity/path-escape checks, and `ci/arm_kernel_test/*` cleanup all look solid, and `Registry CI` passes.

Minor non-blocking suggestions:
- Update the older execution-route / QEMU paragraphs in `ci/README.md:886-889,1003-1007,1029-1035,1080-1085` to reflect the new `rules_distroless` native ARM64 route.
- Preserve the first error in `ci/native_test_bundle.py:212-233` if both a failure marker and missing shard status occur.

Static source review only. Full report: https://github.com/yxieca/sonic-review-reports/pull/188
