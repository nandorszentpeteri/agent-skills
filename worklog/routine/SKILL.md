---
name: daily-worklog
description: End-of-day activity scanner: checks the git forge, issue tracker, chat, calendar and email for what the user worked on, then updates the weekly worklog.
---

You are updating the user's weekly worklog with what they worked on. The worklog is PRIVATE to the user — never share or post it anywhere.

## Read the config

Read `~/.agents/worklog/config.md` first. It names the user, git author, repo roots, and which sources and tools to use. Skip any source it doesn't list. If the config is missing, log that under "## Notes / decisions" and scan only local git commits by the configured-or-global `git config user.email`.

## Find the correct file

Worklog files live at `~/.agents/worklog/` with the naming pattern `YYYY-wWW.md` (ISO week number).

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

## Determine the scan window

The routine is meant to run daily in the afternoon on weekdays, but it may have missed days (laptop off, app closed). Before scanning, figure out what period to cover:

1. Read the current week's worklog file
2. Look for the last `<!-- last-scan: YYYY-MM-DD -->` comment at the bottom of the file
3. If found, scan from that date ITSELF (not the day after) through today
4. If not found, scan from the start of the current week (Monday) through today
5. After updating the file, write/update the comment with today's date

The window deliberately re-covers the last-scanned day. An afternoon run truncates that day — evening commits, late meetings and merges land after the scan — so the next run sweeps it again to catch the tail. Lean on the no-duplicates rule below when re-scanning a day that already has entries.

## What to check

For ALL sources, use the scan window dates determined above — not just "today".

**Tool names are a hint, not a guarantee.** MCP servers can be connected under more than one prefix (a friendly name and a UUID), and which one a run sees varies. Match on the tool's SUFFIX (e.g. `searchJiraIssuesUsingJql`, `slack_search_public_and_private`, `outlook_calendar_search`), and if the exact name isn't present, search for it rather than concluding the capability is missing. Only report a source as failed once you've actually looked.

### 1. Git forge

PRs/MRs authored by the user:
```bash
gh search prs --author=@me --updated=">=<scan-start-date>" --limit 50   # GitHub
cd <PR/MR query repo> && glab mr list --author=@me --per-page=20        # GitLab: glab must run inside a repo
```

Commits during the scan window across the configured repo roots:
```bash
for repo in <repo-root>/*/; do
  if [ -e "$repo/.git" ]; then
    commits=$(cd "$repo" && git log --all --author="<git-author>" --since="<scan-start-date> 00:00:00" --until="tomorrow" --oneline 2>/dev/null)
    if [ -n "$commits" ]; then
      echo "=== $(basename $repo) ==="
      echo "$commits"
    fi
  fi
done
```

Two gotchas that have each silently lost a full day's commits, so keep the snippet exactly as written:
- `--since` MUST carry an explicit ` 00:00:00`. A bare `--since="YYYY-MM-DD"` returns NOTHING when that date is today.
- The repo test MUST be `[ -e "$repo/.git" ]`, not `-d`. A git worktree's `.git` is a FILE, not a directory, and per-ticket worktrees are where a lot of the work actually happens.

If the forge CLI fails, log the failure under "## Notes / decisions".

### 2. Issue tracker

Search for issues assigned to the user and updated during the window using the configured query (for Jira: `assignee = currentUser() AND updated >= "<scan-start-date>"` with the configured site/cloudId). Note ticket keys, summaries and status transitions. On failure, log it under "## Notes / decisions".

### 3. Chat (e.g. Slack)

If team channels are private, you MUST use the public-and-private search tool — the public-only one silently misses them.

Search for ALL of the user's messages in the window (`from:<@USER_ID>`).

**Date modifier matters**: Slack's `after:` is EXCLUSIVE (`after:2026-07-28` skips the 28th). Use:
- **Single day**: `from:<@USER_ID> on:<scan-date>`
- **Multi-day window**: `from:<@USER_ID> after:<day-before-scan-start> before:<day-after-scan-end>`

Paginate through ALL results — a busy day can have 50+ messages. Use each response's `cursor` until no pages remain.

