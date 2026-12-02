# git-workflow

Governs how the AI interacts with git and pull/merge requests on GitHub or GitLab: committing, pushing, rebasing, PR template detection, CODEOWNERS reviewer assignment, and keeping PR descriptions current.

## What It Does

- **Commits** changes following repo conventions, including ticket IDs when known
- **Pushes** with rebase-first strategy to keep history linear
- **Detects PR/MR templates** in the repo and fills them in with real content
- **Assigns reviewers** from CODEOWNERS or the forge's suggestion API
- **Creates PRs/MRs** with conventional commit titles and populated descriptions (`gh` for GitHub; GitLab MCP or `glab` for GitLab)
- **Updates PR descriptions** when fixes change the scope

## When It Triggers

- Directly: "commit my changes", "push this", "create a PR"
- As a dependency: used by `submit-code` (Phase 2 and the CI fix → commit → push cycle)

## Key Rules

- Never bare force-push — `--force-with-lease` only on your own feature branch
- Commits autonomously when straightforward, asks when ambiguous
- Never guesses conflict resolutions
