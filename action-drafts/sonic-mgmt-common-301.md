# Action Drafts: sonic-net/sonic-mgmt-common#301

- **Target PR:** https://github.com/sonic-net/sonic-mgmt-common/pull/301
- **Reviewed HEAD:** `542134bd8fafe2a82506ea9fc854365eac0cb580`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/180

## Approve with comment (`#approve`)

```markdown
Reviewed at `542134bd8fafe2a82506ea9fc854365eac0cb580`. Source changes look good (0 blocking code defects), gated on resolving the `master` merge conflict and confirming a green `Azure.sonic-mgmt-common` run after rebase.

The PR cleanly splits the three compilable standalone `package main` examples (`arloIssue29`, `testmap`, `testsubscribe`) into separate `go_binary` targets in `translib/db/test/BUILD.bazel`, wires `bazel build //translib/db/test:all` into `.github/workflows/bazel.yml`, ignores the non-compiling/stale-API example packages (`cvl/tests`, `translib/test`, and `testdb.go`) with `# gazelle:ignore`, aligns `tests/consumer/MODULE.bazel` to `1.0.2`, clears obsolete `glog` entries from `tests/consumer/go.sum`, and updates `README.bazel.md` to upstream `sonic-net/sonic-bazel-registry` links. `Management-common source and TARs (AMD64)` passed.

Merge-readiness gates & minor non-blocking nits:
1. **Rebase + Azure CI:** The PR is currently `CONFLICTING`/`DIRTY` against `master`, and `Azure.sonic-mgmt-common` (`Build #20261126.14`) failed with 1 error (no annotation detail). Please rebase onto `master` and re-run `/azp run` so all required checks are green.
2. **`tests/consumer/go.sum`:** Consider deleting (`git rm`) the now 0-byte `tests/consumer/go.sum` when rebasing rather than keeping an empty file.
3. **`.github/workflows/bazel.yml:59-60`:** Adding `env: BAZELISK_GITHUB_TOKEN: ""` to the new `Compile standalone database examples` step would keep it consistent with the other Bazel steps in that workflow.
4. **`tests/consumer/MODULE.bazel:3`:** A one-line comment noting that bare `version = "1.0.2"` is intended for `--override_module` (whereas registry builds require a commit-suffixed version per `README.bazel.md`) helps local contributors.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/180
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `542134bd8fafe2a82506ea9fc854365eac0cb580`. The Bazel/Gazelle example fixes, consumer fixture alignment (`1.0.2`), and `README.bazel.md` updates look technically sound with no code defects, and `Management-common source and TARs (AMD64)` passed.

Before merging, two merge-readiness items and a few small nits:
1. **Rebase + Azure CI:** The branch currently has merge conflicts (`CONFLICTING`/`DIRTY`) with `master`, and `Azure.sonic-mgmt-common` (`Build #20261126.14`) failed with 1 error. Could you rebase onto `master` and re-run `/azp run` (or confirm the Azure failure is unrelated)?
2. **`tests/consumer/go.sum`:** Removing the 0-byte `tests/consumer/go.sum` (`git rm`) when rebasing would be cleaner than leaving an empty file.
3. **`.github/workflows/bazel.yml:59-60`:** Consider adding `env: BAZELISK_GITHUB_TOKEN: ""` to `Compile standalone database examples` to match the other Bazel steps.
4. **`tests/consumer/MODULE.bazel:3`:** Consider a brief inline comment noting that bare `1.0.2` expects `--override_module` (or a commit-suffixed registry pin for standalone builds).

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/180
```
