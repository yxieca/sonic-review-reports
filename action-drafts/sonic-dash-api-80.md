# Historical drafts — inactive while existing target discussion awaits author response

**Workflow: Waiting Author Response.** R1 is already raised in [the existing target discussion](https://github.com/sonic-net/sonic-dash-api/pull/80#discussion_r4939620351); an author response or correction is the next useful action. No duplicate target feedback or additional reviewer decision is needed for that concern. Optional N1–N4 remain nonblocking. Source recommendation and original split conclusions are unchanged. Earlier request-changes/question drafts below are historical and inactive while they duplicate that discussion.

## Draft: Request changes with comments

Reviewed at `d4815d50bd8bdcbe8fbe825f0494c48d7eb38d64`. Overall the two-phase Bazel registry publication workflow (`.github/workflows/bazel-registry.yml`) and Python automation scripts are well-structured with strong privilege separation and provenance checks. One blocking issue remains open before merge:

**Blocking:**
- **Reject truncated archive downloads before hashing into `source.json` (R1)** — `.github/scripts/registry_common.py:94-123`, `.github/scripts/publish_registry.py:122`, `.github/scripts/registry_adapter.py:125-136,298-299`: `download_archive()` reads chunks until `b""` without validating an advertised `Content-Length` header or verifying complete gzip decompression (CRC32/ISIZE trailer), and its retry loop does not catch `http.client.HTTPException` / premature EOFs. For a new upstream commit (where `source` has no expected `integrity`), a truncated download can pass `tarfile.open(..., mode="r:gz")` and publish a mismatched SHA-256 into `source.json`, breaking Bazel consumers and blocking subsequent registry PRs until manually closed. Please validate `Content-Length` when present, verify full gzip stream completion before returning, retry premature EOFs / `http.client.HTTPException`, and add unit tests in `registry_test.py`.

**Optional non-blocking nits / questions:**
- `.github/scripts/registry-modules.json:11`: please confirm `"legacy_repository": "securely1g/sonic-dash-api"` matches the prior reviewed registry recipe.
- `.github/scripts/registry_test.py:85-92,267-279`: consider adding a DASH-specific recipe fixture and a smoke test loading the committed `registry-modules.json`.
- `.github/scripts/publish_registry.py:131-133,149`: consider avoiding the ephemeral `/tmp/registry-plan-.../plan.json` path in `planner_command`.
- `.github/workflows/bazel-registry.yml:26-33`: consider adding `timeout-minutes` to the `unit` job.

Static source review only (no live registry publication or Bazel build executed).
Full report: https://github.com/yxieca/sonic-review-reports/pull/202

## Draft: Comment as questions (no verdict)

Reviewed at `d4815d50bd8bdcbe8fbe825f0494c48d7eb38d64`. The workflow separation and safeguards look very solid. A couple of questions before approval:

1. **Truncated archive download handling (`.github/scripts/registry_common.py:94-123`):** For new commits without a pre-known `integrity`, `download_archive()` currently exits on `b""` without checking `Content-Length` or verifying the trailing gzip CRC32/ISIZE footer, and does not retry `http.client.HTTPException`. Could we check `Content-Length` (when present) and drain the gzip stream to EOF before computing `source.json` `integrity` so a transient EOF cannot publish a mismatched digest?
2. **Legacy repository provenance (`.github/scripts/registry-modules.json:11`):** Can you confirm `"legacy_repository": "securely1g/sonic-dash-api"` matches the prior reviewed registry recipe?

Static source review only.
Full report: https://github.com/yxieca/sonic-review-reports/pull/202
