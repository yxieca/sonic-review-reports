# Target merged — actions retired; report evidence incomplete

<!-- monitor-report146-20261214-0930 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31175 · Report: https://github.com/yxieca/sonic-review-reports/pull/146

The target merged at `2026-12-14T16:53:22Z` with terminal HEAD `97a720ada623f94d6fd6c0e77e3d32cbd9f8be16` and merge commit `d5135bcdf1647d47c759569acb67895c2b84f03d`. No verified assistant-submitted approval preceded merge. This is not a claim that the report was unused or ignored.

## Terminal finding outcomes and remaining gate

- **N1:** provisional nonblocking permissions/multi-ASIC follow-up retained; target merge does not establish a correction.
- **N2:** provisional nonblocking restart-cleanup and boot-glob follow-up retained; no additional implementation or runtime validation established here.
- **N3:** provisional fixture/description nit retained; no verified correction claimed by this lifecycle update.
- **Coverage remains incomplete:** second-general source-packet independence/provenance and final coverage-grounding reconciliation remain unresolved under the existing source-review owner. The first general, separate SME and coordinator reasoning remain retained as qualified in the preserved history. External approval and target merge do not complete these obligations.

**Ready to Archive / Coverage Incomplete.** Archival merge is held because this is not yet a verified completed full review. The report remains open, preserving its branch, original owner, source judgments and evidence gaps. Target actions and the temporary named page are retired; all earlier drafts and page links below are historical, not submission instructions. No replacement panel, new source review, target feedback, native test, CI retry or target merge was performed by this lifecycle update.

## Historical drafts — not actionable

<!-- report146-source-isolation-correction-20261209 -->
# Current review qualification — 2026-12-09

> **HELD — Coverage Incomplete.** The retained second-general call audit records reads of a prior reviewer final and panel/task receipt files outside its explicitly assigned source-only packet. Its use of read/ls tools is verified by the retained audit, but a fresh isolated independent source pass is not established by that fact. The second-general contribution is therefore not counted as qualifying independent coverage pending provenance reconciliation. The first general, separate SME, coordinator analysis and N1–N3 remain retained as provisional analysis; no new code defect or withdrawal of credited reasoning is asserted. Current recommendation HELD — Coverage Incomplete; target-action drafts inactive. No replacement panel or target feedback was started.

Target: https://github.com/sonic-net/sonic-buildimage/pull/31175

Report: https://github.com/yxieca/sonic-review-reports/pull/146

Reviewed target HEAD: `97a720ada623f94d6fd6c0e77e3d32cbd9f8be16` · BASE: `3e42d122e927d279144535a91647a88272649d5b`.

## Current issue and gate index

| ID / scope | Disposition |
| --- | --- |
| N1 | Retained provisional nonblocking permissions/multi-ASIC follow-up; no new blocker asserted. |
| N2 | Retained provisional nonblocking restart-cleanup and boot-glob follow-up. |
| N3 | Retained provisional fixture/description nit. |
| Independent coverage | Second general source-only provenance is unqualified; original compliant general/SME evidence remains retained. Coverage/grounding reconciliation must complete before a current panel verdict or feedback draft is offered. |

## Reader actions

[Named inactive status page](https://yxieca.github.io/sonic-review-reports/sonic-buildimage-31175.html) · [Target discussion](https://github.com/sonic-net/sonic-buildimage/pull/31175). Earlier drafts are historical, not submission-ready. This static assessment did not execute native tests, build an image or reproduce CI.

## Historical draft text — inactive, not authorized current feedback

# Action Drafts: sonic-net/sonic-buildimage#31175

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31175
- **Reviewed HEAD:** `97a720ada623f94d6fd6c0e77e3d32cbd9f8be16`
- **Status:** INACTIVE — independent coverage qualification unresolved.

## Approve with comment (`#approve`)

LGTM — moving Mellanox shared runtime state from `/tmp/nv-syncd-shared` to `/run/nv-syncd-shared` and isolating container `/tmp` with `--tmpfs /tmp` is clean and consistent across all 9 changed files, and both companion PRs (`sonic-sairedis#2238` and `sonic-utilities#5129`) are already merged and included in the pinned submodule SHAs.

A few nonblocking follow-ups to consider:
1. **Directory permissions / multi-ASIC subdirs (`nv-syncd-shared.service:31`, `module_host_mgmt_initializer.py:61-66`, `docker_image_ctl.j2:860`):** `/run/nv-syncd-shared` retains mode `0777` without a sticky bit (pre-existing), and Docker auto-creates per-ASIC `/run/nv-syncd-shared/$DEV` subdirs with default root permissions. Now that this directory is no longer container `/tmp`, consider tightening permissions in a follow-up.
2. **Cleanup scope & boot-cleanup note (`files/scripts/syncd.sh:70`, `nv-syncd-shared.service:30`):** Single-ASIC `rm -rf "/run/nv-syncd-shared/${DEV}"/*` still clears `pmon`-owned `sfp_ready`/`asic_ready` markers on `syncd` restart (pre-existing). Also, wrapping `ExecStart=/bin/sh -c 'rm -rf /run/nv-syncd-shared/*'` fixes a latent non-globbing bug in the old unit — worth noting in the PR description.
3. **Test fixture / PR description (`tests/conftest.py`):** `mock_nv_syncd_shared_dirs` does not redirect `Chassis.get_sfp_ready_file()`, and the PR body still leaves the "Tested branch" checkboxes marked pending.

## Comment without approval (`#comment`)

Reviewed at `97a720ada623` — the `/tmp/nv-syncd-shared` → `/run/nv-syncd-shared` migration and `--tmpfs /tmp` isolation look solid across all 9 changed files, and both companion PRs (`sonic-sairedis#2238` and `sonic-utilities#5129`) are already merged and present in the pinned submodules.

Nonblocking notes:
1. **Permissions (`nv-syncd-shared.service:31`, `module_host_mgmt_initializer.py:61-66`):** `/run/nv-syncd-shared` keeps `0777` without sticky bit (pre-existing), and per-ASIC `$DEV` subdirs are auto-created by Docker with default permissions; worth tightening in a follow-up.
2. **Cleanup scope (`syncd.sh:70`, `nv-syncd-shared.service:30`):** Single-ASIC `syncd` restart still wipes `pmon`-owned markers in `/run/nv-syncd-shared/*` (pre-existing). Wrapping `nv-syncd-shared.service` `ExecStart` in `/bin/sh -c` fixes a latent non-globbing bug — worth noting in the PR description.
3. **Tests & PR body:** Consider also redirecting `Chassis.get_sfp_ready_file()` in `conftest.py` and updating the "Tested branch" checkboxes in the PR description.
