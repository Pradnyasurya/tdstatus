# Issue tracker: GitHub

Issues and specifications for this repository live as GitHub issues. Use the `gh` CLI for all operations and infer the repository from the Git remote.

## Common operations

- Create an issue with `gh issue create`.
- Read an issue and its discussion with `gh issue view <number> --comments`.
- List issues with `gh issue list` and request JSON when filtering labels or comments.
- Comment with `gh issue comment <number>`.
- Apply or remove labels with `gh issue edit <number>`.
- Close an issue with `gh issue close <number>` and include a closing comment when useful.

## Pull requests as a triage surface

External pull requests are a request surface. Triage pull requests whose author association is `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, or `NONE`. Do not pull work by owners, members, or collaborators into that queue.

Use `gh pr view`, `gh pr diff`, `gh pr list`, `gh pr comment`, and `gh pr edit` for pull-request operations. GitHub shares issue and pull-request numbers, so resolve an ambiguous number as a pull request first and then as an issue.

## Publishing and dependencies

When a skill says to publish work to the tracker, create a GitHub issue. Use GitHub's native issue dependencies for blocking edges. If the dependency API is unavailable, add a `Blocked by` section with issue references to the dependent issue body.

For native dependencies, fetch the blocker's database ID and add it through the blocked-by dependency endpoint. The database ID is not the visible issue number or GraphQL node ID. An issue is ready when all of its blockers are closed.
