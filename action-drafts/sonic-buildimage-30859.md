# Current action drafts — HEAD e6fca9e58708ab018a476f403210b37c74e393de

Report: https://github.com/yxieca/sonic-review-reports/pull/30

Existing Changes Requested remains active. Do not duplicate feedback.

## Questions

R1 — clarify the BMC publication scope before approval. At `e6fca9e58708ab018a476f403210b37c74e393de`, `files/build_scripts/aspeed_bmc_filter_services.py` adds `switch-platform-init.service` to the ASPEED mask. The selected initializer's BIOS lookup first tries a platform-API BIOS component and only falls back to DMI: https://github.com/sonic-net/sonic-host-services/blob/02fc85796210dfe3dfe37da14cb720d96e5be11a/scripts/switch_platform_init.py#L240-L271 . Missing DMI alone therefore does not establish that initialization always fails. Earlier CPU/chassis/boot-loader writes can occur, and a successful platform-API lookup can reach later network-stack/OS/syslog/readiness publications. The mask suppresses them all.

Please qualify the every-boot/no-data rationale against that current source and explain whether supported BMC consumers require these actual publications. If omission is the accepted product contract, state that scope; otherwise preserve required outputs through a compatible producer or split. No universal BMC telemetry regression or unconditional replacement initializer is asserted. Existing review https://github.com/sonic-net/sonic-buildimage/pull/30859#pullrequestreview-6063810197 already raises R1; this is not an instruction to duplicate it.

Review evidence is static, with original independent coverage plus a bounded rebase cross-check; no native/image/boot or hardware validation was executed. Report and history: https://github.com/yxieca/sonic-review-reports/pull/30

Questions only; no new formal verdict.

## Request changes with comments

R1 — clarify the BMC publication scope before approval. At `e6fca9e58708ab018a476f403210b37c74e393de`, `files/build_scripts/aspeed_bmc_filter_services.py` adds `switch-platform-init.service` to the ASPEED mask. The selected initializer's BIOS lookup first tries a platform-API BIOS component and only falls back to DMI: https://github.com/sonic-net/sonic-host-services/blob/02fc85796210dfe3dfe37da14cb720d96e5be11a/scripts/switch_platform_init.py#L240-L271 . Missing DMI alone therefore does not establish that initialization always fails. Earlier CPU/chassis/boot-loader writes can occur, and a successful platform-API lookup can reach later network-stack/OS/syslog/readiness publications. The mask suppresses them all.

Please qualify the every-boot/no-data rationale against that current source and explain whether supported BMC consumers require these actual publications. If omission is the accepted product contract, state that scope; otherwise preserve required outputs through a compatible producer or split. No universal BMC telemetry regression or unconditional replacement initializer is asserted. Existing review https://github.com/sonic-net/sonic-buildimage/pull/30859#pullrequestreview-6063810197 already raises R1; this is not an instruction to duplicate it.

Review evidence is static, with original independent coverage plus a bounded rebase cross-check; no native/image/boot or hardware validation was executed. Report and history: https://github.com/yxieca/sonic-review-reports/pull/30

The existing before-approval scope clarification remains unresolved.



<details><summary>Historical drafts — old revisions, not current submission instructions</summary>

# Current action drafts — HEAD a25533143fd10a1da50a936f2f82c6ff3b9dc352

Report: https://github.com/yxieca/sonic-review-reports/pull/30

Existing Changes Requested remains active. Do not duplicate feedback.

## Questions

R1 — clarify the BMC publication scope before approval. At `a25533143fd10a1da50a936f2f82c6ff3b9dc352`, `files/build_scripts/aspeed_bmc_filter_services.py` adds `switch-platform-init.service` to the ASPEED mask. The selected initializer's BIOS lookup first tries a platform-API BIOS component and only falls back to DMI: https://github.com/sonic-net/sonic-host-services/blob/02fc85796210dfe3dfe37da14cb720d96e5be11a/scripts/switch_platform_init.py#L240-L271 . Missing DMI alone therefore does not establish that initialization always fails. Earlier CPU/chassis/boot-loader writes can occur, and a successful platform-API lookup can reach later network-stack/OS/syslog/readiness publications. The mask suppresses them all.

Please qualify the every-boot/no-data rationale against that current source and explain whether supported BMC consumers require these actual publications. If omission is the accepted product contract, state that scope; otherwise preserve required outputs through a compatible producer or split. No universal BMC telemetry regression or unconditional replacement initializer is asserted. Existing review https://github.com/sonic-net/sonic-buildimage/pull/30859#pullrequestreview-6063810197 already raises R1; this is not an instruction to duplicate it.

Review evidence is static, with original independent coverage plus a bounded rebase cross-check; no native/image/boot or hardware validation was executed. Report and history: https://github.com/yxieca/sonic-review-reports/pull/30

Questions only; no new formal verdict.

## Request changes with comments

R1 — clarify the BMC publication scope before approval. At `a25533143fd10a1da50a936f2f82c6ff3b9dc352`, `files/build_scripts/aspeed_bmc_filter_services.py` adds `switch-platform-init.service` to the ASPEED mask. The selected initializer's BIOS lookup first tries a platform-API BIOS component and only falls back to DMI: https://github.com/sonic-net/sonic-host-services/blob/02fc85796210dfe3dfe37da14cb720d96e5be11a/scripts/switch_platform_init.py#L240-L271 . Missing DMI alone therefore does not establish that initialization always fails. Earlier CPU/chassis/boot-loader writes can occur, and a successful platform-API lookup can reach later network-stack/OS/syslog/readiness publications. The mask suppresses them all.

