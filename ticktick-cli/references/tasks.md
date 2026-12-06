# Tasks

## Find tasks

Resolve list names with `ticktick project list --json`. A project is a TickTick list. `ticktick project data "$project_id" --json` returns `{project,tasks,columns}` with incomplete tasks. Use `ticktick task get "$project_id" "$task_id" --json` for a specific task.

All three queries below return a JSON array, including `[]` when the API returns no matches. Flags are optional. Pass list values as comma-separated strings. The CLI trims entries and skips blanks in those strings.

| Command | Filters |
|---|---|
| `ticktick task search [keywords] --json` | `--projects`, `--tags`, `--status`, `--due-from`, `--due-to`. Quote a multiword keyword argument. |
| `ticktick task filter --json` | `--projects`, `--tag`, `--priority`, `--kind`, `--status`, `--start-date`, `--end-date`. The two date flags bound `dueDate`. |
| `ticktick task completed --json` | `--projects`, `--start-date`, `--end-date` for the completed-task query. |

- Task statuses are `-1` abandoned, `0` open, and `2` completed. Use `--status=-1,0` for lists containing a negative value.
- Priorities are `0` none, `1` low, `3` medium, and `5` high. Filter kinds are `TEXT`, `NOTE`, and `CHECKLIST`.
- Use offset-qualified timestamps such as `2026-12-06T00:00:00+0100`. The CLI passes filter dates and keywords to the server. Matching rules, boundary inclusivity, and server result limits were unverified. These commands expose no pagination, relative date expressions, or sorting controls. Compare returned timestamps in the intended timezone for precise date ranges.
- Filter and search flags use different names. For example, `--tag` in `filter` maps to the request field `tag`, while `--tags` in `search` maps to `tags`. For exact conditions the CLI does not express, process the returned JSON locally. For example, find open tasks without due dates in a particular list using its incomplete tasks and checking `.status == 0` and `.dueDate == null`.

```bash
ticktick task search "quarterly report" --projects "$project_id" --tags work --status 0 --json
ticktick task filter --projects "$project_id" --priority 3,5 --status 0 --json
```

## Change tasks or comments

Commands below follow `ticktick`. Angle brackets indicate required values and square brackets mark optional arguments.

| Syntax | Result or behavior |
|---|---|
| `task create --title <title> --project <projectId> --json` | Task object. An explicit project ID is required. |
| `task update <taskId> --id <taskId> --project <projectId> --json` | Task object. Pass the same task ID in both places. Add only the fields to change. |
| `task complete <projectId> <taskId>` | Text confirmation. |
| `task complete-batch --tasks <ids> [--project <projectId>] --json` | Comma-separated IDs from one list. Omit the project for Inbox. Process at most 50 IDs per invocation. The CLI truncates the input with a warning and prints `{completed,failed}` containing ID arrays for the submitted tasks. A nonempty `failed` array sets exit code 1. |
| `task delete <projectId> <taskId>` | Text confirmation. |
| `task move --from <sourceId> --to <destinationId> --task <taskId> --json` | Array of move results with `id` and `etag`. For multiple tasks, pass equally sized lists of arguments to each flag or repeat all three flags. Values are paired by position. |
| `task assign --project <projectId> --task <taskId> --assignee <username> --json` | Updated task. Get `username` from `project members <projectId> --json`. |
| `task unassign --project <projectId> --task <taskId> --json` | Updated task. |
| `task comment list <projectId> <taskId> --json` | Comment array with `id` and `title`. |
| `task comment add <projectId> <taskId> --title <text> --json` | New comment object. |
| `task comment delete <projectId> <taskId> <commentId>` | Text confirmation. |

## Create and update fields

| Flags | JSON fields and notes |
|---|---|
| `--title`, `--content`, `--desc` | `title`, `content`, `desc`. Use `desc` for checklist descriptions. |
| `--start-date`, `--due-date`, `--time-zone`, `--all-day` | `startDate`, `dueDate`, `timeZone`, `isAllDay`. For updates, `none`, `null`, or an empty string sends JSON null for the date. `--no-all-day` sets false. |
| `--priority`, `--sort-order` | `priority`, `sortOrder`. Use the numeric priorities above. |
| `--tags`, `--reminders` | `tags`, `reminders`. Comma-separated lists. On update, an empty string sends an empty array. A reminder example is `TRIGGER:-PT15M`. |
| `--repeat`, `--repeat-from` | `repeatFlag`, `repeatFrom`. Use one quoted rule, for example `'RRULE:FREQ=WEEKLY;BYDAY=MO,WE'`. The official README also documents `ERULE` for custom recurrence. `--repeat-from` uses `0` original due date, `1` completion date, or `2` calendar default. Set it with a rule or when the task already has one. |
| `--parent-id` | `parentId`. Set it on the child task. `none` or `null` sends an empty string to unlink. |
| `--items` | `items`. Use a JSON array of checklist items or comma-separated titles for new unchecked items. Checklist item statuses are `0` unchecked and `1` checked. To edit an existing checklist, fetch it first and preserve IDs and entries that should remain. `--items '[]'` sends an empty array. |
| Update `--kind`, `--status`, `--completed-time` | `kind`, `status`, `completedTime`. Update accepts `TASK` as an alias for `TEXT`. The README says the server derives text vs. checklist from `items`. Include items when switching to `CHECKLIST`. Use `--completed-time` only for completed or abandoned tasks. |
| Update `--column-id`, `--column-name` | `columnId`. Resolve the ID with `project column list <projectId> --json`. If given a name, the CLI uses the first exact match, which takes precedence over an explicit ID. |
| Update `--estimated-duration`, `--estimated-pomo` | `focusSummaries` with `estimatedDuration` in seconds and `estimatedPomo` from 0 to 60. |

The CLI checks persisted `columnId` after a column update. The official README reports the server can ignore attempts to remove a column using `--column-id none`. A read-back error can follow a successful write to other fields. Re-read the task before retrying.
