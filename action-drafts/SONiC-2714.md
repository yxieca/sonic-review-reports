# Action Drafts: sonic-net/SONiC#2714 — INACTIVE (Stale Target HEAD)

- **Target PR:** https://github.com/sonic-net/SONiC/pull/2714
- **Prior Reviewed HEAD:** `acd5f38c72cffc9ad4e4450ff3d1eba6db3178be`
- **Current Target HEAD:** `122e6b203d8d0902b14249e16a40332a6d637631`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/167
- **Status:** **INACTIVE — Needs Report Update.** Do not submit prior-head drafts while the `acd5f38c -> 122e6b20` changed-scope verification is in progress.

<details><summary>Preserved prior-head drafts (inactive)</summary>

# Action Drafts: sonic-net/SONiC#2714

- **Target PR:** https://github.com/sonic-net/SONiC/pull/2714
- **Reviewed HEAD:** `acd5f38c72cffc9ad4e4450ff3d1eba6db3178be`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/167

## Comment without approval (`#comment`)

```markdown
Static documentation review of https://github.com/sonic-net/SONiC/pull/2714 at `acd5f38c72cffc9ad4e4450ff3d1eba6db3178be` found no blocking defects. The incremental update accurately marks `P9a` (`sonic-net/sonic-build-infra#42`) and `P10e` (`sonic-net/sonic-platform-daemons#1037`) as merged in both the Python Mermaid rollout diagram and the Section 14 PR table, matching live PR state.

A few non-blocking clarifications/nits worth folding in (none block approval):
1. **Mermaid vs. table alignment (`doc/sonic-build-system/dependency-locks.md:376-416, 529, 597`):** `P10c` (`#31731`) is listed under `P10`'s `Merge after` column (`P8, P10c, P10e; ...`), but is omitted from the Python Mermaid diagram (`P8 -.-> P10` and `P10e -.-> P10`). Adding `P10c -.-> P10` keeps both in sync.
2. **Rollout table `P9a` cell (`lines 531, 540`):** `P9a` lists `Can merge alongside: P9`, while `P9` requires `P9a and its registry release` (and `P9a --> P9` in the diagram).
3. **`grpcio` update-table row (`line 366` vs. `261, 595-596`):** Clarify that the runtime lock and the separate gNOI generator lock (`grpcio-tools` 1.71.0) move independently until optional cleanup `P10`.
4. **Rust path-dependency & FIPS wording (`lines 157, 304, 314, 356-358`):** Clarify how the Rust same-commit check handles `sonic-buildimage`'s path/submodule dependency on `sonic-swss-common`, and narrow "exempts FIPS builds" to FIPS replacement packages so non-FIPS Debian packages in FIPS images stay covered.

Reviewed source report: https://github.com/yxieca/sonic-review-reports/pull/167

AI-assisted source assessment; the submitting reviewer has reviewed this text. Static HLD review only (does not certify downstream implementations or builds); source acceptance is separate from CI, release qualification, and merge permission.
```

## Approve with comment (`#approve`)

```markdown
Static documentation review of https://github.com/sonic-net/SONiC/pull/2714 at `acd5f38c72cffc9ad4e4450ff3d1eba6db3178be` found no blocking defects. The incremental update accurately marks `P9a` (`sonic-net/sonic-build-infra#42`) and `P10e` (`sonic-net/sonic-platform-daemons#1037`) as merged in both the Python Mermaid rollout diagram and the Section 14 PR table, matching live PR state.

A few non-blocking clarifications/nits worth folding in (none block approval):
1. **Mermaid vs. table alignment (`doc/sonic-build-system/dependency-locks.md:376-416, 529, 597`):** `P10c` (`#31731`) is listed under `P10`'s `Merge after` column (`P8, P10c, P10e; ...`), but is omitted from the Python Mermaid diagram (`P8 -.-> P10` and `P10e -.-> P10`). Adding `P10c -.-> P10` keeps both in sync.
2. **Rollout table `P9a` cell (`lines 531, 540`):** `P9a` lists `Can merge alongside: P9`, while `P9` requires `P9a and its registry release` (and `P9a --> P9` in the diagram).
3. **`grpcio` update-table row (`line 366` vs. `261, 595-596`):** Clarify that the runtime lock and the separate gNOI generator lock (`grpcio-tools` 1.71.0) move independently until optional cleanup `P10`.
4. **Rust path-dependency & FIPS wording (`lines 157, 304, 314, 356-358`):** Clarify how the Rust same-commit check handles `sonic-buildimage`'s path/submodule dependency on `sonic-swss-common`, and narrow "exempts FIPS builds" to FIPS replacement packages so non-FIPS Debian packages in FIPS images stay covered.

Reviewed source report: https://github.com/yxieca/sonic-review-reports/pull/167

AI-assisted source assessment; the submitting reviewer has reviewed this text. Static HLD review only (does not certify downstream implementations or builds); source acceptance is separate from CI, release qualification, and merge permission.

LGTM — approving the HLD with the non-blocking documentation clarifications above.
```


</details>
