# Action Drafts: sonic-net/SONiC#2714

- **Target PR:** https://github.com/sonic-net/SONiC/pull/2714
- **Reviewed HEAD:** `06606441ab7af855db408cd6ecbf6f05966bbde1`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/167

## Comment without approval (`#comment`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `06606441ab7af855db408cd6ecbf6f05966bbde1`.

This is a thorough, internally consistent HLD unifying Make/Bazel dependency locks across Python (uv), Rust (per-repo Cargo.lock), Go (go.sum, done), and Debian/FIPS. Found no blocking defects. A few clarifications worth folding in before/while this rolls out:

1. The Rust same-commit check (section 7.3 / 13.1) only specifies comparing the git revision in `Cargo.lock` against the Bazel module commit, but `sonic-buildimage` consumes `sonic-swss-common` **by path** from its submodule (section 7.3), which has no such lock revision. Worth spelling out how the same-commit invariant (REQ-7) is checked for that path-dependency case.
2. Section 7.5 says the Debian check "exempts FIPS builds," while F1 only compares FIPS-specific packages against `rules/sonic-fips.mk`. Suggest clarifying that only FIPS replacement packages are exempted from the ordinary Debian check, not the whole FIPS image, so ordinary packages in FIPS images stay covered.
3. Minor: the `grpcio==1.71.0` example (section 7.2) and the update-table row (section 7.6) could be updated to reflect the post-P8 split between the runtime lock (`grpcio` 1.85.4) and the separate gNOI generator lock (`grpcio-tools` 1.71.0).
4. Minor: rollout table row P9a's "Can merge alongside: P9" contradicts P9's "Merge after: P9a" (and the Mermaid arrow `P9a --> P9`).

None of these are blocking — just tightening the verification contract and table consistency. Full report has 2 more small nits (armhf coverage in the universal-lock test row, and a brief note on whether the Python lock check queries PyPI).

Static source review only (no implementation execution performed; this is a documentation-only HLD PR). Full report: https://github.com/yxieca/sonic-review-reports/pull/167
```

## Approve with comment (`#approve`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `06606441ab7af855db408cd6ecbf6f05966bbde1`.

LGTM -- approving. This HLD for unifying Make/Bazel dependency locks (Python via uv, Rust via per-repo Cargo.lock, Go already done, Debian/FIPS via split image/toolchain APT locks) is concrete and well-reasoned, with a clear incremental, independently-mergeable rollout plan and prior review feedback already incorporated into revision 0.2. No blocking findings.

A few non-blocking clarifications for a future revision (not blocking approval): the Rust same-commit check doesn't explicitly cover the path-dependency case `sonic-buildimage` uses to consume `sonic-swss-common`; the Debian check's "exempts FIPS builds" wording is broader than F1's actual FIPS-package-only comparison; and a couple of rollout-table/example cross-references (grpcio example, P9a's "merge alongside") could be tightened. Full report has the details.

Static source review only (no implementation execution performed; this is a documentation-only HLD PR). Full report: https://github.com/yxieca/sonic-review-reports/pull/167
```
