<!-- evidence-qualification-hold-20261201-2330-report85-345363d6911c8d73e775d791a7fec88dbc7bdd92 -->

**Historical drafts — inactive pending evidence qualification.**

**Needs Report Update — evidence qualification incomplete.** The prior full-panel R1/R2/R3 findings and latest source/discussion reconciliation are preserved. Complete visible final files are retained, but the new role read-receipt lists record tool calls without complete canonical response hashes and full source-range validation. Thus the latest bounded follow-up is not yet fully evidence-qualified; this is a coverage gap, not a newly discovered defect. Existing blocking concerns are not cleared by qualified approvals, KVM-only CI, or attributed earlier physical-test claims. Historical feedback drafts are not actionable until the required reconciliation is complete.

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29103
Reviewed HEAD: `345363d6911c8d73e775d791a7fec88dbc7bdd92`
Report: https://github.com/yxieca/sonic-review-reports/pull/85
Updated: 2026-12-01 (reconciled external risk assessment 7333920929 and author response 7334101820)

## Request changes with comments

**R1 — Reconcile successful transfer on every exit, not only active-version differences.** `complete_install` invokes `post_install` after transfer but before power cycle (`fwutil_common.py:94–104`). A warning/log assertion can raise while preparing oldest from currently active newest. `bmc_firmware_baseline` (`conftest.py:74–80`) then sees active newest and skips restoration; `set_bmc_fw_to_target_version` also skips active equality. The platform API transfers without activation and reports only active firmware. Track transfer/activation state and reconcile after reporting failure, independently of those assertions. Later activation of a staged older image is conditional, not hardware-reproduced. Add a successful-transfer → reporting-failure regression with active newest.

**R2 — Do not count unavailable inventory as invalid-package rejection.** `test_fwutil_bmc_reject_invalid_input` (`test_fwutil_bmc.py:132–165`) accepts truthy `'N/A'`, then accepts `'N/A' == 'N/A'`. Inventory/transport failure can also yield the expected generic install failure, so the oracle does not prove package rejection or unchanged firmware. Require usable initial/final versions plus rejection-specific evidence or independent transport/readiness checks.

**R3 — Preserve configured power-cycle delay.** `install_bmc_fw` (`fwutil_common.py:512–515`) constructs a component-only chassis package, losing `power_cycle_delay`. `call_fwutil:339` silently defaults to 60 seconds. Preserve the original chassis activation metadata or pass delay explicitly through setup/install/restoration; test a non-default delay reaching PDU cycling. This is input propagation loss, not proof of a hardware failure.

Nonblocking follow-ups: (1) complete the declared wrong-device/post-corruption readiness cases or document the subset (N1); (2) bind techsupport version matching to the BMC row (N2); (3) scope `disable_loganalyzer` beyond non-reboot negative tests or add persistent BMC event-log checks with explicit patterns (N3); (4) distinguish absent vs configured-but-unreachable paired Switch-Host in `get_reachable_switch_host()` so broken reachability cannot silently omit validation (N4); (5) enforce or document the newest-at-entry baseline assumption vs original-firmware restoration (Q1).

Source: https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/fwutil_common.py#L439-L535 and https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/test_fwutil_bmc.py#L14-L166.

Static source review only; no native imports/tests, executable probes, firmware/PDU/DUT/service actions, builds/installations or CI retries. Required KVM CI passed (no BMC cases executed); prior-revision non-public physical run claims and qualified approval do not establish current-head hardware qualification or clear R1–R3. Reviewed HEAD: `345363d6911c8d73e775d791a7fec88dbc7bdd92`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85

## Comment as questions

Could restoration track a successful firmware transfer separately from the active-version string? A failing pre-power-cycle warning/log callback (`fwutil_common.py:94–104`) prevents activation, but active newest makes `bmc_firmware_baseline` (`conftest.py:74–80`) and `set_bmc_fw_to_target_version` skip recovery. The source API reports only active firmware, so a transferred image can remain unaccounted for. Can a regression prove safe cleanup after this failure without relying on a later unrelated power cycle?

Could `test_fwutil_bmc_reject_invalid_input` (`test_fwutil_bmc.py:132–165`) reject `'N/A'` inventory and distinguish package validation from transport failure, rather than accepting unchanged `'N/A'`? Could single-entry BMC package construction (`fwutil_common.py:512–515`) preserve chassis `power_cycle_delay` through setup/activation/restoration instead of silently defaulting to 60 seconds (`call_fwutil:339`)?

Additionally, for nonblocking follow-up: could `disable_loganalyzer` be scoped so non-reboot negative tests retain unexpected-error checks (or use persistent BMC event-log checks), and could `get_reachable_switch_host()` (`fwutil_common.py:439–450`) distinguish a standalone testbed from a configured-but-unreachable Switch-Host?

Physical staged-image activation remains conditional and was not exercised by this review.

Source: https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/fwutil_common.py#L439-L535 and https://github.com/sonic-net/sonic-mgmt/blob/345363d6911c8d73e775d791a7fec88dbc7bdd92/tests/platform_tests/fwutil/test_fwutil_bmc.py#L14-L166.

Static source review only; no native imports/tests, executable probes, firmware/PDU/DUT/service actions, builds/installations or CI retries. Required KVM CI passed (no BMC cases executed); prior-revision non-public physical run claims and qualified approval do not establish current-head hardware qualification or clear R1–R3. Reviewed HEAD: `345363d6911c8d73e775d791a7fec88dbc7bdd92`. Full report: https://github.com/yxieca/sonic-review-reports/pull/85
