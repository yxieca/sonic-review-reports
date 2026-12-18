# Action Drafts: sonic-net/sonic-build-infra#3

- **Target PR:** https://github.com/sonic-net/sonic-build-infra/pull/3
- **Reviewed HEAD:** `b47f6a2fc918a101a43770ee19e6eb8a246a9f06`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/178

## Request changes with comments (`#request-changes`)

```markdown
Static review of https://github.com/sonic-net/sonic-build-infra/pull/3 at `b47f6a2fc918a101a43770ee19e6eb8a246a9f06` recommends **requesting changes / closing this PR as superseded**:

1. **Registry fix already landed on `master` (`.bazelrc:1-5`, R1):** Current `master` (`84fb39b27be2`) already sets `common --registry=https://raw.githubusercontent.com/sonic-net/sonic-bazel-registry/main` at `.bazelrc:2` (along with newer cross-build guidance and `build --remote_download_regex` for kernel runtime tools). Rebasing this PR's intended change onto `master` leaves an empty diff, and the branch is currently `CONFLICTING`/`DIRTY`.
2. **Bundled historical commit `9b0d74b7f556` conflicts with `master` and carries stale test expectations (`tests/hello_deploy_tar_debug.expected.txt:1,6-7`, `binary/strip_binary.bzl:36-42`, R2):** The formatting hunks in `deps/vim/BUILD.bazel` and `toolchains/binutils/BUILD.bazel` are already on `master`, `binary/strip_binary.bzl` has diverged on `master`, and `tests/hello_deploy_tar_debug.expected.txt` changes the expected ELF build-id/mode/ownership from `17/8f060e2...` (`9168` bytes, `-rw-r--r--`, `0:0` on `master`) to `55/e9ef49f...` (`9256` bytes, `-rwxr-xr-x`, `1000:1000`), which risks breaking the test against `master`'s toolchain.
3. **Missing DCO sign-off (commit `b47f6a2fc918`, R3):** The head commit lacks a `Signed-off-by:` trailer and the `DCO` check is failing (`ACTION_REQUIRED`).

**Suggested resolution:** Close PR #3 as superseded since the registry URL change is already on `master`.

Reviewed source report: https://github.com/yxieca/sonic-review-reports/pull/178

AI-assisted source assessment; the submitting reviewer has reviewed this text. Static source and git-history review only (no Bazel builds or tests executed).
```

## Comment as questions without a verdict (`#questions`)

```markdown
Static review of https://github.com/sonic-net/sonic-build-infra/pull/3 at `b47f6a2fc918a101a43770ee19e6eb8a246a9f06` raised a few questions before this PR can move forward:

1. **Is PR #3 now superseded by `master` (`.bazelrc:1-5`, R1)?** Current `master` (`84fb39b27be2`) already sets `common --registry=https://raw.githubusercontent.com/sonic-net/sonic-bazel-registry/main` at `.bazelrc:2` alongside newer cross-build comments and `build --remote_download_regex` settings, and this PR is currently `CONFLICTING`/`DIRTY`. Can this PR be closed as superseded?
2. **Was commit `9b0d74b7f556` intentionally included (`tests/hello_deploy_tar_debug.expected.txt`, `binary/strip_binary.bzl`, R2)?** Its formatting changes are already on `master`, `binary/strip_binary.bzl` has since diverged, and the `tests/hello_deploy_tar_debug.expected.txt` build-id/mode/ownership change does not match `master`.
3. **DCO check failing (`b47f6a2fc918`, R3):** If any change is still needed after rebasing, could the commit be amended with `Signed-off-by:` to satisfy DCO?

Reviewed source report: https://github.com/yxieca/sonic-review-reports/pull/178

AI-assisted source assessment; the submitting reviewer has reviewed this text. Static source and git-history review only (no Bazel builds or tests executed).
```
