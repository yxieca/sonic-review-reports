<!-- correction-a7b628-report116-20261208-2330 -->
# Current correction assessment — source HEAD `a7b62883299e`

Target: https://github.com/sonic-net/sonic-buildimage/pull/31488  
Report: https://github.com/yxieca/sonic-review-reports/pull/116  
Assessed delta: `4ee9ca60115f00f0891d1d0b09d0ab9912e180f7` → `a7b62883299e80cb657136c947f05032495f5205`  
Unchanged target BASE: `a5805b16bacea5f73c304cbf287c242186d544b2`  
Date: 2026-12-09

## Recommendation and current gate

**No new blocking defect established in the bounded correction. Full source acceptance remains HELD for incomplete review evidence. Needs Report Update / Coverage Incomplete.** The author’s consumer correction is now published; the former “follow-up unpublished” description is superseded. No target feedback or approval is submitted by this update.

## Current issue index

| ID | Current disposition | Evidence / next action |
|---|---|---|
| R1 | Declared producer mismatch corrected; canonical generated-plan execution not reproduced | The module now selects the source-built 2.8.5 producer and updates the plan-input digest. Full acceptance still awaits coverage/evidence completion. |
| N1 | Fixed in source | Stale bitarray and legacy SDK references corrected. |
| N2 | Optional P3 diagnostics follow-up, nonblocking | Preserve the new check’s log/plan/XML when that check fails; inherited later upload gate does not guarantee failure artifacts. |

## Correction credit and exact source evidence

