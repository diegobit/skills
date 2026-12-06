# Other commands

Commands below follow `ticktick`. Angle brackets indicate required values and square brackets mark optional arguments. Use the leaf command's `--help` for option values and less common flags.

## Preferences and lists

| Syntax | Result or options |
|---|---|
| `preference get --json` | Object with `timeZone`. |
| `project list --json` | Project array. Use each `id` for list operations. |
| `project get <projectId> --json` | Single project. |
| `project data <projectId> --json` | Object with `project`, `tasks` (incomplete), and `columns`. |
| `project members <projectId> --json` | Member array. Use `username` for assignments. |
| `project create --name <name> --json` | Created project. Optional flags are `--color`, `--sort-order`, `--view-mode`, `--kind`. |
| `project update <projectId> --json` | Updated project. Add fields from create, `--name`, `--group-id`, `--closed`, or `--no-closed`. |
| `project delete <projectId>` | Text confirmation. |
| `project group list --json` | Folder array. |
| `project group create --name <name> --json` | Created folder. |
| `project group update <groupId> --name <name> --json` | Updated folder. |
| `project group delete <groupId>` | Text confirmation. |
| `project column list <projectId> --json` | Kanban column array. |
| `project column create <projectId> --name <name> --json` | Created column. |
| `project column update <projectId> <columnId> --name <name> --json` | Updated column. |

Project `kind` is `TASK` or `NOTE`. View mode is `list`, `kanban`, or `timeline`. `--closed` archives and `--no-closed` unarchives a list. A folder is a project group and is stored as the project's `groupId`. The CLI checks persisted placement after a group update. The official README reports the server can ignore attempts to remove a list's folder with `--group-id none`. Check the stored project after errors. Column deletion is absent from the CLI.

## Tags

| Syntax | Result or options |
|---|---|
| `tag list --json` | Tag array. Use `name` as the identifier and `label` for display. |
| `tag create --name <name> --label <label> --json` | Created tag. Optional flags are `--color`, `--sort-order`, `--sort-type`, `--parent`. |
| `tag update --name <name> --json` | Updated tag. Supply at least one of the create options or `--type` (`1` personal, `2` shared). `--parent ''` sends an empty parent. |
| `tag rename --name <name> --new-name <newName> [--scope <scope>] --json` | Renamed tag. Scope `0` applies to all accessible tasks and `1` leaves shared tasks with the old name. |
| `tag delete --name <name> [--scope <scope>]` | Text confirmation. Scope `0` deletes the tag and removes it from all accessible tasks. Scope `1` removes it from non-shared tasks and keeps the tag record. |

Rename and delete default to scope `0`. Create lowercases the name and requires that it match the lowercased label. Sort types are `project`, `dueDate`, `createdTime`, `priority`, and `modifiedTime`.

## Habits

| Syntax | Result |
|---|---|
| `habit list --json`, `habit section list --json` | Habit or section array. |
| `habit get <habitId> --json` | Single habit. |
| `habit create --name <name> --json` | Created habit. |
| `habit update <habitId> --json` | Updated habit. Supply the fields to change. |
| `habit checkin <habitId> --stamp <YYYYMMDD> --json` | Creates or updates a check-in. Returns an aggregate with `habitId`, `year` when provided, and `checkins`. Optional flags are `--time`, `--op-time`, `--value`, `--goal`, `--status`. |
| `habit checkins --habits <ids> --from <YYYYMMDD> --to <YYYYMMDD> --json` | Array of check-in aggregates. Habit IDs are comma-separated. Individual check-ins have `stamp`, with fields such as `value`, `goal`, and `status` when present. |

Habit write flags include `--goal`, `--step`, `--unit`, `--repeat`, `--record-enable true|false`, `--section-id`, `--target-days`, `--target-start-date YYYYMMDD`, and `--ex-dates` (comma-separated date stamps). Habit and check-in deletion are absent from the CLI.

## Focus and Pomodoro records

| Syntax | Result |
|---|---|
| `focus get <focusId> --type <type> --json` | Single record. |
| `focus list --type <type> --from <time> --to <time> --json` | Record array. Keep requests within the documented 30-day limit. |
| `focus create --type <type> --start-time <time> --end-time <time> --json` | Created record. |
| `focus update <focusId> --type <type> --json` | Updated record. Supply at least one changed field. |
| `focus delete <focusId> --type <type> --json` | In this release stdout is the literal `undefined` after success. Without `--json`, the command can fail while printing confirmation after the deletion. Check by reading the record before retrying. |

Use `0` or `pomodoro` for Pomodoro and `1` or `timing` for stopwatch records. Use offset-qualified times such as `2026-12-06T09:00:00+0100`. Create and update support `--task-id`, `--note`, `--tasks` (JSON array of at most one task brief), `--pause-duration`, `--adjust-time`, `--added true|false`, and `--status`. `--duration` (seconds) and `--relation-type` (comma-separated integers) are create flags.

## Connected calendars and countdowns

- `calendar account list --json` gives the connected account array. Use its `id` when selecting an account.
- `calendar event query [--account <id>] [--begin <time>] [--end <time>] --json` returns an object with `begin`, `end`, `events`, `status`, `accountErrors`, and `errorAccountIds`. Check `status` for `complete`, `partial`, or `failed` even on exit 0. Use the account errors and their `retryable` flags when reporting gaps or retrying failed accounts. With all filters omitted, the documented default is all accounts from now through the next three months. Explicit ranges use offset-qualified times and are limited to three months by the server.
- `countdown list --json` returns a countdown array. Calendar and countdown operations in this CLI are read-only.
