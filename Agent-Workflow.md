# Agent Workflow

Agenthera works best when the agent first establishes the state of a project, then makes small changes against current source, and finally verifies the result.

## 1. Select a workspace

Choose a trusted project directory under **Settings → Workspace**. Treat the workspace as the agent's working context, not as an operating system security boundary. On Windows, approved commands can access paths outside it.

Do not use a filesystem root, home directory or private application data directory as the project workspace. Agenthera rejects several broad or protected workspace locations during command preflight.

## 2. Establish context before editing

Start with a read only request. For example:

> Identify the application entry point. Explain startup flow and the modules involved. Cite the files you inspected. Do not modify anything.

The agent can use `list_files`, `search_files` and `read_file` to find and inspect source. Ask it to distinguish confirmed behavior from assumptions and to identify the exact files relevant to the task.

## 3. Make focused edits

Agenthera's editing tools are designed around the current file revision:

- `read_file` retrieves source and revision information.
- `apply_anchored` replaces an exact contiguous block of complete lines using the latest revision.
- `write_file` creates a new file and missing parent directories; it is not the replacement tool for an existing file.

For existing source, ask the agent to reread the file before editing. The replacement text must match the current source exactly, including indentation and line endings. If the revision no longer matches, refresh the source rather than forcing a stale patch.

Edits produce a visible diff or live preview in the conversation. Inspect the actual changes, not just the agent's description. A reported write is evidence that the file tool completed; it is not evidence that the application works.

## 4. Verify the change

Ask for checks appropriate to the change. Common Rust checks include:

```bash
cargo fmt --all -- --check
cargo test
cargo check
```

For a UI change, run the application and inspect the rendered result. For HTML preview work, Agenthera's `screenshot` tool renders the page and reports layout and CSS checks. Inspect the pixels as well, including when the screenshot tool reports an error.

For a behavioral change, include a reproduction or regression test. Distinguish compilation, unit tests, runtime behavior and visual verification in the final report.

## 5. Review the final state

Before accepting the work, ask the agent to:

- Summarize the files changed and why.
- Report exact commands run and their exit status.
- Separate successful checks from checks not run.
- Identify limitations, assumptions and possible regressions.
- Review the final diff and ensure no unrelated files changed.

A useful closing request is:

> Show the final diff summary, list the checks you actually ran with their results, and identify anything still unverified. Do not claim success for checks that were not executed.

## Team mode

When enabled, Team mode can use three specialist roles:

- **Strategist:** owns the overall plan, resolves tradeoffs and coordinates specialist investigation.
- **Practicality:** evaluates feasibility, environment constraints and the smallest reliable implementation.
- **Critic:** independently checks requirements, evidence, risks and counterexamples.

Advisors provide bounded investigation and review. The lead agent remains responsible for execution and user visible actions. Team mode is most useful for consequential design decisions, unfamiliar integrations or independent verification. It adds inference work, so routine small edits usually do not need it.

## Context management

Agenthera estimates context usage and can compact older model context when needed. Compaction does not rewrite the visible transcript. It preserves a bounded checkpoint and recent interaction groups for subsequent model requests. A compacted summary is historical context, not proof that a file or command result is still current. Re-read relevant files before relying on old source details.
