# Action Drafts: sonic-net/sonic-buildimage#31604

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31604
- **Reviewed HEAD:** `d9fc4d409318ce870d0f037b1187de1431df3887`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/172

## Approve with comment (`#approve`)

```markdown
Reviewed at `d9fc4d409318ce870d0f037b1187de1431df3887`. Looks good to merge.

This cleanly raises the Bazel `config-engine` shared Python lock (`lxml==6.2.0`, `redis==6.1.0`, `ijson==3.6.0`, `jsonpointer==3.12`, `jinjanator==26.3.0`, `pluggy==1.7.0`, `python-dotenv==1.2.4`, `markupsafe==3.0.4`) to match the versions Make's `docker-config-engine-trixie` image already installs, regenerates the `src/sonic-config-engine` and `src/sonic-yang-mgmt` locks consistently, and regenerates the dependent `docker-dhcp-relay` and `docker-platform-monitor` runtime locks that inherit these wheels. Head commit `d9fc4d40` also cleanly addresses Bojun-Feng's review comment on the stale `docker-platform-monitor` runtime lock (dropping the obsolete `protobuf<6,>=5.29.6` constraint) with a digest match to the suggested fix. `Python locks match their sources` and all other sampled CI checks pass at this head.

A couple of minor non-blocking notes (not blocking merge):
1. The PR description's "grpcio, grpcio-tools and protobuf stay" bullet is slightly stale now that `sonic-platform-daemons#1026` has landed, but no code change is needed.
2. Worth confirming the still-in-progress arm64 builds (`nvidia_bluefield`, `aspeed_arm64`, `marvell_prestera_arm64`) and the Elastictest KVM matrix finish green before merging.

Static source review only (no local Bazel/uv build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/172
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `d9fc4d409318ce870d0f037b1187de1431df3887`. No blocking issues found; lock/pin parity checks out across `src/sonic-config-engine`, `src/sonic-yang-mgmt`, `dockers/docker-dhcp-relay/python`, and `dockers/docker-platform-monitor/bazel/python`, and the earlier PMON runtime-lock review comment is cleanly resolved in this head.

A few minor non-blocking notes/questions:
1. The PR description's "grpcio, grpcio-tools and protobuf stay" bullet predates `sonic-platform-daemons#1026` landing; purely cosmetic, no code change needed.
2. Exact Make/Bazel version parity isn't fully verifiable from the Dockerfiles alone (`docker-base-trixie` installs unversioned `jinjanator`; `docker-config-engine-trixie` mixes Debian `python3-redis` with locally built wheels) — an amd64/arm64 resolved-version comparison in the description would make the parity claim self-contained.
3. Several arm64 builds and the Elastictest KVM matrix were still `in_progress` at review time; worth confirming they land green before merge.

Static source review only (no local Bazel/uv build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/172
```
