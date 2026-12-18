## Draft: Request changes

Reviewed at `70e73c6d792abab0d8030ab511773aa25f505fe4`. The new `azure-pipelines-bazel-daily.yml` pipeline structure (templates, pools, resources alias) looks sound, but this PR is now stale against current `master`:

1. **`rules/config` (lines 216-220) — already landed on `master`, will conflict:** `BUILD_WITH_BAZEL_WHEN_AVAILABLE ?= n` now exists on `master` at a different location (lines 183-188) with updated documentation, and the surrounding `INCLUDE_P4RT` context line has since changed from `n` to `y`. Please rebase onto current `master` and drop this `rules/config` hunk entirely — the variable is already defined there.
2. **`BAZEL_MIN_READINESS` not set:** Current `master` added an independent `BAZEL_MIN_READINESS ?= bazel_disabled` selector gating readiness-declared docker components, separate from `BUILD_WITH_BAZEL_WHEN_AVAILABLE`. The daily pipeline's `buildOptions` only set `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y`, so readiness-gated components will stay disabled. Please confirm whether `BAZEL_MIN_READINESS=experimental` (or `stable`) should also be passed, or document the narrower intended coverage.

Non-blocking notes:
- Consider aligning the `vs`/`vpp` `BuildVS` legs with current `master`'s `azure-pipelines.yml` (`timeoutInMinutes: 1200`, `asan_image: yes` on `vs`; `vpp` no longer `continueOnError: true`).
- The dead `PullRequest` branch in `BUILD_BRANCH` (unreachable since `pr: none`/`trigger: none`) can be simplified.
- Because this pipeline has `pr: none`, CI never compiled/executed the new YAML itself — please trigger it manually after rebasing to confirm it actually builds all 9 platform legs.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/185

## Draft: Comment (questions only, no verdict)

Reviewed at `70e73c6d792abab0d8030ab511773aa25f505fe4`. Two items worth checking before merge:

1. In `rules/config`, `BUILD_WITH_BAZEL_WHEN_AVAILABLE ?= n` now already exists on `master` (added since this PR's July 2026 base) at a different location with updated docs — rebasing will likely conflict here; is this PR still needed, or has it been superseded?
2. The new `azure-pipelines-bazel-daily.yml` sets `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` but not `BAZEL_MIN_READINESS` (added on `master` after this PR's base), which currently defaults to `bazel_disabled` and would keep readiness-gated docker components out of the daily build. Is that intentional?

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/185
