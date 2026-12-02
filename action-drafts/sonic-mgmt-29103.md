<!-- report85-author-response-7334101820 -->

**Historical drafts — inactive pending additional-evidence review.**

**Needs Report Update — author response requires bounded reconciliation.** The author responds at the unchanged reviewed head (https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7334101820): LogAnalyzer is disabled for this new module because a BMC activation power cycle reportedly wipes its tmpfs marker, while firmware success/rejection logs are checked directly; the paired Switch-Host check is intentionally omitted when unreachable before the test and reportedly fails the test when a reachable host cannot reboot; newest-firmware teardown is claimed to restore the initial version under the deployed testbed's package-list policy. The author reports eight tests and eight activation power cycles on an AST2700 SONiC BMC 202608 image using an EARLIER revision, with logs unavailable publicly. These are attributed explanations and prior-revision hardware claims, not independently verified current-head results, accepted fixes, or clearance of R1/R2/R3. The earlier external risk assessment and missing wrong-device coverage remain available in history for bounded source/discussion reconciliation. Required-green CI, qualified approval and a manual-merge request do not establish exact-head physical qualification or grant merge authority. Existing findings, original independent panel, inactive drafts and owned serial follow-up remain preserved; no duplicate target feedback.

<!-- report85-external-evidence-7333920929 -->

**Historical drafts — inactive pending additional-evidence review.**

**Needs Report Update — new external evidence requires bounded reconciliation.** A new external assessment at the unchanged reviewed head (https://github.com/sonic-net/sonic-mgmt/pull/29103#issuecomment-7333920929) raises paired Switch-Host reachability/recovery prerequisites, module-wide LogAnalyzer suppression, newest-versus-original firmware restoration, missing wrong-device coverage, and the absence of an independently retained exact-head physical BMC run. It reports successful KVM CI without executed BMC-topology cases. These are attributed external assertions pending independent source and discussion reconciliation, not newly accepted defects, reproduced hardware failures, or tests executed by this review. Existing R1/R2/R3 and N1/N2/Q1, original full-panel evidence and history remain retained at the unchanged head; overlapping concerns must be reconciled rather than reposted. Qualified external approval and required-green CI do not establish physical BMC qualification or clear source concerns.

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103
Reviewed HEAD: `345363d6911c8d73e775d791a7fec88dbc7bdd92`
Report: https://github.com/yxieca/sonic-review-reports/pull/85

## Request changes with comments

**R1 — Reconcile successful transfer on every exit, not only active-version differences.** `complete_install` invokes post_install after transfer but before powercycle (`fwutil_common.py:94–104`). A warning/log assertion can raise while preparing oldest from currently active newest. `bmc_firmware_baseline` (`conftest.py:74–80`) then sees active newest and skips restoration; the target-version helper also skips active equality. The platform API transfers without activation and reports only active firmware. Track transfer/activation state and reconcile after reporting failure, independently of those assertions. Later activation of a staged older image is conditional, not hardware-reproduced. Add a successful-transfer → reporting-failure regression with active newest.

**R2 — Do not count unavailable inventory as invalid-package rejection.** `test_fwutil_bmc_reject_invalid_input` (`test_fwutil_bmc.py:132–165`) accepts truthy N/A, then accepts N/A before==after. Inventory/transport failure can also yield the expected generic install failure, so the oracle does not prove package rejection or unchanged firmware. Require usable initial/final versions plus rejection-specific evidence or independent transport/readiness checks.

**R3 — Preserve configured power-cycle delay.** `install_bmc_fw` (`fwutil_common.py:512–515`) constructs a component-only chassis package, losing power_cycle_delay. `call_fwutil:339` defaults to60 seconds. Preserve the original chassis activation metadata or pass delay explicitly through setup/install/restoration; test a nondefault delay reaching PDU cycling. This is input propagation loss, not proof of a hardware failure.

Nonblocking: complete the declared wrong-device/readiness cases, bind techsupport version to its BMC row, and clarify newest-baseline versus original-firmware restoration.

Source: https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/fwutil_common.py#L479-L535 and https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/test_fwutil_bmc.py#L131-L166.

Static source review only; no native imports/tests, executable probes, firmware/PDU/DUT/service actions, builds/installations or CI retries. Required CI passed; source acceptance is not hardware/release qualification. Reviewed HEAD: `345363d6911c8d73e775d791a7fec88dbc7bdd92`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85

## Comment as questions

Could restoration track a successful firmware transfer separately from the active-version string? A failing pre-powercycle warning/log callback prevents activation, but active newest makes the finalizer and target helper skip recovery. The source API reports only active firmware; a transferred image can remain unaccounted for. Can a regression prove safe cleanup after this failure without relying on a later unrelated powercycle?

Could invalid-input tests reject N/A inventory and distinguish package validation from transport failure, rather than accepting unchanged N/A? Could single-entry BMC package construction preserve chassis power_cycle_delay through setup/activation/restoration instead of silently defaulting to60 seconds?

These questions refer to `fwutil_common.py:94–104,512–515,339`, `conftest.py:74–80`, and `test_fwutil_bmc.py:132–165`. Physical staged-image activation remains conditional and was not exercised by this review.

Source: https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/fwutil_common.py#L479-L535 and https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/test_fwutil_bmc.py#L131-L166.

Static source review only; no native imports/tests, executable probes, firmware/PDU/DUT/service actions, builds/installations or CI retries. Required CI passed; source acceptance is not hardware/release qualification. Reviewed HEAD: `345363d6911c8d73e775d791a7fec88dbc7bdd92`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85
