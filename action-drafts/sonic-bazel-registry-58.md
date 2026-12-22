# Archived source review — target MERGED

<!-- terminal-archive-report205-20261222 -->
Target: https://github.com/sonic-net/sonic-bazel-registry/pull/58 · Report: https://github.com/yxieca/sonic-review-reports/pull/205

The target merged at `2026-12-22T23:21:56Z` with merge commit `df045ecb4f48465e1f1b5f20e043bddb51f1e1a8` and terminal target HEAD `cdad48b7132df8d0c3be17e104f137d30636deb6`. This is the covered source revision. External approvals were recorded before merge; no assistant-submitted approval was recorded. This archive does not imply the review was unused or ignored.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Requested serialization correction credited: Sairedis jobs2→1 on both architectures. Earlier OOM results remain historical; merge alone does not establish OOM-free validation. |
| N1 | Earlier unrelated rules_distroless ARM64 failure remains historical; successful final runtime validation is not inferred from merge. |
| N2 | Nonblocking PR-description recommendation remains historical; closure does not establish a documentation fix. |
| Coverage | Original independent general and separate SME assessments, bounded current-head correction and coordinator grounding are retained. Static source verification only; no native execution or CI retry was performed. |

The preserved report below retains every earlier finding, dissent and dated observation. Earlier readiness states and drafts are historical, not submission instructions. The named action page is retired. Target merge does not prove a pending validation gate passed or a concern was fixed. This is report-only archival, not a target merge or target feedback.

## Historical drafts — not actionable

# Inactive reader drafts — sonic-bazel-registry58

Target: https://github.com/sonic-net/sonic-bazel-registry/pull/58 · Report: https://github.com/yxieca/sonic-review-reports/pull/205 · Reviewed HEAD `cdad48b7132df8d0c3be17e104f137d30636deb6`.

Waiting CI: two external current-head approvals are recorded, while module validation remains incomplete (plan cancelled; runner/fixture jobs queued). These are not assistant target receipts. No duplicate feedback or additional source verdict is requested from these historical drafts. The controlling recommendation is in the report.

<details><summary>Historical drafts — inactive</summary>

# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `5430348b1ac894bcfc4c957a972281b21bdc91d2` to `cdad48b7132df8d0c3be17e104f137d30636deb6`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

# Historical drafts — inactive while existing CI discussion awaits author correction

**Workflow: Waiting Author Response.** The outstanding CI failure is already raised in [the target conversation](https://github.com/sonic-net/sonic-bazel-registry/pull/58#issuecomment-7789057712). Exact-head job logs confirm that the attempted two-job cap still OOMs on both architectures. Author correction and successful validation are next; another reviewer decision solely to restate that failure is not required. Original request-changes findings and separate source-favorable SME conclusion remain visible. Duplicate target drafts are retained only as inactive history.

## Draft: Request changes with comments

Reviewed at `5430348b1ac894bcfc4c957a972281b21bdc91d2`. The `sonic-sairedis` `0.0.6-44c165da8dc4e29ccc0da4c055f17fdb02a1b48b` module registration (`metadata.json`, `MODULE.bazel`, `source.json`, `presubmit.json`, `patches/0001-module-version.patch`, `README.md`) is clean and internally consistent, and `@sonic-sairedis//unittest:test_syncd_init_common` is now present in `presubmit.json:75`. One blocking issue remains open before merge:

**Blocking:**
- **`ci/runner_resources.py:122` `"sonic-sairedis": 2` still OOM-kills `cc1plus` on both `amd64` and `arm64` (R1)** — `ci/runner_resources.py:122`, `ci/tests/test_runner_resources.py:100`, `ci/README.md:933-935`: live CI logs for HEAD `5430348b` (run `50414419026`) confirm that with `bazel_jobs: 2` on the 6 GiB (`6442450944` B) cgroup runner, both `sonic-sairedis 0.0.6 (amd64) / Validate module` (`job/155570790450`, `peak_bytes: 6447673344`, `oom_kill: 1`) and `sonic-sairedis 0.0.6 (arm64) / Validate module` (`job/155570857425`, `peak_bytes: 6451785728`, `oom_kill: 1`) fail with `g++-14: fatal error: Killed signal terminated program cc1plus` compiling `syncd/FlexCounter.cpp`. Please lower the `sonic-sairedis` cap to `1` on both architectures (updating `ci/tests/test_runner_resources.py:100` and `ci/README.md:933-935` to match) and verify `Registry CI` passes cleanly with `oom_kill: 0`.

**Optional non-blocking nits:**
- `rules_distroless 0.9.4.sonic.27 (arm64) / Validate module` (`job/155560699582`) also failed in `Prepare a Debian ARM kernel for the Linux AIO test` (exit 100); unrelated to this PR, but re-running after fixing R1 is needed for aggregate `Registry CI` to go green.
- Consider updating the PR description to note the 8th test (`test_syncd_init_common`) and the `ci/runner_resources.py` change.

Static source review + live CI log inspection.
Full report: https://github.com/yxieca/sonic-review-reports/pull/205

## Draft: Comment as questions (no verdict)

Reviewed at `5430348b1ac894bcfc4c957a972281b21bdc91d2`. The `sonic-sairedis` `0.0.6` registration files look clean and consistent. One question before approval:

1. **`sonic-sairedis` CI job cap (`ci/runner_resources.py:122`):** In the HEAD CI run (`50414419026`), both `amd64` (`job/155570790450`) and `arm64` (`job/155570857425`) still hit `oom_kill: 1` compiling `syncd/FlexCounter.cpp` with `bazel_jobs: 2` on the 6 GiB runner. Should we drop `sonic-sairedis` to `jobs = 1` (like `sonic-swss` on `arm64`) and re-run `Registry CI`?

Static source review + live CI log inspection.
Full report: https://github.com/yxieca/sonic-review-reports/pull/205

</details>
