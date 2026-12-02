# submit-code

End-to-end submit workflow for GitHub and GitLab repos. Takes code from local changes through a merge-ready pull/merge request with minimal human intervention.

## What It Does

1. **Phase 1 — Pre-push validation**: runs lint, tests, and a code review (in parallel). Auto-fixes what it can, asks the user about the rest. Delegates to a repo-local QA agent if one exists.
2. **Phase 2 — Commit, push, create PR**: follows `git-workflow` for committing, rebasing, template detection, reviewer assignment, and PR creation.
3. **Phase 3 — CI monitoring**: watches the pipeline, fixes failures caused by the change, handles review comments, and loops until CI is green (or hands off to a CI-monitoring skill if installed).

## When It Triggers

- "submit code", "submit this", "ship it", "get this merge-ready", "send for review"

## Dependencies

- `git-workflow` — commit, push, rebase, PR creation (required)
- A code-review skill such as `/code-review` (optional — falls back to self-review)
- A CI-monitoring skill (optional — falls back to the built-in loop)

## Key Rules

- Does not merge unless explicitly asked
- Discovers repo-local QA agents and delegates to them when available
- Scope detection is dynamic — never hardcodes linters, test runners, or branch names
