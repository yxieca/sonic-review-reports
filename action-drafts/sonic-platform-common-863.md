## Draft: Request changes with comment

Reviewed at `4b4b852eeaaf330a57c69f54d159acf5667d7340`. The two-phase `plan` (read-only) -> `publish` (write-token) separation, provenance validation, HTTPS-only download/redirect checks, safe in-memory archive reads, whole-tree bundle validation, single-module adapter enforcement, and unit tests (54/54) are solid; all 4 Copilot findings from the first commit were resolved. One item should be fixed before merge:

1. **Missing `GH_TOKEN` secret fails the `publish` job instead of skipping cleanly** (`.github/workflows/bazel-registry.yml:83-116`): Once `plan` produces a candidate (`ready == 'true'`), `publish` invokes `publish_registry.py --publish-plan` unconditionally with `secrets.GH_TOKEN`. When `GH_TOKEN` is unset, `gh`/git auth fails with exit code 1 and repeats every 6 hours on schedule. Please guard the step before calling `publish_registry.py` (e.g., if `GH_TOKEN` is empty, emit a notice and `exit 0`) while keeping genuine auth errors fatal when configured and keeping read-only `plan` active.

Non-blocking suggestions:
- Name the exact upstream workflow (`Bazel platform-common`) in `.github/registry-publishing.md:3` and clarify that 6-hour reconciliation checks only the latest successful `master` push run, not a backlog drain.
- Add `timeout-minutes` to the `unit` job for consistency with `plan`/`publish`.
- Consider normalizing both sides of the `MODULE.bazel` version comparison in `registry_adapter.py` in case upstream ever uses single-quoted version literals (currently double-quoted, so latent).

Static source review + local unit tests + live registry recipe cross-check only (no workflow execution or live publication run). Full report: https://github.com/yxieca/sonic-review-reports/pull/191

## Draft: Comment (no approval)

Reviewed at `4b4b852eeaaf330a57c69f54d159acf5667d7340`. The two-phase `plan` -> `publish` design, provenance checks, HTTPS-only download/redirect handling, bundle validation, and unit tests (54/54) look well-structured, and all 4 prior Copilot findings were resolved. One concrete item to address:

1. In `.github/workflows/bazel-registry.yml:101-116`, if `secrets.GH_TOKEN` is not configured, the `publish` job will fail with exit 1 every 6 hours once a candidate is ready; checking for empty `GH_TOKEN` and exiting 0 with a notice avoids recurring failed scheduled runs.

Static source review + local unit tests + live registry recipe cross-check only. Full report: https://github.com/yxieca/sonic-review-reports/pull/191
