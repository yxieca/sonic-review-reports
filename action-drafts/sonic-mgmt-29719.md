# Inactive historical drafts — current-head source coverage pending

Current target HEAD: `02035a2657f29dfb19760666d978fec09e72df09`. Do not submit the preserved prior-revision drafts below.

<details><summary>Historical drafts — inactive</summary>

# Target feedback drafts — sonic-mgmt #29719

Report: https://github.com/yxieca/sonic-review-reports/pull/104
Reviewed HEAD: `df3995516da9b9e6ee9a37eec3cea39f2f7f36af`

No approval draft while retained readiness/metadata gates remain. Recheck revision and existing discussion; no feedback submitted by preparing these drafts.

## Comment without approval

Static source review at `df3995516da9b9e6ee9a37eec3cea39f2f7f36af` found no newly confirmed blocking code defect in the per-SKU registry/decorator update. Exact case-sensitive dispatch, duplicate preservation, and direct negative/preflight tests address the earlier design/testing suggestions. Thank you for those corrections.

Readiness and metadata remain separate from source acceptance:
1. Physical no-PDU validation of `test_bmcctld_power_on_delay` on `Arista-7060XE7-64PRS` remains outstanding per the author reply (https://github.com/sonic-net/sonic-mgmt/pull/29719#discussion_r4832680155). Please attach a passing run identifying image/branch and both paired Power Loss reboot causes, startup timing and recovery before treating this path as hardware-qualified.
2. The PR description checks 202608 for backport/tested branch while stating no backport is requested. Please align the checkboxes with intended scope and actual evidence.

Optional, non-blocking follow-ups: in `tests/common/platform/bmc_utils.py::_cancel_psu_command_tree`, consider guarding worker lookup/root suspend and explicitly typing prctl; in `tests/common/unit_tests/unit_test_bmcctld_startup.py` update stale os.killpg/pool wording; document unconditional psutil in the unit-test README. Direct negative/duplicate-registration tests and the explanatory NoSuchProcess comment are now present, so those earlier requests are resolved. In `tests/platform_tests/daemon/test_bmcctld.py`, please clarify whether leaving a failed paired Switch-Host for diagnosis when only BMC returns is intentional (inherited teardown behavior).

Review limits: carried-forward original source coverage plus bounded static update checks, not a new hardware/test run or integrated release qualification. These are not new formal change requests; preserve the existing human discussions and avoid duplicate feedback.

Reviewed HEAD: `df3995516da9b9e6ee9a37eec3cea39f2f7f36af`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/104

Human-reviewed AI-assisted source assessment; submitted feedback requires the reader's own review.

## Ask as questions

Static source review at `df3995516da9b9e6ee9a37eec3cea39f2f7f36af` found no newly confirmed blocking code defect in the per-SKU registry/decorator update. Exact case-sensitive dispatch, duplicate preservation, and direct negative/preflight tests address the earlier design/testing suggestions. Thank you for those corrections.

Questions for clarification (no formal verdict):
1. Physical no-PDU validation of `test_bmcctld_power_on_delay` on `Arista-7060XE7-64PRS` remains outstanding per the author reply (https://github.com/sonic-net/sonic-mgmt/pull/29719#discussion_r4832680155). Could you attach a passing run identifying image/branch and both paired Power Loss reboot causes, startup timing and recovery before treating this path as hardware-qualified.
2. The PR description checks 202608 for backport/tested branch while stating no backport is requested. Could you align the checkboxes with intended scope and actual evidence?

Optional, non-blocking follow-ups: in `tests/common/platform/bmc_utils.py::_cancel_psu_command_tree`, consider guarding worker lookup/root suspend and explicitly typing prctl; in `tests/common/unit_tests/unit_test_bmcctld_startup.py` update stale os.killpg/pool wording; document unconditional psutil in the unit-test README. Direct negative/duplicate-registration tests and the explanatory NoSuchProcess comment are now present, so those earlier requests are resolved. In `tests/platform_tests/daemon/test_bmcctld.py`, please clarify whether leaving a failed paired Switch-Host for diagnosis when only BMC returns is intentional (inherited teardown behavior).

Review limits: carried-forward original source coverage plus bounded static update checks, not a new hardware/test run or integrated release qualification. These are not new formal change requests; preserve the existing human discussions and avoid duplicate feedback.

Reviewed HEAD: `df3995516da9b9e6ee9a37eec3cea39f2f7f36af`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/104

Human-reviewed AI-assisted source assessment; submitted feedback requires the reader's own review.

</details>
