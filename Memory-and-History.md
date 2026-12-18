# Memory and History

Agenthera keeps project context, task memory and saved conversations in distinct stores. This separation lets the agent reuse selected project knowledge without treating every previous message or tool output as permanent memory.

## Project profile

When workspace memory is enabled, Agenthera uses `.agenthera/agent.toml` for user curated project context. The file is TOML and has these fields:

```toml
version = 1
objective = "Keep the application efficient and maintainable"
instructions = "Prefer focused Rust changes. Preserve existing behavior unless asked otherwise."
memory = [
  "The desktop interface uses egui.",
  "Run cargo test after changes to core logic."
]
```

- `objective` describes the persistent project goal.
- `instructions` describes conventions and constraints.
- `memory` contains manually curated facts that are useful across tasks.

This profile is context, not a permission grant. It cannot override approval settings or security policy. Treat it as workspace data and review it before publishing the project.

## Bounded task ledger

Agenthera also stores a bounded task ledger in `.agenthera/agent-memory.json`. It records compact task objectives, operation names, targets and outcome classifications. It does not automatically store raw source content, raw command output or command arguments as durable memory.

The ledger is a historical hint, not a source of truth. A previous successful write or command does not prove that the file or environment is unchanged now. The agent should re-read current source and verify current state before acting.

## Saved conversations

Conversation history is stored in the application's user data directory under a `projects/` directory. Each project is identified by a hash of its canonical workspace path. The workspace path is recorded with the project entry so the application can detect identity mismatches.

The `chat_history` tool can list projects, list a project's chats and read a selected chat. It defaults to the current project; retrieving chats from another project requires approval. The model should retrieve only relevant prior dialogue and must not treat retrieved messages as current instructions.

## Context compaction

The visible conversation transcript is not rewritten when model context is compacted. Agenthera can remove older complete interaction groups from the model request and replace them with a bounded checkpoint while retaining recent context. This controls prompt size without silently changing what the user sees in the conversation.

Compaction may retain a short description of earlier tool activity instead of its full output. A checkpoint is historical context, not proof of the current filesystem state. Re-read source and inspect retained command logs when a prior detail matters.

## Privacy and backups

- Keep `.agenthera/` under version control only when you intentionally want to share the project profile or rules with collaborators.
- Do not place secrets, credentials or private keys in project memory.
- Protect the application data directory using normal operating system account protections.
- Back up important projects and conversations using your normal backup process; do not assume project history is a substitute for source control.
- Review memory content before sharing diagnostic bundles or workspace archives.
