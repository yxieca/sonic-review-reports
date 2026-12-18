## Draft: Request changes with comment

Reviewed at `ba65376a58542266b3563ba92a3438ef0d4f8073`. The two-phase `plan` (read-only) -> `publish` (write-token) separation, provenance validation, HTTPS-only download/redirect checks, safe in-memory archive reads, whole-tree bundle validation, single-module adapter enforcement, and unit tests (39/39) are solid; the earlier `inputs['dry-run']` and single-module-enforcement findings are resolved. One item should be fixed before merge:

1. **Missing `GH_TOKEN` secret fails the `publish` job instead of skipping cleanly** (`.github/workflows/bazel-registry.yml:83-116`): Once `plan` produces a candidate (`ready == 'true'`), `publish` invokes `publish_registry.py --publish-plan` unconditionally with `secrets.GH_TOKEN`. When `GH_TOKEN` is unset, `gh`/git auth fails with exit code 1 and repeats every 6 hours on schedule. Please guard the step before calling `publish_registry.py` (e.g., if `GH_TOKEN` is empty, emit a notice and `exit 0`) while keeping genuine auth errors fatal when configured and keeping read-only `plan` active.

Non-blocking suggestions:
- Fix `.github/registry-publishing.md:21` ("amd64, arm64 validation" should read "amd64 validation" — `registry-modules.json` only opts into `amd64`) and name the exact upstream workflow (`Native Bazel host services`, not `Bazel`) at line 3.
- Consider bounding decompressed tar-member reads in `registry_adapter.py:125-136` (defense-in-depth; archives are already provenance-verified).
- Add `timeout-minutes` to the `unit` job for consistency with `plan`/`publish`.

Static source review + local unit tests + live registry recipe cross-check only (no workflow execution or live publication run). Full report: https://github.com/yxieca/sonic-review-reports/pull/__REPORT_PR__

## Draft: Comment (no approval)

Reviewed at `ba65376a58542266b3563ba92a3438ef0d4f8073`. The two-phase `plan` -> `publish` design, provenance checks, HTTPS-only download/redirect handling, bundle validation, and unit tests (39/39) look well-structured, and the earlier Copilot findings were resolved. One concrete item to address:

1. In `.github/workflows/bazel-registry.yml:101-116`, if `secrets.GH_TOKEN` is not configured, the `publish` job will fail with exit 1 every 6 hours once a candidate is ready; checking for empty `GH_TOKEN` and exiting 0 with a notice avoids recurring failed scheduled runs.

Static source review + local unit tests + live registry recipe cross-check only. Full report: https://github.com/yxieca/sonic-review-reports/pull/__REPORT_PR__
