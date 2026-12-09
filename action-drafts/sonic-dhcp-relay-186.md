# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-dhcp-relay/pull/186
Reviewed HEAD: `1340e7284869ba6d33c911125782c7ea67723176`
Report: https://github.com/yxieca/sonic-review-reports/pull/120
Updated: 2026-12-08 (R1 downgraded to P3 nonblocking nit; R2 remains open)

## Comment as questions (`#questions`)

```markdown
Reviewed at `1340e7284869` (static source review only).

Shared-head PR discovery (`R1`, two open `master` PRs sharing the exact same head commit SHA) is treated as a nonblocking nit. One remaining question on queue/PR collision handling (`R2` in `resolve_targets`/`reconcile`): on queue events, collision detection only inspects `workflow_run.pull_requests`, and on PR events `queue_targets` is always empty because queue processing returns first — is a PR/queue SHA collision already prevented elsewhere, or should both paths check destination-wide membership?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/120
```

## Request changes (`#request-changes`)

```markdown
Reviewed at `1340e7284869` (static source review only).

Holding for one remaining finding (shared-head PR discovery `R1` is downgraded to a nonblocking nit):
- **Queue/PR SHA collision guards (`resolve_targets`/`reconcile`):** On queue events, the collision check only inspects `workflow_run.pull_requests`, while on PR events the `queue_targets` collision guard is unreachable because queue processing returns first. Please independently check destination-wide PR and merge-queue membership in both paths (or document the invariant preventing collision).

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/120
```
