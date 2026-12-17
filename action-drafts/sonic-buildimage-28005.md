<!-- monitor177-coverage-20261217-0930 -->
## Current coverage qualification — 2026-12-17 UTC

Target: https://github.com/sonic-net/sonic-buildimage/pull/28005 · Report: https://github.com/yxieca/sonic-review-reports/pull/177  
HEAD `54eb0632ba9dc93e784665280ce4ec19c122cef1` · BASE `ad5af67060b35d460f45541f1e7159f22676a7d9`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The original report, stable issue IDs, source assessment and discussion are preserved below. Its full-panel completion claim is qualified by supported retained evidence, not replaced by a coordinator-only review.

Both original general finals are masked in supported sanitized exports and their text is explicitly truncated in supported session history. The separate SME final is complete in the supported export. Scheduler success and partial conclusions therefore do not establish complete retained general-final coverage. Original R1–R5 and N1–N5 and coordinator reasoning are preserved as historical source assessment. In particular, R1 merge conflicts, CI and DCO state are readiness observations, not proof of an introduced source regression; overlap with current master does not itself prove the proposed merge would overwrite upstream changes. No missing sign-off or future rebase regression is newly established by this coverage audit.

Fresh supported sanitized exports match all three original completed run/session receipts; live configuration verifies disabled read/list-only tool restrictions. All 143 distinct tool calls have paired results and no tools other than read/list were used. Malformed calls, if any, are excluded from qualified source-read evidence; no orchestration or peer-findings read is inferred. Sanitized tool-result masking is separately disclosed and is not, by itself, the reason for this hold. Missing complete finals and source-read qualification must not be inferred from raw-store collection flags, capped summaries, manifest claims or another role's conclusion.

The original source/completion owner and disabled jobs are retained for missing-only recovery. No completed-role rerun, unrestricted replacement panel or new source review was launched. No finding is accepted, withdrawn or upgraded by this evidence qualification. Historical drafts are inactive and the named page serves status only. No target comment, review, approval, merge, CI retry, build or native test was performed.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-28005.html). Earlier source reasoning and issue history remain below.

## Inactive historical drafts

<details><summary>Historical text — do not submit</summary>

# Action Drafts: sonic-net/sonic-buildimage#28005

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/28005
- **Reviewed HEAD:** `54eb0632ba9dc93e784665280ce4ec19c122cef1`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/177

## Request changes with comments (`#request-changes`)

```markdown
Reviewed at `54eb0632ba9dc93e784665280ce4ec19c122cef1`. Several blocking merge, dependency, and Bazel-target issues need to be addressed before merge:

### Must-fix items
1. **Merge conflicts, staleness against `master`, and failing DCO / CI gates:**
   - The PR is currently `CONFLICTING`/`DIRTY` (`ms_conflict` failed), and 59 of the 99 changed files already exist on `origin/master`. Head commit `54eb0632ba` is also missing a `Signed-off-by:` trailer (`DCO` is `ACTION_REQUIRED`), and all 7 Azure Pipelines checks are `ACTION_REQUIRED`.
   - **Fix:** Rebase onto current `origin/master` retaining only the unmerged delta, add `Signed-off-by:`, and run CI green.
2. **Personal fork URL and unmerged dependency for `src/sonic-swss-common` (`.gitmodules:1-4`, `src/sonic-sysmgr/MODULE.bazel:13`):**
   - `.gitmodules:4` redirects `src/sonic-swss-common` to `https://github.com/blorente/sonic-swss-common` and `src/sonic-sysmgr/MODULE.bazel:13` pins a commit from that fork; the PR checklist item for `sonic-net/sonic-swss-common#1215` is still unchecked. This affects ordinary Make builds as well as Bazel builds.
   - **Fix:** Merge `sonic-swss-common#1215`, restore `.gitmodules:4` to `https://github.com/sonic-net/sonic-swss-common`, and pin the merged upstream commit.
