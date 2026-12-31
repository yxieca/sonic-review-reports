## Draft: Request changes with comment

Reviewed at `19ab78741c6313cecc26c7e72cff63944e2ee8a3`. The two-phase `plan` (read-only) -> `publish` (write-token) separation, provenance validation, HTTPS-only download/redirect checks, safe in-memory archive reads, whole-tree bundle validation, and unit tests (54/54) are solid. Two items should be fixed before merge:

1. **Missing `GH_TOKEN` secret fails the `publish` job instead of skipping cleanly** (`.github/workflows/bazel-registry.yml:83-116`): Once `plan` produces a candidate (`ready == 'true'`), `publish` invokes `publish_registry.py --publish-plan` unconditionally with `secrets.GH_TOKEN`. When `GH_TOKEN` is unset, `gh`/git auth fails with exit code 1 and repeats every 6 hours on schedule. Please guard the step before calling `publish_registry.py` (e.g., if `GH_TOKEN` is empty, emit a notice and `exit 0`) while keeping genuine auth errors fatal when configured and keeping read-only `plan` active.

2. **Documentation contradicts configured workflow name and architectures** (`.github/registry-publishing.md:3,21`): Line 3 refers to upstream `Bazel` push CI instead of `Bazel dbsyncd` (`.github/workflows/bazel.yml:1`, `.github/workflows/bazel-registry.yml:9`), and line 21 still claims `amd64, arm64 validation` whereas `.github/scripts/registry-modules.json:8` configures `["amd64"]` only.

Non-blocking suggestions:
- Clarify in `.github/registry-publishing.md` that 6-hour reconciliation checks only the latest successful `master` push run (`per_page=1`) and document how maintainers suppress an unwanted candidate PR.
- Consider adding a unit test that loads the checked-in `.github/scripts/registry-modules.json` directly and adding `timeout-minutes` to the `unit` job.

Static source review + local unit tests only (no workflow execution or live publication run). Full report: https://github.com/yxieca/sonic-review-reports/pull/189

## Draft: Comment (no approval)

Reviewed at `19ab78741c6313cecc26c7e72cff63944e2ee8a3`. The two-phase `plan` -> `publish` design, provenance checks, HTTPS-only download/redirect handling, bundle validation, and unit tests (54/54) look well-structured. Two concrete items to address:

1. In `.github/workflows/bazel-registry.yml:101-116`, if `secrets.GH_TOKEN` is not configured, the `publish` job will fail with exit 1 every 6 hours once a candidate is ready; checking for empty `GH_TOKEN` and exiting 0 with a notice avoids recurring failed scheduled runs.
2. In `.github/registry-publishing.md:3,21`, please update `Bazel` -> `Bazel dbsyncd` and `amd64, arm64` -> `amd64` to match `bazel.yml` and `registry-modules.json`.

Static source review + local unit tests only. Full report: https://github.com/yxieca/sonic-review-reports/pull/189
