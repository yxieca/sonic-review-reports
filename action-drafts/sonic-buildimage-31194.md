# Target action drafts — reviewed HEAD ee7aef91fa9a2830c96532637e5948aa64e315be

Report: https://github.com/yxieca/sonic-review-reports/pull/113

## Comment without approval

Reviewed sonic-net/sonic-buildimage#31194 at `ee7aef91fa9a2830c96532637e5948aa64e315be`. The whole-report deadline correction in `dockers/docker-platform-monitor/docker_init.j2:192-209` resolves the previously identified startup blocker: reporting is now terminated after30seconds with a1-second forced-kill grace if needed, timeout is warned about, and both selected/fallback paths continue to supervisord. Thank you for the correction and for identifying the separate adapted202611 revision.

No blocking master source finding remains from this review. Existing author/reviewer discussion already covers the correction; no new fix is requested. The adapted202611 CLI and seven-daemon test changes are source-checked, not a claim that master cherry-picks unchanged or that release/image tests were independently reproduced. Validation here is static source review with retained original independent coverage and a bounded deadline-fix cross-check; no fresh native/Redis/container test was run. Required CI and ms_conflict remain separate readiness gates.

Full report and preserved finding history: https://github.com/yxieca/sonic-review-reports/pull/113

Comment only; no approval verdict.

## Approve with comment

Reviewed sonic-net/sonic-buildimage#31194 at `ee7aef91fa9a2830c96532637e5948aa64e315be`. The whole-report deadline correction in `dockers/docker-platform-monitor/docker_init.j2:192-209` resolves the previously identified startup blocker: reporting is now terminated after30seconds with a1-second forced-kill grace if needed, timeout is warned about, and both selected/fallback paths continue to supervisord. Thank you for the correction and for identifying the separate adapted202611 revision.

No blocking master source finding remains from this review. Existing author/reviewer discussion already covers the correction; no new fix is requested. The adapted202611 CLI and seven-daemon test changes are source-checked, not a claim that master cherry-picks unchanged or that release/image tests were independently reproduced. Validation here is static source review with retained original independent coverage and a bounded deadline-fix cross-check; no fresh native/Redis/container test was run. Required CI and ms_conflict remain separate readiness gates.

Full report and preserved finding history: https://github.com/yxieca/sonic-review-reports/pull/113

Source approved at the reviewed revision; this does not assert CI completion or authorize a merge.

<details><summary>Historical drafts — inactive and superseded</summary>

# Inactive historical drafts — current target HEAD ee7aef91fa9a2830c96532637e5948aa64e315be

Report: https://github.com/yxieca/sonic-review-reports/pull/113

Needs Report Update / Coverage Incomplete. The author supplied the whole-process reporting deadline correction at ee7aef91f and an explicitly adapted202611 patch. Coordinator source inspection and two bounded independent SME finals agree that the shown deadline correction addresses the earlier startup concern. However, the current independent source-result records are masked by an evidence-export failure, including after a missing-only recovery. Current-head evidence qualification therefore remains incomplete; no current approval draft or completed review is asserted. This is a review-evidence blocker, not a new confirmed code defect or a request for the author to repeat the fix.

No current action draft is authorized by this page. Historical text is not submission instructions.

<details><summary>Historical drafts — inactive</summary>

# Inactive historical drafts — reviewed HEAD 0e9ee20719343686a9a1725bfa1ebf9dbda9883b

Waiting Author Response. A newly raised startup concern is independently source-confirmed: both synchronous STATE_DB report invocations can wait without an overall deadline before supervisord, preventing PMON daemons from starting if Redis stops replying. This cumulative-PR blocker was missed by the earlier source-favorable assessment; the target head has not changed. Separate CLI and Rust-test adaptations apply to the inspected 202611 backport snapshot, not as master defects. All three are already in the target discussion, so author response/fix—not duplicate feedback—is next.

Existing discussion: https://github.com/sonic-net/sonic-buildimage/pull/31194#issuecomment-7974812084
Report: https://github.com/yxieca/sonic-review-reports/pull/113

Do not submit old approval text or duplicate the existing concerns.

<details><summary>Historical drafts — not submission instructions</summary>

> **Material discussion requires reconciliation — 2026-12-23 UTC:** A new source-backed discussion raises an unbounded STATE_DB reporting path before PMON starts, plus separate 202611 backport requirements. Earlier approval guidance is inactive until this material evidence is reconciled; completed original coverage and history are retained.

# Reader drafts — sonic-buildimage31194

Reviewed HEAD `0e9ee20719343686a9a1725bfa1ebf9dbda9883b` · https://github.com/yxieca/sonic-review-reports/pull/113

## approve

```text
Current-head source review found no new confirmed blocking regression in the PMON selection change. The Python<3.7 collection exclusion addresses the legacy-interpreter issue, and the Unix-socket CONFIG_DB reader plus authenticated STATE_DB writer match the pinned connector API. Earlier optional naming observations are already recorded in the prior review and are not reposted as new defects.

This is static source review only: no fresh tests, generated-binding check, live Redis/container validation or architecture qualification. Schema/CLI/GCU/Rust-package and the separately scoped daemon-template integrations remain outside this acceptance. Source acceptance does not imply CI readiness.

Reviewed HEAD `0e9ee20719343686a9a1725bfa1ebf9dbda9883b`, base `167af0fa84f6b98615f754903c7c52cb26f0fb78`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/113
```

## comment

```text
Changed-scope source review, without a formal approval verdict.

Current-head source review found no new confirmed blocking regression in the PMON selection change. The Python<3.7 collection exclusion addresses the legacy-interpreter issue, and the Unix-socket CONFIG_DB reader plus authenticated STATE_DB writer match the pinned connector API. Earlier optional naming observations are already recorded in the prior review and are not reposted as new defects.

This is static source review only: no fresh tests, generated-binding check, live Redis/container validation or architecture qualification. Schema/CLI/GCU/Rust-package and the separately scoped daemon-template integrations remain outside this acceptance. Source acceptance does not imply CI readiness.

Reviewed HEAD `0e9ee20719343686a9a1725bfa1ebf9dbda9883b`, base `167af0fa84f6b98615f754903c7c52cb26f0fb78`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/113
```


</details>

</details>

</details>
