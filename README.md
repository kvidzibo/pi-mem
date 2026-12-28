# pi-mem

[npm](https://www.npmjs.com/package/@kvidzibo/pi-mem) · [Pi package directory](https://pi.dev/packages)

SQLite-backed project and global memory for Pi. Agent additions become session-local candidates; evaluate and approve them before sharing. Active lessons are recalled automatically and can be superseded or archived. Replacements preserve old records rather than overwriting them. There is no restore or delete operation.

No transcript harvesting, embeddings, or background model calls. Memory is stored and recalled through SQLite; Markdown is written only for explicit audit exports.

## Setup

Requires Pi **0.85.1+** (tested with 0.85.1), Node **22.19+**, and Git for repository scoping.

```bash
pi install npm:@kvidzibo/pi-mem
```

Append `@<version>` to the npm source to pin a version. Git installation remains available with `pi install git:github.com/kvidzibo/pi-mem` (append `@<tag-or-commit>` to pin it). For a local checkout, use `pi install /absolute/path/to/pi-mem`. Load the package once through `packages`, not also through `extensions`, then run `/reload` in existing Pi sessions.

Capture timing belongs to your agent's rules; this package does not change them. Configure selective saves of verified, reusable lessons during authorized work, or explicitly ask the agent to remember a lesson.

## Usage

Ask the agent to remember a lesson, or run **`/pi-mem`** to browse and manage memory.

1. The agent’s `memory` tool stages a **candidate** with its evidence. Only that session recalls it.
2. **`/pi-mem evaluate`** sends all pending candidates, from every project, to the current model. You choose which to promote to project or global lessons.
3. Active lessons are recalled automatically: global ones in every project, project ones in that Git repository and its worktrees.

| Common command | Purpose |
|---|---|
| `/pi-mem` | Open the menu |
| `/pi-mem add <lesson>` | Save an active project lesson yourself |
| `/pi-mem search <text>` | Search active lessons |
| `/pi-mem supersede <id> <lesson>` | Replace a lesson and archive the original |
| `/pi-mem archive <id>` | Stop recalling a lesson, permanently |
| `/pi-mem audit` | Have the model propose cleanups for you to approve |
| `/pi-mem reload` | Apply configuration changes |

Settings live in `pi-mem.json` in Pi’s agent directory (normally `~/.pi/agent/`). By default each lesson has up to 20 words, and recall is limited to 30 lessons or 8 KiB per scope.

**Store no secrets.** New databases are readable only by your user but not encrypted, and recalled lessons go to the selected model. Automatic backups are off by default. Back up before upgrading.

## Topics

| Topic | Covers |
|---|---|
| [Lessons, menu and footer](docs/menu.md) | Saving, browsing, moving, history, footer counts |
| [Commands](docs/commands.md) | Every `/pi-mem` command, IDs, exports |
| [Evaluate candidates](docs/evaluation.md) | Grouping, promotion, occurrence counts |
| [Audit lessons](docs/audit.md) | Bulk archive and move proposals |
| [Agent tools](docs/agent-tools.md) | `memory`, `memory_audit` and `memory_evaluate` inputs and results |
| [Configuration and recall](docs/configuration.md) | Limits, thresholds, project scope, what the model receives |
| [Database selection](docs/database.md) | Paths, schema versions, older databases |
| [Privacy, backups and upgrades](docs/privacy-backups.md) | Schedules, restore, upgrade steps |
| [Development and publishing](docs/development.md) | Tests and releases |

## License

[MIT](LICENSE).
