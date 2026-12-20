# Action drafts — sonic-buildimage#31616

Target: https://github.com/sonic-net/sonic-buildimage/pull/31616

Reviewed HEAD: `0fe206e69c33c8e3d9dc34a5e7269af40db42fdf`. Report: https://github.com/yxieca/sonic-review-reports/pull/221. Recheck freshness before use.

## Draft: Approve with comment

```markdown
Reviewed at `0fe206e69c33c8e3d9dc34a5e7269af40db42fdf` (base `master` `c204ca91d95b`).

Isolating the gNOI protobuf code generator (`grpcio-tools==1.71.0`) into its own `@gnoi_generator_pip` hub (`src/sonic-py-common/generator/requirements_lock.txt` with `--no-emit-package` for `grpcio`, `protobuf`, `setuptools`, and `typing-extensions`) cleanly unblocks raising the shared config-engine runtime lock and `docker-platform-monitor` (Make + Bazel) to `grpcio==1.85.4` and `protobuf==7.36.2`. Verified `MODULE.bazel`, all four `generator_requirement("grpcio-tools")` consumers (`src/sonic-py-common/BUILD.bazel`, `tools/bazel/tests/BUILD.bazel`), automatic lock-check coverage in `tools/bazel/ci/check_python_locks.py`, Make/Bazel pin alignment in `docker-platform-monitor`, and the `renovate.json` grouping split. Static review found no blocking defects and CI is green.

Two non-blocking notes:
1. **Renovate & docs for the generator lock (`renovate.json:143-159`, `src/sonic-py-common/generator/requirements.in`, `src/sonic-py-common/README.bazel.md`):** Consider including `src/sonic-py-common/generator/requirements.in` in the `grpcio in sonic-slave-trixie` Renovate group (dropping `matchManagers: ["custom.regex"]` as on the pmon/config-engine rule) so Renovate keeps `sonic-slave-trixie` and the Bazel generator in sync, and optionally document the generator lock's `--no-emit-package` regeneration flags in `README.bazel.md`.
2. **Merge order:** As noted in the PR description, please ensure `#31604` and the `sonic-platform-daemons#1026` submodule bump land first (and rebase if needed) before merging.

Static source review only (no local Bazel build or gNOI regeneration run). Full report: https://github.com/yxieca/sonic-review-reports/pull/221

AI-assisted source assessment; the submitting reviewer has reviewed this text.
```

## Draft: Comment (no approval)

```markdown
Reviewed at `0fe206e69c33c8e3d9dc34a5e7269af40db42fdf` (base `master` `c204ca91d95b`).

Static review found no blocking defects: the `@gnoi_generator_pip` hub isolation, `--no-emit-package` exclusions, automatic `check_python_locks.py` coverage, `docker-platform-monitor` Make/Bazel pin alignment (`grpcio==1.85.4`, `grpcio-tools==1.85.4`, `protobuf==7.36.2`), and `renovate.json` grouping look clean, and CI is green.

Two minor non-blocking notes:
1. **Renovate & docs (`renovate.json:143-159`, `src/sonic-py-common/generator/requirements.in`, `src/sonic-py-common/README.bazel.md`):** Worth considering whether `src/sonic-py-common/generator/requirements.in` should join the `grpcio in sonic-slave-trixie` Renovate group so Renovate bumps both together, and optionally noting the generator lock's `--no-emit-package` regeneration command in `README.bazel.md`.
2. **Merge order:** Confirm `#31604` and the `sonic-platform-daemons#1026` submodule bump land first (as documented in the PR description) before merging.

Static source review only (no local Bazel build or gNOI regeneration run). Full report: https://github.com/yxieca/sonic-review-reports/pull/221

AI-assisted source assessment; the submitting reviewer has reviewed this text.
```

