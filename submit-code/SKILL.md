---
name: submit-code
description: >-
  Full submit workflow: validate (lint, test, code review), commit, push, create
  PR/MR, monitor CI until merge-ready. Use when the user says "submit", "ship it",
  or "send for review." Always use this over git-workflow for delivery with
  validation.
---

# Submit Code

Takes code from local changes through a **merge-ready** PR (GitHub pull request or GitLab merge request) with minimal human intervention, using **git-workflow** for all git and PR mechanics. **Merging** is out of scope unless the user explicitly asks.

**Announce at start:** "Starting the submit workflow."

**Parallel sub-agents:** spawn sub-agents for independent, long-running work throughout the flow. Keep commits and pushes sequential (collect sub-agent results first, then commit), but investigation and code fixes can happen in parallel.

## Prerequisites

- **git-workflow** — for host detection, commit, push, rebase, PR template, PR creation, and reviewer assignment (Phase 2)
- **A code-review skill** (optional) — whichever is available in the environment (e.g. `/code-review`, or a project-local review skill). Only used when changed files include code changes. If none is available, do a focused self-review of the diff for correctness bugs.
- **A CI-monitoring skill** (optional) — if one is installed, delegate Phase 3 to it; otherwise follow Phase 3 below.

## Phase 1: Pre-Push Validation

Before touching git, validate that the code is ready.

### 1.1 Detect the base branch

```bash
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||'
```

If that fails (e.g., `origin/HEAD` is not set), fall back to the network call:

```bash
git remote show origin | grep 'HEAD branch' | awk '{print $NF}'
```

Use this as `<BASE_BRANCH>` throughout.

### 1.2 Discover repo-local agents and skills

Scan for repo-specific agents and skills that can augment the flow:

```bash
ls .agents/agents/ .agents/skills/ .claude/agents/ .claude/skills/ 2>/dev/null
```

Read the frontmatter (`name`, `description`) of each discovered file. Look for agents or skills related to **QA, testing, linting, or code review**.

**If a QA-type agent is found** (e.g. one that runs lint, tests, and/or code review): **delegate steps 1.4–1.7 to that agent** instead of running each step independently. The repo agent already knows the project's specific commands, patterns, and conventions. Pass the changed file list and base branch. Collect its summary and feed results into the gate (1.8).

**If no QA agent is found**, fall back to the generic detection logic in 1.4–1.7.

### 1.3 Identify changed files

```bash
git diff --name-only origin/<BASE_BRANCH>...HEAD
git diff --name-only          # unstaged
git diff --name-only --cached # staged
```

Collect the union — these scope what to lint and test.

### 1.4–1.7 Run lint, tests, and code review in parallel

**Skip this if step 1.2 found a QA agent.**

Spawn as **parallel sub-agents** — they are independent. Collect all results before the gate (1.8).

#### 1.4 Lint

**First**, read the project manifest (`package.json` and any workspace root, `pyproject.toml`, `Makefile`, etc.) to discover available scripts. **Do not run any lint command until you have checked it.**

Detection order — stop at the first match:

1. **Diff-scoped scripts first** — if the project defines `lint:diff`, `lint:changed`, or similar **changed-lines / changed-file** targets, prefer those over full-repo `lint` to avoid unrelated failures.
2. **Manifest scripts** — `lint`, `lint:fix`, `eslint`, or similar. Prefer auto-fix. Pass only changed files if the script accepts them.
3. **Makefile targets** — `lint`, `check`, `format`.
4. **Pre-configured tools** — config files (`.eslintrc*`, `eslint.config.*`, `.prettierrc*`, `pyproject.toml`, `setup.cfg`, `.flake8`, `ruff.toml`) → run the tool directly against changed files.
5. **Nothing found** — skip and note it.

If lint fails: auto-fix what can be auto-fixed. For unfixable errors, present them and ask.

#### 1.5 Evaluate test coverage

Check changed files for missing test coverage:

- New functions/modules without corresponding test files
- Changed behavior that existing tests don't cover
- Deleted tests without replacement

If tests are needed, ask: _"These changes may need new tests for [specific areas]. Should I write them, or skip?"_

#### 1.6 Run tests

**First**, read the project manifest to discover test scripts.

Detection order — stop at the first match:

