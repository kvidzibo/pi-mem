# Configuration and recall

Settings in `pi-mem.json`, project scope and what the model receives.

Defaults, in `<Pi agent directory>/pi-mem.json` (normally `~/.pi/agent/pi-mem.json`):

```json
{
  "databasePath": "memory.sqlite3",
  "maxLessonWords": 20,
  "maxEvidenceWords": 20,
  "maxRecallLessons": 30,
  "maxRecallBytes": 8192,
  "projectMinOccurrences": 2,
  "globalMinOccurrences": 4,
  "globalMinProjects": 3
}
```

`PI_MEMORY_DB` overrides the database base filename. Relative paths resolve against the Pi agent directory, **not the project**; `~` expands to the home directory and `PI_CODING_AGENT_DIR` is respected. Project-local configuration cannot redirect storage. See [Database selection](database.md) for schema-versioned filename selection. Changing paths selects another store; it does not move data. Run `/pi-mem reload` after configuration changes.

Limits must be positive safe integers; `maxRecallBytes` must be at least **64** to fit the recall heading and omission notice. It counts UTF-8 bytes, not tokens. For 100 short lessons, `maxRecallLessons: 100` with `maxRecallBytes: 32768` (32 KiB) is a reasonable starting budget; unusually long lessons may still be omitted.

Promotion thresholds are positive safe integers. Project groups require `projectMinOccurrences` independent lineages in one project; global groups require both `globalMinOccurrences` lineages and `globalMinProjects` distinct independently represented projects. These are eligibility requirements, not automatic promotion or proof of truth. Explicit human menu/command additions bypass candidate evaluation.

Words are whitespace-separated; overlong saves fail rather than truncate. Text/evidence also have hard caps of 1,200/600 characters. Lowering limits does not rewrite existing lessons.

- **Scope:** the canonical main Git worktree root, or canonical cwd outside Git. All linked worktrees and their subdirectories share project lessons, including edits and archives; separate clones remain separate. Ordinary main-checkout lessons keep their scope. Worktrees of a bare repository use its canonical Git directory. Submodules and their linked worktrees share the submodule checkout's scope, separate from the parent project. `--separate-git-dir` layouts require an explicit `core.worktree` pointing to the main checkout. Unregistered Git-directory pointers or layouts without a verifiable main checkout are rejected rather than guessing a shared project identity. Previously stored lessons under other paths are not automatically moved or merged. Global lessons use a reserved non-path scope in the same database and are recalled across projects. There is no parent-project inheritance. Project scope follows Pi's cwd, not a shell tool's `cd`.
- **Recall:** checked before each model request, including after compaction and other sessions' writes. Within an unchanged conversation prefix, the initial snapshot stays fixed and changes append as ID-based updates after the current messages, preserving earlier prompt-cache content. Active lessons load newest-created first, then by ID ascending, up to `maxRecallLessons` or `maxRecallBytes` (default **8 KiB**, including headings, IDs, and omission notice), whichever fills first. Omitted lessons stay stored but are unavailable to the agent on demand.
- **Global recall:** appears first under `GLOBAL LESSONS` when active global lessons exist, followed by `PROJECT LESSONS`. Global lessons have a separate budget of `maxRecallLessons` and **maxRecallBytes** (default 8 KiB); they do not consume the project budget. Ordering and omission rules apply independently to each scope.
- **Provisional recall:** pending candidates load only for their exact originating session and project, under `SESSION CANDIDATES`, with separate `maxRecallLessons`/`maxRecallBytes` budgets. They append as fixed-boundary updates without rewriting earlier recall or the system prompt, survive compaction/reload/resume within that session, and disappear after promotion. Other sessions and forks receive no automatic candidate recall. Forked or copied conversation history can still contain previously disclosed text; automatic recall cannot erase historical messages. Candidate visibility is a recall/tool-response boundary, not protection against direct database access.
- **Archiving:** removes the lesson from the current recall selection; an appended update tells the model to disregard its earlier recalled version. The same applies when a lesson leaves the selection through scope changes or recall limits. This cannot erase text already in the conversation or sent to a model.

Active lesson recall contains plain-text bullets with stable IDs:

```text
PROJECT LESSONS
- Back up databases before schema changes. #43
- Use the project-local environment. #42
```

Provisional candidates are recalled separately under `SESSION CANDIDATES`.

Whitespace is collapsed for display only. If recall limits omit lessons, a final `[N lessons omitted.]` line is added. Evidence, dates, origins, and predecessor links stay in SQLite and the `/pi-mem` UI, not automatic recall.

Recall uses UI-hidden user-role messages: one initial snapshot before the conversation, then small updates for additions, replacements, scope changes, removals, or availability/omission changes. Earlier messages and updates stay in place; unchanged requests add nothing. Updates are request-local, not persisted session entries, and do not trigger agent turns. They accumulate until compaction, tree navigation, changed/truncated history, or session start/resume/reload rebuilds a fresh bounded snapshot. Recall limits bound the current selection, not accumulated update history; compact a long, frequently edited session to reclaim that space. `/pi-mem reload` keeps the prefix and appends any selection changes on the next request.

Save-writing guidance and word limits are separately appended to the system prompt; changing those limits can still invalidate the prompt cache. Cache reuse also depends on the provider and other prompt changes. `/pi-mem` marks lessons omitted by recall limits; `/pi-mem reload` prints the refreshed recall block plus the database path (not a capture of the previous model request; output above 16 KiB can be clipped).
