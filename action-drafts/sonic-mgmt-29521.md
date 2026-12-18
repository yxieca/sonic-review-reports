

<details><summary>Historical inactive drafts — do not submit</summary>

## Current revision freshness warning — 2026-12-18 UTC

<!-- monitor149-freshness-20261218-1030 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29521 · Report: https://github.com/yxieca/sonic-review-reports/pull/149

**Needs Report Update / Coverage Incomplete. Target action drafts remain inactive.** HEAD changed from `f08fe115e259b82de4fbd531d5d6d38ed87a3ff2` to `5970176227ffbfafa68624b6e2171347895a1161` / BASE `41f26cdbbb1c4962b6461defcc9b170cd0ffe33f`. Previous source conclusions, N1/N2 and the existing [physical-DUT evidence request](https://github.com/sonic-net/sonic-mgmt/pull/29521#pullrequestreview-6316650446) are preserved historically, not presumed satisfied or automatically current. A new CodeQL unreachable-code annotation is a checker input, not a confirmed defect; earlier similar diagnostics were previously explained by `pytest.raises` control flow. New bot review and pipeline-start notices do not prove source acceptance, native evidence or green CI.

The prior Questions decision remains recorded as **not submitted** because the active matching draft was absent and the evidence question already existed in target discussion. It is not replayed against this new revision. Full prior source coverage and exact receipt history are preserved; the current revision needs changed-scope reconciliation before any new action. No target comment/review/approval/merge, test, build or CI retry was performed.

<details><summary>Historical inactive drafts — do not submit</summary>

# Current disposition — waiting for author evidence

<!-- monitor149-discussion-20261215-0930 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29521 · Report: https://github.com/yxieca/sonic-review-reports/pull/149  
Reviewed HEAD `f08fe115e259b82de4fbd531d5d6d38ed87a3ff2`, BASE `8e6e4b808f22e486e87331e12d4d12cc5e034b64` (unchanged).

**Source assessment remains favorable, with no grounded blocking defect.** N1 is an intentional VS-coverage tradeoff, not a required correction; N2 is an optional unit-coverage improvement. Neither requires duplicate target feedback. The controlling gate is the existing [external request for physical ordered-ECMP and cSONiC T1-LAG runtime evidence](https://github.com/sonic-net/sonic-mgmt/pull/29521#pullrequestreview-6316650446); an author response/evidence is the next useful action. Workflow: **Waiting Author Response**, not a new reviewer decision. No target approval/comment has been submitted through this report. Approval/action drafts remain inactive while that external request is outstanding.

## Current issue index and source clarifications

| ID | Current disposition |
|---|---|
| N1 | Nonblocking intentional VS behavior change; no required fix. Existing helper docstring explains the tradeoff. |
| N2 | Optional tests for caller wiring and stop/toggle/recovery failure; not a demonstrated defect. |
| External evidence | Already requested in the linked review; physical/cSONiC execution remains externally unverified here. |

Fanout lookup occurs **before** the helper's `try`; stop, sleeps and toggle occur inside it. A toggle failure after stop attempts restoration. The outer route cleanup is reached if recovery raises, but a failed route-removal assertion can still prevent ARP cleanup; this is inherited, not a newly introduced finding. The prior summary's “matching BASE's net effect” and fully unconditional-cleanup wording must not be read as proof of all exceptional cleanup paths.

## Reused independent coverage and limits

The exact successful platform-restricted two-general and separate SME runs are retained with their complete visible final text, actual read/list call audits and omitted ranges. General 1 reported no introduced defect and optional nits; general 2 supplied the VS tradeoff discussion; the separate SME independently checked restoration and inherited cleanup limitations. Their verdict wording is not replaced with invented unanimous approval language. Coordinator grounding rechecked the staged changed source and enclosing call/cleanup paths; no new panel was launched.

Sanitized tool-result bodies remain partly masked. Complete visible final text is retained through its ending; history-envelope/thinking display limits are not claimed to be complete canonical raw bytes. Packet-only read/list discipline and exact successful runs were verified, and source claims were directly grounded. This does not claim independent hardware/CI execution. Original per-role omissions remain in the retained evidence. Earlier source recommendations and draft text below are preserved history, not current submission instructions.

## Historical target drafts — inactive

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29521
Reviewed HEAD: `f08fe115e259b82de4fbd531d5d6d38ed87a3ff2`
Report: https://github.com/yxieca/sonic-review-reports/pull/149
Updated: 2026-12-14

## Approve with comment (`#approve`)

```markdown
Reviewed at `f08fe115e259b` (static source review only; no local pytest/hardware run executed; all 28 CI checks passing).

No code-level defects found in the `bgp_stopped_for_nhop_link_flap()` extraction. The `bgp_stop_attempted` guard correctly gates BGP restoration whether the physical toggle succeeds or raises, matching (and slightly improving on) the original unconditional-restart behavior. The new unit test (`unit_test_nhop_group_bgp_lifecycle.py`) asserts VS-skip, physical ordering, and exception-path restoration via AST-extracted isolation.

One discussion point (not a source defect): on VS testbeds, HEAD now skips the *entire* BGP stop/start/session-recovery sequence (previously only the physical fanout toggle was skipped on VS, per BASE). This is explained as intentional in the docstring, but it does mean VS CI runs no longer exercise that recovery path at all — worth confirming that's the intended tradeoff.

I don't have the physical ordered-ECMP or cSONiC T1-LAG hardware evidence requested in the existing review thread — that evidence gap remains open regardless of this source review.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/149
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `f08fe115e259b` (static source review only; no local pytest/hardware run executed; all 28 CI checks passing).

The `bgp_stopped_for_nhop_link_flap()` extraction and new unit test look correct — no code-level defects found, and the exception-path BGP restoration is in fact improved vs. the original always-restart behavior.

One discussion point: HEAD skips BGP stop/start/session-recovery entirely on VS testbeds (BASE only skipped the physical toggle there). The docstring frames this as intentional since it added no coverage on VS, but it's worth confirming that tradeoff with the author since it changes what VS CI verifies.

This comment doesn't resolve the existing request for physical ordered-ECMP / cSONiC T1-LAG hardware evidence, which remains open.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/149
```

</details>

</details>
