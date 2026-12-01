---
name: report-publication
description: Format and publish revision-pinned reports, deploy human-operated GitHub Pages drafts, and archive reports with verified page and branch cleanup.
---

# Report publication and lifecycle

## Repository and website map

Use the **target repository name and target PR number** for paths—not the report PR number. For example, target `sonic-net/sonic-utilities#4716` is report PR **#86**, but its files and page use **4716**:

| Artifact | Repository path | Branch / lifetime |
|---|---|---|
| Permanent formatted report | `reports/sonic-utilities/4716.md` | Report branch while open; `main` after archival |
| Editable feedback source | `action-drafts/sonic-utilities-4716.md` | Same report branch; retained as historical after archival |
| Report-specific HTML source | `docs/sonic-utilities-4716.html` | Report branch while active; remove before archival |
| **Live** HTML copy | `docs/sonic-utilities-4716.html` | **`site/action-pages` only**; remove at retirement |
| **Live** website directory | `docs/index.html` | **`site/action-pages`**; one entry per active report page |

Public URLs:
- Formatted report: `https://github.com/yxieca/sonic-review-reports/blob/review/sonic-utilities-4716/reports/sonic-utilities/4716.md`.
- Active page: `https://yxieca.github.io/sonic-review-reports/sonic-utilities-4716.html`.
- Draft selection: append `#questions`, `#request-changes`, `#comment` or `#approve` only when that action exists on the page.
- Website directory: `https://yxieca.github.io/sonic-review-reports/`.
- Archived report: replace the branch in the GitHub blob URL with the verified immutable archive commit; do not move or rename the Markdown into a different archive directory.

The published URL **does not contain `/docs/`**: GitHub Pages maps the configured `/docs` source directory to the project-site root. Markdown reports are read through GitHub's rendered blob view; these HTML pages are temporary feedback interfaces, not the permanent report archive. See [the complete trees, naming rules and lifecycle matrix](references/repository-contract.md#directory-trees-and-naming-rules).

## 1. Establish scope and ownership

Use this skill **after a report's analysis and findings have been supplied**. It covers presentation, uploading, report PRs, editable drafts, Pages, maintenance and retirement. It does not prescribe how to review code, choose models, discover findings, assign technical severity or run tests. Do not invent missing analysis or label a partial assessment complete to publish it.

Read [the repository contract](references/repository-contract.md) and [the merger/cleanup runbook](references/archival.md) before publishing or archiving. Use [the publication checklist](assets/publication-checklist.md) for handoff.

Keep these objects distinct:
- **Target PR:** the implementation being discussed, normally in a SONiC repository.
- **Report PR:** the report/drafts/page changes in `yxieca/sonic-review-reports`.
- **Pages source:** a separate publishing branch; merging a report PR does not deploy or remove its live page.

Name one **publication owner** for each report. Record the report URL, target URL, report branch/head, reviewed target head/base, page filename and publication/cleanup receipts in the team's existing tracker. Do not publish private tracker paths or create a new recurring scheduler. Record a named successor if ownership changes; a message being sent is not an accepted handoff.

Inspect live state before acting:

```sh
gh api user --jq '{login,type}'
gh api repos/yxieca/sonic-review-reports --jq '{default_branch,permissions}'
gh api repos/yxieca/sonic-review-reports/pages --jq '{source,build_type}'
gh pr view TARGET_NUMBER --repo TARGET_OWNER/TARGET_REPO \
  --json url,state,isDraft,headRefOid,baseRefOid,mergedAt,closedAt
gh pr list --repo yxieca/sonic-review-reports --state all --limit 200 \
  --json number,title,headRefName,state,body
```

Find an existing report for the same target/scope; update it instead of creating duplicates. Paginate if the list limit is insufficient. A terminal target does not need a new actionable report; use the archival path for an existing report. If the target is open but supplied evidence is stale, show that limitation and disable drafts until the analysis owner supplies current conclusions.

Check: destination, target, existing report, publication owner and permissions are explicit. This skill grants no credentials, review-submission permission, merge privilege or protection bypass. Follow the operator's required confirmation policy for writes. Report publication never authorizes target feedback or a target merge.

