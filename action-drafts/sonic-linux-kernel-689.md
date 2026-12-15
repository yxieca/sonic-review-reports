# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-linux-kernel/pull/689
Reviewed HEAD: `82fcc4f74e4ce8c777ab8a143203ac31f11a4de7`
Report: https://github.com/yxieca/sonic-review-reports/pull/153
Updated: 2026-12-15

## Approve (`#approve`)

```markdown
Reviewed at `82fcc4f7` (static source review; CI `unit` and kernel checks green).

LGTM — the publication workflow is well-structured and fail-closed: PR-triggered publication is excluded, exact-commit push CI provenance is verified, overlay compatibility and integrity hashes are checked, and both earlier Copilot findings (full-tree comparison before reusing an existing bot branch, and paginated PR file listing with rename/count validation) are resolved and covered in `registry_test.py`.

A few non-blocking notes / follow-ups:
- **Trust boundary (`.github/workflows/bazel-registry.yml:57`, `publish_registry.py:122-125`):** `publish_registry.py` runs the planner cloned from `sonic-bazel-registry` `main` while inheriting `GH_TOKEN` (including during `--dry-run`); note that workflow `permissions: read` bounds `GITHUB_TOKEN`, not `GH_TOKEN`. Keeping `GH_TOKEN` minimally scoped (and optionally stripping it from the planner subprocess env) is good defense-in-depth.
- **Retry after baseline advance (`publish_registry.py:132-139`):** If push succeeds, PR creation fails, and registry `main` advances before the next run, retry fails closed on the full-tree mismatch and requires deleting the stale bot branch. Safe as-is, worth noting operationally.
- **Minor cleanups:** `(item.get(field) or "").startswith(...)` for null-safe `previous_filename` (`publish_registry.py:65-66`), normalizing the ephemeral `/tmp/registry-plan-...` path in the generated PR body, and scoping version replacement (`kernel_registry.py:129-131`) to `MODULE.bazel` files if non-text overlays are ever added.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/153
```

## Comment as questions without a verdict (`#questions`)

```markdown
Reviewed at `82fcc4f7` (static source review; CI green). No blocking defects found — both earlier Copilot findings look cleanly resolved. A couple of non-blocking questions:

1. **Planner subprocess env (`publish_registry.py:122-125`):** Does the `sonic-bazel-registry` planner need `GH_TOKEN` in its environment, or can we strip `GH_TOKEN` when invoking the planner subprocess so only `publish_registry.py` holds the cross-repo credential?
2. **Dry-run verification:** Since `publish` is skipped on PRs, is the plan to run a manual `workflow_dispatch` with `dry-run: true` immediately after merge to validate live planner compatibility and `GH_TOKEN` scope?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/153
```
