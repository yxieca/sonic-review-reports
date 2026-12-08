# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-buildimage/pull/31203
Reviewed HEAD: `dda4718bdc27ba1f5863614d49c284f16170ebeb`
Report: https://github.com/yxieca/sonic-review-reports/pull/139
Updated: 2026-12-08

## Approve (`#approve`)

```markdown
Reviewed at `dda4718bdc27` (static source review only; all 34 CI checks passing).

Looks good — clean, minimal Aspeed-only fix:
- `files/build_scripts/aspeed_bmc_filter_services.py:41-45` adds `'smartmontools.service'` (Debian's canonical unit name) to `BMC_EXCLUDED_SERVICES`, which strips its `*.wants` enablement symlink and masks `/etc/systemd/system/smartmontools.service -> /dev/null` during Aspeed BMC image assembly (`sonic_debian_extension.j2:1630-1652`).
- Removes `smartmontools` from `sysmonitor.py`'s wants-based service discovery so eMMC-only Aspeed BMCs reach `sysready-status` ready without affecting non-Aspeed images or uninstalling `smartctl`.

*(Nonblocking note: built-image verification output is already requested in `#6124738279`, and pre-existing `os.path.exists()` symlink handling in `mask_services_in_filesystem()` can be hardened separately if needed.)*

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/139
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `dda4718bdc27` (static source review only; all 34 CI checks passing).

No blocking findings identified: adding `'smartmontools.service'` to `BMC_EXCLUDED_SERVICES` in `files/build_scripts/aspeed_bmc_filter_services.py:41-45` targets Debian's canonical unit, is scoped to Aspeed BMC builds, and cleanly resolves `sysmonitor.py` reporting the `-q nodev0` exited unit as `Down`.

Optional nonblocking notes:
- Built-image verification of `systemctl is-enabled smartmontools` and `show system-health sysready-status` (already requested in `#6124738279`) will close the minor gap between runtime `systemctl disable/mask` and `mask_services_in_filesystem()`.
- Pre-existing `os.path.exists(mask_file)` in `aspeed_bmc_filter_services.py:193-208` could be hardened to `os.path.lexists()` in a separate follow-up (does not affect `smartmontools.service`).

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/139
```
