# Report repository contract and layout

This is publishing/lifecycle guidance, not code-review methodology or a grant of target write permissions.

## Established layout — inspect live settings before use

- Repository: `yxieca/sonic-review-reports`; default branch: `main`.
- Report branches: normally `review/REPO-NUMBER`; older reports may use `pending/REPO-NUMBER`. Keep an existing report's actual branch.
- Permanent Markdown: `reports/REPO/NUMBER.md`.
- Saved editable target feedback: `action-drafts/REPO-NUMBER.md`.
- Unique temporary action page: `docs/REPO-NUMBER.html`.
- Live publishing source: `site/action-pages`, `/docs`, legacy GitHub Pages branch deployment.
- Site: `https://yxieca.github.io/sonic-review-reports/`; index lists active named pages.
- Report branch HTML and live publishing HTML are separate copies; synchronize both while active, retire both at terminal lifecycle.
- Metadata/skills/templates/tooling use separate PRs from target reports.

A case-sensitive repository name or multiple owners can require a collision discriminator. Bind exact report/target/filename mappings in tracker receipts; do not infer them from a reused template.

## Labels

Use existing labels; inspect `gh label list --repo yxieca/sonic-review-reports --limit 100` before changing label definitions.

One origin category per target report: **Focused Review** (direct request), **Community Service** (proactive). Neither belongs on metadata/skill PRs.

One current workflow state:
- **Awaiting Reviewer:** current supplied report awaits disposition.
- **Needs Report Update:** revision/evidence freshness gate, inactive stale drafts.
- **Waiting Author Response:** existing feedback/questions await explanation or correction; reference already-raised concerns instead of duplicate posts.
- **Waiting CI:** source concerns cleared, actual CI gate outstanding.
- **Waiting External Review:** named maintainer/qualified-review agreement remains.
- **Ready to Merge:** target readiness only when actually verified under target policy; never implies permission to merge.
- **Ready to Archive:** target terminal, report merge/cleanup due.
- **Archived:** report archival plus page/branch cleanup verified.

Independent verified feedback labels: **Target Commented**, **Target Approved**, **Target Changes Requested**. Require actual comment/review receipts; recommendations, drafts and someone else's reviews are not these receipts. **Merged Without Our Approval** records the absence of a qualifying maintainer-account approval before target landing, not proof nobody reviewed it.

Attention flags: **Blocking Findings**, **Coverage Incomplete** as supported by supplied current assessment. Do not retain obsolete attention labels solely from historical findings or clear real unknowns merely to make a label green.

## Report PR body scaffold

```markdown
[**Read the formatted review report**](https://github.com/yxieca/sonic-review-reports/blob/REPORT_BRANCH/reports/REPO/NUMBER.md)

Target: TARGET_URL
Reviewed HEAD: `HEAD_SHA` · BASE: `BASE_SHA`
Current disposition: SUPPLIED_RECOMMENDATION_AND_REMAINING_GATES

Current issues: STABLE_IDS_AND_DISPOSITIONS
Validation/coverage limits: SUPPLIED_SCOPE_LIMITS
Target feedback: HELD_OR_VERIFIED_RECEIPT

## Human-operated target actions
- [ACTION_ONE](https://yxieca.github.io/sonic-review-reports/REPO-NUMBER.html#FRAGMENT_ONE)
- [ACTION_TWO](https://yxieca.github.io/sonic-review-reports/REPO-NUMBER.html#FRAGMENT_TWO)

Drafts only; nothing is submitted automatically. Check revision and existing discussion.
```

Replace every placeholder and use only actions currently permitted. Until deployment succeeds, mark links pending/inactive. After archival, replace the branch reading link with an immutable archive link and remove active action links.

## Scope and evidence boundaries

Uploading, report approval, formal target feedback, target merge, report archive merge and Pages deployment are distinct operations. A human can merge a report PR without a target approval; that is preservation/archival, not an implementation verdict. Technical assessment belongs to its author, publication correctness to the publisher, cleanup correctness to the named merger/cleanup owner. Explicit authority and existing repository protections apply to each operation.
