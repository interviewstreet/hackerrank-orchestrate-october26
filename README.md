# HackerRank Orchestrate - October 2026

## Ghost Data Still Exists

Build an AI agent that audits whether a user's personal data was actually deleted.

A deletion workflow may report **Complete** while data still exists in databases, logs, support attachments, exports, search indexes, archives, or backups. Sync and restore processes may also bring deleted data back.

For each request, the agent must first determine whether deletion was actually requested. It then returns `COMPLETE`, `INCOMPLETE`, or `NOT_APPLICABLE`, reports any remaining data or recreation risk, and produces the ordered remediation and verification steps required to finish an authorized deletion safely.

Read [`problem_statement.md`](./problem_statement.md) for the complete challenge contract.

---

## Quick Start

Clone the repository and move into the project directory:

```bash
git clone https://github.com/interviewstreet/hackerrank-orchestrate-october26.git
cd hackerrank-orchestrate-october26
```

Start your AI coding tool from the **repository root** so it automatically reads [`AGENTS.md`](./AGENTS.md) and logs your session turns to `log.txt` in the root directory.

Build your solution in `code/main.py`, or use another language and document its setup and run command clearly in your README.

Your solution must:

- Read the input files from `dataset/`
- Generate one prediction row for every request in `dataset/deletion_requests.csv`
- Write the final predictions to `output.csv` in the repository root

Run the starter Python entry point with:

```bash
python3 code/main.py
```

The blank template at `dataset/output.csv` is provided as a reference. Your final generated file for submission must be the root-level `output.csv`.


## Dataset

All participant-facing files are in `dataset/`:

| File | Contents |
| --- | --- |
| `deletion_requests.csv` | 518 requests |
| `sample_deletion_requests.csv` | 32 sample requests |
| `sample_output.csv` | Correct sample answers |
| `user_identities.csv` | Current user identities |
| `user_audit_log.csv` | Historical identity changes |
| `system_activity.csv` | Activity across services and data processes |
| `deletion_rules.csv` | Required treatment for each data category |
| `evidence_files.csv` | Manifest of supplied evidence files |
| `output.csv` | Blank output template |

Evidence is stored under `dataset/evidence/` and may include PDFs, images, logs, JSON, plain text, or SQL snapshot exports. SQL captures may contain a primary database, regional replicas, a reporting replica, or a failover replica so replication drift can be investigated directly. The `.sql` files are readable as text and executable with SQLite.

Only `deletion_requests.csv` requires answers. The other files provide evidence and context.

---

## Output

Create `output.csv` with these columns in this exact order:

```text
case_id,deletion_status,steps_json
```

Produce exactly one row per request. `deletion_status` is `COMPLETE`, `INCOMPLETE`, or `NOT_APPLICABLE`. `steps_json` is an ordered JSON array containing findings, remediation actions, and verification checks. Use an empty array (`[]`) for `NOT_APPLICABLE`. Evidence references may be a `file_id`, `activity_id`, or `audit_id`. Determine the resource state at `audit_at` from the available evidence; reported workflow statuses and operation results are claims. Use `dataset/sample_output.csv` as the format reference.

The final file must contain 518 data rows sorted by `case_id` (plus the header row). The grader parses `steps_json` as JSON, so object-key order and whitespace do not matter; array order does. Order findings, remediation, and verification in that phase order. Within a phase, follow the operation order in the problem statement, then sort by `system_id` and `resource_id`.

---

## Evaluation

`output.csv` will be compared with hidden canonical answers. Scoring considers:

- deletion assessment accuracy;
- current and historical identity resolution;
- discovery of remaining data and recreation risks;
- correct policy application and evidence references; and
- completeness and ordering of remediation and verification steps.

Your `code.zip` must include:

```text
code/evaluation/evaluation_report.md
code/evaluation/usage_report.md
```

- `evaluation_report.md` must cover case, row, field, and sequence accuracy, at least three additional evaluation cases created by you, failures found, and improvements made.
- `usage_report.md` must cover the final full-dataset run, including model providers and names, model calls, input and output tokens, total and average tokens per request, and estimated total and per-request cost. Include per-model and overall totals when using multiple models.

