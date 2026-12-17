# Action Drafts: sonic-net/sonic-platform-daemons#1037

- **Target PR:** https://github.com/sonic-net/sonic-platform-daemons/pull/1037
- **Reviewed HEAD:** `6a2164c61db338df3818fe11c9c6fdbc80f37ec5`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/169

## Approve with comment (`#approve`)

```markdown
Reviewed at `6a2164c61db338df3818fe11c9c6fdbc80f37ec5`. Looks good to merge.

This cleanly restores `grpcio-tools==1.71.0` in `bazel/requirements-codegen.in`, regenerates `bazel/requirements-codegen-lock.txt` consistently against `bazel/requirements-codegen-constraints.txt` (updating only `wheel` to `0.46.3`), scopes `renovate.json` to avoid isolated `grpcio-tools` bumps, and resolves the earlier isolated-build concern in `sonic-ycabled/setup.py` via `GRPC_TOOLS_VERSION`. All CI checks are green at this head.

A couple of minor non-blocking nits (not blocking merge):
1. `sonic-ycabled/setup.py:29` imports `packaging.version.Version`, while `setup_requires` (lines 97–100) only lists `'wheel'` and `'grpcio-tools'`. Active Make (`python3 -m build -n`), isolated PEP 517 (`wheel>=0.46`), and Bazel builds all have `packaging` transitively, so this works today, though adding `'packaging'` explicitly to `setup_requires` would protect minimal `setup.py` environments.
2. In `sonic-ycabled/setup.py:31-32` and `renovate.json:15`, "need grpcio and protobuf at least as new as the generator" could be phrased as "runtime versions required by the generator" since `grpcio` and `protobuf` have separate version series.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/169
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `6a2164c61db338df3818fe11c9c6fdbc80f37ec5`. No blocking issues found; all CI checks are green and the isolated-build fix via `GRPC_TOOLS_VERSION` cleanly addresses the prior feedback.

A few minor non-blocking notes/questions:
1. `sonic-ycabled/setup.py:29` imports `from packaging.version import Version`, while `setup_requires` (lines 97–100) only declares `'wheel'` and `'grpcio-tools'`. All active Make/PEP 517/Bazel paths pull `packaging` transitively today, but declaring `'packaging'` in `setup_requires` would make the dependency explicit for minimal `setup.py` environments.
2. Note that when a Make container runs with a newer `grpcio-tools` before `GRPC_VERSION`/`PROTOBUF_VERSION` are bumped, the wheel's `install_requires` still floors at `1.71.0`/`5.29.6` (relying on coordinated container runtime pins during the transition).
3. In `sonic-ycabled/setup.py:31-32` and `renovate.json:15`, "at least as new as the generator" could be tightened to "at least as new as the runtime versions required by that generator" since `grpcio` and `protobuf` have separate version series.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/169
```
