# Worklog config

Copy to `~/.agents/worklog/config.md` and fill in. Delete any source you don't use — the scan skips sources that aren't listed.

## Identity
- Name (for "from:" searches): Jane Doe
- Email: jane@example.com
- Git author (matches `git log --author`): jdoe

## Git forge
- CLI: gh            # or glab
- PR/MR query repo: ~/dev/my-main-repo   # glab must run inside a repo; gh can use --search
- Repo roots to scan for commits:
  - ~/dev/*/

## Issue tracker
- Kind: jira
- Site / cloudId: example.atlassian.net
- Query: assignee = currentUser() AND updated >= "<scan-start-date>"

## Chat
- Kind: slack
- User ID: U00000000
- Private channels matter: yes   # use the public+private search tool

## Calendar
- Tool: outlook_calendar_search   # or google calendar, meeting_lookup, ...

## Email
- Tool: outlook_email_search
- Ignore senders: jira@, gitlab@, github.com notifications, CI bots

## Schedule
- Routine runs: weekdays 16:00 local
