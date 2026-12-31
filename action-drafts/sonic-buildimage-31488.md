# Target merged — actions retired; report evidence incomplete

<!-- terminal-report116-20261212-0630 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31488 · Report: https://github.com/yxieca/sonic-review-reports/pull/116

The target merged at `2026-12-12T13:38:32Z` with HEAD `5dda02b1273253b2067be829fc8e5c8ada23c8e5` and merge commit `58b893e941f0dd37f7f1a232b26f9f3d35aead1d`. No verified assistant-submitted approval preceded merge. An [existing current-head account approval](https://github.com/sonic-net/sonic-buildimage/pull/31488#pullrequestreview-6294184233) preceded merge, but has no verified assistant-submission receipt and is not attributed to this report. This is not a claim that the report was unused or ignored.

## Terminal finding outcomes and remaining gate

- **R1:** corrected in declared source at the retained assessed head; canonical generated-plan execution was not independently reproduced. Target merge does not supply that validation.
- **N1:** fixed in source; correction credit retained.
- **N2:** optional nonblocking failure-artifact diagnostics follow-up; no subsequent implementation verified by this lifecycle update.
- **Coverage remains incomplete:** original complete-final retention, independent second-general reconciliation, exact-base provenance and full source/lockfile qualification remain unresolved under the existing source-review owner. External approval and target merge do not complete these obligations. Runtime/DHCP qualification remains historical and unverified here.

**Ready to Archive / Coverage Incomplete.** Archival merge is held because this is not yet a verified completed full review. The report stays open, with its original ownership and evidence gaps preserved. All target actions are retired; historical drafts and named-page links in the preserved history below are inactive, not submission instructions. No new source panel, replacement evidence, target feedback, native tests, CI retry or target merge was performed by this lifecycle update.

## Historical drafts — not actionable

<!-- external-approval-report116-20261210-1530 -->
## 2026-12-10 — external approval and remaining evidence gate

An [external current-head approval](https://github.com/sonic-net/sonic-buildimage/pull/31488#pullrequestreview-6289996099) accepts the patched source SDK selection and reports byte-identical config-engine lock regeneration, with bitarray 2.8.1 → 2.8.5 as the version movement in config-engine and PMON. These are attributed reviewer observations, not independently reproduced validation here. The reviewer asks to align the title/body/changelog with upstream removal of the Go ZIP-lock change, and lists nonblocking follow-ups on duplicated update-command text, SDK revision wording, repeated ijson pins and a displaced SDK comment. These external nits are not newly adopted blocking findings or independently source-qualified report findings.

The review's CI-green statement is not current required-CI completion: this cadence's live required-check read has Azure.sonic-buildimage QUEUED, while Semgrep and EasyCLA pass; Azure platform builds are in progress. The status rollup does not separately prove the claimed DHCP CLI/VS lock-test execution. No CI rerun or native validation was requested or performed.

**Needs Report Update / Coverage Incomplete remains the controlling gate.** External approval does not repair missing independent-role/source-retention evidence, authorize target feedback, or enable the inactive action drafts. R1 remains corrected in declared source, N1 fixed, N2 optional; prior findings, dissent, history and original ownership remain unchanged. No own target approval is claimed.

<!-- merge-contract-report116-20261210-1430 -->
# Current merge-contract assessment — HEAD `5dda02b12732`

Target: https://github.com/sonic-net/sonic-buildimage/pull/31488  
Report: https://github.com/yxieca/sonic-review-reports/pull/116  
Current HEAD: `5dda02b1273253b2067be829fc8e5c8ada23c8e5`  
Current BASE: `492777d8213a2d28bd5f7a6688ac20c2f028f0d1`  
Prior assessed HEAD: `a7b62883299e80cb657136c947f05032495f5205`  
Date: 2026-12-10

## Recommendation and current gate

**No new blocking defect established in the bounded merge-contract follow-up. Full-review acceptance remains HELD: Needs Report Update / Coverage Incomplete.** This merge does not restore missing historical review evidence. Target actions remain inactive. No target feedback or approval is submitted.

## Current issue index

| ID | Current disposition | Evidence / next action |
|---|---|---|
| R1 | Declared producer mismatch corrected; generated-plan execution not independently reproduced | Current source still selects source-built `bitarray@2.8.5.sonic.1`; prior runtime-input correction survives. Original coverage/evidence qualification remains pending. |
| N1 | Fixed in source; correction retained | Corrected bitarray/legacy SDK documentation survives unchanged. |
| N2 | Optional P3 failure-artifact diagnostics follow-up, nonblocking | The AMD64 lock-test step and later success-gated upload remain unchanged; retain available failure log/plan/XML as an optional improvement. |

## What changed, and what did not

The new HEAD is a two-parent merge of the prior HEAD and current master BASE. The three original commits remain in history. Direct content hashing verifies **18 of the 19 files in the current PR diff are byte-identical to the prior assessed HEAD**. The nineteenth, `MODULE.bazel`, combines inherited master changes with the retained Python source-dependency and VS bitarray corrections. The current target diff no longer contains the old root Go ZIP-lock file.

- **Go ZIP lock is superseded upstream, not an isolated lost fix.** Current [MODULE.bazel:31–35](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/MODULE.bazel#L31-L35) no longer registers the root ZIP-lock extension/plan. The updater, lock file and associated workflow hooks are absent in current BASE as well as HEAD. The old go-redis ZIP-entry correction is historical, not a current executable requirement. [Resolution collection:93–177](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/tools/bazel/ci/resolution.py#L93-L177) still retains the generated module lock and graph without reading that deleted root ZIP file. This is source-contract inspection, not proof of external checksum enforcement or successful provenance execution.
- **Inherited Redis correction is preserved.** [MODULE.bazel:44–52](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/MODULE.bazel#L44-L52), the [patch export](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/src/redis-dump-load.patch/BUILD.bazel#L1-L5) and [series](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/src/redis-dump-load.patch/series#L1-L4) include [patch 0004](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/src/redis-dump-load.patch/0004-Forward-Unix-socket-for-pretty-dumps.patch#L1-L10), forwarding `unix_socket_path` for pretty file dumps. The [compatibility regression:38–44](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/src/sonic-py-common/tests/test_redis_dump_load_compatibility.py#L38-L44) is also inherited from BASE. The unchanged [source-test runner:77–104](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/tools/bazel/tests/integration/component_pytest_runner.py#L77-L104) retains the dependency-wheel import path and subprocess propagation. No Redis test or patch application was executed here.
- **R1 remains corrected in declared source.** [MODULE.bazel:934](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/MODULE.bazel#L931-L936) selects `2.8.5.sonic.1`, consistent with [config-engine metadata](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/src/sonic-config-engine/BUILD.bazel#L113-L125) and the [VS source-producer plan](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/tools/bazel/image/vs/python/BUILD.bazel#L90-L120). The VS runtime input file, wrapper and [AMD64 lock-test declaration](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/tools/bazel/image/vs/python/BUILD.bazel#L142-L163) are byte-identical to the prior correction. No fresh canonical digest regeneration or native runtime validation is claimed.
- The [Python-2-only Jinja bound](https://github.com/sonic-net/sonic-buildimage/blob/5dda02b1273253b2067be829fc8e5c8ada23c8e5/src/sonic-config-engine/setup.py#L20-L43) also comes from BASE. Its misleading comment/broadened constraint is not introduced by this merge's PR-specific Python-3 fix; no incompatible installed selection was demonstrated. It is not retained as a new PR blocker.

## Discussion reconciliation

The [existing bitarray thread](https://github.com/sonic-net/sonic-buildimage/pull/31488#discussion_r4835913527) remains unresolved on GitHub, but its old version assertion is not evidence that the current declared pin regressed. The [author's earlier response](https://github.com/sonic-net/sonic-buildimage/pull/31488#issuecomment-7510537910) and prior correction history remain preserved below. The newer [external review](https://github.com/sonic-net/sonic-buildimage/pull/31488#pullrequestreview-6289387847) notes the previously reported DHCP native-runner abort before test collection; that runtime/CI qualification is not a newly reproduced source defect. Later pipeline-start comments are not successful validation and were not retried by this review. No duplicate target comment or thread resolution is warranted from this follow-up.

## Review evidence and limits

Two initial general source roles and a separate SME lens examined this bounded merge/upstream contract scope, followed by coordinator grounding and current-head/base verification. One original general role initially misread old discussion as a current bitarray regression and misclassified inherited Redis/Jinja changes. Its same-original addendum corrected the source assertions, but the actual call audit shows that continuation also read a prior report and a peer result outside its assigned packet. **That addendum is excluded as independent second-general evidence.** The initial dissent and non-independent addendum are retained, not silently discarded. The other initial general role and SME evidence remain preserved. A qualified current second-general reconciliation is still missing; this update does not claim complete current coverage. No stale allegation was sent to the target.

This is **not a fresh full-review panel or replacement for the original missing evidence**. Long lock files, external registry implementations and portions of unchanged fixtures/full-diff context were not fully re-reviewed. Original complete-final retention, independent-role, full-source/lock and exact-base-provenance qualification holds remain. Sanitized history/export receipts are retained privately; display-capped or masked content is not certified as canonical raw bytes. Current drafts stay inactive until those obligations are actually reconciled.

Static source/discussion inspection only. No target tests/imports/evaluators, package installs, builds, hardware/services, target merge, target feedback, or CI retry. Earlier author/hosted test claims remain attributed rather than reproduced.

## Reader actions

[Named inactive action page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-31488.html). No submission-ready draft is offered. The historical findings and drafts below retain their original revision context and are **not current submission instructions**.

## Historical inactive drafts — do not submit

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
