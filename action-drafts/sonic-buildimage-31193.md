# Target feedback drafts — sonic-buildimage #31193

Report PR: https://github.com/yxieca/sonic-review-reports/pull/108
Reviewed HEAD: `a8c0d65d8aca443f23d3960dedd2ad86839a212a`



Submission status: [schema-source approval already submitted](https://github.com/sonic-net/sonic-buildimage/pull/31193#pullrequestreview-6234897622) at `a8c0d65d8aca443f23d3960dedd2ad86839a212a`. These drafts are retained for history/reference, not a request to repeat that approval. Required checks are green and the schema-source approval is verified. The current head still has a failing ms_conflict check; GitHub reports APPROVED / UNSTABLE, not a clean merge-ready state. Waiting CI describes that red-check gate, not a source objection or a claimed Git merge conflict.

Freshness warning: recheck target revision/discussion before submission. No action submitted by preparing these drafts.

## Comment without approval

Source review of the PMON_DAEMON schema at `a8c0d65d8aca443f23d3960dedd2ad86839a212a` found no blocking source defect. The optional fields without YANG defaults preserve independent platform inheritance; model registration and the seven paired fixture files fit the existing package/test-discovery paths. This assesses the schema prerequisite, not integrated daemon switching.

Two optional wording improvements (not approval conditions):

1. In `src/sonic-yang-models/doc/Configuration.md`'s PMON Daemon section (https://github.com/sonic-net/sonic-buildimage/blob/a8c0d65d8aca443f23d3960dedd2ad86839a212a/src/sonic-yang-models/doc/Configuration.md#L2316-L2354), explicitly say that a Rust row with no CONFIG_DB/platform `platform_api` preference uses `pyo3`, and that requesting `native` requires native support rather than falling back to pyo3. The model's enum/leaf descriptions already declare that contract; mirroring it helps operators interpret the native example.
2. In `src/sonic-yang-models/tests/yang_model_tests/tests/pmon_daemon.json`, describe `PMON_DAEMON_INVALID_NAME` as rejecting invalid name syntax (uppercase `PSUD`), rather than a name outside the pmon program inventory. The model intentionally uses a constrained string, and the unknown-daemon fixture is positive.

Runtime consumption/CLI/template prerequisites remain separately coordinated in buildimage #31194 and utilities #5132; this schema alone does not establish all daemon implementations are available. Static source review only: no reviewer-executed native tests, YANG/XPath evaluator, build, DUT/hardware operations or CI retries. Author validation remains attributed rather than independently reproduced.

Reviewed HEAD: `a8c0d65d8aca443f23d3960dedd2ad86839a212a`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/108

## Approve with comment

Source review of the PMON_DAEMON schema at `a8c0d65d8aca443f23d3960dedd2ad86839a212a` found no blocking source defect. The optional fields without YANG defaults preserve independent platform inheritance; model registration and the seven paired fixture files fit the existing package/test-discovery paths. This assesses the schema prerequisite, not integrated daemon switching.

Two optional wording improvements (not approval conditions):

1. In `src/sonic-yang-models/doc/Configuration.md`'s PMON Daemon section (https://github.com/sonic-net/sonic-buildimage/blob/a8c0d65d8aca443f23d3960dedd2ad86839a212a/src/sonic-yang-models/doc/Configuration.md#L2316-L2354), explicitly say that a Rust row with no CONFIG_DB/platform `platform_api` preference uses `pyo3`, and that requesting `native` requires native support rather than falling back to pyo3. The model's enum/leaf descriptions already declare that contract; mirroring it helps operators interpret the native example.
2. In `src/sonic-yang-models/tests/yang_model_tests/tests/pmon_daemon.json`, describe `PMON_DAEMON_INVALID_NAME` as rejecting invalid name syntax (uppercase `PSUD`), rather than a name outside the pmon program inventory. The model intentionally uses a constrained string, and the unknown-daemon fixture is positive.

Runtime consumption/CLI/template prerequisites remain separately coordinated in buildimage #31194 and utilities #5132; this schema alone does not establish all daemon implementations are available. Static source review only: no reviewer-executed native tests, YANG/XPath evaluator, build, DUT/hardware operations or CI retries. Author validation remains attributed rather than independently reproduced.

Reviewed HEAD: `a8c0d65d8aca443f23d3960dedd2ad86839a212a`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/108

Approved from a schema-source perspective; integration and repository landing gates remain separate.
