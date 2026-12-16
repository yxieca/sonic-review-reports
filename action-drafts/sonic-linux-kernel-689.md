<!-- monitor153-changed-b87c6f1f-20261215-2030 -->
## Current publication-boundary correction review — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-linux-kernel/pull/689 · Report: https://github.com/yxieca/sonic-review-reports/pull/153  
Inspected HEAD `b87c6f1fcd35df4dc2c29edfd68034e03c641f04` · BASE `d9c369f7990a3fe07e5f365900d4ba1ab0a9c1da` · prior source HEAD `82fcc4f74e4ce8c777ab8a143203ac31f11a4de7`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The original first- and second-general complete-final retention holds remain. Reviewing this new material scope does not replace those original records or retroactively qualify the earlier whole-PR panel. [Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-linux-kernel-689.html).

### Stable issue index and source correction credit

| ID | Current disposition | Evidence / limit |
|---|---|---|
| N1 | Original publishing-secret inheritance into mutable registry planner corrected in source | `.github/workflows/bazel-registry.yml` separates a read-only planning job (`GH_TOKEN: github.token`) from the credentialed publishing job; `publish_plan` does not execute the registry planner. The planner still executes mutable registry code with a read-only token; least privilege and maintainer trust remain relevant, but this is not the former publishing-secret exposure. |
| N2 | Baseline-advance retry problem corrected in source | `publish_plan` qualifies the bot branch by source commit **and baseline**, rechecks registry main and competing module PRs before creation, and validates an existing branch's tree and single baseline parent before reuse. Stale plans defer; old branches are not overwritten or force-pushed. |
| N3 | Partly improved; original low-risk follow-ups remain | New `module_version` parsing and invalid-run guards are added, but `pending_prs` still uses `item.get(field, "").startswith(...)` (explicit null is not normalized), the generated planner command retains an ephemeral output path, and the unchanged kernel adapter still replaces the old version across copied files. These remain nonblocking defensive/maintainability observations, not newly introduced blockers. |

Additional source credit: the publication phase revalidates exact successful upstream push-CI provenance, candidate SHA/tree/one-parent ancestry, module-only append paths, regular-file modes, source URL/strip prefix, module version and architecture selection. The new documentation records read-only planning, publishing-secret scope, dry-run behavior and stale-plan deferral. Download code adds HTTPS-only routing, a 256-MiB byte bound and differentiated transient/permanent HTTP retry handling. The checked-in regression cases cover these intentions; none was executed by this review.

### Deployment and discussion are separate gates

