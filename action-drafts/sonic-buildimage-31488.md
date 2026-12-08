> Current status: Needs Report Update. Earlier drafts are historical, not instructions to repeat feedback. See the latest report discussion below.

## 2026-12-08 — author response, unpublished follow-up

At unchanged target HEAD `4ee9ca60115f00f0891d1d0b09d0ab9912e180f7`, the [author response](https://github.com/sonic-net/sonic-buildimage/pull/31488#issuecomment-7510537910) accepts the bitarray producer and documentation concerns and links the proposed source-built producer release [sonic-bazel-registry #57](https://github.com/sonic-net/sonic-bazel-registry/pull/57). The author reports local producer/lock controls and upstream tests, and explicitly says the buildimage follow-up is not published pending registry review/publication. These are attributed author claims, not validation performed or independently qualified by this report.

**R1 remains open at the published HEAD; N1 remains open pending a published documentation correction.** No unpublished candidate is treated as reviewed, no fix is credited as landed, and the dependency is not treated as merged. Required compliant general coverage, exact BASE provenance and full-source/lockfile reconciliation remain incomplete under the original review owner. The current action remains **Needs Report Update / Coverage Incomplete**, with no submit-ready draft or duplicate target feedback. All prior source reasoning and history remain preserved below. No new source panel, native test, target write or CI retry was performed.

> **INACTIVE — required compliant coverage and exact BASE/source qualification are incomplete. Do not submit the historical drafts below.** Report: https://github.com/yxieca/sonic-review-reports/pull/116

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-buildimage/pull/31488
Reviewed HEAD: `4ee9ca60115f00f0891d1d0b09d0ab9912e180f7`
Report: https://github.com/yxieca/sonic-review-reports/pull/116
Updated: 2026-12-07

## Request changes (`#request-changes`)

```markdown
Reviewed at `4ee9ca60115f` (static source review only; no local Bazel or VS image builds run).

### Blocking finding

1. **VS host Python runtime plan version conflict (`bitarray==2.8.5` vs `@bitarray//:bitarray.runtime` 2.8.1)**
   - **Where:** [`src/sonic-config-engine/BUILD.bazel#L117-L118`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/src/sonic-config-engine/BUILD.bazel#L117-L118), [`MODULE.bazel#L932`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/MODULE.bazel#L932), and [`tools/bazel/image/vs/python/BUILD.bazel#L90-L120`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/tools/bazel/image/vs/python/BUILD.bazel#L90-L120).
   - **Condition & consequence:** `_SOURCE_REQUIRES` in `src/sonic-config-engine/BUILD.bazel:118` now requires exact `bitarray==2.8.5` (feeding `//src/sonic-config-engine:sonic-config-engine.runtime`), while `tools/bazel/image/vs/python/BUILD.bazel:90-120` combines that target with `@bitarray//:bitarray.runtime` in `python_runtime_plan(name = "plan")`. `MODULE.bazel:932` still pins `bazel_dep(name = "bitarray", version = "2.8.1.sonic.3")`, whose registry metadata declares `version = "2.8.1"` (and `sonic-bazel-registry/modules/bitarray` currently only has `2.8.1.sonic.3`). This exact-version mismatch causes source-version validation to reject the VS host runtime plan and block VS image builds (`Native Bazel VS installer (AMD64)` was skipped on this PR because it only runs on `workflow_dispatch`).
   - **Fix:** Publish/align the `bitarray` Bazel registry module to `2.8.5`, update `MODULE.bazel:932` accordingly, and regenerate/validate `//tools/bazel/image/vs/python:runtime` (and its checked inputs/lock if affected).

### Nonblocking nit

- Update stale `bitarray 2.8.1` comments/docs in [`MODULE.bazel#L184`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/MODULE.bazel#L184) and [`src/sonic-config-engine/README.bazel.md#L14`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/src/sonic-config-engine/README.bazel.md#L14), and the stale `config_engine_pip` DHCP SDK comment in [`MODULE.bazel#L822-L823`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/MODULE.bazel#L822-L823).

The SWSSSDK test-only isolation (`@legacy_swsssdk//:swsssdk`), `component_pytest_runner.py` wheel fixture, PMON lock regeneration, and Go ZIP lock update look good.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/116
```

## Comment as questions without verdict (`#questions`)

```markdown
Reviewed at `4ee9ca60115f` (static source review only; no local Bazel or VS image builds run).

Before merging, could you clarify/check one integration issue?

1. **VS host Python runtime plan (`bitarray==2.8.5` vs `@bitarray//:bitarray.runtime` 2.8.1):**
   - [`src/sonic-config-engine/BUILD.bazel#L118`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/src/sonic-config-engine/BUILD.bazel#L118) now requires exact `bitarray==2.8.5` for `//src/sonic-config-engine:sonic-config-engine.runtime`, which is consumed alongside `@bitarray//:bitarray.runtime` in [`tools/bazel/image/vs/python/BUILD.bazel#L90-L120`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/tools/bazel/image/vs/python/BUILD.bazel#L90-L120).
   - [`MODULE.bazel#L932`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/MODULE.bazel#L932) still pins `bitarray` `2.8.1.sonic.3` (metadata `version = "2.8.1"`), and `sonic-bazel-registry/modules/bitarray` currently only has `2.8.1.sonic.3`. Because `Native Bazel VS installer (AMD64)` was skipped on this PR (`workflow_dispatch`-only), has `//tools/bazel/image/vs/python:runtime` been validated against `bitarray==2.8.5`, or does `@bitarray` need a `2.8.5` registry bump and VS runtime-input regeneration?

*(Minor nonblocking nit: [`MODULE.bazel#L184`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/MODULE.bazel#L184), [`MODULE.bazel#L822-L823`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/MODULE.bazel#L822-L823), and [`src/sonic-config-engine/README.bazel.md#L14`](https://github.com/sonic-net/sonic-buildimage/blob/4ee9ca60115f00f0891d1d0b09d0ab9912e180f7/src/sonic-config-engine/README.bazel.md#L14) still reference `bitarray 2.8.1` / `config_engine_pip`.)*

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/116
```
