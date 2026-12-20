# Action Draft — `sonic-net/sonic-buildimage#31813`

Target: https://github.com/sonic-net/sonic-buildimage/pull/31813 · Reviewed HEAD: `63f5c2b2d454001ebf0772b038a8b52dd09982b3` · Report: https://github.com/yxieca/sonic-review-reports/pull/220

Static source review plus local shell verification; full VS installer build was not executed locally. If the target PR has changed since `63f5c2b2d454001ebf0772b038a8b52dd09982b3`, re-check before using.

## Option A — Request changes with comments

```
Reviewed at `63f5c2b2d454001ebf0772b038a8b52dd09982b3`. The core `MODULE.bazel` fix (commit `a62737e3`, moving `github.com/openconfig/gnmi` into the existing `build_file_generation = "clean"` Gazelle override alongside `gnoi`/`gnsi`) looks clean and consistent with `0006-gnmi-build.patch`. Three blocking items remain on the current head before merge:

**Blocking:**
1. **Remove temporary PR-31813 workflow exceptions and test mock (R1)** — `.github/workflows/bazel-oci.yml:969-970, 1028, 1033-1034`, `.github/workflows/bazel-image-rules.yml:123-134`, `tools/bazel/tests/source_image_worker_test.py:88`: The temporary `pull_request.number == 31813` clauses allow subsequent pushes on fork PR #31813 to run PR-controlled code on the persistent self-hosted VS runner (`[self-hosted, linux, bazel-x64, vs]`) with Docker access and Azure managed-identity ACR authentication, and would leave PR-number-specific workflow conditions in `master`. Please revert commits `6d0223ed`, `97e08c8a`, and `dd346cee` before merge.
2. **Split the unrelated ACR OAuth2 authentication refactor into its own PR (R2)** — commit `63f5c2b2` (`.github/workflows/bazel-oci.yml`, `.github/workflows/sonic-slave-images.yml`, `tools/ci/runner/azure_acr_login.sh`, `tools/bazel/tests/slave_images_workflow_test.py`, `tools/bazel/ci/README.md`, `tools/ci/runner/container-vs.md`): Replacing `az acr login` / `ACR_SUBSCRIPTION_ID` with direct `/oauth2/exchange` affects both VS consumer pull and slave-image publisher push (`AcrPush`, not exercised here) and is unrelated to the PR's OpenConfig gNMI title/description. Please split commit `63f5c2b2` into a dedicated PR and keep #31813 scoped strictly to `MODULE.bazel`.
3. **Tighten `REGISTRY_SERVER` hostname validation in `azure_acr_login.sh` (R3)** — `tools/ci/runner/azure_acr_login.sh:14-17, 43`: The bash glob `"$1-"?*.azurecr.io` matches `/`, `@`, and `.` (for example, `sonicdev-attacker.example/.azurecr.io` or `sonicdev-x@attacker.example/.azurecr.io` passes), which would cause `curl` at line 43 to POST the managed-identity `access_token` to an unintended host. In the split-out ACR PR, please validate `$1` (`^[a-zA-Z0-9]+$`) and `REGISTRY_SERVER` (`^${1}(-[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?)?\.azurecr\.io$`) with strict single-label DNS regexes.

**Non-blocking nits / questions:**
- `tools/ci/runner/azure_acr_login.sh:44-49` & `tools/bazel/tests/slave_images_workflow_test.py`: When splitting out the ACR PR, handle non-JSON `/oauth2/exchange` responses cleanly (avoiding a raw Python `JSONDecodeError` traceback under `set -e`) and add negative unit tests for non-JSON responses and malformed `REGISTRY_SERVER` values.
- CI status: `[OPTIONAL] Image assembly contracts (amd64)` passed, but `[OPTIONAL] VS installer in SONiC slave (AMD64)` failed at step 28 (`Build sonic-vs.bin through the host Make wrapper`). Please confirm whether that failure is unrelated to OpenConfig gNMI.

Static source review plus local shell verification; full VS installer build was not executed locally.
Full report: https://github.com/yxieca/sonic-review-reports/pull/220
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `63f5c2b2d454001ebf0772b038a8b52dd09982b3`. The core `MODULE.bazel` change (`a62737e3`, moving `github.com/openconfig/gnmi` into the `build_file_generation = "clean"` Gazelle override) looks clean. A few questions before approval (comment only, no formal verdict):

1. **Temporary PR-31813 workflow exceptions (`.github/workflows/bazel-oci.yml:969-970, 1028, 1033-1034`, `.github/workflows/bazel-image-rules.yml:123-134`, `tools/bazel/tests/source_image_worker_test.py:88`):** Are commits `6d0223ed`, `97e08c8a`, and `dd346cee` ready to be reverted so the fork-PR self-hosted VS runner exception and PR-specific workflow step are removed before merge?
2. **Bundled ACR OAuth2 token-exchange refactor (commit `63f5c2b2`):** Could the 6-file `azure_acr_login.sh` / `ACR_SUBSCRIPTION_ID` refactor be split into its own PR (with publisher push validation) so #31813 stays scoped to OpenConfig gNMI `MODULE.bazel`?
3. **`REGISTRY_SERVER` validation (`tools/ci/runner/azure_acr_login.sh:14-17, 43`):** The bash glob `"$1-"?*.azurecr.io` accepts URL metacharacters like `/` and `@` (e.g. `sonicdev-attacker.example/.azurecr.io`). Could that check be tightened to strict single-label DNS regex validation (and non-JSON `/oauth2/exchange` handling + negative unit tests added) in the ACR PR?
4. **VS installer CI failure:** `[OPTIONAL] Image assembly contracts (amd64)` passed, while `[OPTIONAL] VS installer in SONiC slave (AMD64)` failed at step 28 (`Build sonic-vs.bin through the host Make wrapper`). Is that failure unrelated to OpenConfig gNMI?

Static source review plus local shell verification; full VS installer build was not executed locally.
Full report: https://github.com/yxieca/sonic-review-reports/pull/220
```
