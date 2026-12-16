# Action drafts — sonic-swss-common #829

Target: https://github.com/sonic-net/sonic-swss-common/pull/829
Report: https://github.com/yxieca/sonic-review-reports/pull/161
Reviewed HEAD: `1875539072fbed080bb0121849ddfa219e136234` (base `0cbceed343dc88237acff20bc1fd0855b06c1c3c`, `master`)

1 blocking finding (R1). Verify the target has not received new commits before submitting (freshness check), and check for existing duplicate feedback first.

## Option A — Request changes with comments

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `1875539072fbed080bb0121849ddfa219e136234`.
>
> Requesting changes before this can merge:
>
> ### Must-fix (blocking)
> 1. **R1 — Deleting `.bazelversion` conflicts with current `master` and breaks `MODULE.bazel`'s exact Bazel `8.5.1` pin** (`.bazelversion:1` vs current `master` `.bazelversion:1` and `MODULE.bazel:1-9`):
>    - **Condition & consequence:** This PR was opened in 2023 against a base where `.bazelversion` held `4.0.0`. Current `master` has migrated to Bazel `8.5.1` + Bzlmod: `.bazelversion` is now `8.5.1` and `MODULE.bazel:1-9` enforces `bazel_compatibility = [">=8.5.1", "<=8.5.1"]` (synchronized with `sonic-buildimage`'s `.bazelversion`). Deleting `.bazelversion` hits a modify/delete merge conflict against `master`, and carrying the deletion forward causes Bazelisk (without `USE_BAZEL_VERSION`) to pick the latest Bazel release, which `MODULE.bazel` immediately rejects at startup.
>    - **Suggested fix:** Keep `.bazelversion` pinned to `8.5.1` in sync with `MODULE.bazel` (rebase onto `master`) — or close this PR as obsolete/superseded, since the historical `4.0.0` pin has already been replaced.
>
> ### Non-blocking follow-ups / questions
> 2. **N1 — Undocumented `WORKSPACE` `com_google_googletest` bump (`WORKSPACE:12-17` vs `MODULE.bazel:14`):** The diff bumps `com_google_googletest` from `1.10.0` to `1.12.1` in `WORKSPACE` without mentioning it in the PR title/body, while current `master`'s `MODULE.bazel:14` pins `googletest` `1.11.0`. If a `googletest` upgrade is still desired, please clarify the intended build mode (Bzlmod vs legacy `WORKSPACE`) and align versions on a rebased branch.
> 3. **Q1 — Missing CI coverage:** No CI checks are recorded on `1875539072fbed080bb0121849ddfa219e136234`; please trigger CI if rebasing rather than closing.
>
> Static source review only (no builds or archive downloads executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/161

## Option B — Comment as questions without a verdict

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `1875539072fbed080bb0121849ddfa219e136234`.
>
> A few questions before this PR moves forward:
>
> 1. **Should this 2023 PR be closed as superseded, or rebased while keeping `.bazelversion`?** (`.bazelversion:1` vs current `master` `.bazelversion:1` and `MODULE.bazel:1-9`) — Since 2023, `master` has migrated to Bazel `8.5.1` + Bzlmod with `MODULE.bazel:1-9` hard-pinning `bazel_compatibility = [">=8.5.1", "<=8.5.1"]` in sync with `sonic-buildimage`. Deleting `.bazelversion` now conflicts with `master` and would cause unpinned Bazelisk invocations to pick a non-`8.5.1` Bazel version that `MODULE.bazel` rejects.
> 2. **Is the `WORKSPACE` `com_google_googletest` bump (`1.10.0` -> `1.12.1` at `WORKSPACE:12-17`) still intended?** It is not mentioned in the PR title/body, and current `master`'s `MODULE.bazel:14` separately pins `googletest` `1.11.0`.
> 3. **CI status:** No CI checks are recorded on this commit (`1875539072fbed080bb0121849ddfa219e136234`); if this PR is still active, could it be rebased onto `master` with CI triggered?
>
> Static source review only (no builds or archive downloads executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/161

**Evidence limits:** Static source review only; no builds, archive downloads, or live merge dry-runs executed. Zero CI checks recorded at reviewed HEAD.
