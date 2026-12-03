# Agent Trace Instructions

Please submit the complete agent trace for the work you did on this challenge as a **ZIP file**. A trace helps us understand the prompts, model responses, tool calls, and work performed during the session and improve our evaluation from the next time.

Include every session you used for this challenge, including sessions in which you planned, coded, debugged, or reviewed the solution. If you used more than one agent harness, include traces from each one. Keep the original files and folder structure where practical; do not convert JSONL, SQLite, or other structured logs into screenshots or summaries.

## Prepare With Orchestrate MCP

The output is **`agent-trace.zip` in the challenge repository root**, beside `code.zip`, `output.csv` and `log.txt`. The trace archive is a separate artifact from the root conversation log. It can be prepared before the interview, but is uploaded only when live challenge status enables the later `agent_trace` phase.

Ask your coding assistant:

> Find this project's agent traces and create agent-trace.zip in the repository root. Show which sessions you included and anything missing or incomplete.

Start trace discovery/collection and packaging only after the participant explicitly asks to prepare/package finished artifacts or collect their traces. A question about submission or normal coding is not permission to collect traces. Do not run collection in the background. Preparation alone does not authorize uploading. After later edits, wait for an explicit regeneration request before replacing the archive.

The hosted MCP supplies live requirements and upload operations; the coding assistant performs local export and packaging. When preparation is requested, the assistant should:

1. Work in this challenge checkout. Read the live requirements with `get_orchestrate_submission` when connected; disclose unavailable live checks instead of claiming readiness.
2. Follow the harness-specific instructions below to identify this challenge's sessions by recorded project directory, session IDs and timestamps. A mention of the project inside an unrelated conversation is not a match. Show selected sessions and disclose ambiguity or unavailable exports. Never copy an entire session store or home directory.
3. Select only this challenge's sessions, including relevant planning, coding, debugging and review work. For other harnesses, follow their export steps below and stage reviewed structured exports under `agent-trace/<harness>/` inside this checkout. Do not package a raw database containing unrelated sessions.
4. Build a fresh root `agent-trace.zip` from the reviewed staging folder using the archive commands below, or an inspected local helper only if it exists. Inspect its members and explain exclusions/warnings. Preserve source logs and the prior archive until its requested replacement succeeds. Exclusions/redaction are not a complete secret scan; review the staged copy before sharing it.
5. Treat traces from a running session as **incomplete snapshots**. Prepare a new archive after the relevant sessions finish; a running assistant must not claim to have its own complete final trace or quit itself automatically. A later session can collect the finished session's export.
6. Inspect the local archive and available live type/size/phase limits before upload. Explain findings and unavailable checks. Local preparation does not upload files or change server progress; the hosted MCP cannot inspect local archive bytes. Do not claim a server validation result until the existing validation tool actually returns it. Content warnings remain advisory; file access, type/size, phase and authorization restrictions still apply.
7. Upload only when the existing challenge phase permits agent traces. Preparing or checking the archive is not permission to upload or finalize it.

For a custom trace location, unsupported tool or export that the MCP cannot identify, explain the limitation and use the explicit staging workflow. Do not invent missing sessions, fabricate a trace, or silently include unrelated history.

## Manual Collection Or Other Coding Tools

Use the harness instructions below; if the assistant cannot access files or export sessions, perform these steps manually and disclose what could not be collected:

1. Let the sessions you intend to submit finish, and close each finished app/CLI when needed to flush its logs. If you collect while a session is running, label it as a snapshot and collect it again afterward. Do not ask the active assistant to terminate itself.
2. Create `agent-trace/` **inside the challenge repository root**. Keep each tool in its own subfolder, such as `agent-trace/claude-code/` or `agent-trace/codex/`.
3. Copy only identified challenge-session exports. Include relevant sessions from each tool you used; preserve their structured formats and relevant subagent folders. Missing exports must be disclosed rather than reconstructed.
4. Review staged copies. Remove or redact credentials, tokens, cookies, passwords, private keys, real personal data and material you cannot share. Exclude `auth.json`, `config.toml`, `.env`, MCP/settings files, and unrelated sessions. Keep originals unchanged.
5. Create a fresh root `agent-trace.zip` from the reviewed staging folder, inspect its members and keep the previous archive until you intentionally replace it. Do not update an old ZIP in place because removed files can survive.

## Claude Code

### Where traces are stored

Claude Code stores session transcripts by project under:

- **macOS/Linux:** `~/.claude/projects/`
- **Windows:** `%USERPROFILE%\.claude\projects\`

Each project folder contains session files, commonly JSONL files named with a session ID. Find the folder corresponding to your challenge checkout and copy the session files you created for this challenge into `agent-trace/claude-code/`. The folder name may encode the project path, so check the session content and timestamps to identify the right files.

### Export a readable transcript

In each Claude Code session, run:

```text
/export
```

Save the exported transcript in `agent-trace/claude-code/`. `/export` produces a readable conversation export; include the original session JSONL files as well when available because they preserve the structured trace.

If you used Claude in the Claude web app or desktop chat rather than Claude Code, that is a different product history: use **Settings → Privacy → Export data** and follow the download instructions. Include only the relevant conversation export.

## OpenAI Codex

### Where traces are stored

Codex CLI and local Codex app sessions commonly store structured rollout files under:

- **macOS/Linux:** `~/.codex/sessions/`
- **Windows:** `%USERPROFILE%\.codex\sessions\`

The files are organized into date folders and are typically named `rollout-*.jsonl`. If you set `CODEX_HOME`, look under `$CODEX_HOME/sessions/` instead. Copy the rollout JSONL files for the challenge sessions into `agent-trace/codex/`. You can use their timestamps and session IDs to identify them. Include a matching `session_index.jsonl` only if useful for mapping session IDs to titles; review it for unrelated information first.

Do **not** copy `auth.json`, `config.toml`, credential stores, or the whole `.codex` directory.

If you used Codex only in a hosted/cloud interface and there is no local rollout file, use the interface’s conversation export or share/download option if available. If no transcript download is available, submit the conversation transcript in the format the interface provides and note that it was a hosted session with no local trace file.

## Google Antigravity

Antigravity writes a `transcript.jsonl` for each conversation under that conversation’s `brain` folder. The transcript includes agent activity; the same folder can also contain artifacts and screenshots associated with the conversation. Preserve the full relevant conversation folder when you need its artifacts to understand the trace.

Typical locations:

- **Antigravity app:** `~/.gemini/antigravity/brain/<conversation-id>/`
- **Antigravity CLI:** `~/.gemini/antigravity-cli/brain/<conversation-id>/`
- **Antigravity IDE:** `~/.gemini/antigravity-ide/brain/<conversation-id>/`
- **Windows:** look under `%USERPROFILE%\.gemini\antigravity\brain\`, `%USERPROFILE%\.gemini\antigravity-cli\brain\`, or `%USERPROFILE%\.gemini\antigravity-ide\brain\`, depending on the product used.

Within the relevant conversation folder, the transcript is at:

```text
.system_generated/logs/transcript.jsonl
```

Copy the complete `<conversation-id>` folder(s) for this challenge to `agent-trace/antigravity/`. Do not copy the entire `.gemini` directory: it may contain unrelated data. Antigravity CLI’s `last_conversations.json` is a session lookup cache, not the transcript itself.

## OpenCode

OpenCode stores session and message data in a local SQLite database. Its default application-data directory is:

- **macOS/Linux:** `~/.local/share/opencode/`
- **Windows:** `%USERPROFILE%\.local\share\opencode\`

The database is usually `opencode.db`. To find its active path (including custom XDG or `OPENCODE_DB` locations), run:

```sh
opencode db path
```

Prefer exporting each relevant session as JSON rather than copying the database. List sessions and export each challenge session:

```sh
opencode session list --format json
opencode session export <session-id> > <session-id>.json
```

To redact sensitive transcript and file data during export, add `--sanitize`:

```sh
opencode session export <session-id> --sanitize > <session-id>.json
```

Place the exported files in `agent-trace/opencode/`. If the CLI is unavailable, obtain an export through the supported interface or explain that the trace cannot yet be collected. Do not submit a raw database that contains unrelated sessions. Never include `auth.json`, which can contain provider credentials. The default OpenCode data folder also contains logs and snapshots; those are not substitutes for the session exports.

## Other Harnesses

If you used an agent harness or coding tool that is not listed above (for example, Aider, Goose, RooCode, Cline, Devin, Factory, or JetBrains Junie):

1. **Finish the relevant session** and let its logs flush; close the finished app/CLI when needed. A copy from an active session is only a snapshot. Do not terminate the active assistant automatically.
2. **Create a tool subfolder** inside `agent-trace/` named after the harness (for example, `agent-trace/cursor/`, `agent-trace/windsurf/`, `agent-trace/copilot/`, `agent-trace/aider/`, or `agent-trace/goose/`).
3. **Export and copy the session traces for this challenge:**
   - Use the tool’s built-in session, chat, or trajectory export feature (UI or CLI) to save a readable or structured export into `agent-trace/<harness-name>/`.
   - Copy the raw structured trace files for this challenge from the tool’s local storage directory (such as `.jsonl`, `.json`, `.db`, or chat history files) into `agent-trace/<harness-name>/`, preserving original file formats and any subagent folders. Include only the sessions from this challenge.
4. **Redact secrets and exclude credentials:** Remove or redact any API keys, tokens, passwords, cookies, private keys, or personal data. Do **not** include authentication files, settings, or credential stores (such as `auth.json`, `config.json`, `mcp.json`, `mcp_config.json`, or `.env`).
5. **Package and upload:** Follow the steps below to create `agent-trace.zip` and upload it with your challenge submission.

## Create The ZIP Manually

With `agent-trace/` reviewed inside the repository root, create a fresh archive in a temporary directory on macOS/Linux:

```sh
orchestrate_archive_dir="$(mktemp -d)"
zip -r "$orchestrate_archive_dir/agent-trace.zip" agent-trace
unzip -l "$orchestrate_archive_dir/agent-trace.zip"
```

Inspect only after ZIP creation succeeds. Move the reviewed ZIP to repository-root `agent-trace.zip` deliberately; keep any previous archive until you approve replacement. Remove the temporary directory when empty.

On Windows, run `Compress-Archive` on the reviewed `agent-trace/` staging folder using a new, unused destination ZIP filename, inspect it, then rename it to root `agent-trace.zip`. Avoid `-Force` until you intend to replace a previous result. Always exclude credentials from the staging copy first.

Confirm the archive contains the intended sessions and disclose any incomplete snapshots or unavailable history. Review is still necessary after automated redaction. Upload `agent-trace.zip` only in the enabled agent-trace phase; it does not replace `log.txt` or the required AI interview.