The [latest external review](https://github.com/sonic-net/sonic-linux-kernel/pull/689#pullrequestreview-6364633473) reports no open inline issue but requests supervised end-to-end validation of shallow-clone/bundle/fork-push integration and confirmation of token/fork access before scheduled writes are enabled. That is an attributed owner-validation requirement, not evidence that such a run happened or a newly reproduced source defect. Fixture-based tests and static review do not establish live registry planner compatibility, token permissions, bot-fork ownership, published-archive behavior or a successful production publication.

No target comment/review/approval/merge, test execution, evaluator, native operation, authenticated publication dry run, build or CI retry was performed. Earlier N1/N2 reasoning and drafts remain preserved as dated history below, superseded only by the explicit source corrections above.

### Grounding and actual retained coverage

No newly confirmed blocking source defect was established in this changed scope. A proposed unconditional shallow-push failure was not adopted: it depends on fork history/server behavior, was labeled inherited by its reviewer, and belongs with the already-existing supervised fresh-clone/bundle/fork-push qualification request. No live failure was reproduced. Proposed HTTPS-handler-order and artifact-permission defects were rejected during grounding; the same original general role read its initially omitted test source and withdrew both claims. No broader token permissions are requested from those unsupported claims. The original N3 remains partly open as described above; fixes to different null-input/path guards do not close it.

Two independent general source roles, a separate SME and an additional privilege-boundary risk lens actually executed with read/list-only tool enforcement. The second general's original omitted test-source reads and its inaccurate first continuation full-read claim were audited against exact ranges and corrected through bounded continuations of that same original job. Both initial reasoning and corrections are retained. The risk job executed on the same model family as the second general, not the requested distinct risk model; this substitution is disclosed rather than represented as another vendor. Its original all-files-read claim omitted documentation/tests, so only missing source was continued in that original restricted job. Its complete original final was recovered from supported history separately from a capped thinking field. All observed tools were read/list only, with no out-of-packet access; source-result masking is not being conflated with a missing final.

All five changed HEAD files are now covered by the retained call ranges for each selected role, with complete visible role finals and coordinator grounding. This qualifies the bounded new scope only; it is not recovery of either unavailable original general-final record.

The two original general-final retention holds remain explicit; full-review acceptance and target action drafts stay held. Candidate structural checks do not independently rebuild or qualify registry packaging semantics. Unrelated queues and prior owners remain preserved; no replacement panel was used to conceal missing original evidence.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

## Current evidence-retention qualification — 2026-12-15 UTC

<!-- monitor153-original-finals-qualification-20261215-1330 -->
Target: https://github.com/sonic-net/sonic-linux-kernel/pull/689 · Report: https://github.com/yxieca/sonic-review-reports/pull/153  
Inspected HEAD `82fcc4f74e4ce8c777ab8a143203ac31f11a4de7` · BASE `d9c369f7990a3fe07e5f365900d4ba1ab0a9c1da` (unchanged).

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The originating review's favorable source assessment and nonblocking concerns (N1/N2/N3) remain retained below. This reconciliation introduces no new code defect and does not change those concern severities. Full-panel acceptance is held because the complete original first- and second-general final texts are not currently retained in verifiable supported projections.

### Current issue index and evidence

- **N1/N2/N3:** prior nonblocking dispositions preserved; no new source concern or blocking code finding added by this monitor.
- **General1 / General2 final retention:** both exact restricted runs succeeded, but their final text is masked in the supported sanitized exports. A success receipt, capped run summary, coordinator report or source-tool-call count is not the complete original role report.
- **Separate SME:** complete visible original final retained from supported export, including its scope/omissions. Its successful read/list-only run does not replace either general final.
- **Tool discipline:** all three role manifests enforce read/list-only tools, and supported call audits confirm packet-only access with no prohibited calls. Source-tool-result masking is separate and is not by itself the reason for this hold.

The temporary original jobs were already cleaned by the originating review owner. Preserve those completed runs and recover only already-existing original final evidence through supported history/export or a verifiable retained capture; do not launch replacement passes to conceal missing retention. No full coverage claim or fresh source acceptance is inferred merely from the public report's earlier completion wording. CI status and existing external discussions remain separate from this evidence-retention gate.

The current actionable recommendation is **hold target submission until both original general-final records are reconciled**. Earlier approval/question drafts, links and favorable completion wording below are preserved dated history, not current submission instructions. The existing originating review owner and hourly monitor retain this scoped continuation; unrelated review queues are not blocked.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-linux-kernel-689.html). No target feedback/approval/merge, test execution, evaluator/build, CI retry, new review role or replacement panel was performed by this reconciliation.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-linux-kernel/pull/689
Reviewed HEAD: `82fcc4f74e4ce8c777ab8a143203ac31f11a4de7`
Report: https://github.com/yxieca/sonic-review-reports/pull/153
Updated: 2026-12-15

## Approve (`#approve`)

```markdown
Reviewed at `82fcc4f7` (static source review; CI `unit` and kernel checks green).

LGTM — the publication workflow is well-structured and fail-closed: PR-triggered publication is excluded, exact-commit push CI provenance is verified, overlay compatibility and integrity hashes are checked, and both earlier Copilot findings (full-tree comparison before reusing an existing bot branch, and paginated PR file listing with rename/count validation) are resolved and covered in `registry_test.py`.

A few non-blocking notes / follow-ups:
- **Trust boundary (`.github/workflows/bazel-registry.yml:57`, `publish_registry.py:122-125`):** `publish_registry.py` runs the planner cloned from `sonic-bazel-registry` `main` while inheriting `GH_TOKEN` (including during `--dry-run`); note that workflow `permissions: read` bounds `GITHUB_TOKEN`, not `GH_TOKEN`. Keeping `GH_TOKEN` minimally scoped (and optionally stripping it from the planner subprocess env) is good defense-in-depth.
- **Retry after baseline advance (`publish_registry.py:132-139`):** If push succeeds, PR creation fails, and registry `main` advances before the next run, retry fails closed on the full-tree mismatch and requires deleting the stale bot branch. Safe as-is, worth noting operationally.
- **Minor cleanups:** `(item.get(field) or "").startswith(...)` for null-safe `previous_filename` (`publish_registry.py:65-66`), normalizing the ephemeral `/tmp/registry-plan-...` path in the generated PR body, and scoping version replacement (`kernel_registry.py:129-131`) to `MODULE.bazel` files if non-text overlays are ever added.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/153
```

## Comment as questions without a verdict (`#questions`)

```markdown
Reviewed at `82fcc4f7` (static source review; CI green). No blocking defects found — both earlier Copilot findings look cleanly resolved. A couple of non-blocking questions:

1. **Planner subprocess env (`publish_registry.py:122-125`):** Does the `sonic-bazel-registry` planner need `GH_TOKEN` in its environment, or can we strip `GH_TOKEN` when invoking the planner subprocess so only `publish_registry.py` holds the cross-repo credential?
2. **Dry-run verification:** Since `publish` is skipped on PRs, is the plan to run a manual `workflow_dispatch` with `dry-run: true` immediately after merge to validate live planner compatibility and `GH_TOKEN` scope?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/153
```

</details>

</details>
