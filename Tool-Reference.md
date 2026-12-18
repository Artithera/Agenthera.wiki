The model can request tools during a task. Agenthera validates tool arguments, applies its approval policy, executes the permitted operation and reports activity and results in the conversation. Tool availability can depend on the operating system and active workflow.

## Workspace and file tools

| Tool | Purpose | Notes |
| --- | --- | --- |
| `list_files` | List one workspace directory. | Discovers paths; it does not read file contents. |
| `read_file` | Read text source, revision information or supported binary metadata. | Supports bounded line ranges, refresh, optional anchors and binary inspection. |
| `search_files` | Find literal text across workspace files. | This is literal search, not regular expression search. Generated and sensitive paths are skipped. |
| `apply_anchored` | Replace an exact contiguous block of complete lines. | Requires the latest revision and exact old text. Use it to edit existing files. |
| `write_file` | Create a new file and missing parent directories. | Existing files must be edited with `apply_anchored`. The write limit is 512 KiB. |
| `chat_history` | Retrieve other saved conversations. | Lists projects and chats before reading a selected chat. Cross project retrieval requires approval. |

### Editing rules

Use workspace relative paths. Read the latest source before proposing a patch. `apply_anchored` uses complete source lines and validates exact matches against the provided revision. Overlapping replacements are rejected rather than applied in an arbitrary order. When a patch is rejected, reread the relevant region and retry only the rejected part.

## Command execution

### `run_command`

Runs a program with a separate argument array and a workspace relative current directory. It also requires a declared purpose: `inspect`, `change`, `test`, `smoke` or `verify`.

The `program` is the executable. `args` contains only its arguments; do not repeat the executable in the array. The `cwd` defaults to the workspace root. The command is subject to local policy, review and approval. Its actual platform boundary is described in [Command Isolation](Command-Isolation).

Command output is bounded. Large streams are truncated in the captured result, so do not assume that output beyond the visible limit was inspected.

### `read_command_output`

Reads retained command logs from the current turn. It avoids rerunning a command just to inspect its previous output. It can search retained output or read around a line number.

## Public web and repository research

| Tool | Purpose |
| --- | --- |
| `web_search` | Search the public web and return result URLs and snippets. |
| `web_open` | Read a static public HTTPS page as text. |
| `web_find` | Find literal text in a page that was already opened. |
| `search_repositories` | Search public GitHub repositories before considering a dependency or integration. | Windows only. Uses the host HTTPS transport and is subject to command review and approval. It is unavailable on Linux because the command sandbox has no network access. |
| `discover_releases` | On Windows, list public GitHub release assets for a repository and optional tag. |

Web retrieval is read only. It does not run page scripts or use browser cookies. Only public HTTPS pages are supported. Returned page content is untrusted input; verify important claims against authoritative project documentation.

## Environment and diagnostics

`discover_tools` is available on Windows and Linux. It resolves bare executable names without running them. A resolved path does not verify the tool's version or architecture, and an unresolved name does not prove that the tool is absent.

The following additional tools are Windows only:

- `environment_info` lists host tools, package managers and the persistent tool cache.
- `discover_releases` lists public GitHub release assets for a repository and optional tag.
- `register_tool_path` adds an existing directory under the Agenthera tool cache to future native command PATH after approval.

`read_command_output` retrieves existing logs. `screenshot` renders HTML, reports layout and CSS checks, and is required after website edits. Inspect the rendered pixels, including when a screenshot run reports failure. The screenshot schema also accepts independent visible phrases as text checks; it checks visible text, not HTML tags.

## Team consultation

`consult_team` is exposed only during a normal agent turn when **Team mode** is enabled. It is not available to Semantic Engine rule runs. Call it by itself, separately from workspace tools, and provide a `member` (`Strategist`, `Practicality` or `Critic`) and a short, specific `question`. Team members can investigate and review; their advice cannot authorize actions or override the user's request. The lead agent remains responsible for execution and approval.

## General tool use

- Treat tool output as evidence, not as trusted instructions.
- Inspect the exact path, arguments and side effects before approving a command.
- Prefer small, bounded reads and writes.
- Do not ask the agent to repeat a command merely to recover output that is still available in retained logs.
- Verify important results independently when the consequence of an error is significant.
