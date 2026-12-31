# Action Drafts: sonic-net/sonic-swss-common#1331

- **Target PR:** https://github.com/sonic-net/sonic-swss-common/pull/1331
- **Reviewed HEAD:** `423ca51ce450e8997150314954e7029382ab8abc`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/182

## Approve with comment (`#approve`)

```markdown
Reviewed at `423ca51ce450e8997150314954e7029382ab8abc`. Looks good from a code/pipeline perspective once the unrelated `Test vstest` CI failure is re-run green and `.azure-pipelines/` CODEOWNER approval is obtained.

The 1-file change in `.azure-pipelines/build-ubuntu-template.yml` (+12/-0) cleanly bind-mounts `$BUILD_ARTIFACTSTAGINGDIRECTORY/bazel-trixie-amd64` at `/export`, copies all 8 built Trixie AMD64 Bazel packaging outputs (`runtime_packages.json`, `libswsscommon_sdk.tar`, `libswsscommon_pkg{,.debug_symbols}.tar`, `sonic-db-cli_pkg{,.debug_symbols}.tar`, `swsscommon_pkg.tar.gz`, `swsscommon_pkg.debug_symbols.tar`) with `install -m 0644` after `bazel build //...` and `bazel test //...` pass, and publishes them as `sonic-swss-common-bazel-trixie-amd64`. Every output path matches `BUILD.bazel`, `dist/BUILD.bazel`, and `pyext/BUILD.bazel`, `bash -se` + default `succeeded()` prevents publishing on failure, and `Azure.sonic-swss-common (Build Bazel amd64/trixie)` passed with 0 errors/warnings.

Minor non-blocking notes:
1. `Azure.sonic-swss-common (Test vstest)` failed on Bookworm VS tests untouched by this PR; a `/azp run` and `.azure-pipelines/` CODEOWNER approval are still needed before merge.
2. `build-ubuntu-template.yml` is currently instantiated once in `azure-pipelines.yml`, so the fixed `BazelTrixie` job name and `sonic-swss-common-bazel-trixie-amd64` artifact name do not collide; if this template is ever matrixed across releases/arches, parameterizing both names will avoid collisions.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/182
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `423ca51ce450e8997150314954e7029382ab8abc`. No blocking defects found in `.azure-pipelines/build-ubuntu-template.yml`.

All 8 exported paths match the Bazel targets in `BUILD.bazel`, `dist/BUILD.bazel`, and `pyext/BUILD.bazel`, `install -m 0644` dereferences Bazel symlinks into readable regular files in `/export`, `bash -se` prevents partial publication on build/test failure, and `Azure.sonic-swss-common (Build Bazel amd64/trixie)` passed with 0 errors/warnings.

Non-blocking notes:
1. Re-run `/azp run` to clear the unrelated Bookworm `Test vstest` failure and obtain `.azure-pipelines/` CODEOWNER approval before merge.
2. If `build-ubuntu-template.yml` is ever instantiated more than once in `azure-pipelines.yml`, parameterizing `BazelTrixie` and `sonic-swss-common-bazel-trixie-amd64` will prevent name collisions.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/182
```
