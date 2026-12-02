---
name: worklog
description: >-
  View, update, or scan the user's private weekly worklog. Use when the user
  says "worklog", "log this", "what did I do", or wants to add/edit/review
  worklog entries manually.
---

# Worklog

Manage the user's private weekly worklog at `~/.agents/worklog/`.

## Config

Personal details (git author, repo roots, tracker site, chat user ID, which sources are enabled) live in `~/.agents/worklog/config.md`, never in this skill. Read it before scanning. If it is missing, offer to create it from [config.example.md](config.example.md) and ask the user for the values.

## Find the correct file

```bash
YEAR=$(date +%Y)
WEEK=$(date +%V)
FILE="$HOME/.agents/worklog/${YEAR}-w${WEEK}.md"
```

If the file doesn't exist, create it with this template:
```markdown
# YYYY-WWW (Mon DD – Fri DD)

## Plan

_Triage on Monday — what are we focusing on this week?_

- [ ] ...

## Log

## Notes / decisions

## Done

---
<!-- last-scan: YYYY-MM-DD -->
```

The trailing `last-scan` comment matters: the scheduled routine ([routine/SKILL.md](routine/SKILL.md)) reads it to decide how far back to scan. A week file created without it sends the routine back to Monday. Leave the date as the literal placeholder when creating an empty file — the routine fills it in on its next run.

## What the user can do

### 1. View — "show worklog", "what did I do this week"
Read and display the current week's file. If the user asks about a different week, find the right `YYYY-wWW.md` file.

### 2. Add entries — "log this", "add to worklog", or just describing work done
- Determine today's date and day name
- Find or create today's day header: `### YYYY-MM-DD (DayName)`
- Append the entry as a bullet under today's header
- Meetings MUST be prefixed with `[meeting]` (e.g. `- [meeting] Team Dev Sync`)
- Work items should include ticket IDs and repo context where relevant
- Do NOT duplicate existing entries — check first
- If an item is clearly completed, also add it under `## Done` with a checkmark

### 3. Move / correct entries
If the user says an entry is on the wrong day, move it to the correct day header.

### 4. Update the Plan
If the user describes what they're focusing on this week, update `## Plan` with concise bullets.

### 5. Scan for activity — "scan today", "catch up"
Run the same scan the routine does, but interactively. [routine/SKILL.md](routine/SKILL.md) is the CANONICAL scan spec — read it and follow its source sections rather than working from the summary below. It carries the exact queries, date-modifier gotchas and filtering rules.

The sources (each optional, enabled in the config):
1. **Git forge** — your PRs/MRs (`gh` / `glab`), plus commits across the configured repo roots
2. **Issue tracker** — issues assigned to you and updated in the window
3. **Chat** — your own messages in the window (Slack or similar)
4. **Calendar** — meetings that ended in the window
5. **Email** — human-written mail with decisions, memos and assignments

Two git gotchas that have each silently lost a full day of commits:
- `--since` needs an explicit ` 00:00:00`. A bare `--since="YYYY-MM-DD"` returns NOTHING when that date is today.
- Test repos with `[ -e "$repo/.git" ]`, not `-d` — a worktree's `.git` is a FILE, and per-ticket worktrees are where much of the work happens.

Present findings and let the user confirm before writing.

Do NOT move the `<!-- last-scan: YYYY-MM-DD -->` marker after an interactive scan. It belongs to the routine, an interactive pass is often partial, and advancing it would shrink the routine's next window. The routine re-sweeps that day anyway and its no-duplicates rule stops double entries.

## Format rules

- Day headers: `### YYYY-MM-DD (DayName)` (e.g. `### 2026-07-15 (Wednesday)`)
- Work items: `- PROJ-1234 short description — context (repo-name)`
- Meetings: `- [meeting] Meeting Title — optional context`
- Do NOT add date headers for days with no entries
- Do NOT remove or modify existing entries unless the user explicitly asks

## Important
- The worklog is PRIVATE to the user — never share or post it anywhere
- Only log what the user tells you or what tools verify — don't invent activity
