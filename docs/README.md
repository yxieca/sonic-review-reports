# Pages publishing documentation

**Current procedure:** use the [report-publication skill](../skills/report-publication/SKILL.md), particularly deployment and [archival cleanup](../skills/report-publication/references/archival.md). Pages currently publishes named report pages from `site/action-pages:/docs`; inspect live settings before changes. Root fragments and report-branch preview hosting below describe the initial pilot only, not current deployment instructions. Do not switch publishing branches or overwrite the shared index to publish one report.

## Historical initial pilot


`sonic-mgmt-28850.html` is a report-specific standalone page with two deep-link fragments:
- `#request-changes`
- `#questions`

The button copies the editable draft and opens the corresponding target GitHub page. The reader still pastes, selects any formal review verdict, and submits using their own account. Clipboard failure leaves the text selected for manual copying. No token, API posting, tracking or automatic review/merge exists.

Verified live pilot URLs:
- https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28850.html#request-changes
- https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28850.html#questions

The pilot can be preview-hosted from the report branch `/docs` without merging the report PR. This requires an explicit GitHub Pages setting change. After a maintainer merges the template/report, the Pages source can be moved to `main` by a separately reviewed setting change.

Draft text is copied from the report's action-drafts file; update both if the human changes issue dispositions. The page shows a pinned reviewed head, not a live freshness assertion. A hash navigation resets the selected draft to its saved text. Hosting must use HTTPS for normal clipboard access.

## Separation of site metadata and report content

The `.nojekyll` marker is site-wide metadata. A report action HTML page contains target-specific drafts and belongs with its report, not the metadata PR. The pilot now uses `docs/sonic-mgmt-28850.html`; every target gets its own `<repository>-<PR-number>.html` page. Removing one named page retires only that report’s actions. Shared styling and button logic are currently embedded in that page. Extract them only with a coordinated deployment that keeps the live report functional. Report-specific filenames are implemented. A stable publishing source that aggregates pages from multiple open report branches remains implementation work; this cleanup does not provide that aggregation.
