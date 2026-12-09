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
