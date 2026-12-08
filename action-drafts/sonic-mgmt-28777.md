<!-- decision7506519635-receipt -->

## Current target submission status — 2026-12-08

The prepared source approval was submitted once at `919d1b292300ba25fa18c2367dc0cc6a0a42e3cf`: [verified target approval](https://github.com/sonic-net/sonic-mgmt/pull/28777#pullrequestreview-6235042701). **Ready to Merge.** Required checks and observed checks are green, current approval is verified and GitHub reports APPROVED / CLEAN; no unresolved review thread or source blocker was found. This is report metadata only, not merge authority. Optional source notes remain nonblocking. Earlier source/publication gate statements below are historical snapshots, not instructions to repeat feedback. No target merge was performed.


**Historical prepared draft — approval already submitted; do not repeat it.**

# Human-operated target feedback drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/28777
Reviewed HEAD: `919d1b292300ba25fa18c2367dc0cc6a0a42e3cf` (tree-identical to prior covered HEAD `f657f4379ddcaff38787ed1f8a90e1ec980da1ff`; DCO sign-off added, `DCO` now `SUCCESS`)
Compared BASE: `9054124524da6d383a6f729ba43a5acee8bb3b70` (`master`)
Report: https://github.com/yxieca/sonic-review-reports/pull/48

## Comment without approval

Source review observations on `tests/common/snappi_tests/snappi_helpers.py:497` (`is_traffic_converged()`):

The one-line threshold scaling fix (`float(threshold_perentage / 100)` -> `float(threshold_perentage)`) is source-supported and aligns the threshold with the percentage-scaled `rate_difference` and docstring contract (0.01% instead of 0.0001%). Reached callers (`reboot_helper.py:594`, `test_bgp_single_port_down.py:93,174`, `test_bgp_single_port_up.py:94`) and `dataplane/imports.py` remain unchanged against current `master`, and DCO is now green.

Nonblocking notes:
- (N1) Consider softening the PR description's "every run" / "essentially never" wording to "can falsely reject convergence and cause timeouts," since zero-loss or <=0.0001% samples could still pass before the fix.
- (N2, optional) A small unit test covering the 0.01% vs 0.0001% boundary would help guard against regressions.

Evidence limits: Static source review and retained inert differential helper/caller controls only (carried forward from the tree-identical revision); not a live Snappi/DUT/reboot test run. Hosted KVM/Elastictest CI checks are separate.

Reviewed HEAD: 919d1b292300ba25fa18c2367dc0cc6a0a42e3cf
Report: https://github.com/yxieca/sonic-review-reports/pull/48
Check the current target head/replies before using this edited draft. Nothing is submitted automatically.

## Approve with comment

Source approval draft, subject to independent reader review and current CI/external-review gates:

The one-line fix in `tests/common/snappi_tests/snappi_helpers.py:497` (`is_traffic_converged()`) removes the unintended `/ 100` double-scaling so `threshold_perentage=0.01` enforces the documented 0.01% tolerance matching `rate_difference`. Reached call sites and imports are verified unchanged against current `master`, and DCO is now green. No blocking source defects remain.

Optional nonblocking notes:
- (N1) Soften "every run" / "essentially never" in the PR description to "can falsely reject convergence and cause timeouts."
- (N2) A small unit test for the 0.01% vs 0.0001% boundary would be a useful follow-up.

Evidence limits: Static source review and retained inert differential helper/caller controls only (carried forward from the tree-identical revision); not a live Snappi/DUT/reboot test run. Hosted KVM/Elastictest CI checks are separate.

Reviewed HEAD: 919d1b292300ba25fa18c2367dc0cc6a0a42e3cf
Report: https://github.com/yxieca/sonic-review-reports/pull/48
Check the current target head/replies before using this edited draft. Nothing is submitted automatically.
