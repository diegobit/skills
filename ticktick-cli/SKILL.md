---
name: ticktick-cli
description: Use the official TickTick CLI to find, filter, create, update, and complete tasks, manage lists and tags, or work with habits, focus records, connected calendars, and countdowns. Use when the user asks for TickTick work through the terminal or names @ticktick/ticktick-cli.
---

# TickTick CLI

- Use `ticktick` and check `ticktick <subcommand> --help` for unfamiliar flags. Prefer `--json` where supported. Check the exit code and stderr, then parse stdout as a whole JSON value.
- Start with `ticktick project list --json` for list IDs, `ticktick project data "$project_id" --json` for a list's incomplete tasks and columns, or `ticktick task search --status 0 --json` to search across lists. Resolve names to IDs before changes. Ask which item the user means if the matches are ambiguous.
- Use the user's timezone for relative dates, or check `ticktick preference get --json` for the TickTick `timeZone`. Pass explicit time offsets to date filters.
- Use the CLI's existing session. If authentication is missing or expired, have the user run `ticktick auth login`. Avoid `auth status` in agent sessions because it prints part of the stored token. Keep credentials out of commands, logs, and chat.

## References

- [Tasks](references/tasks.md) covers search, filters, task fields, comments, and task changes.
- [Other commands](references/commands.md) covers preferences, lists, folders, columns, tags, habits, focus, connected calendars, and countdowns.
- [Authentication and errors](references/runtime.md) covers account setup, JSON exceptions, and recovery after failed or partial operations.
