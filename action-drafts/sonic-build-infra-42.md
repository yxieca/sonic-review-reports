# Action drafts — sonic-build-infra #42

Target: https://github.com/sonic-net/sonic-build-infra/pull/42
Report: https://github.com/yxieca/sonic-review-reports/pull/__REPORT_PR__
Reviewed HEAD: `210b012805478592db0c111a96ba3763bb8896a5` (base `fb1a3bbe27ac9315522ec36f236583cf5bae37a5`, `master`)

No blocking findings. Verify the target has not received new commits before submitting (freshness check), and check for existing duplicate feedback first.

## Option A — Comment without approval

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `210b012805478592db0c111a96ba3763bb8896a5`.
>
> No blocking issues found. The new `requires_file` attribute on `source_package_install`/`site_packages` is correctly wired (mutual exclusion with `requires` enforced in Starlark, file declared as an action input, parsed in order into both `METADATA` and the runtime record), and matches the PR's stated goal of parity with `py_wheel`'s own `requires_file` reader — verified directly against `rules_python` `1.9.0`'s `tools/wheelmaker.py:626-634`, which uses the identical `partition("#")` comment-stripping logic.
>
> A few non-blocking notes for your consideration:
>
> 1. **N1 — Bare `#` stripping would truncate URL fragments if ever used** (`python/source_package_builder.py:78`). This matches `py_wheel` exactly, so it's not a regression, but if a `requires_file` line ever contains a PEP 508 direct URL with `#subdirectory=...` or `#egg=...`, the fragment would be silently dropped. Worth a one-line note in `site_packages.md` documenting this limitation.
> 2. **N2 — Mutual exclusion is checked in Starlark but not in `PackageSource`** (`source_package.bzl:61-63` vs `source_package_builder.py:74-80`). `PackageSource.__init__` silently appends `requires_file` entries onto `requires` if both were somehow set; adding the same `requires`/`requires_file` exclusivity check there would keep the builder's contract self-consistent with the rule.
> 3. **N3 — No Bazel-level test exercises `requires_file` through `source_package_install`** (only `PackageSource` directly, via `source_package_builder_test.py:70-77`). An analysis-level or integration test covering the macro wiring and the `fail()` mutual-exclusion path would lock this down further.
>
> None of these block merge. Full report: https://github.com/yxieca/sonic-review-reports/pull/__REPORT_PR__

## Option B — Approve with comment

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `210b012805478592db0c111a96ba3763bb8896a5`.
>
> Approving — no blocking issues. The new `requires_file` attribute is correctly wired and matches `py_wheel`'s own `requires_file` parsing (verified against `rules_python` `1.9.0`'s `tools/wheelmaker.py:626-634`).
>
> Non-blocking notes (optional follow-ups, not required before merge):
> 1. `#` comment stripping would truncate URL fragments if a `requires_file` line ever used a VCS/URL requirement with `#subdirectory=`/`#egg=` — matches `py_wheel` parity, just worth documenting.
> 2. Consider adding the same `requires`/`requires_file` mutual-exclusion check inside `PackageSource.__init__` (currently only enforced in Starlark).
> 3. Consider a Bazel-level test exercising `requires_file` through `source_package_install` directly.
>
> Full report: https://github.com/yxieca/sonic-review-reports/pull/__REPORT_PR__

**Evidence limits:** Static source review only; no local Bazel build/test execution. Recorded CI (Bazel AMD64/ARM64, Shared Rust AMD64/ARM64, cross-build/sysroot comparison, DCO, EasyCLA) all green at reviewed HEAD.
