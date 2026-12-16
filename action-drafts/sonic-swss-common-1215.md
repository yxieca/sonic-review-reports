<!-- monitor155-reconcile-20261216-0830 -->
### Current coverage and action status — 2026-12-16 UTC

**Needs Report Update / Coverage Incomplete — target action drafts are inactive.** The source findings and their stable IDs below are retained, not withdrawn or represented as a newly completed review. This correction qualifies the earlier claim that full uncapped role transcripts had been verified.

Original independent-role manifests record two general passes and a separate SME pass through restricted read/list-only jobs, with saved reports. However, the supported session-history probe and sanitized trajectory export cannot currently resolve the original role sessions after cleanup. Saved local reports and collection assertions alone do not verify the complete original role finals and source-read provenance. Only same-original evidence recovery and qualification remain requested; this is not authorization for a replacement panel or rerunning completed work.

No target REQUEST_CHANGES submission receipt exists in the inspected target conversation/reviews for this report. The former Target Changes Requested label described a recommendation rather than verified submitted feedback and has been removed. Source concerns remain separate from any formal review verdict. No target feedback, approval, merge, build, native test or CI retry was performed by this reconciliation.

The named page now shows this status without an editable target draft. Historical report reasoning and drafts remain available below for audit, but must not be submitted as current qualified feedback.

## Inactive historical drafts — do not submit

<details><summary>Historical text</summary>

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-swss-common/pull/1215
Reviewed HEAD: `4dd92542fd34ce465e1bf8bdf132c4285c2a6ffd`
Report: https://github.com/yxieca/sonic-review-reports/pull/155
Updated: 2026-12-16

## Request changes with comments (`#request-changes`)

```markdown
Reviewed at `4dd92542fd34ce465e1bf8bdf132c4285c2a6ffd` (static source review only; no build/package extraction executed; all 16 CI checks passing).

One blocking packaging defect:

**`dist/BUILD.bazel` installs the shared library under the wrong filename for its own SONAME.** `BUILD.bazel:97` sets `-Wl,-soname,libswsscommon.so.0` on `libswsscommon_consolidated_base`, and `BUILD.bazel:111` notes linking `libswsscommon_shared` produces `DT_NEEDED: libswsscommon.so.0`. But `dist/BUILD.bazel:52` packages the library only as `usr/lib/<multiarch>/libswsscommon.so` — no `libswsscommon.so.0` file or symlink is added anywhere in `libswsscommon_pkg`. Any consumer dynamically linked against `libswsscommon_shared` (or Make-built binaries) will fail at runtime in a clean image built from this package with `libswsscommon.so.0: cannot open shared object file`.

Fix: install the object as `libswsscommon.so.0` (optionally with an unversioned `libswsscommon.so` symlink for dev linking).

Non-blocking: the `//:alwayslink` transition label in `tools/bazel/always_link_transition.bzl` isn't Bazel-6-external-consumer portable (should use `str(Label("//:alwayslink"))`); `common/BUILD.bazel`'s header glob could collide with an in-tree `cfg_schema.h` from a prior `./configure && make` run; `_APT_DEPS` in `tools/bazel/deps.bzl` includes `libyang` unconditionally even when YANG modules are disabled; a couple of comment typos (`cfg_schema_stuf`, `sonic-buidimage`) and a missing leading colon on one `deps` label.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/155
```

## Comment as questions, no verdict (`#questions`)

```markdown
Reviewed at `4dd92542fd34ce465e1bf8bdf132c4285c2a6ffd` (static source review only; no build/package extraction executed).

Overall this looks like a solid Bazel 8/bzlmod migration with a reasonable Bazel 6 compatibility layer for `p4rt`. One question before merge: `BUILD.bazel:97` sets the shared library's SONAME to `libswsscommon.so.0`, but `dist/BUILD.bazel:52` only packages it as the unversioned `libswsscommon.so`, with no `.so.0` file/symlink anywhere in `libswsscommon_pkg`. Was this intentional (e.g., relying on an external `ldconfig`/repackaging step downstream), or should `dist/BUILD.bazel` install the versioned name directly?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/155
```

</details>