Please qualify the every-boot/no-data rationale against that current source and explain whether supported BMC consumers require these actual publications. If omission is the accepted product contract, state that scope; otherwise preserve required outputs through a compatible producer or split. No universal BMC telemetry regression or unconditional replacement initializer is asserted. Existing review https://github.com/sonic-net/sonic-buildimage/pull/30859#pullrequestreview-6063810197 already raises R1; this is not an instruction to duplicate it.

Review evidence is static, with original independent coverage plus a bounded rebase cross-check; no native/image/boot or hardware validation was executed. Report and history: https://github.com/yxieca/sonic-review-reports/pull/30

The existing before-approval scope clarification remains unresolved.


<details><summary>Historical drafts — superseded</summary>

# Inactive historical drafts — sonic-buildimage30859

Current HEAD `a25533143fd10a1da50a936f2f82c6ff3b9dc352` has not completed current-source evidence qualification. Do not submit historical drafts or replay the existing R1 review. See https://github.com/yxieca/sonic-review-reports/pull/30.

<details><summary>Previously prepared feedback — historical, not active</summary>

# Current response drafts: sonic-buildimage #30859

## Questions
Thank you for the source explanation. The missing-DMI rationale is supported conditionally; the pre-failure publication details below still need an accepted scope decision.

R1 — narrow the BMC publication scope answer. In selected sonic-host-services@7f82db2 scripts/switch_platform_init.py::main, a missing DMI BIOS-version file does stop later network-stack/OS/SYSLOG/readiness writes, but earlier PORT_TABLE:CPU, possible CHASSIS_INFO firmware-version and SW_COMP_INFO|boot_loader name/parent writes can already persist. The latter two occur before write_sw_bootloader_paths reads /sys/devices/virtual/dmi/id/bios_version. Therefore “no SW_COMP_INFO rows/no data removed” is broader than the source supports. write_host_paths is not called by main, so HOST_STATS is not a later output newly lost to this mask.

The image’s selected sonic-mgmt-common@c49a9496 xfmr_platform.go can discover/read partial boot-loader records, and ASPEED includes the gNMI/common package path; that does not prove a supported BMC client requires those records or a universal telemetry failure. The separate ASPEED platform-init only installs wheels/symlinks and is not a replacement metadata publisher.

Please correct the partial-write premise and state whether those pre-DMI outputs are intentionally optional/unsupported for supported BMC consumers. If their omission is accepted, the mask can be evaluated on that contract without demanding a replacement unconditionally. If required, preserve them with a BMC-compatible producer or split incompatible responsibilities. This remains a before-approval scope acceptance question, not a proved high-severity hardware regression or evidence that every BMC must publish every NOS table.

ReviewedHEAD7d9e0caac5be00833b484fa69e41d1873a83f89a BASE71d15c250208c374511b9a6fced4c1bfd9325837. Original full panel retained at unchanged source, new independent general/separate-SME reply/caller/consumer source reconciliation plus coordinator grounding. No boot/Redis/service/systemd/native/DUT/build/install/HW/network operations; source-only in-memory control is not device validation. Report: https://github.com/yxieca/sonic-review-reports/pull/30. Existing Changes Requested6063810197 remains unchanged; do not duplicate feedback or treat this draft as an authorized review edit.

## Request changes clarification
The existing R1 scope condition remains pending reviewer acceptance of the corrected publication facts. Do not resubmit an already-filed review without a new decision.

R1 — narrow the BMC publication scope answer. In selected sonic-host-services@7f82db2 scripts/switch_platform_init.py::main, a missing DMI BIOS-version file does stop later network-stack/OS/SYSLOG/readiness writes, but earlier PORT_TABLE:CPU, possible CHASSIS_INFO firmware-version and SW_COMP_INFO|boot_loader name/parent writes can already persist. The latter two occur before write_sw_bootloader_paths reads /sys/devices/virtual/dmi/id/bios_version. Therefore “no SW_COMP_INFO rows/no data removed” is broader than the source supports. write_host_paths is not called by main, so HOST_STATS is not a later output newly lost to this mask.

The image’s selected sonic-mgmt-common@c49a9496 xfmr_platform.go can discover/read partial boot-loader records, and ASPEED includes the gNMI/common package path; that does not prove a supported BMC client requires those records or a universal telemetry failure. The separate ASPEED platform-init only installs wheels/symlinks and is not a replacement metadata publisher.

Please correct the partial-write premise and state whether those pre-DMI outputs are intentionally optional/unsupported for supported BMC consumers. If their omission is accepted, the mask can be evaluated on that contract without demanding a replacement unconditionally. If required, preserve them with a BMC-compatible producer or split incompatible responsibilities. This remains a before-approval scope acceptance question, not a proved high-severity hardware regression or evidence that every BMC must publish every NOS table.

ReviewedHEAD7d9e0caac5be00833b484fa69e41d1873a83f89a BASE71d15c250208c374511b9a6fced4c1bfd9325837. Original full panel retained at unchanged source, new independent general/separate-SME reply/caller/consumer source reconciliation plus coordinator grounding. No boot/Redis/service/systemd/native/DUT/build/install/HW/network operations; source-only in-memory control is not device validation. Report: https://github.com/yxieca/sonic-review-reports/pull/30. Existing Changes Requested6063810197 remains unchanged; do not duplicate feedback or treat this draft as an authorized review edit.

</details>

</details>

</details>