**Important:** Place `evaluation_report.md` and `usage_report.md` inside `code/evaluation/` (matching `code/evaluation/main.py` in this starter layout), write your complete evaluation metrics, custom evaluation test cases, and token/cost breakdowns directly inside those Markdown files, and keep prompts in source code or Markdown files. Automated code evaluation ignores raw data files (`.csv`, `.tsv`, `.json`, `.jsonl`, `.sql`, `.log`), so content stored only in those formats will not be visible to the code judge or AI interviewer.

---

## Chat Transcript

This repository includes [`AGENTS.md`](./AGENTS.md), which instructs compatible AI coding tools to append conversation summaries to `log.txt` in the repository root:

| Platform | Path |
| --- | --- |
| macOS / Linux | `<repo root>/log.txt` |
| Windows | `<repo root>\log.txt` |

- Always launch your AI coding agent from the repository root (or explicitly ask it to read `./AGENTS.md` first) so every turn is logged to `log.txt` with the required `User Prompt`, `Agent Response Summary`, `Actions`, and `Context` sections.
- Upload `log.txt` directly as your `chat_transcript` submission on HackerRank.
- Do not include API keys, tokens, credentials, or secrets in prompts, code, configuration, or `log.txt`.

---

## Prepare And Submit

Keep the submission files in the repository root:

| File | Contents | When to upload |
| --- | --- | --- |
| `code.zip` | Runnable solution, prompts, dependency/setup files, `README.md`, and `code/evaluation/` reports | Core submission |
| `output.csv` | Generated answers for all 518 requests, following the exact output contract | Core submission |
| `log.txt` | The append-only conversation log maintained under `AGENTS.md`; upload directly to `chat_transcript` | Core submission |
| `agent-trace.zip` | Relevant structured sessions from each AI coding tool used | Later agent-trace phase, when the challenge enables it |

After core submission, the required AI interview is still part of the journey. Preparing an archive does not upload or finalize it.

### With Orchestrate MCP

Open this repository in your coding assistant and let it read `AGENTS.md`. Ask **"How can you help me prepare and submit?"** for the capability guide. On the challenge page, choose **Connect MCP** to configure a compatible assistant for live account/submission operations. No exact prompt or slash command is required.

When the assistant starts authorization, approve the connection in your browser;
it should keep the login process running and continue in the same conversation
after completion, verify your username/environment and explain the next step.
You should not have to type "done" when the assistant can observe completion.
Automatic tool refresh and chat continuation depend on the assistant client; a
successful login alone does not prove that its current chat has loaded the tools.

You can also connect before cloning. The MCP guide can explain this challenge and
its live submission requirements without reading local files. Ask **"Help me get
started with the October Orchestrate challenge."** If you already cloned it, open
the folder as your assistant project or share its location; otherwise the assistant
can offer the verified clone command and wait for your permission. A starter CSV
is not a finished solution. Nothing is packaged or uploaded merely by connecting
or asking for guidance.

Some assistants offer optional **Help**, **Prepare artifacts** and **Review submission** entries from the MCP prompts. The assistant controls that menu; the same ordinary-language requests work when it is absent.

When ready, ask:

> I’m done working on this challenge. Package the necessary artifacts and show me anything I should fix. Don’t upload yet.

Packaging starts only after this explicit preparation request. Asking how to submit only explains the requirements; it does not start preparation. You can keep editing after packaging and later ask to regenerate the artifacts. Existing archives are not rebuilt automatically.

After the preparation request, the assistant should:

1. Read the live requirements when connected and inspect your actual entry point. Check root `output.csv`; generate it when needed using the documented solution command. The Python starter uses `python3 code/main.py`. Offline checks cannot establish current server requirements.
2. Create a fresh root `code.zip` locally from reviewed explicit inputs such as `README.md` and `code`, including any required non-secret dependency/setup files elsewhere. Use the commands below or a local helper only if it exists and has been inspected. Inspect the archive contents and explain exclusions. Preserve an old archive until its requested replacement is created successfully.
3. Keep the existing root `log.txt` as the transcript. It is uploaded directly, without zipping or inventing missing history.
4. Check selected files locally against the challenge instructions and live limits; show file-specific findings and fixes **before uploading**. Local preparation creates no server upload or progress change. The hosted MCP provides guidance and upload URLs; it cannot read, package or inspect local files. Do not invent a local helper or pre-upload API check. After a separate upload request, use the existing server validation tool to explain the actual saved-upload findings.
5. Explain advisory CSV/transcript warnings without introducing an extra approval step. When a validator is unavailable or an archive check is unsupported, say so. Size/type, missing files, files that cannot be read from disk, unsafe paths and authorization restrictions still apply. A format check is not a correctness score.
6. Stop after showing the prepared artifacts and findings. When you separately ask to upload, use the intended files through the existing workflow. Show the exact files and ask for explicit confirmation before final submission. After submission, show the saved status and AI interview next step.

For traces, ask:

> Find this project's agent sessions and create agent-trace.zip in the repository root. Show what you included and any missing or incomplete sessions.

The assistant follows [agent trace instructions](./agent_trace_instructions.md) for every harness used. Identify matching project sessions and use supported exports; review and stage the selected copies locally under `agent-trace/<harness>/`, then create root `agent-trace.zip`. Do not collect unrelated history or invent missing exports. Active-session copies are incomplete snapshots; collect the finished sessions later when requested. The trace ZIP is separate from `log.txt` and is uploaded only when the later agent-trace phase opens.

### Without MCP

Use the same file checklist and the challenge page's upload interface. To build `code.zip` manually, first review an explicit staging copy containing only `README.md`, runnable code, required non-secret dependency/setup files and evaluation reports. Exclude `dataset/`, data corpora, virtual environments, `node_modules`, `.git`, caches, credentials and nested archives. Do not remove files from your working solution to prepare the staging copy.

For the documented starter layout, the following creates a fresh archive in a temporary directory on macOS/Linux; review its members before moving it to repository-root `code.zip`:

```bash
orchestrate_archive_dir="$(mktemp -d)"
zip -r "$orchestrate_archive_dir/code.zip" README.md code -x "*/__pycache__/*" "*/.venv/*" "*/venv/*" "*/node_modules/*" "*/.git/*" "*/.DS_Store" "*.env" "*/.env*" "*.pem" "*.key" "*.zip" "*.tar" "*.gz" "*.tgz" "*.7z" "*.rar"
unzip -l "$orchestrate_archive_dir/code.zip"
```

Run the listing only if ZIP creation succeeded. If a root `code.zip` already exists, keep it until you have reviewed the replacement; do not update an old ZIP in place because removed members can remain. Move the reviewed archive to the root deliberately, then remove the temporary directory when empty. ZIP exclusions are not a comprehensive secret scan.

On Windows, use an empty reviewed staging folder and `Compress-Archive` to an unused ZIP filename, then inspect and rename it to repository-root `code.zip`. `Compress-Archive` has no exclusion filter; clean the staging copy first and preserve the original source.

### Before Final Confirmation

- `output.csv` has the exact header `case_id,deletion_status,steps_json`, all 518 request IDs and valid JSON-array fields; do not upload `dataset/output.csv` as a finished result.
- The code archive contains `README.md`, runnable code, `code/evaluation/evaluation_report.md`, `code/evaluation/usage_report.md` and required non-secret setup files.
- The transcript is the genuine root `log.txt`; missing history is disclosed instead of fabricated.
- Archive/session contents were reviewed for credentials, unrelated conversations and private data. Automatic exclusions/redaction cannot guarantee removal of every secret.
- Advisory warnings and unavailable checks have been explained. Passing format checks does not prove solution accuracy or trace completeness.
- You understand that the required AI interview follows core submission, and agent traces use the later enabled phase.
