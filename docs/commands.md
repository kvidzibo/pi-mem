# Commands

`/pi-mem` commands for people. Agents use the [memory tools](agent-tools.md) instead.

Direct commands remain available; without UI, `/pi-mem` retains its text status output:

| Command | Purpose |
|---|---|
| `/pi-mem` | Open the project memory menu; text status without UI |
| `/pi-mem global add\|list\|archived\|search …` | Run these commands in global scope; ID commands resolve either current-project or global IDs |
| `/pi-mem add <lesson>` | Save explicitly |
| `/pi-mem supersede <id> <lesson>` | Replace and archive the original |
| `/pi-mem archive <id>` | Archive without deleting |
| `/pi-mem move <id> <destination-path\|--global\|--project>` | Move lesson and linked history, preserving IDs; `--global` selects shared scope, `--project` selects the current project; paths may contain spaces, without quotes |
| `/pi-mem list [offset]` | Page through active lessons |
| `/pi-mem archived [offset]` | Page through archived records |
| `/pi-mem search <text>` | Search active text/evidence by literal substring |
| `/pi-mem get <id>` | Inspect a retained record and its predecessor link |
| `/pi-mem history <id> [offset]` | Inspect activity, five entries per page with `nextOffset` |
| `/pi-mem audit [--all-projects]` | Send every active current-project + global lesson for a staged agent proposal, then Apply all / Cancel; the flag explicitly includes all projects |
| `/pi-mem audit cancel` | Discard a pending audit or close its approval dialog without writes |
| `/pi-mem evaluate` | Send all pending candidates to the current model; review individual promotions and finish the evaluation |
| `/pi-mem evaluate cancel` | Cancel a pending evaluation/review; candidates remain pending |
| `/pi-mem audit [--all-projects] --file <path>` | Export the same audit to a new Markdown file; no agent turn; paths may contain spaces, without quotes |
| `/pi-mem reload` | Reread configuration, select the compatible database, and reconnect |
| `/pi-mem help` | Show command help |

IDs are stable positive integers, unique across the database and never reused—not list positions. Use the number from a lesson's `#id` suffix; commands also accept `#42` instead of `42`. UUIDs are not valid references. Direct list/archived command pages return `nextOffset`; ordinary command output is capped at 30 records and 16 KiB. Audits bypass those limits and recall budgets; large agent audits may exceed the selected model's context window, so use file export instead. Audit files are created with private permissions (`0600`), never overwrite existing files/symlinks, and require an existing parent directory. Relative export paths resolve against Pi's cwd; `~/` is supported. Keep exports out of Git. Agent audits send evidence and origins as well as lessons and project paths to the selected model and retain them in session history. These explicit commands authorize export/dispatch immediately; menu audits ask for confirmation. Search returns one bounded page, with SQLite's ASCII case-insensitive matching.

`--no-session` still recalls memory. Agent writes in ephemeral sessions require `basis: "user_request"`; explicit user commands remain available.
