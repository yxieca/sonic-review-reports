<!-- monitor168-coverage-20261216-2130 -->
## Current coverage qualification — 2026-12-17 UTC

Target: https://github.com/sonic-net/sonic-swss-common/pull/1073 · Report: https://github.com/yxieca/sonic-review-reports/pull/168  
HEAD `390b0fecfa1fbafb53cb5fec698254173a4051e6` · BASE `8ce10b52c94b787ab2c6c7e0c28aa88ba6022541`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The original report, stable issue IDs, source assessment and discussion are preserved below. Its full-panel completion claim is qualified by supported evidence retention, not replaced by a coordinator-only review.

The separate SME has a complete supported exported final. Both general passes have masked exported finals and truncated supported history final text. Their complete final reasoning is therefore not qualified through the supported interfaces. Existing R1–R5 and N1–N4 and the original source recommendation remain visible in history, not replaced by a coordinator-only review. The SME independently corroborates the libyang dependency migration and standalone registry concerns; other retained subclaims have not been independently requalified by this evidence-retention audit. CI, DCO and CLA are separate readiness gates, not proof of any particular source defect.

Fresh supported sanitized exports of all three original sessions match the exact completed run/session receipts; live job configuration confirms disabled read/list-only tool restrictions. All 107 distinct tool calls have paired results and remain within staged source/discussion boundaries, without reading panel tasks/manifests, peer reports or coordinator findings. Sanitized tool-result masking is separately disclosed and is not, by itself, the reason for this hold. The affected both general passes completed successfully, but their missing complete supported finals must not be inferred from a capped scheduler summary, raw-store collection flag, or another role's conclusion.

Current actionable feedback remains held until the original affected-role final qualification and final coverage-grounding reconciliation are resolved. Existing qualified source evidence is retained; no completed-role rerun, unrestricted replacement panel or new target technical review was launched. Original source/completion ownership and disabled jobs are preserved for missing-only recovery. All historical target drafts are inactive and the named page serves status only. No tests, builds, CI retries, target comment/review/approval/merge or target labels were performed.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-swss-common-1073.html). Earlier source reasoning and issue history remain below.

## Inactive historical drafts

<details><summary>Historical text — do not submit</summary>

# Action Drafts: sonic-net/sonic-swss-common#1073

- **Target PR:** https://github.com/sonic-net/sonic-swss-common/pull/1073
- **Reviewed HEAD:** `390b0fecfa1fbafb53cb5fec698254173a4051e6`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/168

## Request changes with comments (`#request-changes`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `390b0fecfa1fbafb53cb5fec698254173a4051e6`.

This is a substantial Bazel 4 → Bazel 8/Bzlmod migration, bundled with a libyang1→libyang2 API rewrite. All 3 passes unanimously found blocking issues, and CI/DCO/EasyCLA are all currently failing at this head:

1. **The libyang2 migration in `common/defaultvalueprovider.{h,cpp}` is unconditional** and breaks the existing libyang1 Autotools/Debian build (`azure-pipelines.yml` still installs `libyang-dev`). It also drops the keyless-list guard (`GetKeySchema` no longer returns `nullptr` when `keyFieldCount == 0`) and leaks `moduleDir`/`dfltValues` on throw paths. Recommend splitting this into its own coordinated PR with Autotools/Debian/CI updates, or guarding libyang1 vs libyang2 explicitly.
2. **`pyext/py3/__init__.py` was accidentally deleted** (shows in the diff as a rename to `bazel/BUILD.bazel`) — please restore it as an independent file.
3. **Standalone Bazel builds are broken**: `.bazelrc` hardcodes `--registry=file://%workspace%/../../tools/bazel/registry`, which only exists when checked out as a `sonic-buildimage` submodule, and also references a personal GitHub registry/fork (`thesayyn/bazel-central-registry`, `blorente/rules_m4`) ahead of/instead of the official BCR.
4. **`BUILD` hardcodes internal Bzlmod canonical repo names with pinned amd64 versions** (`@@rules_distroless++apt+bookworm_libbsd-dev-amd64_0.11.7-2//...`), which will silently break on any snapshot/deb/`rules_distroless` bump or non-amd64 arch. The `alwayslink_cc_binary`-transitioned output also lacks a `.so` extension, and the installed library is unversioned with no SONAME.
5. **Bazel's `:common` target omits all 13 `common/c-api/*.cpp` sources** and `@libnl3//:libnl_genl_3`, both present in the Autotools build (`common/Makefile.am`, `configure.ac`).

A few non-blocking nits also noted (see full report): missing `-DENABLE_YANG_MODULES`/`-DSWIGWORDSIZE64`/`-DDEBUG` parity with Autotools, a stale `WORKSPACE` file left alongside `MODULE.bazel`, and missing transitive headers in `goext/BUILD.bazel`.

Static source review only (no local Bazel/Autotools build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/168
```

## Comment as questions, no verdict (`#questions`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `390b0fecfa1fbafb53cb5fec698254173a4051e6`.

A few questions on this Bazel 8/Bzlmod migration before it lands:

1. The libyang1 → libyang2 API rewrite in `common/defaultvalueprovider.{h,cpp}` looks unconditional — is the existing Autotools/Debian build (which still installs `libyang-dev`, i.e. libyang1) expected to keep compiling, or is this meant to be a coordinated libyang2-only cutover?
2. The diff shows `pyext/py3/__init__.py` renamed to `bazel/BUILD.bazel` — was that file's deletion intentional, or a `git mv` mistake?
3. `.bazelrc` points at `file://%workspace%/../../tools/bazel/registry` and a personal GitHub registry (`thesayyn/bazel-central-registry`) — is standalone `bazel build //...` (as run in `azure-pipelines.yml`) actually expected to work outside a `sonic-buildimage` submodule checkout?
4. `BUILD`'s `libswsscommon_consolidated_base` embeds pinned Bzlmod canonical repo labels (`@@rules_distroless++apt+bookworm_libbsd-dev-amd64_...`) — how is this meant to survive a Debian snapshot bump or an arm64/armhf build?
5. `common/c-api/*.cpp` and `@libnl3//:libnl_genl_3` don't appear in the new `:common` Bazel target, though both are built by Autotools — is C-API support intentionally out of scope for this PR's Bazel target, or an oversight?

Note: all 3 Azure Pipelines build jobs and DCO are currently failing at this head, and EasyCLA flags unsigned commits — those will need to clear regardless of the above.

Static source review only (no local Bazel/Autotools build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/168
```

</details>
