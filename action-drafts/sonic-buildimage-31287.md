# Action Drafts — sonic-buildimage #31287

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31287
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/98
- **Reviewed HEAD:** `8650b1e1c6c9ba453ba683febd35c0eedf48e249`
- **Source Recommendation:** APPROVE (0 blocking findings; 3 minor non-blocking nits N1–N3)

---

## Approve with comment (`#approve`)

```markdown
Source review of `8650b1e1c6c9` looks good — approving.

- Cleanly migrates Bazel registry, archive, and mirror resolution off the personal staging fork to official `sonic-net` / upstream sources, with defense-in-depth blocking in `tools/bazel/debian_mirrors.cfg` and `tools/bazel/ci/check_registry_sources.py`.
- Restores automatic Bazel CI while keeping the native Bazel VS installer on `workflow_dispatch`, isolates concurrent VS kernel handoff checks, and aligns Make/Bazel inputs (`rules/docker-gnmi-watchdog.mk`, `src/socat/Makefile`, `PyYAML==6.0.4`) without regressing Make builds.

Optional non-blocking follow-ups (no action required to merge):
1. `.github/workflows/bazel-registry-sources.yml:5-19`: consider adding `tools/bazel/debian_mirrors.cfg` (and `tools/bazel/ci/libteam_draft_bazel.sh`) to `on.pull_request.paths` so mirror/block-policy-only edits also trigger the provenance check.
2. `tools/bazel/ci/check_registry_sources.py:56`: `value.lower().startswith(...)` avoids skipping uppercase URL schemes before `urlsplit()`.
3. `.github/workflows/bazel-registry-sources.yml:38`: if tracking `sonic-net/sonic-bazel-registry` at `ref: main` is intentional for live policy updates, a brief comment (or pinning a commit SHA for reproducibility) is helpful.

*(Static source review only; no local Bazel/Make builds executed. Full review notes: https://github.com/yxieca/sonic-review-reports/pull/98)*
```

---

## Comment without approval (`#comment`)

```markdown
Completed a static source review of `8650b1e1c6c9` — no blocking issues found. A few minor non-blocking suggestions:

1. **Path filter coverage (`.github/workflows/bazel-registry-sources.yml:5-19`):** The workflow runs `tools/bazel/ci/source_mirrors.py`, which prepends `tools/bazel/debian_mirrors.cfg` (including the new fork-blocking rewrite rules), but `on.pull_request.paths` does not list `tools/bazel/debian_mirrors.cfg` (or `tools/bazel/ci/libteam_draft_bazel.sh`). Adding it ensures mirror/block-policy-only edits also trigger the provenance workflow.
2. **Case-insensitive URL scheme check (`tools/bazel/ci/check_registry_sources.py:56`):** `value.startswith(("https://", "http://", "git://", "ssh://"))` is case-sensitive, whereas `urlsplit()` normalizes schemes to lowercase. Switching to `value.lower().startswith(...)` closes uppercase-scheme edge cases.
3. **Policy checkout ref (`.github/workflows/bazel-registry-sources.yml:38`):** Checking out `sonic-net/sonic-bazel-registry` at `ref: main` means re-running the same commit later can run different policy code. If live tracking is intentional, a short comment (or pinning a reviewed SHA) would make that explicit.

*(Static source review only; no local Bazel/Make builds executed. Full review notes: https://github.com/yxieca/sonic-review-reports/pull/98)*
```
