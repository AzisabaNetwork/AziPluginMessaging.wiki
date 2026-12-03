# Documentation Automation

A GitHub Actions workflow named **CodeWiki** keeps the GitHub Wiki updated from the repository. Its definition is `.github/workflows/codewiki.yml`.

## How it works

- The workflow is triggered by pushes and can also be started with `workflow_dispatch`.
- The update job runs only for the repository's default branch, and skips deleted-branch push events. Therefore, a push to another branch does not publish an update.
- It checks out the repository with full history, then runs the `acrylic-style/codewiki` action pinned to a commit.
- The action uses the `agents` backend and `gpt-6-luna` model, and publishes to the GitHub Wiki.
- The workflow grants `contents: write`, passes the built-in `github.token` to the action, and expects an `OPENAI_API_KEY` repository secret.
- Runs are grouped by Git ref and are not canceled when a newer run starts. Each update job has a 30-minute timeout.

## When to use

Use this workflow when repository changes should be reflected in the GitHub Wiki. It runs automatically after changes are pushed to the default branch; use the **CodeWiki** workflow's manual dispatch option to request an update without a new push.

## Find by usage

Look here for information about automatically updating or manually refreshing the Wiki, the CodeWiki GitHub Actions workflow, the `OPENAI_API_KEY` secret, or why updates from non-default branches are not published.
