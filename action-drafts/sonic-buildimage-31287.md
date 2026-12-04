# Archived source review — target MERGED

<!-- terminal-archive-report98-20261204 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31287 · Report: https://github.com/yxieca/sonic-review-reports/pull/98

The target merged at `2026-12-03T21:23:00Z` with merge commit `e51467d1f6dc85fc263274312c7fd0f8f802e4da` and terminal target HEAD `8650b1e1c6c9ba453ba683febd35c0eedf48e249`. No assistant-submitted target approval is established by the retained provenance receipts. Merged Without Our Approval records that receipt fact, not that the report was ignored. No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 / N2 / N3 | Published nonblocking nits/notes retained as historical optional follow-ups; target merge does not demonstrate they were addressed. |
| Coverage | Published configured static independent source-panel evidence and all source/test limitations retained; no new native validation or full panel was run by this monitor. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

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
