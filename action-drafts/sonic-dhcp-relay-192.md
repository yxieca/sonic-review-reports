## Draft: Request changes with comments

Reviewed at `015348bc9b4f03eafbb9774b19403cf8a90e4e7b`. One distinct concern remains for this feedback; the documentation mismatch and public-registry token question already have target discussions and are not repeated.

- **Reject truncated archive downloads before hashing into `source.json` (R1)** — `.github/scripts/registry_common.py:94-123`, `.github/scripts/publish_registry.py:122`, `.github/scripts/registry_adapter.py:127`: `download_archive()` reads chunks until `b""` without validating an advertised `Content-Length` header or verifying complete gzip decompression (CRC32/ISIZE trailer), and its retry loop does not catch `http.client.HTTPException` / premature EOFs. For a new upstream commit (where `source` has no expected `integrity`), a truncated download can pass `tarfile.open(..., mode="r:gz")` and publish a mismatched SHA-256 into `source.json`, breaking Bazel consumers and blocking subsequent registry PRs until manually closed. Please validate `Content-Length` when present, verify full gzip stream completion before returning, retry premature EOFs / `http.client.HTTPException`, and add unit tests in `registry_test.py`.

Static source review only; no tests, builds or live publication were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/204

## Draft: Comment as questions (no verdict)

Reviewed at `015348bc9b4f03eafbb9774b19403cf8a90e4e7b`. **Truncated archive download handling (`.github/scripts/registry_common.py:94-123`, `.github/scripts/publish_registry.py:122`, `.github/scripts/registry_adapter.py:127`):** For new commits without a pre-known integrity, chunked reads may reach an early EOF without validating Content-Length or the complete gzip trailer; http.client.HTTPException is not in the retry loop. Could we validate advertised lengths and complete gzip decompression and retry premature EOFs before recording source.json integrity, with regression cases for truncated bodies and trailers? A partial archive can otherwise receive a digest that differs from the later complete archive fetched by Bazel.

The documentation/config mismatch already has its own target discussion and is not repeated here. Static source review only; no tests, builds or live publication were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/204

<details><summary>Superseded original drafts — history only, do not submit</summary>

## Draft: Request changes with comments

Reviewed at `015348bc9b4f03eafbb9774b19403cf8a90e4e7b`. Overall the two-phase Bazel registry publication workflow (`.github/workflows/bazel-registry.yml`) and Python automation scripts are well-structured with strong privilege separation and provenance checks. Two blocking issues remain open before merge:

**Blocking:**
- **Reject truncated archive downloads before hashing into `source.json` (R1)** — `.github/scripts/registry_common.py:94-123`, `.github/scripts/publish_registry.py:122`, `.github/scripts/registry_adapter.py:127`: `download_archive()` reads chunks until `b""` without validating an advertised `Content-Length` header or verifying complete gzip decompression (CRC32/ISIZE trailer), and its retry loop does not catch `http.client.HTTPException` / premature EOFs. For a new upstream commit (where `source` has no expected `integrity`), a truncated download can pass `tarfile.open(..., mode="r:gz")` and publish a mismatched SHA-256 into `source.json`, breaking Bazel consumers and blocking subsequent registry PRs until manually closed. Please validate `Content-Length` when present, verify full gzip stream completion before returning, retry premature EOFs / `http.client.HTTPException`, and add unit tests in `registry_test.py`.
- **Align `.github/registry-publishing.md` with actual `overlay` mode, `amd64`-only architectures, and workflow name (R2)** — `.github/registry-publishing.md:3,21` vs `.github/scripts/registry-modules.json:7-15` and `.github/workflows/bazel.yml:1`: the doc states `"The adapter retains the reviewed native recipe, existing integration tests, and amd64, arm64 validation"` and references `` `Bazel` push CI ``, whereas the actual config uses `"mode": "overlay"`, `"architectures": ["amd64"]`, and workflow `"Bazel AMD64 source"` (also noted in `discussion_r4939711748`). Please update `.github/registry-publishing.md` so maintainers have accurate expectations.

**Optional non-blocking nits / questions:**
- `.github/workflows/bazel-registry.yml:59`, `.github/scripts/publish_registry.py:55-63`: please confirm `gh pr list --repo sonic-net/sonic-bazel-registry` succeeds in `plan` with repo-scoped `github.token` on a live Actions dry-run.
- `.github/scripts/registry_test.py:61-69,85-91`: consider adding a smoke test exercising the committed `overlay` + `amd64` `registry-modules.json` without patching `CONFIG`.
- `.github/scripts/registry_adapter.py:179-199`: consider slicing `text.encode()` consistently in `stamp_references()` (matching `module_version()`).
- `.github/scripts/publish_registry.py:150`, `.github/workflows/bazel-registry.yml:26-33`: consider avoiding ephemeral temp paths in `planner_command` and adding `timeout-minutes` on `unit`.

Static source review only (no live registry publication or Bazel build executed).
Full report: https://github.com/yxieca/sonic-review-reports/pull/204

## Draft: Comment as questions (no verdict)

Reviewed at `015348bc9b4f03eafbb9774b19403cf8a90e4e7b`. The workflow separation and safeguards look very solid. A few questions before approval:

1. **Truncated archive download handling (`.github/scripts/registry_common.py:94-123`):** For new commits without a pre-known `integrity`, `download_archive()` currently exits on `b""` without checking `Content-Length` or verifying the trailing gzip CRC32/ISIZE footer, and does not retry `http.client.HTTPException`. Could we check `Content-Length` (when present) and drain the gzip stream to EOF before computing `source.json` `integrity` so a transient EOF cannot publish a mismatched digest?
2. **Documentation vs config mismatch (`.github/registry-publishing.md:3,21`):** The doc mentions `native` packaging, `amd64, arm64` validation, and `Bazel` push CI, while `registry-modules.json` configures `overlay`, `amd64` only, and `Bazel AMD64 source`. Can we update the doc to match?
3. **Cross-repo `github.token` in `plan` (`.github/workflows/bazel-registry.yml:59`):** Have we verified `gh pr list --repo sonic-net/sonic-bazel-registry` succeeds in Actions with repo-scoped `github.token`?

Static source review only.
Full report: https://github.com/yxieca/sonic-review-reports/pull/204

</details>
