# Action Drafts: `sonic-net/sonic-utilities#5204`

- **Target PR:** https://github.com/sonic-net/sonic-utilities/pull/5204
- **Reviewed HEAD:** `46f6f05b2eb6e3ace6356cb685f1799a26ed2c8d`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/192
- **Action Page:** https://yxieca.github.io/sonic-review-reports/sonic-utilities-5204.html

## Draft: request-changes

Reviewed at `46f6f05b2eb6e3ace6356cb685f1799a26ed2c8d`. The two-phase `plan` (read-only) -> `publish` (write-token) separation, provenance validation, HTTPS-only download/redirect checks, safe in-memory archive reads, whole-tree bundle validation, and unit tests (54/54) are solid. Three items should be fixed before merge:

1. **Missing `GH_TOKEN` secret fails the `publish` job instead of skipping cleanly** (`.github/workflows/bazel-registry.yml:83-116`): Once `plan` produces a candidate (`ready == 'true'`), `publish` invokes `publish_registry.py --publish-plan` unconditionally with `secrets.GH_TOKEN`. When `GH_TOKEN` is unset, `gh`/git auth fails with exit code 1 and repeats every 6 hours on schedule. Please guard the step before calling `publish_registry.py` (e.g., if `GH_TOKEN` is empty, emit a notice and `exit 0`) while keeping genuine auth errors fatal when configured and keeping read-only `plan` active.

2. **Documentation contradicts configured workflow, adapter mode, and architectures** (`.github/registry-publishing.md:3,21`): Line 3 refers to upstream `Bazel` push CI instead of `Bazel wheels` (`.github/workflows/bazel-wheels.yml:1`, `.github/workflows/bazel-registry.yml:9`), and line 21 still claims the `native` recipe and `amd64, arm64 validation` whereas `.github/scripts/registry-modules.json:7-14` configures `"mode": "overlay"` and `["amd64"]` only. Already flagged by Copilot (`#discussion_r4940655466`).

3. **Unchanged single-quoted `version` falsely rejects as a metadata change** (`.github/scripts/registry_adapter.py:259-261`): `module_version(upstream, MODULE, module_version(original, MODULE)) == original` compares a double-quoted re-stamped literal against the original, so an identical `MODULE.bazel` using `version = '1.2'` would fail with "Module metadata changed". Already flagged by Copilot (`#discussion_r4940655413`); not exploitable at current HEAD (double-quoted), but please normalize both sides and add a regression test.

Non-blocking suggestions:
- Clarify that 6-hour reconciliation checks only the latest successful `master` push run (coalescing, not a backlog drain) and note how closed/rejected candidate PRs are handled; add `timeout-minutes` to the `unit` job.
- Guard `publication_body()`'s PR-template lookup against a symlinked template to avoid a late failure after the bot branch is pushed.

Static source review + local unit tests + live registry recipe cross-check only (no workflow execution or live publication run). Full report: https://github.com/yxieca/sonic-review-reports/pull/192

## Draft: comment

Reviewed at `46f6f05b2eb6e3ace6356cb685f1799a26ed2c8d`. The two-phase `plan` -> `publish` design, provenance checks, HTTPS-only download/redirect handling, bundle validation, and unit tests (54/54) look well-structured. Three concrete items to address:

1. In `.github/workflows/bazel-registry.yml:101-116`, if `secrets.GH_TOKEN` is not configured, the `publish` job will fail with exit 1 every 6 hours once a candidate is ready; checking for empty `GH_TOKEN` and exiting 0 with a notice avoids recurring failed scheduled runs.
2. In `.github/registry-publishing.md:3,21`, please update `Bazel` -> `Bazel wheels` and `native`/`amd64, arm64` -> `overlay`/`amd64` to match `registry-modules.json`.
3. In `.github/scripts/registry_adapter.py:259-261`, the `MODULE.bazel` version-metadata comparison normalizes only one side through `json.dumps`-style quoting; a single-quoted (but otherwise unchanged) version literal would currently fail closed. Please normalize both sides before comparing.

Static source review + local unit tests + live registry recipe cross-check only. Full report: https://github.com/yxieca/sonic-review-reports/pull/192
