## Draft: Approve with comment

Reviewed at `a44716d2bfedab7e456f0db42235b2012ecc1447`. This is a clean, minimal, mechanically-verified refresh of `tools/bazel/image/vs/python/runtime.inputs.json` to match the already-merged `filelock==4.3.0` lock update (#31389).

I independently recomputed the SHA-256 digest of `requirements_lock.txt` and confirmed it matches the updated `lock_sha256`, and cross-checked the `filelock` stanza (version, requirement, both hashes) byte-for-byte against the lock file — all 39 other packages and companion fields (`plan_sha256`, `requirements_sha256`, `uv_version`) are correctly untouched. Current `202611` HEAD still carries the stale metadata this fix corrects, so it's still needed. All 33 CI checks pass.

One optional note: future lock-only updates could go through the declared `bazel run //tools/bazel/image/vs/python:update` maintenance target rather than an isolated script, to exercise the full upstream schema/plan check — not blocking here since the resulting values were independently verified exact.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/186

## Draft: Comment (no approval)

Reviewed at `a44716d2bfedab7e456f0db42235b2012ecc1447`. No blocking defects found — the `lock_sha256` and `filelock` package stanza changes exactly match `requirements_lock.txt`, and all other package entries/companion fields are untouched. Current `202611` HEAD still has the stale metadata this PR corrects.

One suggestion: future updates could run the repo's declared `:update` Bazel maintenance target instead of an isolated script, for full schema/plan validation — not required here since I independently verified the resulting values are exact.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/186
