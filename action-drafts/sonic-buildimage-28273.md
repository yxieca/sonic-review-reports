## Draft: Comment (no approval)

Reviewed HEAD `70e73c6d792abab0d8030ab511773aa25f505fe4` (base `517c631d4de4ac5cda1326e618dcf43ed9e34f0e`), static source only. No confirmed blocking implementation defect was established in this review.

Two nonblocking integration questions:
1. `rules/config:216–220` adds `BUILD_WITH_BAZEL_WHEN_AVAILABLE ?= n`; the separately inspected master snapshot `5ac5cce51f025c2dce21c01dd4061c419c5daf68` already defines the same default at `rules/config:188`. Could the redundant hunk be dropped when integrating onto that snapshot? A duplicate identical `?=` default is not by itself a runtime defect, and GitHub currently reports MERGEABLE/BLOCKED, not a confirmed merge conflict; no merge was executed by this review.
2. `.azure-pipelines/azure-pipelines-bazel-daily.yml:44,49,55,66` enables `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` but not the newer master-only `BAZEL_MIN_READINESS` selector (`rules/config:217–225`). Is the daily build intentionally limited to explicitly configured profiles, or should readiness-declared components also be included? This is a scope clarification, not a demonstrated failure in the reviewed historical base.

Optional drift notes: the newer master VS leg has a longer timeout/ASAN setting; the `BUILD_BRANCH` PullRequest branch is unreachable with `pr: none`. The supplied green CI snapshot does not establish that the new schedule-only pipeline was expanded or executed; its manual-run evidence remains separate from static source acceptance. No build, pipeline retry or native test was run here.

Full report and dated correction: https://github.com/yxieca/sonic-review-reports/pull/185

## Draft: Approve with comment

No blocking implementation defect identified at the reviewed revision. The following integration recommendations and validation limits are nonblocking; this approval does not certify execution of the new schedule-only pipeline.

Reviewed HEAD `70e73c6d792abab0d8030ab511773aa25f505fe4` (base `517c631d4de4ac5cda1326e618dcf43ed9e34f0e`), static source only. No confirmed blocking implementation defect was established in this review.

Two nonblocking integration questions:
1. `rules/config:216–220` adds `BUILD_WITH_BAZEL_WHEN_AVAILABLE ?= n`; the separately inspected master snapshot `5ac5cce51f025c2dce21c01dd4061c419c5daf68` already defines the same default at `rules/config:188`. Could the redundant hunk be dropped when integrating onto that snapshot? A duplicate identical `?=` default is not by itself a runtime defect, and GitHub currently reports MERGEABLE/BLOCKED, not a confirmed merge conflict; no merge was executed by this review.
2. `.azure-pipelines/azure-pipelines-bazel-daily.yml:44,49,55,66` enables `BUILD_WITH_BAZEL_WHEN_AVAILABLE=y` but not the newer master-only `BAZEL_MIN_READINESS` selector (`rules/config:217–225`). Is the daily build intentionally limited to explicitly configured profiles, or should readiness-declared components also be included? This is a scope clarification, not a demonstrated failure in the reviewed historical base.

Optional drift notes: the newer master VS leg has a longer timeout/ASAN setting; the `BUILD_BRANCH` PullRequest branch is unreachable with `pr: none`. The supplied green CI snapshot does not establish that the new schedule-only pipeline was expanded or executed; its manual-run evidence remains separate from static source acceptance. No build, pipeline retry or native test was run here.

Full report and dated correction: https://github.com/yxieca/sonic-review-reports/pull/185

## Historical inactive drafts — superseded 2026-12-18 UTC

<details><summary>Original feedback — do not submit</summary>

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

</details>
