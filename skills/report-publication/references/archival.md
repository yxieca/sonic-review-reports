# Terminal-target archival and cleanup runbook

## Responsibilities — including a merge by any other person or bot

- **Publication owner:** maintains report, drafts, page, PR body, state and receipts while active; watches or registers the target with an existing monitor.
- **Report merger:** before merging, confirms target is MERGED/CLOSED, names the cleanup owner, and records the exact report head. By default the merger is the cleanup owner. Merging does not transfer cleanup to an unnamed assistant or eventual cron tick.
- **Cleanup owner:** completes archive links, both page-source retirements, live index removal, deployment/content checks, branch deletion and state updates. Ownership lasts through partial failure until a successor explicitly accepts it.
- **Observer of an external report merge:** reconciles live state and notifies the merger/publication owner of remaining cleanup. An existing monitor can perform authorized recovery, but must deduplicate from receipts and never merge twice. If the merger lacks site access, identify the site maintainer and obtain an accepted handoff, or leave cleanup visibly pending.

These roles apply whoever clicks Merge. Do not rely on deleting the report branch to delete a page: the live page is served from a different branch. Do not close the report as a substitute for preserving its archive, and do not infer technical fixes from a target merge or closure.

## A. Inspect before mutation

Use explicit repository arguments on every GitHub command. Replace uppercase parameters with verified values; do not paste placeholders unchanged.

```sh
gh pr view TARGET_NUMBER --repo TARGET_OWNER/TARGET_REPO \
  --json url,state,headRefOid,mergedAt,closedAt,mergeCommit
gh pr view REPORT_NUMBER --repo yxieca/sonic-review-reports \
  --json url,state,headRefName,headRefOid,baseRefName,mergeCommit,files,body,labels
gh api repos/yxieca/sonic-review-reports/pages --jq '{source,build_type}'
```

Record target terminal URL/date/head/merge SHA if applicable, report state/head/branch, unique page path and index entry, current publishing branch/head, and any prior merge/deployment/branch-deletion receipts. If target remains open, keep the report open/actionable only at a qualified revision; report approval alone is not archival eligibility.

Check current report review objections and repository protections. Follow normal report-repository merge permissions; this runbook does not waive them or authorize a target merge. An archived target with unresolved findings keeps those findings visible as unresolved/deferred—not fixed.

## B. Prepare terminal report while the report PR is open

1. Add a terminal banner with target outcome, date and immutable source/merge link. State each finding's outcome: verified fixed at a supplied revision, unresolved at merge/closure, accepted deferral or withdrawn. Preserve history and existing actual feedback receipts.
2. Mark drafts historical/non-actionable. Remove the report-specific HTML page from the report branch before archival so `main` does not gain an active feedback page. Keep report Markdown and historical drafts. Inspect the entire report diff: do not accidentally archive metadata/tooling or another report's content.
3. Replace active action links in the PR body with a rendered commit-pinned reading link and cleanup state. Clearly mark old Reader actions in retained Markdown inactive/historical; do not leave a button presented as current instruction.
4. Commit/push additively. Re-fetch the **final** report head after retirement edits; binding a merge request to an earlier head is unsafe.
5. Retire the named page and index entry from the independent live Pages branch as in section D. Record each operation separately; the order of report merge and live deployment can vary, but neither proves the other.
6. Merge **only the report PR**, if authorized and checks/protections permit, using the repository-supported merge path bound to that exact final head. Do not bypass rules or use a target PR command by accident. Verify state MERGED and capture `mergeCommit.oid`; an enqueued merge is not a completed merge.

For this repository, an existing protected asynchronous merge interface has been used. Use it only when currently supported and authorized; otherwise use the repository's normal permitted merge UI/API. No fallback may bypass protections:

```sh
gh api -H 'X-Octopool-Require: merge-async-v1' --method PUT \
  repos/yxieca/sonic-review-reports/pulls/REPORT_NUMBER/merge-async \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  -f sha=FINAL_REPORT_HEAD -f merge_method=squash -f merge_action=direct_merge
# Save details.uuid from the response; collect that request, never resubmit to poll.
gh api -H 'X-Octopool-Require: merge-async-v1' \
  repos/yxieca/sonic-review-reports/pulls/REPORT_NUMBER/merge-async/REQUEST_UUID \
  -H 'X-GitHub-Api-Version: 2026-03-10' -H 'Cache-Control: max-age=0'
```

If a request reports changed head, inspect the new diff and terminal-page retirement, reconcile any completed merge first, then obtain a new authorized exact-head request only if still needed. If protected merge fails, leave `Ready to Archive` with the concrete blocker and owner; do not silently close a valid completed report.

## C. If someone already merged the report PR

Do **not** create a second archival PR for the same report, reopen/remerge it, or recreate the disposable branch just to run cleanup. Inspect its actual merge commit and current `main`:

