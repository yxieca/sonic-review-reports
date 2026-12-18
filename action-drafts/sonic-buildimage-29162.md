# Action Drafts: sonic-net/sonic-buildimage#29162

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/29162
- **Reviewed HEAD:** `c5654a82056b968c612af017ffa5e1126cd6b08e`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/170

## Request changes with comments (`#request-changes`)

```markdown
Reviewed at `c5654a82056b968c612af017ffa5e1126cd6b08e`. The wheel metadata and template-mapping parity in `src/sonic-frr-mgmt-framework/BUILD.bazel` (`py_wheel`) looks carefully built, but there are 4 blocking issues before this can merge:

1. **Competing Bazel workspace root conflicts with current `master` (`.bazelrc`, `.bazelversion`, `BUILD.bazel`, `MODULE.bazel`, `MODULE.bazel.lock`):** Current `master` already has a full Bazel workspace root pinned to Bazel `8.5.1` (`bazel_compatibility = [">=8.5.1", "<=8.5.1"]`) with `.sonic`-patched rule modules (`rules_python 1.9.0.sonic.2`, `tar.bzl 0.10.5.sonic.2`, `bazel_skylib 1.9.2`). This PR's from-scratch Bazel `8.6.0` root files, placeholder `.bazelrc`, and lockfile directly conflict with `master`. Please rebase onto current `master`, drop the root file additions, and integrate only `src/sonic-frr-mgmt-framework` into `master`'s existing `MODULE.bazel`.
2. **`sonic-build-infra` submodule points to a personal fork (`.gitmodules:161-163`, `MODULE.bazel:14-18`):** Adding `[submodule "sonic-build-infra"]` with `url = https://github.com/oikox/sonic-build-infra.git` introduces a build-infrastructure dependency on a personal fork and contradicts `master`'s official `sonic-build-infra` Bzlmod module from `sonic-net/sonic-bazel-registry`. Please remove the submodule/override and use `master`'s official `sonic-build-infra` dependency.
3. **Bazel unit tests run against `netaddr 1.3.0` instead of `netaddr==0.8.0` (`src/sonic-frr-mgmt-framework/bazel/pyproject.toml:20`, `bazel/uv.lock:38-44`):** Both `setup.py` and `py_wheel(requires=...)` strictly pin `netaddr==0.8.0`, but `bazel/pyproject.toml` leaves `netaddr` unpinned and `uv.lock` resolves `1.3.0`. Please pin `netaddr==0.8.0` in the Bazel test dependency manifest (or align with `master`'s `rules_python` `pip.parse` lock).
4. **`:install` tar target diverges from `:wheel` (`src/sonic-frr-mgmt-framework/BUILD.bazel:114-136`):** `tar(name = "install")` hardcodes `frrcfgd/__init__.py` and `frrcfgd/frrcfgd.py` separately from `frrcfgd_lib`'s glob and omits `*.dist-info/` metadata (and `tests/`), so it is not equivalent to `pip3 install <wheel>` and can silently miss new modules added under `frrcfgd/`. Please derive `:install` from `:wheel` (preserving `dist-info/` and package files) or explicitly narrow its scope without duplicating the source list.

Non-blocking nits: `src/sonic-frr-mgmt-framework/MODULE.bazel:10` uses placeholder version `"0.0.0"` for `sonic-build-infra` (preventing standalone resolution), `aspect_rules_py`'s unstable `uv` extension diverges from `master`'s `rules_python` `pip.parse`, and CI (`Azure.sonic-buildimage`) is currently red on KVM t0/t0-vpp without Bazel CI coverage.

Static source review only (no local Bazel build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/170
```

## Comment as questions, no verdict (`#questions`)

```markdown
Reviewed at `c5654a82056b968c612af017ffa5e1126cd6b08e`. A few questions before this moves forward:

1. Since `master` now already has a full Bazel `8.5.1` workspace root (`.bazelrc`, `.bazelversion`, `BUILD.bazel`, `MODULE.bazel`, and registry-based `sonic-build-infra`), is the plan to rebase this PR onto current `master` and keep only the `src/sonic-frr-mgmt-framework` migration (dropping the competing root files and the `oikox/sonic-build-infra.git` submodule)?
2. `src/sonic-frr-mgmt-framework/bazel/pyproject.toml` leaves `netaddr` unpinned so `bazel/uv.lock` resolves `1.3.0`, whereas `setup.py` and `py_wheel` pin `netaddr==0.8.0` — should the Bazel test dependency be pinned to `0.8.0` (or moved to `master`'s `rules_python` `pip.parse` lock) to preserve Make/Bazel test parity?
3. `tar(name = "install")` (`src/sonic-frr-mgmt-framework/BUILD.bazel:114-136`) hardcodes `frrcfgd/__init__.py` and `frrcfgd/frrcfgd.py` and omits `*.dist-info/` metadata — is omitting `dist-info/` intentional for image layers, or should `:install` be derived from `:wheel` so it stays in sync with `pip3 install`?

Note: `Azure.sonic-buildimage` is also currently red on KVM t0/t0-vpp at this head, and no Bazel CI job ran on this older base.

Static source review only (no local Bazel build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/170
```
