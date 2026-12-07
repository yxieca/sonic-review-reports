# Action Drafts: sonic-net/sonic-mgmt#29719

- **Target PR:** https://github.com/sonic-net/sonic-mgmt/pull/29719
- **Reviewed HEAD:** `a48f5624d9c820940261cad93c33899fcf0fd0f3`
- **Recommended Action:** `comment`

## Draft — Comment Only

```markdown
Reviewed HEAD `a48f5624d9c8` (including the `PSU_POWER_CYCLE_HANDLERS` / `@register_psu_power_cycle` refactor and added dispatch/duplicate-registration unit tests). Source looks clean with no blocking code defects; the handler-registry refactor preserves non-disruptive preflight, exact case-sensitive SKU gating, and the shared cancellable worker/recovery checks. Holding approval on two remaining readiness/metadata items plus minor non-blocking follow-ups:

1. **Physical PSU-fallback validation (R1):** The supplied testbed run skipped `test_bmcctld_power_on_delay` (no PDU wired), so full-system PSU cycling, BMC + Switch-Host `Power Loss` reboot causes, cooling-aware delay, and recovery remain unvalidated on `Arista-7060XE7-64PRS`. Please attach a passing no-PDU hardware run (with image version/branch) before merge.
2. **Backport / tested-branch metadata contradiction (R2):** The PR body checks `202608` under both Backport and Tested branch while stating `N/A; no backport requested` and leaving `master` unchecked. Please align the checkboxes and labels with the intended branch scope.
3. **Minor nits (non-blocking):**
   - `bmc_utils.py`: move `psutil.Process(worker.pid)` inside the `try:` block in `_cancel_psu_command_tree` (and guard root suspend / type `prctl` args).
   - `unit_test_bmcctld_startup.py` / `README.md`: add an explanatory comment on `except psutil.NoSuchProcess: pass` (CodeQL `#4821520303`), clean up the stale `os.killpg` assertion / "pool" naming, and list `psutil` under `README.md` top-level requirements (since `import psutil` is unconditional at module import).
4. **Clarification (non-blocking):** If the BMC recovers after a PSU cycle but the paired Switch-Host remains down, outer cleanup restores BMC readiness without explicitly powering the host back on — please confirm leaving the failed host state for diagnosis is intentional.
```

## Draft — Approve

```markdown
Reviewed HEAD `a48f5624d9c8`. The `PSU_POWER_CYCLE_HANDLERS` / `@register_psu_power_cycle` implementation, preflight-before-configuration checks, cancellable worker, and unit test coverage look solid with no blocking code defects.
```