- If terminal banner, finding outcomes, historical-draft warning or active-page retirement are missing, make a small additive cleanup commit/PR on the current default branch under normal permissions. Preserve the original merge commit and discussion. This is correction of the archive, not a new target report.
- Remove any still-active `docs/PAGE.html` from the default branch through that correction. Verify the corrective commit has actually landed on the current default branch and inspect its report/page contents before completing archival; an opened cleanup PR is not completion. This alone does not remove the live site copy.
- Set the report PR body's reading link to an immutable commit that actually contains the complete archived Markdown. Use a later correction commit when necessary; keep the original archive commit in history.
- Complete live site retirement, receipt updates and branch cleanup below. If a leg is already verified, skip it. A missing branch/page is an idempotent success only after inspection, not an instruction to recreate it.
- If a report was merged while its target is still OPEN, record the lifecycle mistake. Disable misleading actions or coordinate a maintained status surface with the owner; do not call the target terminal, fixed or approved merely because the report merged.

## D. Retire the live site page and index entry

1. Fetch the latest `site/action-pages` (or actual configured source), in a clean dedicated worktree. Inspect the exact page and matching index entry; preserve every unrelated entry, HTML page, CNAME, `.nojekyll` and settings file.
2. Remove **only** `docs/PAGE.html` and its own index entry; normal non-force commit/push. If no page/entry exists, save evidence and do not create an empty commit. If the publishing branch advances, rebase/merge the small documentation change normally after inspection; never overwrite another publisher's work.
3. Wait for a successful Pages build/deployment for this publishing commit or a verified descendant that still lacks the page. A different newer commit is not automatically equivalent; inspect its tree.
4. Fetch the old named HTTPS URL **without its fragment** and inspect status **and content**. A 404/custom fallback/tombstone must not serve old editable drafts, copy buttons or target submission instructions. HTTP200 can be a custom fallback; HTTP404 alone can also serve stale content. Save the response/hash and explicitly verify the report's draft text is absent. Account for caching with bounded spaced retries; do not claim deletion while stale content remains.
5. Verify the deployed index has no active link for the retired report, and at least one other active report still serves expected content. Compare other publishing-tree blobs before/after to show only intended paths changed. Do not disable the entire Pages site.

If deployment fails or stale content persists, keep `cleanup pending: Pages retirement` with the publishing head, failing check, owner and next step. Do not undo a successful archive merge or merge again.

## E. Permanent links and branch retirement

Verify the archive before deleting a branch:

```sh
gh api 'repos/yxieca/sonic-review-reports/contents/reports/TARGET_REPO/TARGET_NUMBER.md?ref=ARCHIVE_COMMIT'
# PR body reading URL:
# https://github.com/yxieca/sonic-review-reports/blob/ARCHIVE_COMMIT/reports/TARGET_REPO/TARGET_NUMBER.md
```

Check that this is a rendered Markdown link, contains the terminal banner/outcomes and remains reachable independently of the disposable branch. Verify target approval/comment links point to the **correct target repository and number**, not a reused template's repository.

Delete only the recorded report branch after checking the ref still names the archived head and is not being reused. Confirm it is not the default or Pages branch. If it advanced after merge, inspect and stop rather than deleting another contributor's work. Deleting a branch is an external mutation; follow applicable confirmation/permissions.

```sh
gh api repos/yxieca/sonic-review-reports/git/ref/heads/REPORT_BRANCH
# Only after inspecting exact ref/head and required authority:
gh api --method DELETE repos/yxieca/sonic-review-reports/git/refs/heads/REPORT_BRANCH
```

An already-deleted branch needs only verification. Branch deletion does not change archive availability or live Pages contents.

## F. Close the lifecycle with a receipt

Record independently:
- Target terminal outcome/date/head/merge SHA; no false fixed-finding inference.
- Report merge state/commit and complete immutable archive URL.
- Report/default-branch HTML retirement and historical-draft warning.
- Publishing branch commit, successful deployment and absence of old actionable page/index entry.
- Other pages preserved and branch deletion verified.
- Any unresolved permission/deployment/cache/merge issue with a named cleanup owner.

Use `Ready to Archive` or an explicit cleanup-pending body while any leg is incomplete; apply `Archived` only after all required legs verify. Preserve review-category and verified target-feedback receipts; remove obsolete workflow states. Update the existing tracker and stop terminal-target review work without falsely marking unfinished follow-ups complete. Post one substantive completion receipt to the report discussion and requester; no duplicate unchanged updates.

Suggested completion text:

> Target [merged/closed without merge] at DATE. The report is archived at IMMUTABLE_URL. Its temporary action page and live index entry are retired, deployment verified, and source branch removed. Finding outcomes/history remain preserved. No target action was performed during cleanup.