## 2. Format the supplied report

Use `reports/TARGET_REPO/TARGET_NUMBER.md`; preserve repository-name case and add an owner discriminator if two owners would collide. Follow the existing `templates/REVIEW_REPORT.md` structure, removing empty example findings. Include:

1. Target PR link, reviewed head/base, date, report PR backlink, supplied coverage and current disposition.
2. A recommendation that separates source assessment, CI/integration readiness and actual submitted feedback.
3. Summary and a current issue index with stable IDs, kinds, severity and disposition.
4. Each supplied finding's descriptive title, immutable source anchor, condition/consequence, evidence limits, correction/question and existing discussion link.
5. Validation: distinguish reviewer execution, author reports, cached results and unverified behavior. Preserve supplied dissent and coverage limits without adding new claims.
6. Reader actions and lifecycle state, followed by dated history when updates supersede earlier conclusions.

Keep withdrawn, fixed and deferred findings traceable. Do not renumber issues or erase prior reasoning. A merged/closed target does not itself prove a finding fixed.

Publish public-facing material only: no credentials, private hosts/inventories, absolute local paths, private tracking instructions, raw prompts/transcripts or uninspected private artifacts. Do not claim a human's approval or attribute feedback to someone who did not review it. Functional repository URLs are retained even when their owner contains an account name.

Check: every current issue appears consistently in the index, detail and summary; source SHAs and provenance match the supplied assessment. Missing facts are explicitly unknown, not filled in by the publisher.

## 3. Prepare report-specific drafts and inert page

Write `action-drafts/TARGET_REPO-TARGET_NUMBER.md` and `docs/TARGET_REPO-TARGET_NUMBER.html`. Use the same collision discriminator in both when needed. Use a unique filename, not a single report's fragments on the site root.

For reports with blockers, offer **questions without a verdict** and **request changes with comments**. For favorable reports, offer **comment without approval** and **approve with comment**. If target policy or a hold prohibits an action, omit or disable it and state why. Do not invent an approval draft for an incomplete report.

Each draft must stand alone: explain the issue, file/function, trigger, consequence and requested correction inline. IDs and report links supplement—not replace—the explanation. Include the reviewed target SHA, applicable limits and actual report PR backlink. Link existing target discussions and avoid duplicate feedback. A drafted verdict is not a submitted review.

The page must show target/report links, reviewed SHA, freshness warning, editable text and the action selector. A **Copy draft and open GitHub** control may copy text and open the correct conversation/Files changed page. It must not request tokens, call target mutation APIs, submit reviews, select a verdict automatically or imply GitHub guarantees prefilled review text. Use `noopener,noreferrer` for external windows. On clipboard failure, select text and give manual-copy instructions.

For stale, terminal or already-submitted states, disable inappropriate active copy/navigation controls and clearly explain the state. Preserve historical draft text as non-actionable evidence where useful. No analytics, credentials or automatic target actions.

Check: page fragments select only this report's matching saved drafts; escaping preserves text; links and disabled states agree with report/drafts. Inspect JavaScript syntax without running target code. Test actual editing, copy/fallback, fragment selection and open behavior in an available browser; report browser checks as unverified when unavailable, not passed from syntax/HTTP alone.

## 4. Upload one scoped report PR

Work from current remote default branch in a clean, separate worktree. Inspect status and preserve other contributors' changes. Keep repository-wide tooling/docs/skills in a separate metadata PR, never bundled with a target report.

```sh
git fetch origin main
git worktree add -b review/TARGET_REPO-TARGET_NUMBER WORKTREE origin/main
# Write only the report, its drafts and its page in WORKTREE.
git diff --check
git diff --name-only origin/main...HEAD
# Inspect the staged diff, then commit and push normally.
git push -u origin review/TARGET_REPO-TARGET_NUMBER
gh pr create --repo yxieca/sonic-review-reports --base main \
  --head review/TARGET_REPO-TARGET_NUMBER --title TITLE --body-file BODY_FILE
```

