# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `a3e33ac159658b6b686f4fc99aceb952bd437ff8` to `f1ad29659914d57c32cc8002ae2e6c68f8418562`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

## Draft: Comment (no approval)

Static review of preparatory host Python lock staging at `a3e33ac159658b6b686f4fc99aceb952bd437ff8` found no blocking source defect. Original independent source coverage is reused after a bounded rebase SME and contribution/integration check; no new native build, lock regeneration, multi-architecture or runtime test was performed. Current CI and follow-up consumer dependency/ownership validation remain separate.

Optional, nonblocking follow-ups:
- `renovate.json:92–102`: confirm the generated `requires.in` rule's repository-wide scope and intended vulnerability-alert behavior; no unsafe update is established here.
- `files/host-python/requirements.in` and `files/build_templates/sonic_debian_extension.j2:357`: clarify Debian-versus-pip ownership of `systemd-python` and whether optional Kubernetes packages are intentionally outside this preparatory lock before switching the installer.
- `scripts/host_python_requires.py:15–30`: consider explicit parsing errors/roots validation and a generated-input freshness check. Existing supported inputs are unchanged; this is not an approval condition.
- `files/host-python/requires.in:4,6,13–14,17–18`: duplicate intersecting constraints are cosmetic only.

Review report and evidence limits: https://github.com/yxieca/sonic-review-reports/pull/173


## Draft: Approve with comment

Source acceptance for preparatory lock staging only; this does not approve follow-up consumer activation or certify runtime/FIPS/multi-architecture readiness.

Static review of preparatory host Python lock staging at `a3e33ac159658b6b686f4fc99aceb952bd437ff8` found no blocking source defect. Original independent source coverage is reused after a bounded rebase SME and contribution/integration check; no new native build, lock regeneration, multi-architecture or runtime test was performed. Current CI and follow-up consumer dependency/ownership validation remain separate.

Optional, nonblocking follow-ups:
- `renovate.json:92–102`: confirm the generated `requires.in` rule's repository-wide scope and intended vulnerability-alert behavior; no unsafe update is established here.
- `files/host-python/requirements.in` and `files/build_templates/sonic_debian_extension.j2:357`: clarify Debian-versus-pip ownership of `systemd-python` and whether optional Kubernetes packages are intentionally outside this preparatory lock before switching the installer.
- `scripts/host_python_requires.py:15–30`: consider explicit parsing errors/roots validation and a generated-input freshness check. Existing supported inputs are unchanged; this is not an approval condition.
- `files/host-python/requires.in:4,6,13–14,17–18`: duplicate intersecting constraints are cosmetic only.

Review report and evidence limits: https://github.com/yxieca/sonic-review-reports/pull/173


<details><summary>Historical inactive drafts — do not submit</summary>

## Revision freshness warning — 2026-12-18 UTC

<!-- monitor173-stale-rebase-20261218-0930 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31598 · Report: https://github.com/yxieca/sonic-review-reports/pull/173

**Needs Report Update / Coverage Incomplete. Target action drafts are inactive.** The target changed from previously observed HEAD `aec8ac653b4146bbcc9d212b032d8f258c33b9cd` to HEAD `a3e33ac159658b6b686f4fc99aceb952bd437ff8` / BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`. Earlier findings, conclusions and validation below apply only to their recorded revisions, not automatically to this new head. This freshness warning is not a new source assessment or an assertion that historical findings remain unfixed. Original coverage, independent review evidence, decisions and discussion history are preserved. No target feedback or CI retry has been performed by this monitor.

<details><summary>Historical inactive drafts — do not submit</summary>

# Action Drafts: sonic-net/sonic-buildimage#31598

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31598
- **Reviewed HEAD:** `aec8ac653b4146bbcc9d212b032d8f258c33b9cd`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/173

## Approve with comment (`#approve`)

```markdown
Reviewed at `aec8ac653b4146bbcc9d212b032d8f258c33b9cd`. Looks good to merge as a preparatory lock.

`files/host-python/requirements_lock.txt` cleanly stages a universal Python 3.13 lock from `files/host-python/requirements.in` and `files/host-python/requires.in`, `scripts/host_python_requires.py` reproduces `requires.in` byte-for-byte from `tools/bazel/image/vs/python/requirements.in` and `BUILD.bazel`, `Python locks match their sources` passes at this head, and nothing consumes the lock yet.

A few minor non-blocking notes/questions (not blocking merge):
1. `renovate.json:92-102`: Both `**/requires.in` and `files/host-python/**` use `"enabled": false`, which `vulnerabilityAlerts` overrides. If you want Renovate to never edit the generated `requires.in` even during a security alert (and avoid matching unrelated future `requires.in` files), consider excluding `files/host-python/requires.in` via `pip-compile` `ignorePaths` or scoping the glob.
2. `files/host-python/requirements.in` vs `files/build_templates/sonic_debian_extension.j2:356-357,1242-1259`: `systemd-python` is pip-installed unconditionally in `sonic_debian_extension.j2` but mapped to Debian `python3-systemd` in Bazel (`tools/bazel/image/vs/python/BUILD.bazel:80`); a brief comment noting Debian ownership (and confirming optional `include_kubernetes_master` packages are out of scope) would help when H2 wires Make to the lock.
3. `scripts/host_python_requires.py:15-30`: `spec` is unused, and the single-line `roots = ... [...]` regex has no non-empty guard if `BUILD.bazel` is ever line-wrapped; a `--check` mode or non-empty assertion is a nice follow-up.

Static source review only (no local build executed; multi-arch wheel/sdist validation and #31615 Debian/FIPS `cryptography` protections remain prerequisites before consumer activation). Full report: https://github.com/yxieca/sonic-review-reports/pull/173
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `aec8ac653b4146bbcc9d212b032d8f258c33b9cd`. No blocking defects found; `scripts/host_python_requires.py` reproduces `files/host-python/requires.in` byte-for-byte, `Python locks match their sources` passes at this head, and nothing consumes the lock yet.

A few non-blocking questions/nits:
1. `renovate.json:92-102`: Because `vulnerabilityAlerts` overrides `"enabled": false` (and lines 103-112 enable automerge for vulnerability alerts), could a security alert on a package pinned in `files/host-python/requires.in` (e.g., `netaddr==0.8.0`, `scp==0.14.5`, `protobuf<8,>=5.29.6`) cause Renovate to edit the generated `requires.in` directly? Scoping or using `ignorePaths` for `files/host-python/requires.in` would prevent that.
2. `files/host-python/requirements.in` vs `files/build_templates/sonic_debian_extension.j2:356-357,1242-1259`: Worth noting why `systemd-python` is omitted (Debian `python3-systemd` ownership in Bazel vs `pip3 install systemd-python` in Make) and confirming optional `include_kubernetes_master` packages are intentionally out of scope.
3. `scripts/host_python_requires.py:15-30`: `spec` is unused, and the single-line `roots = ... [...]` regex would fail if `BUILD.bazel` wraps that list across lines. Worth guarding `roots` non-empty and eventually checking `requires.in` freshness in CI.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/173
```

</details>

</details>
