---
name: git-workflow
description: >-
  Git mechanics: commit, rebase, push, PR/MR creation from template with
  CODEOWNERS reviewers, on GitHub or GitLab. No validation. Use submit-code when
  intent is "submit" / "ship it." Use THIS for commit, push, rebase, or PR/MR
  creation without validation.
---

# Git Workflow

Rules and procedures for interacting with git and pull/merge requests. Used standalone (e.g. "commit my changes") or as a dependency of other skills.

"PR" below means a GitHub pull request or a GitLab merge request — whichever the remote is.

## 0. Detect the host and base branch

Detect the forge from the remote:

```bash
git remote get-url origin
```

- `github.com` (or a GitHub Enterprise host) → use `gh`
- a GitLab host → use a GitLab MCP server if one is connected, otherwise `glab`

If the calling skill (e.g. submit-code) already detected the base branch, reuse it — do not re-detect. Otherwise:

```bash
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||'
```

If that fails (e.g., `origin/HEAD` is not set), fall back to the network call:

```bash
git remote show origin | grep 'HEAD branch' | awk '{print $NF}'
```

Use this as `<BASE_BRANCH>` throughout. Do not hardcode branch names.

## 1. Commit

Stage and commit changes.

- Follow the repo's commit message conventions (check recent `git log --oneline -10`)
- If a ticket ID is known from the branch name or conversation, include it

**Straightforward — commit without asking:**

- One cohesive changeset (or clearly related edits) and a **clear** message can be inferred from diffs + branch name + repo conventions
- No open question still pending (tests, lint, user decision)

**Not straightforward — propose a message and wait for the user:**

- Unrelated changes mixed in one working tree (user may want split commits or scope choices)
- No usable convention and the summary would be vague or misleading
- Anything that feels like a **policy or product** choice belongs in the PR description, not guessed into a commit message

## 2. Push (and rebase if needed)

Prefer a **linear, up-to-date branch** against the base branch before push:

```bash
git fetch origin
git rebase origin/<BASE_BRANCH>
git push -u origin HEAD
```

**Straightforward — rebase/push without asking:**

- Rebase completes **with no conflicts**
- Push is a normal fast-forwardable update (no force-push)
- Auth / remote errors are transient — retry once, then escalate

**Not straightforward — stop and involve the user:**

- **Merge/rebase conflicts** — surface conflict files and options
- **Non-fast-forward** and the only remedy would be force-push — ask the user
- **Ambiguous history** (e.g. merge vs rebase strategy unclear for the repo/team)
- **Protected branch / hook rejections** where the fix is unclear

If push is rejected because the branch is behind, a clean rebase onto `origin/<BASE_BRANCH>` followed by a normal push is **straightforward** — do it and continue.

If push is still rejected as non-fast-forward **after** a rebase on **your own feature branch**, and team policy allows it, **`git push --force-with-lease`** may be appropriate — **never** bare `git --force`. If a **project-local git skill** exists (e.g. under `.agents/skills/`), prefer its push/rebase rules.

## PR creation (steps 3–5)

**Only run these steps when creating a PR.** If the user just wants to commit and push, stop after step 2.

### 3. Detect PR template

Search the repo for a description template:

```bash
find . -maxdepth 4 -type f \( -iname "*pull_request_template*" -o -iname "*merge_request*" -o -iname "*mr_template*" -o -iname "*pr_template*" \) -not -path "*/node_modules/*" | head -20
```

Standard locations: `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, `.gitlab/merge_request_templates/`. If multiple templates are found, prefer one named `Default.md` or the most generic one — ask the user if ambiguous.

If no template is found, use a sensible default:

```markdown
## Summary
- <bullet points describing changes>
```

When a template is found, fill in every section with real content based on actual changes. Don't leave placeholder text.

### 4. CODEOWNERS and reviewers

Help humans merge faster, but the forge's **approval rules** and branch protection are authoritative — CODEOWNERS is only a hint.

- Check `CODEOWNERS` (root, `.github/` or `.gitlab/`) and any reviewer-suggestion API the forge offers
- If you can assign reviewers confidently, do so
- If assignment fails, APIs reject it, or it's unclear who should approve — **skip assignment**, note it in the output, and let the user set reviewers
- Some repos have no mandatory approvers — skipping is fine

### 5. Create PR

- **GitHub:** `gh pr create --base <BASE_BRANCH> --title ... --body-file ...` (add `--draft` / `--reviewer` as needed)
- **GitLab:** the GitLab MCP's create-merge-request tool, or `glab mr create --target-branch <BASE_BRANCH> ...`

Fields:

- **Title**: conventional commit format — `feat:`, `fix:`, `refactor:`, etc. Include the ticket ID if known.
- **Description**: populated template from step 3
- **Target branch**: `<BASE_BRANCH>`
- **Reviewers**: from step 4
- **Draft**: create as draft if the user asks or if work is clearly in progress; otherwise create as ready

After PR creation, output the PR URL to the user.

## 6. Keep the PR description current

Applies whenever a PR exists — during creation, CI monitoring, or any subsequent push.

Every time you commit and push a fix, check if the PR description still accurately reflects the changes. If the fix changes the scope or behavior of the PR, update the description (`gh pr edit --body-file ...`, or the GitLab update-merge-request tool / `glab mr update`). Keep the original template structure — just update the content.

**GitLab: never re-send quick actions on an update.** If the MR template embeds `/`-prefixed quick-action lines (`/assign_reviewer`, `/assign`, `/label`, `/milestone`, etc.), **strip them from the body before updating**. GitLab processes quick actions once on submit, then removes them from the stored description; re-submitting a body that still contains them **re-fires the action** — e.g. re-requesting review from the whole reviewer roster on every push. Safe pattern: fetch the current stored description (quick actions already stripped), edit only the prose sections, and send that back — do **not** regenerate from the raw template.

## Hard rules

- **Never `git push --force`** (bare force). Prefer new commits when possible. **`git push --force-with-lease`** is allowed only on **your** feature branch when rebasing/amending and team/project policy permits — **never** force-push to shared default or integration branches unless the user explicitly instructs. Prefer a **project-local git skill** when the repo defines stricter rules.
- **Never guess conflict resolutions** — surface them and ask the user
- **Scope detection is dynamic** — never hardcode branch names in automation; use detected `<BASE_BRANCH>`
- Autonomous commit/push when straightforward; ask the user when ambiguous or risky
