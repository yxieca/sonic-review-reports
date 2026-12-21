# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-20:** The target advanced from reviewed `63f5c2b2d454001ebf0772b038a8b52dd09982b3` to `b8385e46bf5aa8faf026f02e3de103a26811dffc`. The new revision has not completed changed-scope reconciliation. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are stale and must not be submitted until report, target revision and discussion are reconciled. This is not a new verdict or acceptance of any fix.

# Action drafts — sonic-buildimage#31813

Target: https://github.com/sonic-net/sonic-buildimage/pull/31813

Reviewed HEAD: `63f5c2b2d454001ebf0772b038a8b52dd09982b3`. Report: https://github.com/yxieca/sonic-review-reports/pull/220. Recheck freshness before use.

## Option A — Request changes with comments

```
Reviewed at `63f5c2b2d454001ebf0772b038a8b52dd09982b3`. The core `MODULE.bazel` fix (commit `a62737e3`, moving `github.com/openconfig/gnmi` into the existing `build_file_generation = "clean"` Gazelle override alongside `gnoi`/`gnsi`) looks clean and consistent with `0006-gnmi-build.patch`. The existing R1 runner-trust concern remains unresolved in https://github.com/sonic-net/sonic-buildimage/pull/31813#discussion_r4973005725; it is acknowledged here rather than duplicated. Two distinct prepared items remain:

**Blocking:**
1. **Split the unrelated ACR OAuth2 authentication refactor into its own PR (R2)** — commit `63f5c2b2` (`.github/workflows/bazel-oci.yml`, `.github/workflows/sonic-slave-images.yml`, `tools/ci/runner/azure_acr_login.sh`, `tools/bazel/tests/slave_images_workflow_test.py`, `tools/bazel/ci/README.md`, `tools/ci/runner/container-vs.md`): Replacing `az acr login` / `ACR_SUBSCRIPTION_ID` with direct `/oauth2/exchange` affects both VS consumer pull and slave-image publisher push (`AcrPush`, not exercised here) and is unrelated to the PR's OpenConfig gNMI title/description. Please split commit `63f5c2b2` into a dedicated PR and keep #31813 scoped strictly to `MODULE.bazel`.
2. **Tighten `REGISTRY_SERVER` hostname validation in `azure_acr_login.sh` (R3)** — `tools/ci/runner/azure_acr_login.sh:14-17, 43`: The bash glob `"$1-"?*.azurecr.io` matches `/`, `@`, and `.` (for example, `sonicdev-attacker.example/.azurecr.io` or `sonicdev-x@attacker.example/.azurecr.io` passes), which would cause `curl` at line 43 to POST the managed-identity `access_token` to an unintended host. In the split-out ACR PR, please validate `$1` (`^[a-zA-Z0-9]+$`) and `REGISTRY_SERVER` (`^${1}(-[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?)?\.azurecr\.io$`) with strict single-label DNS regexes.

**Non-blocking nits / questions:**
- `tools/ci/runner/azure_acr_login.sh:44-49` & `tools/bazel/tests/slave_images_workflow_test.py`: When splitting out the ACR PR, handle non-JSON `/oauth2/exchange` responses cleanly (avoiding a raw Python `JSONDecodeError` traceback under `set -e`) and add negative unit tests for non-JSON responses and malformed `REGISTRY_SERVER` values.
- CI status: `[OPTIONAL] Image assembly contracts (amd64)` passed, but `[OPTIONAL] VS installer in SONiC slave (AMD64)` failed at step 28 (`Build sonic-vs.bin through the host Make wrapper`). Please confirm whether that failure is unrelated to OpenConfig gNMI.

Static source review; earlier coordinator shell verification is reused, not rerun here. Full VS installer build was not executed locally.
Full report: https://github.com/yxieca/sonic-review-reports/pull/220
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `63f5c2b2d454001ebf0772b038a8b52dd09982b3`. The core `MODULE.bazel` change (`a62737e3`, moving `github.com/openconfig/gnmi` into the `build_file_generation = "clean"` Gazelle override) looks clean. The existing R1 runner-trust discussion remains unresolved (https://github.com/sonic-net/sonic-buildimage/pull/31813#discussion_r4973005725); this comment does not repeat it. Distinct questions (comment only, no formal verdict):

1. **Bundled ACR OAuth2 token-exchange refactor (commit `63f5c2b2`):** Could the 6-file `azure_acr_login.sh` / `ACR_SUBSCRIPTION_ID` refactor be split into its own PR (with publisher push validation) so #31813 stays scoped to OpenConfig gNMI `MODULE.bazel`?
2. **`REGISTRY_SERVER` validation (`tools/ci/runner/azure_acr_login.sh:14-17, 43`):** The bash glob `"$1-"?*.azurecr.io` accepts URL metacharacters like `/` and `@` (e.g. `sonicdev-attacker.example/.azurecr.io`). Could that check be tightened to strict single-label DNS regex validation (and non-JSON `/oauth2/exchange` handling + negative unit tests added) in the ACR PR?
3. **VS installer CI failure:** `[OPTIONAL] Image assembly contracts (amd64)` passed, while `[OPTIONAL] VS installer in SONiC slave (AMD64)` failed at step 28 (`Build sonic-vs.bin through the host Make wrapper`). Is that failure unrelated to OpenConfig gNMI?

Static source review; earlier coordinator shell verification is reused, not rerun here. Full VS installer build was not executed locally.
Full report: https://github.com/yxieca/sonic-review-reports/pull/220
```

