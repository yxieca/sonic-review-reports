## Draft: Request changes with comments

Reviewed at `c674870d9c9a2b3273fa09e528984c289634fa21`. Overall the two-phase Bazel registry publication workflow (`.github/workflows/bazel-registry.yml`) and Python automation scripts are well-structured with strong privilege separation, `.sonic.N` version handling, and provenance checks. Two blocking items remain before merge:

**Blocking:**
- **Reject truncated archive downloads before hashing into `source.json` (R1)** — `.github/scripts/registry_common.py:94-123`, `.github/scripts/publish_registry.py:122`, `.github/scripts/registry_adapter.py:127`: `download_archive()` reads chunks until `b""` without validating an advertised `Content-Length` header or verifying complete gzip decompression (CRC32/ISIZE trailer), and its retry loop does not catch `http.client.HTTPException` / premature EOFs. For a new upstream commit (where `source` has no expected `integrity`), a truncated download can pass `tarfile.open(..., mode="r:gz")` and publish a mismatched SHA-256 into `source.json`, breaking Bazel consumers and blocking subsequent registry PRs until manually closed. Please validate `Content-Length` when present, verify full gzip stream completion before returning, retry premature EOFs / `http.client.HTTPException`, and add unit tests in `registry_test.py`.
- **Align `.github/registry-publishing.md` with actual `Bazel WPA` workflow and `amd64`-only validation (R2)** — `.github/registry-publishing.md:3,21` vs `.github/scripts/registry-modules.json:7-9` and `.github/workflows/bazel-registry.yml:9`: the doc claims `amd64, arm64 validation` and workflow `Bazel`, whereas the actual config and workflow gate on `amd64`-only validation and workflow `Bazel WPA`. Please update `.github/registry-publishing.md` to match.

**Optional non-blocking nits:**
- `.github/scripts/registry_test.py:55-92`: consider adding a contract test exercising the committed `registry-modules.json` without patching `CONFIG`.
- `.github/scripts/registry_adapter.py:25`: `PATCH = "0001-module-version.patch"` is only used by tests and differs from the real configured patch `"0001-stamp-registry-module-version.patch"`; consider moving it into `registry_test.py`.
- `.github/workflows/bazel-registry.yml:26-34`: consider adding `timeout-minutes: 10` to the `unit` job for consistency.

Static source review only; no tests, builds, or live publication were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/208

## Draft: Comment as questions (no verdict)

Reviewed at `c674870d9c9a2b3273fa09e528984c289634fa21`. The workflow separation and safeguards look solid. Two questions before approval:

1. **Truncated archive download handling (`.github/scripts/registry_common.py:94-123`):** For new commits without a pre-known `integrity`, `download_archive()` currently exits on `b""` without checking `Content-Length` or verifying the trailing gzip CRC32/ISIZE footer, and does not retry `http.client.HTTPException`. Could we check `Content-Length` (when present), verify complete gzip decompression, and retry premature EOFs before computing `source.json` `integrity`?
2. **Documentation vs config mismatch (`.github/registry-publishing.md:3,21`):** The doc mentions `amd64, arm64 validation` and workflow `Bazel`, while `registry-modules.json` and `bazel-registry.yml` configure `amd64`-only validation and workflow `Bazel WPA`. Can we update `.github/registry-publishing.md` to match?

Static source review only; no tests, builds, or live publication were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/208
