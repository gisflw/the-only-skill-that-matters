# GitHub issue relationships

Verify the exact GitHub destination before writing, especially when a clone has both fork and upstream remotes. Prefer a GitHub tool that exposes native relationships. With `gh`, use modern relationship flags if supported or the REST calls below. Pass issue bodies with `--body-file` and specify the destination with `--repo`.

GitHub's REST relationship endpoints take a numeric issue database ID. To resolve one, run `gh api repos/<owner>/<repo>/issues/<number> --jq .id`.

- Attach a child to a parent with `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`.
- Mark a task as blocked by another issue with `gh api --method POST repos/<owner>/<repo>/issues/<task>/dependencies/blocked_by -F issue_id=<blocker-db-id>`.
- Verify with GET on the corresponding collection endpoints. Paginate where necessary. An open blocker still gates its dependent task.

If no authenticated tool can set the required relationships, surface that limitation before creating issues. If publication partially succeeds, verify existing issues and links before retrying. Reuse created issues, add only missing relationships, and report what remains. Use text-only relationships only if the user explicitly accepts that fallback.

[Sub-issues API](https://docs.github.com/en/rest/issues/sub-issues) · [Issue dependencies API](https://docs.github.com/en/rest/issues/issue-dependencies)
