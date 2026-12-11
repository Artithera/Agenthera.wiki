Agenthera keeps project context in the workspace and chat history in your user profile. A new conversation can use project conventions without replaying the previous transcript.

## Project memory

**Settings → Workspace → Use persistent workspace objectives and memory** is on by default. The first interactive turn creates `.agenthera/agent.toml` if missing. Edit the file to change what later turns read.

~~~toml
version = 1
objective = "Improve reliability and reduce resource consumption."
instructions = "Prefer concise Rust. Preserve existing behavior and verify changes."
memory = ["The project uses a local llama.cpp model.", "Use regression tests for bug fixes."]
~~~

The separate `.agenthera/agent-memory.json` ledger records up to 12 recent tasks and 16 actions per task. It checkpoints after tool batches. A final response records that the turn finished, which does not establish that the task succeeded. The ledger omits raw file contents, command arguments and tool output. Objectives and names can still be private.

Keep the ledger and `agent-memory.lock` out of version control. Review any profile before sharing it. Workspace data cannot grant new permissions. Semantic rules use their own [configuration and state](https://github.com/Artithera/Agenthera/wiki/Rule-Configuration).

## When context fills up

The header shows estimated prompt usage and provider totals when available. Agenthera compacts near 95% utilization, or earlier to leave space for output, temporary instructions and screenshots.

Compaction preserves system policy and the current request. It replaces older groups of calls and results with short notes, sometimes shortening workspace metadata first. The latest complete result can use part of the output reserve. The transcript on disk stays intact.

If a source page drops out of context, ask for the relevant lines again. If the objective alone is too large, shorten it or increase the configured context. **Unlimited (-1)** cannot expand the model window.

## Settings and conversations

| Platform | Data directory |
| --- | --- |
| Windows | `%LOCALAPPDATA%\Agenthera\` |
| Linux | `$XDG_CONFIG_HOME/Agenthera/` or `~/.config/Agenthera/` |

**Save settings** updates `settings.json`. The `conversations/` directory contains a snapshot per chat and `index.json` for order and selection. A lock prevents competing writers. Conversations load at startup, so large archives can increase memory use.

The sidebar supports search, renaming, pinning, duplication and deletion. Autosave checkpoints streaming activity approximately every two seconds and flushes on normal exit. A crash can lose recent updates. On restart, inspect interrupted work before continuing. Earlier tool activity remains visible without automatically replaying its commands.

## Share diagnostics safely

**Copy full chat** exports structured JSON including collapsed activities, tool arguments, recorded output, reasoning, errors, reviews and timing. It excludes screenshot pixels and separate runtime logs. Redact private paths, source and secrets before sharing. Keep local snapshots private. Deleting a conversation does not securely erase old disk contents.
