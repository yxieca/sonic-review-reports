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

## Directory trees and naming rules

### Report branch and archive branch

A report branch contains only the target-specific changes against the default branch. The other files visible in its checkout are inherited repository contents—not permission to include unrelated changes.

```text
review/sonic-utilities-4716       # branch for target sonic-utilities#4716
├── reports/
│   └── sonic-utilities/         # group permanent reports by target repository
│       └── 4716.md              # filename is TARGET PR number, not report PR #86
├── action-drafts/
│   └── sonic-utilities-4716.md   # source text for this report's feedback variants
└── docs/
    └── sonic-utilities-4716.html # target-specific temporary HTML source
```

On archival, `main` retains `reports/sonic-utilities/4716.md` at the **same path**, with terminal banner/outcomes/history, and the historical draft Markdown. It must not retain an active target-specific HTML page for that archived report. Do not create a second report under `reports/86.md`, duplicate it into an `archive/` directory, or rename it because the report PR number/state changed. Git commits and the report PR preserve historical versions and discussion.

Repository-wide material is separate:

```text
main
├── README.md
├── WORKFLOW.md
├── templates/REVIEW_REPORT.md
├── tools/                       # inspect each tool's actual supported scope
├── skills/report-publication/   # this skill and its references/checklist
├── reports/<target-repo>/<target-number>.md
└── action-drafts/<target-repo>-<target-number>.md
```

### Independent live GitHub Pages tree

```text
site/action-pages               # actual Pages publishing branch; NOT main
└── docs/                       # configured publishing root
    ├── index.html              # directory of active report pages
    ├── sonic-utilities-4716.html
    ├── SONiC-2465.html          # preserve target repository case
    └── <other-active-report-pages>.html
```

Preserve any existing `.nojekyll`, CNAME or other site files even when not shown above. The site uses flat, uniquely named report HTML pages. The index is a directory/listing, not one target's action page or a report-number-to-target-number conversion. Update only the report's exact index entry; never replace the whole shared index from a report branch snapshot.

### File-to-URL mapping

| Source / artifact | Reader URL |
|---|---|
| Report PR #86 | `https://github.com/yxieca/sonic-review-reports/pull/86` |
| Target PR #4716 | `https://github.com/sonic-net/sonic-utilities/pull/4716` |
| Report Markdown on its branch | `https://github.com/yxieca/sonic-review-reports/blob/review/sonic-utilities-4716/reports/sonic-utilities/4716.md` |
| `site/action-pages:docs/index.html` | `https://yxieca.github.io/sonic-review-reports/` |
| `site/action-pages:docs/sonic-utilities-4716.html` | `https://yxieca.github.io/sonic-review-reports/sonic-utilities-4716.html` |
| An existing page action selector | Same named HTML URL plus its actual supported fragment |
| Archived Markdown at commit `ARCHIVE_SHA` | `https://github.com/yxieca/sonic-review-reports/blob/ARCHIVE_SHA/reports/sonic-utilities/4716.md` |

`docs/` is the configured source root, so it is **not part of the hosted page URL**. A file on the report branch or `main` is **not live** merely because its path begins with `docs/`. Only the configured publishing branch/deployment controls the site. Conversely, deleting the report branch does not delete the live HTML copy.

### Naming and collisions

- Use `<target-repo>/<target-number>.md` under `reports/`, and `<target-repo>-<target-number>` for draft/page stems and new report branches.
- Keep the existing branch/path mapping for older `pending/` reports; do not migrate them simply to match the new convention.
- Preserve repository-name case in filenames and links. Use URL-safe path components, not PR title text; escape URL components when needed.
- If owners share a repository name and PR number, use an owner discriminator consistently, for example `reports/<owner>/<repo>/<number>.md`, `action-drafts/<owner>-<repo>-<number>.md`, and `docs/<owner>-<repo>-<number>.html`. Record the chosen mapping instead of guessing it during cleanup.
- Never use report PR numbers as target file identifiers or reuse another report's root-only fragments.

### Lifecycle location matrix

| Location | Open report | Terminal-target archival |
|---|---|---|
| Report Markdown | Report branch; GitHub rendered reading link | Same path in `main`; immutable commit reading link |
| Draft Markdown | Current editable source | Retained, clearly historical/non-actionable |
| Report-branch HTML | Current source copy | Remove before archive merge |
| Default-branch HTML accidentally merged | Not the live publishing authority | Remove via landed additive cleanup commit/PR |
| Publishing-branch HTML | Deployed active page | Remove exact page and verify old URL no longer serves drafts |
| Publishing-branch index | Link to active page | Remove exact entry and verify deployed index |
| Report source branch | Retained while report open | Delete only after archive verification and exact-ref safety check |

The report merger/accepted cleanup owner is responsible for **both source-tree retirement and live publishing-tree retirement**, deployment verification, permanent links and branch cleanup. These are separate receipts; none is implied by another.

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
