## Draft: Approve with comment

Reviewed at `da6af5bb1cbc7489ad518b30c61c92130bc9953f`. The incremental release `rules_distroless@0.9.4.sonic.28` is a small, well-scoped addition over `0.9.4.sonic.27` (2 added files, 9 modified, 136 unchanged across the module directory). The new `deb_payload` repository rule and `DebPayloadInfo` provider cleanly add lazy, content-addressed Debian payload sharing (`:prepared_data`, `:prepared_packages`) alongside the existing `:data`/`:raw_data`/`:packages` targets without touching them. Static review found no blocking source defects.

Before merging, please:
1. **Re-run the ARM64 `Validate module` CI job** — it failed due to a runner proxy connection issue (`Unable to connect to 10.43.32.189:3128`) during Debian APT setup, before Bazel validation started. This looks like infra flakiness rather than a code issue, but needs a green run.

Non-blocking suggestions:
- Clarify the PR description: the implementation prepares only the `data` payload (not "data and control payloads" as currently worded).
- Add a defensive `fail()` check in `apt/payload.bzl`'s `_deb_payload_set_impl` if `ctx.attr.prepared[DebPayloadInfo].entries` ever has more than one entry.
- Extend `prepare_deb_payload_test.py` to cover plain symlinks (`SYMTYPE`), sparse-file members, and the `.zst` decompression path.

Static source review + incremental-diff reconstruction + SRI-hash recomputation only (no Bazel build or registry CI re-execution performed). Full report: https://github.com/yxieca/sonic-review-reports/pull/__REPORT_PR__

## Draft: Comment (no approval)

Reviewed at `da6af5bb1cbc7489ad518b30c61c92130bc9953f`. The shared Debian payload design (`patches/0066-shared-debian-payload-repository.patch`) is sound and additive — no existing targets are affected. One item needs resolution before merge:

1. The ARM64 `Validate module` CI check is currently red due to what the logs show is a runner proxy connectivity failure during Debian APT setup, before Bazel started. Please re-run CI to confirm this is transient infra flakiness and not a regression.

Static source review + incremental-diff reconstruction + SRI-hash recomputation only. Full report: https://github.com/yxieca/sonic-review-reports/pull/__REPORT_PR__