Uncommitted/new files are not included in the three-dot diff: also inspect `git status --short` and `git diff --cached --name-only` before committing. Use current default branch from step 1 if it is not `main`. Do not force-push or silently replace history.

After GitHub assigns the report number, bind its **actual** URL into all three files and commit/push the backlink update. Never guess a future number or leave placeholders published as real links. `tools/bind_report_pr.py` is pilot-specific, not a generic binder; inspect it before use rather than applying it to other reports.

Put **Read the formatted review report** at the top of the PR body, using GitHub rendered blob view. Include target, reviewed SHA, recommendation, current issues/limits and two report-specific hosted action links. Files changed is supplementary, not the primary reading pane. The report PR should not claim a page is deployed before verification.

Apply one origin category (`Focused Review` or `Community Service`) to target reports, not metadata PRs. Keep one current workflow state, independent feedback-receipt labels and attention flags according to [the repository contract](references/repository-contract.md). A label is not an approval or a finding's technical proof.

Check: remote report head and changed files, all backlinks, visible rendered report and resulting labels. Save the actual report URL/head and per-file hashes. No target PR write is part of this step.

## 5. Deploy Pages separately and verify delivery

Inspect Pages settings first; the established source is `site/action-pages`, `/docs`, legacy branch publishing. Reconfirm live settings rather than assuming this snapshot. Do not switch to `main`, change domain/settings or add a workflow to publish one report.

Fetch the current publishing branch in a separate clean worktree. Copy only this report's named HTML page into its `docs/` and add/update its exact entry in `docs/index.html`. Preserve every other page, index entry, `.nojekyll`/CNAME/configuration and unrelated file. Use a normal additive commit and non-force push; if the branch advances, fetch and merge/reapply the small change before retrying. Do not deploy from a disposable report branch.

```sh
git fetch origin site/action-pages
git worktree add SITE_WORKTREE origin/site/action-pages
# Edit only this named page and its index entry; inspect staged paths/diff.
git push origin HEAD:site/action-pages
gh api repos/yxieca/sonic-review-reports/pages/builds/latest \
  --jq '{status,commit,error}'
```

Wait with bounded spaced checks for deployment of the publishing commit or a verified descendant containing the page. A push or queued build is not completion. Do not repeatedly trigger deployments to poll them.

Fetch the named HTTPS page, compare its actual body/hash with expected content, confirm report/target links and selected drafts, and verify another live report remains available. Check the index too. Browser interaction is separate from build/HTTP/content validation. Persist publishing head, build/deployment result, HTTP/content checks and any browser limitation; then mark the report deployed and notify the requester.

Check: committed, pushed, built and delivered are separately evidenced. A failed deployment retains one owner and a precise remaining task.

## 6. Maintain all reader surfaces together

On a supplied finding/disposition update, synchronize report index/detail/summary, PR body, saved drafts, deployed page and labels in the same maintenance operation. Keep dated original history. When target source advances, disable stale drafts and identify the mismatch; request changed-source assessment from the analysis owner rather than inventing a new verdict.

Store an actual comment/review URL only after a separately authorized target action has a verified receipt. Disable duplicate submission controls as appropriate. Do not interpret another person's GitHub approval as this report's acceptance or the assistant's submitted review. Answer report questions in existing discussion; suppress unchanged-status spam.

Check: no current page offers superseded actionable advice; report and site publication receipts agree. Existing monitors are a recovery aid, not a substitute for named ownership or proof a new report was polled.

## 7. Archive and retire after a terminal target

Follow [the archival runbook](references/archival.md), including the **already-merged-by-someone-else** recovery branch. The report merger owns cleanup until verified completion or an explicitly accepted handoff; report merge is not the finish line.

Preserve Markdown/report discussion/history, record terminal target state and finding outcomes, retire actionable links, remove this page from both report source and live publishing source, remove its live index entry, verify deployment, set an immutable archive link, and delete only the verified report branch. Do not touch the target branch/PR or other reports' pages.

Check: archive readable, report merge/state correct, live actionable page absent, other pages intact, branch absent, final labels and tracker receipts current. If any leg fails, keep cleanup pending with an owner; never declare `Archived` from merge alone.