1. **Manifest scripts** — `test`, `test:unit`, `test:related`. Prefer `--changedSince=origin/<BASE_BRANCH>` if the runner supports it.
2. **Makefile targets** — `test`, `check`.
3. **Pre-configured runners** — `jest.config.*`, `vitest.config.*`, `pytest.ini`, `go test`, `cargo test`, etc.
4. **Nothing found** — skip and note it.

If tests fail: fix failures caused by current changes. For pre-existing failures, inform the user and ask.

#### 1.7 Code review

Run automatically when changed files include code changes — files matching `*.ts, *.tsx, *.js, *.jsx, *.py, *.go, *.rs, *.java, *.kt, *.rb, *.swift, *.c, *.cpp, *.h` or similar source extensions. Skip when the changeset is **only** docs (`*.md, *.txt, *.rst`), config (`*.json, *.yaml, *.yml, *.toml, *.ini`), or assets (`*.png, *.svg, *.css`).

Use the available code-review skill (see Prerequisites); without one, review the diff yourself for correctness bugs, regressions and missed edge cases.

If the review produces multiple findings, spawn parallel sub-agents to investigate independently. Auto-fix what can be fixed. For findings needing human review, include the full output (findings, severity, file locations) — do not summarize or truncate.

### 1.8 Gate

Summarize pre-push results:

```
## Pre-push Summary
- 🟢 Lint: passed (3 auto-fixed) | 🔴 failed (2 errors) | ⏩ skipped — <reason>
- 🟢 Tests: 42 passed | 🔴 3 failed (1 pre-existing) | ⏩ skipped — <reason>
- 🟢 Review: clean | 🟢 2 findings fixed | ⏩ skipped — <reason>
```

When a step is skipped, always include a short reason:
- `⏩ Lint: skipped — no lint script, no Makefile target, no config files found`
- `⏩ Tests: skipped — no test script, no test runner config detected`
- `⏩ Review: skipped — changeset is docs/config only, no code changes`

**Blocking issues** (require user decision before proceeding):
- Lint errors that could not be auto-fixed
- Test failures the user hasn't acknowledged
- Review findings that weren't auto-fixed

If there are blocking issues, ask the user. Otherwise, proceed to Phase 2.

## Phase 2: Commit, Push, and Create PR

**Resume check:** before creating anything, check whether a PR already exists for the current branch:

```bash
git rev-parse --abbrev-ref HEAD
gh pr view --json url,number 2>/dev/null        # GitHub
glab mr view 2>/dev/null                        # GitLab (or the GitLab MCP)
```

If a PR exists, skip PR creation — commit, push, and proceed to Phase 3 with the existing PR.

Follow the **git-workflow** skill for all steps in this phase:

1. **Commit** all changes including Phase 1 auto-fixes
2. **Push** with rebase-first strategy
3. **Create PR** (if none exists) with detected template, CODEOWNERS reviewers, and conventional commit title

After PR creation (or detection of an existing one), output the PR URL.

## Phase 3: CI Monitoring Loop

If a CI-monitoring skill is available, hand off to it. Otherwise loop:

1. **Watch the pipeline** for the PR's head commit:
   - GitHub: `gh pr checks --watch` (or `gh run watch <run-id>`)
   - GitLab: `glab ci status --live`, or the GitLab MCP's pipeline tools
2. **On failure:** fetch the failing job's log (`gh run view <run-id> --log-failed` / `glab ci trace <job>`), find the cause, and fix it if it is caused by this change. Commit and push via **git-workflow**, then go back to 1.
   - Flaky or infrastructure failures: retry the job once; if it fails again, escalate.
   - Failures unrelated to this change (already broken on `<BASE_BRANCH>`): report them, don't fix them here.
3. **Review threads:** check open review comments (`gh pr view --comments`, `glab mr note list` or the MCP). Address mechanical ones, reply where useful, and escalate judgment calls to the user.
4. **Done** when CI is green and no actionable threads remain — or escalate after three fix attempts on the same failure.

**Offer background mode:** _"Phase 3 monitors CI — want me to run it in the background so you can keep working?"_ If the user accepts, delegate the loop with a self-contained prompt: project path, PR number/URL, base branch, and the loop above.

The flow is not complete until CI is green or the loop escalates.

## Guidelines

- **Human-in-the-loop for decisions** — auto-fix mechanical issues, escalate judgment calls
- **Scope detection is dynamic** — never hardcode linters, test runners, or branch names
- **Never merge** unless the user explicitly asks
