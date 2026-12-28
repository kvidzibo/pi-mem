# Lessons, menu and footer

What agents can save, and how to browse and manage lessons in `/pi-mem`.

## Saving lessons

The agent's `memory` tool exposes only:

- **`add`** — stage a provisional candidate with `text`, `evidence`, and `basis` (`validated_learning`, `validated_fix`, or `user_request`). `reason` is optional. Do not supply `scope`. Only the originating session recalls a candidate; other sessions receive no candidate text, matches, or occurrence counts.
- **`supersede`** — supply an active lesson's `id` and the new lesson fields. Creating the linked replacement and archiving its predecessor succeed together or neither does.
- **`archive`** — supply `id` to exclude that record from future recall while retaining its content and provenance.

Agent submissions accept no `scope`. The originating project and session context are captured automatically. During evaluation, the model proposes project or global promotion based on the evidence and configured thresholds; the user approves promotion. ID-based actions retain the active lesson's scope and can target only current-project or global lessons. Pending candidate identity is project + normalized wording; active duplicate detection remains scope-local.

All three agent-exposed tools and their input/output interfaces are documented in [Agent tools](agent-tools.md). Runtime JSON schemas are defined by `pi.registerTool` in [`src/index.ts`](../src/index.ts).

Every tool action accepts an optional `reason` (up to 600 characters), retained in candidate provenance or the active lesson's activity log.

There are no agent read/search/history actions. An archived record cannot be superseded or restored. Exact repeated candidate submissions from one session retain the first observation; independently submitted wording/evidence remains separate provenance. Submission acknowledgements do not reveal prior matches. Human menu/command additions still save active lessons immediately; duplicate active wording returns its existing ID. Promotion reuses an exact active duplicate. Superseding rejects text already held by another active lesson without changing either record.

## Menu

Run **`/pi-mem`** (formerly `/memory`) to open the project menu in TUI or RPC mode:

- Browse/search active or archived lessons by stable **#ID**, up to **1,000 items per page**; inspect evidence, origin, dates, and predecessor links. **Not recalled only** filters active lessons excluded from this session’s recall. Omission explanations identify whether the byte budget or lesson-count limit stopped recall; other projects are never recalled here.
- **Global lessons** opens shared active/archived lessons, with add, replace, archive, and history actions. These lessons are recalled in every project using this database; whole-project moves exclude them.
- **All projects** searches stored project paths, including archived-only projects and missing folders. Rows show project names, active/archive counts, and paths (home abbreviated as `~`). Select a project to manage its lessons without switching cwd or recalling its memories here.
- Lesson details offer **Replace…**, **History**, moves, and **Archive**. Archive asks for confirmation, retains the record, and cannot be undone.
- Human menu additions save active lessons after review; replacements and archiving also require approval. Every change is recorded atomically in an append-only SQLite activity log. The TUI editor shows a live word count; RPC uses cancellable text inputs (blank keeps existing text). Editors and reviews identify the target project or global scope.
- **History** lists timestamped summaries of recorded actions. Open an event for its reason, actor, provider/model, harness/session, and replacement links. History follows project moves and stays out of automatic recall. Browsing, recall, failures, and no-ops are not logged. Model attribution comes from the assistant message issuing the tool call; missing attribution is marked unknown.
- **Move lesson to project…** or **Move lesson to global…** in lesson details moves only that lesson and its linked replacement history (including any successor), preserving IDs and metadata. Unrelated lessons stay put. Nonempty destinations are allowed; duplicate active text is refused atomically. Available for active and archived lessons; choose a known project or **Enter path…**. A project destination must be an existing directory and resolves to its canonical main Git worktree root or cwd. Global destinations need no path and are recalled across all projects using the database.
- **Move memory** lists all stored project paths, including archived-only projects and folders that no longer exist. Search/select a source, choose an empty known destination or **Enter path…** (prefilled with Pi’s cwd), then confirm. The destination must exist; its canonical main Git worktree root or cwd becomes the new scope. All lessons and archived history move together with IDs preserved. Occupied destinations are refused; no folders or files move. In RPC, blank input keeps the displayed default cwd.

- **Backups…** configures **Off / Daily / Weekly / Monthly** automatic backups (default Off), selects an existing **Backup folder…**, runs **Back up now**, or opens **Backup statistics**. Statistics show the selected folder, last successful backup's time/path/size and active/archived lesson counts, backup-file count, and total folder size. Backups include all projects, global lessons, candidates, evaluations, and retained history, not just the current project.
- Inspect read-only status and limits, reload memory, or open help. Database selection/initialization errors still allow status/help/reload.

## Navigation

Use arrow keys and Enter to navigate, Escape to go back/close, and Page Up/Down to scroll long details (respecting configured keybindings). Browsing stays out of conversation history and makes no model calls; sending an audit deliberately adds model-visible data and starts a turn. In the terminal browser, type to filter lesson text/evidence immediately (literal substring, up to 200 characters); Backspace edits the query. RPC clients retain the Search dialog. Search, recall filter, and page selection survive returning from lesson details. Session changes or memory reloads invalidate pending menu actions.

## Footer and chat entries

The footer shows `🧠 project|global (+A -R) ~N · 🌱 C (+new)` (for example, `🧠 8|4 (+2 -1) ~850 · 🌱 12 (+3)`). Brain counts are loaded active lessons only. **🌱** counts pending candidates across the whole database; `+new` counts pending candidate identities first added since the last **completed** evaluation. Starting or cancelling an evaluation does not reset it; additional observations of an existing candidate are not new candidate identities. Omission details stay in the menu. `~N` is the estimated token count, using Pi's compact units (e.g. `~132`, `~1.2k`, `~12k`, `~1.2M`); the whole status has a space on either side. Zero session-change counts are omitted. Change counts and tokens combine current-project and global lessons. It tracks this session's additions and archives separately: adding then archiving gives `(+1 -1)`, as does superseding an existing lesson. Duplicates and already-archived records do not count again. Counts survive reload/resume; new sessions and forks start at zero. Other sessions' changes do not count.

Saves and archives in the current project or global scope add chat entries with the lesson ID and text (plus the predecessor ID for replacements). Audit archives suppress these chat cards while retaining session footer counts and database history. These entries are stored in the Pi session, not added to model context; browsing remains private. Changes to other projects retain database activity history but do not add chat entries or affect this session's change counts.

Tokens use Pi's characters/4 estimate, not a model-specific tokenizer. The footer counts the current SQLite snapshot—active lessons and this session's provisional candidates, IDs, and headings—not the accumulated recall updates in the model context. Evidence, other metadata, and omitted/archived lessons are excluded from the estimate.
