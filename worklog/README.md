# worklog

A private weekly worklog kept as markdown at `~/.agents/worklog/YYYY-wWW.md`, plus an end-of-day routine that fills it in from your git forge, issue tracker, chat, calendar and email.

## Pieces

- `SKILL.md` — interactive: view, add, move entries, update the weekly plan, run an on-demand scan
- `routine/SKILL.md` — the scheduled scan (e.g. a weekday 4pm scheduled task). Canonical spec for what each source is checked for
- `config.example.md` — copy to `~/.agents/worklog/config.md`; holds your identity, repo roots and tool choices so the skills stay generic

## Setup

1. `mkdir -p ~/.agents/worklog && cp config.example.md ~/.agents/worklog/config.md`, then fill it in
2. Optionally register `routine/SKILL.md` as a daily scheduled task in your agent tool

## Key Rules

- Never shares or posts the worklog
- Only logs verified activity; failures are recorded under "Notes / decisions", empty sources add nothing
- Re-scans the last-scanned day to catch late activity; dedupes against existing entries
