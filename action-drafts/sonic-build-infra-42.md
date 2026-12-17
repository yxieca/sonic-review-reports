# Archived source review — target MERGED

<!-- monitor158-terminal-archive-20261217-0730 -->
Target: https://github.com/sonic-net/sonic-build-infra/pull/42 · Report: https://github.com/yxieca/sonic-review-reports/pull/158

The target merged at `2026-12-17T14:40:07Z`, terminal HEAD `7a5f8d31c5e855a7a786e20f92db4a43b75be146`, merge commit `84fb39b27be2aeaf9555edaf31360decf599afa9`. Original completed source review covered HEAD `210b012805478592db0c111a96ba3763bb8896a5` and BASE `fb1a3bbe27ac9315522ec36f236583cf5bae37a5`. The final rebased target uses BASE `ada427e6a6ed4afbdc39e239c4ce8af8f6ed0fea`. All four contribution files and the forwarding macro have identical Git blobs at the reviewed and terminal heads; the intervening upstream dependency update is not newly reviewed or runtime-qualified here. This archival preserves the completed original two-general plus separate SME and coordinator-grounded assessment; it is not a new whole-base integration review.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Nonblocking URL-fragment/comment-stripping limitation retained. Matching contribution bytes do not establish an optional fix. |
| N2 | Nonblocking Python-builder mutual-exclusion suggestion retained; the Starlark guard remains. No fix is claimed. |
| N3 | Nonblocking Bazel-level wiring/regression-coverage suggestion retained. No additional test was run or credited as ours. |

No own assistant-submitted approval was found in the target review receipts: **Merged Without Our Approval** records that fact, not that the report was unused or ignored. The external approval remains attributed to its actual reviewer. Target merge is not proof that optional suggestions were implemented or accepted. Earlier action drafts and readiness snapshots are historical and inactive. No target comment, review, approval, merge, CI retry, native test or build was performed by this lifecycle update.

The named live page/index entry are retired. Permanent Markdown and discussion history remain preserved; report archival is distinct from approval of the target implementation.

## Historical inactive drafts

# Action drafts — sonic-build-infra #42

Target: https://github.com/sonic-net/sonic-build-infra/pull/42
Report: https://github.com/yxieca/sonic-review-reports/pull/158
Reviewed HEAD: `210b012805478592db0c111a96ba3763bb8896a5` (base `fb1a3bbe27ac9315522ec36f236583cf5bae37a5`, `master`)

No blocking findings. Verify the target has not received new commits before submitting (freshness check), and check for existing duplicate feedback first.

## Option A — Comment without approval

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `210b012805478592db0c111a96ba3763bb8896a5`.
>
> No blocking issues found. The new `requires_file` attribute on `source_package_install`/`site_packages` is correctly wired (mutual exclusion with `requires` enforced in Starlark, file declared as an action input, parsed in order into both `METADATA` and the runtime record), and matches the PR's stated goal of parity with `py_wheel`'s own `requires_file` reader — verified directly against `rules_python` `1.9.0`'s `tools/wheelmaker.py:626-634`, which uses the identical `partition("#")` comment-stripping logic.
>
> A few non-blocking notes for your consideration:
>
> 1. **N1 — Bare `#` stripping would truncate URL fragments if ever used** (`python/source_package_builder.py:78`). This matches `py_wheel` exactly, so it's not a regression, but if a `requires_file` line ever contains a PEP 508 direct URL with `#subdirectory=...` or `#egg=...`, the fragment would be silently dropped. Worth a one-line note in `site_packages.md` documenting this limitation.
> 2. **N2 — Mutual exclusion is checked in Starlark but not in `PackageSource`** (`source_package.bzl:61-63` vs `source_package_builder.py:74-80`). `PackageSource.__init__` silently appends `requires_file` entries onto `requires` if both were somehow set; adding the same `requires`/`requires_file` exclusivity check there would keep the builder's contract self-consistent with the rule.
> 3. **N3 — No Bazel-level test exercises `requires_file` through `source_package_install`** (only `PackageSource` directly, via `source_package_builder_test.py:70-77`). An analysis-level or integration test covering the macro wiring and the `fail()` mutual-exclusion path would lock this down further.
>
> None of these block merge. Full report: https://github.com/yxieca/sonic-review-reports/pull/158

## Option B — Approve with comment

> AI-assisted review (3-role restricted `read,ls` panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `210b012805478592db0c111a96ba3763bb8896a5`.
>
> Approving — no blocking issues. The new `requires_file` attribute is correctly wired and matches `py_wheel`'s own `requires_file` parsing (verified against `rules_python` `1.9.0`'s `tools/wheelmaker.py:626-634`).
>
> Non-blocking notes (optional follow-ups, not required before merge):
> 1. `#` comment stripping would truncate URL fragments if a `requires_file` line ever used a VCS/URL requirement with `#subdirectory=`/`#egg=` — matches `py_wheel` parity, just worth documenting.
> 2. Consider adding the same `requires`/`requires_file` mutual-exclusion check inside `PackageSource.__init__` (currently only enforced in Starlark).
> 3. Consider a Bazel-level test exercising `requires_file` through `source_package_install` directly.
>
> Full report: https://github.com/yxieca/sonic-review-reports/pull/158

**Evidence limits:** Static source review only; no local Bazel build/test execution. Recorded CI (Bazel AMD64/ARM64, Shared Rust AMD64/ARM64, cross-build/sysroot comparison, DCO, EasyCLA) all green at reviewed HEAD.
