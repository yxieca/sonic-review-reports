# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `b8385e46bf5aa8faf026f02e3de103a26811dffc` to `91a9b8f34353ce67c4667d38830a5840e8e82f63`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

# Action drafts — sonic-buildimage#31813

Target: https://github.com/sonic-net/sonic-buildimage/pull/31813 · Reviewed HEAD: `b8385e46bf5aa8faf026f02e3de103a26811dffc` (BASE `5ac5cce51f02`) · Report: https://github.com/yxieca/sonic-review-reports/pull/220

Recheck target freshness before submitting. Existing unresolved target threads for R1 (`#discussion_r4973005725`) and R3 (`#discussion_r4995676831`) are acknowledged rather than duplicated.

## Option A — Request changes with comments

```
Reviewed at `b8385e46bf5aa8faf026f02e3de103a26811dffc` (base `master` `5ac5cce51f02`). The core `MODULE.bazel` fix (`a62737e3`, moving `github.com/openconfig/gnmi` into the existing `build_file_generation = "clean"` Gazelle override alongside `gnoi`/`gnsi`) looks clean, and the newly added `dockers/docker-dhcp-relay/python/*` MarkupSafe `3.0.4` lock refresh (`b8385e46`) matches `sonic-config-engine` / `sonic-dhcp-utilities` with consistent hashes and `lock_sha256`.

Existing unresolved target discussions already cover R1's fork-PR self-hosted runner exception (https://github.com/sonic-net/sonic-buildimage/pull/31813#discussion_r4973005725) and R3's permissive `REGISTRY_SERVER` glob in `tools/ci/runner/azure_acr_login.sh:14` (https://github.com/sonic-net/sonic-buildimage/pull/31813#discussion_r4995676831); both remain blocking and are acknowledged here rather than duplicated.

**Distinct blocking item to address before merge:**
1. **Split unrelated changes out of this OpenConfig gNMI PR (R2 — compounded at `b8385e46bf5a`):** This PR now bundles two unrelated multi-file changes into a `MODULE.bazel` OpenConfig gNMI fix whose title/description mention only gNMI:
   - Commit `63f5c2b2`: 6-file Azure ACR OAuth2 token-exchange refactor (`.github/workflows/bazel-oci.yml`, `.github/workflows/sonic-slave-images.yml`, `tools/ci/runner/azure_acr_login.sh`, `tools/bazel/tests/slave_images_workflow_test.py`, `tools/bazel/ci/README.md`, `tools/ci/runner/container-vs.md`), which also affects slave-image publisher push (`AcrPush`, unexercised here).
   - Commit `b8385e46`: 3-file `docker-dhcp-relay` Python lock refresh for MarkupSafe `3.0.4` (`dockers/docker-dhcp-relay/python/constraints.txt`, `requirements_lock.txt`, `requirements_lock.inputs.json`).
   Please split both into dedicated PRs (and revert the temporary PR-31813 workflow/test commits `6d0223ed`, `97e08c8a`, `dd346cee`) so `#31813` stays scoped strictly to `MODULE.bazel`.

**Non-blocking nits / questions:**
- `tools/ci/runner/azure_acr_login.sh:44-49` & `tools/bazel/tests/slave_images_workflow_test.py`: When splitting out the ACR PR, handle non-JSON `/oauth2/exchange` responses cleanly (avoiding a raw Python `JSONDecodeError` traceback under `set -e`) and add negative unit tests for non-JSON responses and malformed `REGISTRY_SERVER` values.
- CI status at `b8385e46bf5a`: `[OPTIONAL] VS installer in SONiC slave (AMD64)` and `[OPTIONAL] Container archive (AMD64)` still report `FAILURE`. Please confirm whether those failures are unrelated to OpenConfig gNMI.

Static source review (original full 3-role panel at `63f5c2b2d454` preserved + bounded independent SME reconciliation at `b8385e46bf5a`; no local VS installer build executed).
Full report: https://github.com/yxieca/sonic-review-reports/pull/220
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `b8385e46bf5aa8faf026f02e3de103a26811dffc` (base `master` `5ac5cce51f02`). The core `MODULE.bazel` change (`a62737e3`) looks clean, and the new `docker-dhcp-relay` MarkupSafe `3.0.4` lock refresh (`b8385e46`) is internally consistent (`lock_sha256` and 151 MarkupSafe wheel hashes match `sonic-config-engine` / `sonic-dhcp-utilities`).

Existing unresolved threads already cover the PR-31813 self-hosted runner exception (https://github.com/sonic-net/sonic-buildimage/pull/31813#discussion_r4973005725) and the `azure_acr_login.sh:14` `REGISTRY_SERVER` glob (https://github.com/sonic-net/sonic-buildimage/pull/31813#discussion_r4995676831); this comment does not repeat them. Distinct questions (comment only, no formal verdict):

1. **PR scope (`63f5c2b2` + `b8385e46`):** Could the 6-file ACR OAuth2 refactor (`63f5c2b2`, including publisher `AcrPush` validation and non-JSON `/oauth2/exchange` error handling/tests) and the 3-file `docker-dhcp-relay` MarkupSafe `3.0.4` lock refresh (`b8385e46`) be split into separate PRs so `#31813` stays scoped to OpenConfig gNMI `MODULE.bazel`?
2. **VS installer CI failure:** `[OPTIONAL] VS installer in SONiC slave (AMD64)` and `[OPTIONAL] Container archive (AMD64)` still report `FAILURE` at `b8385e46bf5a`. Is that failure unrelated to OpenConfig gNMI?

Static source review (original full 3-role panel at `63f5c2b2d454` preserved + bounded independent SME reconciliation at `b8385e46bf5a`; no local VS installer build executed).
Full report: https://github.com/yxieca/sonic-review-reports/pull/220
```
