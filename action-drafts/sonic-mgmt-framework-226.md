# Action Draft — `sonic-net/sonic-mgmt-framework#226`

Target: https://github.com/sonic-net/sonic-mgmt-framework/pull/226 · Reviewed HEAD: `c15d11a8a72732b44292e9bc77a0af1c5b4ffa50` · Report: https://github.com/yxieca/sonic-review-reports/pull/219

Static source review plus local unit-test execution (54/54 passing) and local reproduction of R1; no live registry publication was run. If the target PR has changed since `c15d11a8a72732b44292e9bc77a0af1c5b4ffa50`, re-check before using.

## Option A — Request changes with comments

```
Reviewed at `c15d11a8a72732b44292e9bc77a0af1c5b4ffa50`. The two-phase plan/publish privilege separation, SHA-pinned Actions, upstream push-CI provenance checks, bounded HTTPS-only archive downloads, and alignment of `registry-modules.json` with `sonic-bazel-registry` (`patched` mode, `amd64`, 4 patches + 2 overlays) are well-engineered. One distinct blocking defect is proposed below; the other current blocker is already in target discussion:

**Blocking:**
- **Shallow (`--depth=1`) clone breaks cross-fork push in `--publish-plan` (R1)** — `.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`: `clone()` always clones `sonic-net/sonic-bazel-registry` `main` with `--depth=1`, and `--publish-plan` pushes the candidate branch to `mssonicbld/sonic-bazel-registry`. When the bot fork lags upstream `main`'s shallow boundary commit (expected because the workflow never syncs the fork's `main`), Git rejects even a brand-new branch push with `shallow update not allowed` (reproduced locally). Please use a full-history clone or unshallow in `--publish-plan` before pushing, and add a regression test covering a push to a lagging fork.

**Optional non-blocking nits:**
- `.github/scripts/registry_adapter.py:139-143, 197, 216-227`: `stamp_packaging_patch()` matches `b"+++ b/MODULE.bazel\n"` verbatim, silently skips if `module_version(text, MODULE) != previous`, and could pass `-c diff.noprefix=false -c diff.mnemonicPrefix=false` to `git diff`; `version_patch()` produces a corrupt diff if `MODULE.bazel` lacks a trailing newline (dormant in `patched` mode).
- `.github/scripts/publish_registry.py:63-65, 134, 205-207`: align `validate_candidate()`'s `presubmit["architectures"]` check with `recipe()`'s safe `.get()` + type check, guard `previous_filename` against explicit `null`, and avoid embedding the ephemeral temp path in `planner_command` inside the PR body.
- `.github/scripts/registry_test.py:58-91`: consider adding a multi-patch + overlay unit test matching the checked-in 4-patch/2-overlay `registry-modules.json`.

Static source review plus local unit-test execution (54/54 passing) and local reproduction of R1; no live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/219

R2 (`.github/registry-publishing.md:3, 21` `native` + `amd64, arm64` vs `patched` + `amd64`-only) remains tracked in existing discussion (https://github.com/sonic-net/sonic-mgmt-framework/pull/226#discussion_r4940838030) and is intentionally not repeated here; this is not acceptance of that unresolved concern.
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `c15d11a8a72732b44292e9bc77a0af1c5b4ffa50`. The plan/publish privilege separation and provenance checks look solid. One distinct question before approval (comment only, no formal verdict):

1. **Shallow-clone push to the bot fork (`.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`):** `--publish-plan` clones `sonic-net/sonic-bazel-registry` with `--depth=1` and pushes to `mssonicbld/sonic-bazel-registry`. If the fork lacks the shallow boundary commit, Git rejects the push with `shallow update not allowed`. Could `--publish-plan` use a full clone or unshallow before pushing, with a regression test?

Static source review plus local unit-test execution (54/54 passing) and local reproduction; no live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/219

R2 (`.github/registry-publishing.md:3, 21` `native` + `amd64, arm64` vs `patched` + `amd64`-only) remains tracked in existing discussion (https://github.com/sonic-net/sonic-mgmt-framework/pull/226#discussion_r4940838030) and is intentionally not repeated here; this is not acceptance of that unresolved concern.
```
