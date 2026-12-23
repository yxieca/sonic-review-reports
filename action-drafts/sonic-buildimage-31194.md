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
