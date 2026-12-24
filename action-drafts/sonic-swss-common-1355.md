## Draft: Approve with comment

Reviewed at `fc01a0ca5965a38fa07ec6ab6596ea95a8e087fb`. LGTM — clean, minimal fix for bzlmod MVS version skew in `common_rev`, preserving standalone file-reading, cross-workspace checks, `--module-commit` precedence, and fail-closed override detection.

Optional non-blocking nits:
- `tools/bazel/rust_graph/rust_graph_test.py:232-237`: `run_main` passes `[".", version]` whereas `bazel run` prepends `py_binary.args` before user args (`[version, "."]`); both parse identically with `argparse`, though mirroring `[version, "."]` is slightly closer to `bazel run`.
- `tools/bazel/rust_graph/common_rev.py:56-58,90-99`: combined `git_override` + CLI `--override_module` still requires `--module-commit` (inherent to `module_version() == ""`).

Static source review only; no local builds or tests were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/207

## Draft: Comment without approval

Reviewed at `fc01a0ca5965a38fa07ec6ab6596ea95a8e087fb`. The change looks clean and well-scoped with no blocking issues found.

Optional non-blocking nits:
- `tools/bazel/rust_graph/rust_graph_test.py:232-237`: `run_main` passes `[".", version]` whereas `bazel run` prepends `py_binary.args` (`[version, "."]`); both parse identically, though mirroring `bazel run` order is slightly more realistic.
- `tools/bazel/rust_graph/common_rev.py:111-116`: passing `--module-version` outside `BUILD_WORKSPACE_DIRECTORY` silently falls back to reading `MODULE.bazel` (matches the docstring and fails safe; a brief note in usage that the flag is Bazel-supplied could help manual callers).

Static source review only; no local builds or tests were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/207