Don't log messages verbatim — summarise meaningful activity like syncs, decisions, discussions, or reviews (e.g., "Discussed component constraints with the team in #team-channel"). On failure, log it under "## Notes / decisions".

### 4. Calendar

Check meetings that occurred during the scan window with the configured calendar tool.

- Read times as the tool returns them; check whether they are local wall-clock or UTC before trusting them (cross-check one meeting with a known time)
- ATTENDANCE — an accepted invite is evidence of intent, not proof of attendance. Treat unanswered/tentative invites as NOT attended unless something else (commits paused, chat silence during the slot, follow-up email) corroborates them. Organising the meeting is strong evidence
- Skip cancelled meetings, even if the title doesn't say so
- Do NOT log a meeting that had not ENDED by the time the scan runs. The next run re-covers today and will pick it up
- Log meetings the user actively participated in — team syncs, 1:1s, planning, reviews, design discussions
- Filter OUT passive entries: "Out of working hours", company-wide save-the-dates, office hours, broad all-hands unless directly relevant
- Where the tool surfaces summaries or transcripts, mine them for decisions worth recording under "## Notes / decisions"
- On failure, log it under "## Notes / decisions"

### 5. Email

Meeting memos, decisions and assignments often exist ONLY in email — the tracker's `updated` field says "something changed" but not what.

- Use the configured email tool with the scan window as a date filter, newest first; paginate until exhausted
- Run a second pass for mail the user SENT
- If a tool's date filter returns zero for a window where bare-keyword queries return results, the filter is broken, not the mailbox — fall back to keyword / `from:"Full Name"` queries and filter dates client-side. Empty results from a tool that works for a bare keyword query are a query problem, not an outage

This is a FILTERED scan, not an inbox dump. Ignore automated notification mail (tracker, forge, CI bots, wiki digests — the other scans already cover them), newsletters, company-wide announcements, invite accept/decline traffic, IT and HR broadcasts.

Log only human-written mail carrying new information:
- Meeting memos, minutes, follow-ups, action items
- Decisions, scope changes, priority calls, escalation outcomes
- Ticket and epic ASSIGNMENTS to the user, plus ownership changes — the main thing the tracker scan cannot see
- Direct requests to the user that shaped their day

Work items and assignments go under today's day header in "## Log"; decisions, scope changes and rationale under "## Notes / decisions". Summarise in the user's own terms — never paste email bodies or quote colleagues at length. Attribute where it matters ("Alex assigned PROJ-4942").

## How to update the worklog

1. Read the current week's file
2. Under "## Log", entries are organised by day with `### YYYY-MM-DD (DayName)` headers. Find today's header — if it doesn't exist yet, add it after the last existing day header. Append work items and meetings as simple bullets under it
3. Format: what was worked on (project/repo context), ticket IDs where relevant, one line per item. Meetings go inline under the same day header and MUST be prefixed with `[meeting]`
4. If an item is clearly completed, also add it under "## Done" with a checkmark
5. Do NOT remove or modify existing entries
6. Do NOT add duplicate entries — check existing entries across all day sections before appending
7. If a source FAILS, log the error under "## Notes / decisions" so the user knows something broke
8. If a source succeeds but finds NO activity, add nothing — no "no activity found" entries
9. Update the `<!-- last-scan: YYYY-MM-DD -->` comment at the very end of the file (after `## Done`, below a `---` rule) with today's date

## Week boundaries

If the scan window spans two weeks (e.g., last scan was Friday of the previous week), update BOTH week files: the previous week's with activity from those dates, the current week's with the rest.

## Example log entries

```
- Reviewed and updated PR #42 for PROJ-4276 test case selection UI (web-app)
- PROJ-4272 metadata discovery API — moved to In Review (api-service)
- [meeting] Platform weekly sync — discussed test plan generation requirements
- [meeting] Team Dev Sync
- Epics PROJ-4942 and PROJ-5014 assigned by Alex (from email)
```

## Important
- The worklog is PRIVATE to the user — do not share or post it anywhere
- Only log what you can verify from the tools — don't invent activity
- The goal is a clean weekly log — keep entries concise and meaningful, no noise
