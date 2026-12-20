# Action Draft — `sonic-net/sonic-sairedis#2276`

Target: https://github.com/sonic-net/sonic-sairedis/pull/2276 · Reviewed HEAD: `b3828d8d75e5174778c86fd685923a357c4c6cb6` · Report: https://github.com/yxieca/sonic-review-reports/pull/218

Static source review plus local unit-test execution (54/54 passing) and local reproduction of R1; no live registry publication was run. If the target PR has changed since `b3828d8d75e5174778c86fd685923a357c4c6cb6`, re-check before using.

## Option A — Request changes with comments

```
Reviewed at `b3828d8d75e5174778c86fd685923a357c4c6cb6`. The two-phase plan/publish privilege separation, SHA-pinned Actions, upstream push-CI provenance checks, bounded HTTPS-only archive downloads, and alignment with `MODULE.bazel` / `sonic-bazel-registry` (`patched` mode, `amd64`/`arm64`) are well-engineered. One blocking defect remains before merge:

**Blocking:**
- **Shallow (`--depth=1`) clone breaks cross-fork push in `--publish-plan` (R1)** — `.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`: `clone()` always clones `sonic-net/sonic-bazel-registry` `main` with `--depth=1`, and `--publish-plan` pushes the candidate branch to `mssonicbld/sonic-bazel-registry`. When the bot fork lags upstream `main`'s shallow boundary commit (expected because the workflow never syncs the fork's `main`), Git rejects even a brand-new branch push with `shallow update not allowed` (reproduced locally). Please use a full-history clone or unshallow in `--publish-plan` before pushing, and add a regression test covering a push to a lagging fork.

**Optional non-blocking nits:**
- `.github/scripts/registry_adapter.py:139-143, 197, 219-227`: `version_patch()` produces a corrupt diff if `MODULE.bazel` lacks a trailing newline (currently dormant in `patched` mode); `stamp_packaging_patch()` matches `b"+++ b/MODULE.bazel\n"` verbatim and could pass `-c diff.noprefix=false -c diff.mnemonicPrefix=false` to `git diff`.
- `.github/scripts/publish_registry.py:63-65, 134, 205-207`: align `validate_candidate()`'s `presubmit["architectures"]` check with `recipe()`'s safe `.get()` + type check, guard `previous_filename` against explicit `null`, and avoid embedding the ephemeral temp path in `planner_command` inside the PR body.

Static source review plus local unit-test execution (54/54 passing) and local reproduction of R1; no live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/218

N1 (`.github/registry-publishing.md:21` `native` vs `patched`) is already tracked in existing discussion (https://github.com/sonic-net/sonic-sairedis/pull/2276#discussion_r4940699980) and is intentionally not repeated here.
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `b3828d8d75e5174778c86fd685923a357c4c6cb6`. The plan/publish privilege separation and provenance checks look solid. One question before approval (comment only, no formal verdict):

1. **Shallow-clone push to the bot fork (`.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`):** `--publish-plan` clones `sonic-net/sonic-bazel-registry` with `--depth=1` and pushes to `mssonicbld/sonic-bazel-registry`. If the fork lacks the shallow boundary commit, Git rejects the push with `shallow update not allowed`. Could `--publish-plan` use a full clone or unshallow before pushing, with a regression test?

Static source review plus local unit-test execution (54/54 passing) and local reproduction; no live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/218

N1 (`.github/registry-publishing.md:21` `native` vs `patched`) is already tracked in existing discussion (https://github.com/sonic-net/sonic-sairedis/pull/2276#discussion_r4940699980) and is intentionally not repeated here.
```
