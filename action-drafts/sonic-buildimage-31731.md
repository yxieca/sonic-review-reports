# Action Draft — `sonic-net/sonic-buildimage#31731`

Target: https://github.com/sonic-net/sonic-buildimage/pull/31731 · Reviewed HEAD: `682064ff49b666b8b142e147585d9e54a294e1b5` · Report: https://github.com/yxieca/sonic-review-reports/pull/211

Static source review only; no tests, builds, or live publication were run. This draft reflects coverage up to the reviewed HEAD above; if the PR has since changed, re-check before using it.

## Option A — Request changes with comments

```
Reviewed at `682064ff49b666b8b142e147585d9e54a294e1b5`. The dependency-resolution rationale for moving `protobuf` to `>=6.33.5,<7` (snappi 1.73.0, grpcio 1.80.1, keeping the CVE-2026-0994 floor) is sound and CI is green. One blocking item before merge:

**Blocking:**
- **Removing transitive `grpcio-tools` breaks `sonic-mgmt`'s `tests/build-gnmi-stubs.sh` when SAI validation is enabled (R1)** — `dockers/docker-sonic-mgmt/Dockerfile.j2:104` (dependency block 60-137): moving to `snappi 1.73.0` drops the transitive `grpcio-tools` dependency that `snappi 1.53.0` used to pull in, and `Dockerfile.j2` doesn't declare `grpcio-tools` explicitly. `sonic-mgmt/tests/build-gnmi-stubs.sh:42` runs `python -m grpc_tools.protoc ...` during the pytest session startup hook whenever SAI validation is enabled (`--disable_sai_validation=false`), and does not self-install `grpcio-tools`. Since that flag defaults to `true`, default CI runs don't exercise this path, but any SAI-validation-enabled test run would fail with `No module named grpc_tools`. Please either add a `grpcio-tools` constraint compatible with `protobuf>=6.33.5,<7`/`grpcio~=1.80.0` to `Dockerfile.j2`, or have `build-gnmi-stubs.sh` provision its own `grpcio-tools`.

**Optional non-blocking nits:**
- `dockers/docker-sonic-mgmt/Dockerfile.j2:95-97,104-105`: the PR's verification list covers `snappi.api(...)` and `sonic_grpc.gnoi` import/round-trip, but not an explicit runtime smoke test for `pygnmi==0.8.15` (patches `0004`/`0005`) or `opentelemetry-exporter-otlp==1.41.0` under `protobuf 6.33.6`. Recording a quick import/parse check would close that gap.
- `dockers/docker-sonic-mgmt/Dockerfile.j2:31,171-178`: `dash_api` stubs are generated with Ubuntu 24.04's system `protoc` while the venv runtime moves to `protobuf 6.33.x` — worth tracking for a future `protobuf` 7.x bump.

Full report: https://github.com/yxieca/sonic-review-reports/pull/211
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `682064ff49b666b8b142e147585d9e54a294e1b5`. The protobuf/snappi/grpcio resolution is internally consistent and CI is green. One question before approval:

1. **`grpcio-tools` removal and `sonic-mgmt`'s `tests/build-gnmi-stubs.sh` (`dockers/docker-sonic-mgmt/Dockerfile.j2:104`):** moving to `snappi 1.73.0` drops the transitive `grpcio-tools` dependency. `sonic-mgmt/tests/build-gnmi-stubs.sh` runs `python -m grpc_tools.protoc` when SAI validation is enabled (default off). Should `grpcio-tools` be added back explicitly, or should `build-gnmi-stubs.sh` self-provision it, to avoid breaking SAI-validation-enabled test runs?

Static source review only; no tests, builds, or live publication were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/211
```