3. **Wrong relative path depth (`../../..`) in `submodule-config.bazelrc` (`tools/bazel/registry/submodule_config_test.py:22-25`, `tools/bazel/submodule-config.bazelrc:29-44`):**
   - Submodules under `src/` are 2 levels below the repo root, but `OVERRIDE_MODULE_DOTS = "../../.."` generates `%workspace%/../../../src/<mod>` (one level above the repo root), breaking `--config=unpinned-*` inside `src/*` submodules.
   - **Fix:** Change `OVERRIDE_MODULE_DOTS = "../.."` and regenerate `tools/bazel/submodule-config.bazelrc`.
4. **`docker-sysmgr-dbg` overrides `entrypoint` to `/usr/bin/bash` (`dockers/docker-sysmgr/BUILD.bazel:96-108`):**
   - Previously flagged in review comments (`Bojun-Feng`) and still unresolved: setting `entrypoint = ["/usr/bin/bash"]` on line 99 causes noninteractive container startup to exit instead of running `/usr/local/bin/supervisord`.
   - **Fix:** Remove `entrypoint = ["/usr/bin/bash"]` so `docker-sysmgr-dbg` inherits `supervisord` from `:docker-sysmgr`.
5. **Hardcoded `amd64` / `x86_64-linux-gnu` paths conflict with `--config=aarch64` (`src/sonic-sysmgr/MODULE.bazel:32-38`, `src/sonic-sysmgr/BUILD.bazel:7-20`, `src/libnl3/libnl3.BUILD:570-610`):**
   - `src/sonic-sysmgr/MODULE.bazel:37` unconditionally fetches `libdbus-c++-bin_0.9.0-11_amd64.deb` and packaging hardcodes `usr/lib/x86_64-linux-gnu`.
   - **Fix:** Constrain these experimental targets to `amd64` or select tool/multiarch paths by architecture.

### Non-blocking nits
- `tools/bazel/registry/publish_to_remote_registry.py:249`: `e.code`/`e.reason` references an undefined `e` (should be `response.status_code`/`response.reason`).
- `Makefile.work:726` / `slave.mk:478`: Verify `SONIC_BAZEL_CACHE_SOURCE` vs `SONIC_BAZEL_USER_CACHE_SOURCE` against current `master` during rebase.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/177
```

## Comment as questions, no verdict (`#questions`)

```markdown
Reviewed at `54eb0632ba9dc93e784665280ce4ec19c122cef1`. Before moving forward, could you clarify/update a few items?

1. **Rebase & CI status:** This PR is currently `CONFLICTING`/`DIRTY` with 59/99 files already on `origin/master`, `DCO` is failing on `54eb0632ba`, and Azure CI checks are `ACTION_REQUIRED`. Are we planning to rebase this PR to the remaining unmerged delta or supersede it with smaller PRs?
2. **`src/sonic-swss-common` fork pointer (`.gitmodules:1-4`, `src/sonic-sysmgr/MODULE.bazel:13`):** `.gitmodules` still points to `https://github.com/blorente/sonic-swss-common` pending `sonic-swss-common#1215`. Will that be restored to `sonic-net/sonic-swss-common` before merge?
3. **`tools/bazel/registry/submodule_config_test.py:25` (`OVERRIDE_MODULE_DOTS = "../../.."`):** Since `src/*` submodules are 2 levels below the repo root, shouldn't this be `"../.."` so `%workspace%/../../src/<mod>` resolves inside the repo?
4. **`dockers/docker-sysmgr/BUILD.bazel:99`:** Should `entrypoint = ["/usr/bin/bash"]` be removed from `docker-sysmgr-dbg` so it inherits `/usr/local/bin/supervisord` from `:docker-sysmgr`?
5. **ARM64 compatibility (`src/sonic-sysmgr/MODULE.bazel:37`, `src/sonic-sysmgr/BUILD.bazel:9,16-19`):** Should these targets be explicitly constrained to `amd64` while `libdbus-c++-bin` and `usr/lib/x86_64-linux-gnu` remain hardcoded?

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/177
```

</details>
