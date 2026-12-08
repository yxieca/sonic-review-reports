# Archived source review — target MERGED

<!-- terminal-archive-report139-20261208 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31203 · Report: https://github.com/yxieca/sonic-review-reports/pull/139

The target merged at `2026-12-08T21:19:44Z` with merge commit `3025a5cf699e27642962ab91968f3b85c046feda` and terminal target HEAD `dda4718bdc27ba1f5863614d49c284f16170ebeb`. No assistant-submitted target approval is present in the terminal review receipts. Other reviewers approved independently; no inference that the report was ignored or unused is made.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Built-image verification and alias note remain nonblocking validation limits; target merge does not supply missing built-image evidence. |
| N2 | Inherited symlink hardening note remains optional; target merge does not establish a correction. |
| Coverage | Published direct review declares two independent general passes plus separate SME and coordinator grounding. Original larger issue102 intake history is retained separately; archival does not silently certify its prior three-general obligation. No new source or native review during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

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
