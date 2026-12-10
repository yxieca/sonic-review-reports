# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-dbsyncd/pull/108
Reviewed HEAD: `19d177218d4e4d5ce46dbe51cc1d88f15a5a54a0`
Report: https://github.com/yxieca/sonic-review-reports/pull/119
Updated: 2026-12-10 (R1 and R2 both downgraded to P3 nonblocking nits; 0 blocking findings — APPROVE)

## Approve with comment (`#approve`)

```markdown
LGTM at `19d177218d4e` (static source review only).

Both shared-SHA edge cases (`R1` shared-head PR discovery and `R2` event-local vs destination-wide queue/PR SHA collision guards in `resolve_targets`/`reconcile`) are tracked as nonblocking follow-up nits rather than blockers. Aggregate activation remains separately gated per the PR/README rollout plan.
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `19d177218d4e` (static source review only) — no blocking findings.

Two nonblocking follow-up nits noted for future hardening in `.github/scripts/merge_readiness.py`:
- **R1 (P3):** Named-PR event discovery returns before associated-PR lookup when two open `master`-targeting PRs share the exact same head SHA.
- **R2 (P3):** Queue/PR SHA collision checks in `resolve_targets`/`reconcile` are event-local rather than destination-wide.
```
