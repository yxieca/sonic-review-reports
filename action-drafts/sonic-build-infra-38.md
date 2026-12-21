# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-20:** New external review and four inline discussions at unchanged target `42a4f09cd88fdae2c8c800fbba2ab434285d5a1b` require source-grounded discussion reconciliation. External test and correctness claims are inputs, not verified conclusions. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are stale and must not be submitted until report, target revision and discussion are reconciled. This is not a new verdict or acceptance of any fix.

# Action drafts — sonic-build-infra #38

Target: https://github.com/sonic-net/sonic-build-infra/pull/38
Report: https://github.com/yxieca/sonic-review-reports/pull/160
Reviewed HEAD: `42a4f09cd88fdae2c8c800fbba2ab434285d5a1b` (base `fb1a3bbe27ac9315522ec36f236583cf5bae37a5`, `master`)

No blocking findings. Verify the target has not received new commits before submitting (freshness check), and check for existing duplicate feedback first.

## Option A — Comment without approval

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `42a4f09cd88fdae2c8c800fbba2ab434285d5a1b`.
>
> No blocking issues found. The external-lock mode across `checked_python_runtime`, `python_runtime_lock_check`, and `runtime_lock.py` cleanly supports externally generated locks (including `uv pip compile --universal`) with target-marker filtering, exact source-version matching, constraint rejection, preserved installation verification, and strong unit/real-`uv`/Bazel fixture coverage without breaking existing owned-lock callers.
>
> Two minor non-blocking nits for your consideration:
>
> 1. **N1 — Parameter shadowing in `verify_installation`** (`python/runtime_lock.py:308-312`): The new `external=False` parameter is immediately shadowed on line 312 by `external = installed_distributions(third_party_tars, plan.get("site_packages"))`. It is consumed on line 309 before reassignment so behavior is correct, but renaming the parameter to `external_lock=False` (matching `--external-lock`) avoids the shadowing.
> 2. **N2 — Clarify `uv_version` requirement in docs** (`python/wheel_layer.md:93-95`, `python/runtime_lock.bzl:79`, `python/runtime_lock.py:140-141`): `wheel_layer.md` notes that `uv_version` is not used for external locks, while `python_runtime_plan` still requires a non-empty `uv_version` (`mandatory = True`). A brief note clarifying that a non-empty value is still required on `python_runtime_plan` would prevent consumer confusion.
>
> Neither blocks merge. Static source review only (no local Bazel execution; recorded CI checks are green at this HEAD). Full report: https://github.com/yxieca/sonic-review-reports/pull/160

## Option B — Approve with comment

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `42a4f09cd88fdae2c8c800fbba2ab434285d5a1b`.
>
> Approving from the inspected source perspective — no blocking issues found. The external-lock mode across `checked_python_runtime`, `python_runtime_lock_check`, and `runtime_lock.py` cleanly supports externally generated universal locks with target-marker filtering, exact source-version matching, constraint rejection, preserved installation verification, and thorough unit/real-`uv`/Bazel fixture tests.
>
> Two minor optional follow-ups (not approval conditions):
> 1. **N1 (`python/runtime_lock.py:308-312`):** Rename `verify_installation`'s `external=False` parameter to `external_lock=False` to avoid being shadowed by `external = installed_distributions(...)` on line 312.
> 2. **N2 (`python/wheel_layer.md:93-95`):** Note that `uv_version` on `python_runtime_plan` is still `mandatory = True` (must be non-empty) even though external-lock mode does not use its value.
>
> Static source review only (no local Bazel execution; recorded CI checks are green at this HEAD). Full report: https://github.com/yxieca/sonic-review-reports/pull/160

**Evidence limits:** Static source review only; no local Bazel build/test execution. Recorded CI (8/8 checks) all green at reviewed HEAD.
