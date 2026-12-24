## Draft: Approve with comment

Reviewed at `bd575382f78b1381dc19a7b09ad1d7e8144f8fa1`. Removing the legacy Docker 17.06.1 minimum-version gate (`docker_min`, `docker_min_ver`, `docker_ver`, `docker_is_valid`) from `Makefile.work` is clean and self-contained — none of the four removed variables is referenced anywhere else in `Makefile.work` or `Makefile`, `README.md` already documents the newer Docker 20.10.10+ prerequisite, and the full Azure build/test matrix is green.

One non-blocking observation (no change required for merge):
- **Fail-fast diagnostic when `docker` is missing or unreachable (`Makefile.work:114-125, 273-285, 379-382`):** Previously, an unreachable or missing `docker` daemon caused `docker_ver` to evaluate empty and fail during Make parse (with a misleading minimum-version error). Without that check, `DOCKER_MACHINE` silently falls back to `amd64` and Make runs parse-time `$(shell ...)` setup (Dockerfile generation, lockfile/`$(DOCKER_ROOT)` prep) before failing when a recipe invokes `docker`. A lightweight, version-independent engine-access check up front would be a nice optional follow-up if fail-fast diagnostics on misconfigured hosts matter.

Scope note: Static source review only (no local Podman or Docker build executed); pre-existing Docker-specific assumptions elsewhere in `Makefile.work` (such as `docker info | grep Architecture:` and `/var/run/docker.sock` in DooD mode) remain out of scope for this PR. Full report: https://github.com/yxieca/sonic-review-reports/pull/195

## Draft: Comment (no approval)

Reviewed at `bd575382f78b1381dc19a7b09ad1d7e8144f8fa1`. No blocking defects found — removing the 10-line Docker 17.06.1 check in `Makefile.work` leaves zero dangling variable references and clears the immediate parse-time failure under a `docker -> podman` symlink.

One non-blocking note:
- **Fail-fast diagnostic when `docker` is missing or unreachable (`Makefile.work:114-125, 273-285, 379-382`):** With the version check removed, a missing/stopped Docker daemon no longer halts Make during parse, allowing parse-time `$(shell ...)` setup (Dockerfile generation, lockfile/`$(DOCKER_ROOT)` prep) to run before failing on the first recipe `docker` call. Consider whether a lightweight version-independent `docker info >/dev/null` check is worth adding in a follow-up.

Static source review only (no local Podman build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/195
