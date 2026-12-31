# Historical drafts — inactive while existing target discussion awaits author response

**Workflow: Waiting Author Response.** R1 is already raised in [the existing target discussion](https://github.com/sonic-net/sonic-snmpagent/pull/419#discussion_r4940713443); an author response or correction is the next useful action. No duplicate target feedback or additional reviewer decision is needed for that concern. Optional N1–N3 remain nonblocking. Source recommendation and original split conclusions are unchanged. Earlier request-changes/question drafts below are historical and inactive while they duplicate that discussion.

## Draft: Request changes with comments

Reviewed at `f2545aaa87c704991d39db106ea7dd7b1b921c33`. The two-phase workflow privilege separation, pinned action SHAs, provenance verification, and unit test suite look solid. One blocking documentation/config mismatch remains unresolved at HEAD:

**Blocking (R1) — `.github/registry-publishing.md:21` contradicts `.github/scripts/registry-modules.json:7-15`:**
- `.github/registry-publishing.md:21` states that the adapter retains the reviewed `native` recipe and `amd64, arm64` validation.
- `.github/scripts/registry-modules.json:7-15` configures `"mode": "overlay"` (`overlay: ["MODULE.bazel"]`) and `"architectures": ["amd64"]` only.
- Consequence: maintainers relying on the doc will assume `native` packaging and `arm64` validation are enforced when they are not.
- Fix: update `.github/registry-publishing.md:21` to describe the configured `overlay` recipe and `amd64`-only validation (or update `registry-modules.json` if `arm64` validation is actually intended and supported).

Optional non-blocking nits:
- `.github/registry-publishing.md:3`: use exact workflow name `Bazel snmpagent` (matching `.github/workflows/bazel-registry.yml:9`) instead of `Bazel`.
- `.github/scripts/registry_test.py`: consider a small smoke test loading the checked-in `registry-modules.json` directly.

Static source review only (no live registry publication or Bazel build executed).
Full report: https://github.com/yxieca/sonic-review-reports/pull/198

## Draft: Comment as questions (no verdict)

Reviewed at `f2545aaa87c704991d39db106ea7dd7b1b921c33`. The workflow hardening and test coverage look strong; one question before approval:

- **Packaging mode & architecture coverage (R1):** `.github/registry-publishing.md:21` states the adapter retains the reviewed `native` recipe and `amd64, arm64` validation, whereas `.github/scripts/registry-modules.json:7-15` configures `"mode": "overlay"` (`MODULE.bazel`) and `"architectures": ["amd64"]` only. Should `.github/registry-publishing.md:21` be updated to match `overlay` + `amd64`-only, or is `arm64` validation intended?

Static source review only (no live registry publication or Bazel build executed).
Full report: https://github.com/yxieca/sonic-review-reports/pull/198