- **R1:** [MODULE.bazel:932](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/MODULE.bazel#L929-L934) selects `bitarray@2.8.5.sonic.1`; [VS runtime sources](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/tools/bazel/image/vs/python/BUILD.bazel#L90-L120) still select `@bitarray//:bitarray.runtime`, matching the unchanged [config-engine declaration](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/src/sonic-config-engine/BUILD.bazel#L113-L125) of `bitarray==2.8.5`. The selected registry’s [source metadata](https://github.com/sonic-net/sonic-bazel-registry/blob/7d62f8130890e5e124fd0a19d187957090064f1b/modules/bitarray/2.8.5.sonic.1/overlay/packaging.bzl#L1-L13) declares the real 2.8.5 source-built runtime rather than a pip fallback. The prior [existing target discussion](https://github.com/sonic-net/sonic-buildimage/pull/31488#discussion_r4835913527) is credited, not duplicated or resolved by this report.
- [runtime.inputs.json:683](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/tools/bazel/image/vs/python/runtime.inputs.json#L680-L687) updates only `plan_sha256`; external package records, requirements/lock digests, schema and uv version remain unchanged. This is verified source scope, **not** a claim that the canonical plan digest, payload or platform behavior was regenerated or executed by the reviewers.
- **N1:** [MODULE.bazel:184](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/MODULE.bazel#L181-L187), [MODULE.bazel:823](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/MODULE.bazel#L820-L826) and [config-engine README:14](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/src/sonic-config-engine/README.bazel.md#L10-L17) now identify 2.8.5 and `legacy_swsssdk` correctly.
- [New runtime-lock test](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/tools/bazel/image/vs/python/BUILD.bazel#L142-L163) declares the real producer plan and reviewed lock inputs, invokes the existing read-only checker through the [six-line wrapper](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/tools/bazel/image/vs/python/runtime_lock_test.py#L1-L6), and is selected only on AMD64 in [package CI](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/.github/workflows/bazel-oci.yml#L510-L519). It checks metadata/lock structure, not installed-image behavior; installation validation remains a distinct existing runtime target.

## N2 — Preserve failure evidence for the added runtime-lock check (optional)

The new [CI step](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/.github/workflows/bazel-oci.yml#L510-L519) copies plan/XML only after its test command. The later [upload gate](https://github.com/sonic-net/sonic-buildimage/blob/a7b62883299e80cb657136c947f05032495f5205/.github/workflows/bazel-oci.yml#L658-L700) requires the later `packages` step to succeed. Consider bounded always-run collection/upload for the new check’s available log and outputs, so a failed check remains diagnosable. This is an optional diagnostics refinement, not a blocking regression, evidence that the test passed incorrectly, or a request to execute/retry CI. The upload condition itself is inherited.

## Independent reasoning, grounding and limits

The new bounded correction has two independent general source roles and a separate SME, same-original missing-read supplements, coordinator grounding and exact-head verification. Earlier complete-original-final/source-provenance gaps remain independently unresolved: this correction neither repairs missing historical review artifacts nor establishes a full-review PASS. Coverage Incomplete / Needs Report Update stays in force; drafts remain inactive.

An initial review alleged absent pipefail and an ARM64 upload error. Both were rejected by coordinator grounding and withdrawn by that same original reviewer: inherited explicit `shell: bash` supplies pipeline failure propagation, while the pinned upload action’s `if-no-files-found` error applies to zero combined matches, not each unmatched path. No defect or optional request is retained from those overclaims. A diagnostic-command quote/style suggestion is also not retained without a demonstrated functional problem. The other general role’s initial “canonical-retention gaps corrected” language is explicitly rejected: source commits cannot restore missing review evidence. Original dissent, partial range claims and corrected addenda remain retained privately.

Static source/discussion review only. No tests, native imports/evaluators, builds, dependency installs, services, DUT/hardware action, target feedback, target merge or GitHub CI retry. Hosted CI and author validation remain attributed evidence, not reviewer reproduction. No current source blocker is inferred from old-head findings; no full-review acceptance is inferred from narrow fixes.

## Reader actions

[Current inactive action page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-31488.html). No submission-ready draft is offered until missing source/retention evidence is reconciled. The earlier report, complete finding history and old drafts below are historical, not current instructions.

## Historical inactive drafts — do not submit

<!-- coverage-receipt-20261208-2230 -->

## Published panel completion claim needs complete retained receipts — 2026-12-09

The prerequisite [sonic-bazel-registry #57](https://github.com/sonic-net/sonic-bazel-registry/pull/57) merged at `2026-12-09T06:07:52Z`. This does not apply the consumer pin/runtime-input correction to the unchanged reviewed target; R1 and N1 remain as recorded. The prior source-review owner published a fresh two-general/separate-SME completion claim, but the available retained role reports end at approximately 2,000 bytes with truncated sentences. Full canonical role reports and the exact BASE/full-source coverage receipt are not available for verification; the original second-general session is no longer retrievable. **Coverage Incomplete / Needs Report Update** remains the honest qualification until the same owner supplies complete original results and source/provenance reconciliation. The original source findings, author acceptance, and newer owner conclusions remain preserved below as history; this receipt audit neither endorses an unverified full-panel PASS nor reruns/replaces any panel. Current drafts are inactive and must not be submitted. No target feedback or native execution was performed.

## Preserved report and draft history — not current submission instructions

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-buildimage/pull/31488
Reviewed HEAD: `4ee9ca60115f00f0891d1d0b09d0ab9912e180f7`
Report: https://github.com/yxieca/sonic-review-reports/pull/116
Updated: 2026-12-08

## Request changes (`#request-changes`)

```markdown
Reviewed at `4ee9ca60115f` (static source review only; all 51 executed CI checks passing, 15 skipped including `workflow_dispatch`-only `Native Bazel VS installer (AMD64)`).

Holding for one blocking issue (already confirmed in `#7510537910` pending `sonic-net/sonic-bazel-registry#57`):

1. **Blocking — VS host Python runtime `bitarray` mismatch & unrefreshed VS runtime inputs (`src/sonic-config-engine/BUILD.bazel:118`, `MODULE.bazel:932`, `tools/bazel/image/vs/python/BUILD.bazel:92-119`, `tools/bazel/image/vs/python/runtime.inputs.json:683`):**
   `src/sonic-config-engine/BUILD.bazel:118` bumps `_SOURCE_REQUIRES` to `bitarray==2.8.5`, while `MODULE.bazel:932` still pins `bitarray@2.8.1.sonic.3` for `@bitarray//:bitarray.runtime` in `tools/bazel/image/vs/python/BUILD.bazel`, and `tools/bazel/image/vs/python/runtime.inputs.json` was not refreshed for the updated source metadata. Once `sonic-bazel-registry#57` lands, please bump `MODULE.bazel:932` to the source-built `2.8.5` module and regenerate `tools/bazel/image/vs/python/` so `//tools/bazel/image/vs/python:runtime` validates cleanly.

2. **Nonblocking nit — stale comments/docs (`MODULE.bazel:184,823`, `src/sonic-config-engine/README.bazel.md:14`):**
   Update the remaining `bitarray 2.8.1` and `config_engine_pip` SWSSSDK references.

The `@legacy_swsssdk//:swsssdk` isolation, `component_pytest_runner.py` wheel fixture, PMON/shared pip lockfiles, and `go.zip.sums.json` update look clean.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/116
```

## Comment without formal verdict (`#comment`)

```markdown
Reviewed at `4ee9ca60115f` (static source review only).

Confirmed the `@legacy_swsssdk//:swsssdk` isolation, `component_pytest_runner.py` wheel fixture, PMON/shared pip lockfiles, and `go.zip.sums.json` swap look clean. Holding approval pending the follow-up commit noted in `#7510537910` (once `sonic-net/sonic-bazel-registry#57` merges) to bump `MODULE.bazel:932` to source-built `bitarray` `2.8.5`, regenerate `tools/bazel/image/vs/python/runtime.inputs.json`, and refresh the stale `bitarray 2.8.1` / `config_engine_pip` comments.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/116
```
