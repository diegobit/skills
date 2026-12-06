# Authentication and errors

## Credentials

The npm package requires Node.js 20 or later and exposes `ticktick` and `ticktick-cli`. Check a local install with `ticktick --version` and `ticktick --help`. The official installation command is `npm install -g @ticktick/ticktick-cli`.

| Command | Behavior |
|---|---|
| `ticktick auth login` | Preferred user-run login. Opens the browser for OAuth with PKCE. The browser returns to `http://localhost:8765/callback` on the machine running the CLI. The callback times out after three minutes. |
| `ticktick auth token <token>` | Manual headless setup. The account owner can generate a token in the TickTick web app under **Settings → Account → API Token**, then set it privately. The command takes the secret as an argument, so keep it out of agent sessions, logs, and shell history. |
| `ticktick auth status` | Checks local token presence only and displays its first eight and last four characters. It can exit 0 when signed out. Keep it out of agent sessions. Use a needed read command to verify that the server accepts the session. |
| `ticktick auth logout` | Clears the token in the CLI's local configuration. |

The CLI reads the session from `~/.config/ticktick-cli/config.json`. Let the CLI handle this file. Keep its contents out of shell inspection, chat, logs, and artifacts. The installed implementation exposes no environment-token override or automatic refresh path.

## JSON, exit status, and recovery

- `--json` is a leaf option. Use it where that command's help lists it. Most commands print one pretty-printed API object or array on stdout. Parse the entire value at once with a JSON parser such as `jq`. Warnings and command failures use stderr. Preserve both the CLI's exit status and stderr when piping or capturing output.
- Auth commands, `task complete`, `task delete`, `task comment delete`, `project delete`, `project group delete`, and `tag delete` return text. `focus delete` accepts `--json` but prints `undefined` after success in this release. With any missing or invalid JSON, inspect exit status and command semantics before treating it as a failure.
- `task complete-batch` can return usable `completed` and `failed` arrays with exit 1. A calendar event query can exit 0 with `partial` or `failed` status. Report the actual outcome and scope any retry to failed items or accounts.
- Unknown flags and missing required options fail before the action. Recheck leaf help. Invalid task enum values fail. Some other numeric values can be accepted with a warning and sent as JSON null, and certain invalid list entries are dropped. Use valid inputs and check warnings even on exit 0.
- A missing token produces `No access token found`. API HTTP failures surface as `TickTick API error <status>: <body>` with exit 1. For 401, have the owner sign in again. For 403, check account permissions. For 404, recheck IDs and the owning list. For rate limits or transient network failures, retry reads within a bounded scope.
- After a timeout, uncertain write, or placement read-back error, inspect the affected state before retrying. The CLI can exit 1 after the server has already applied a change.

## Verification

Verified with installed `@ticktick/ticktick-cli` **0.1.16** using recursive leaf and group help, shipped code and type declarations, and isolated mock responses. Live authorization, account permissions, server-side matching, persistence, and plan-specific availability remain unverified. When updating this reference, repeat those checks against the new installed version and review the official docs. [npm README](https://www.npmjs.com/package/@ticktick/ticktick-cli/v/0.1.16), [TickTick CLI help](https://help.ticktick.com/articles/7465251130025443328).
