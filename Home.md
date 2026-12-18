# Agenthera Wiki

Agenthera is a native Rust desktop coding agent built around local language models. Point it at a project, connect a model, and ask it to inspect source, make focused edits, run checks, and report what happened. Tool activity and file changes remain visible in the conversation.

This wiki expands on the [README](https://github.com/Artithera/Agenthera#readme) with setup guides, workflow references, and operational details.

## Start here

1. [Install Agenthera](Installation), including the managed `llama.cpp` runtime.
2. [Configure a model](Models-and-Inference) or connect an OpenAI compatible server.
3. Follow the [agent workflow](Agent-Workflow) for a safe first task.
4. Read [Approvals and Privacy](Approvals-and-Privacy) and [Command Isolation](Command-Isolation) before enabling automation or approving commands.

## Guides

| Guide | Contents |
| --- | --- |
| [Installation](Installation) | Build prerequisites, runtime setup, Windows and Linux |
| [Models and Inference](Models-and-Inference) | GGUF models, external servers, GPU settings, context and streaming |
| [Agent Workflow](Agent-Workflow) | Project context, source inspection, edits, previews and verification |
| [Tool Reference](Tool-Reference) | File, command, web, GitHub and diagnostic tools |
| [Approvals and Privacy](Approvals-and-Privacy) | Permission controls, review gates and information sent to models |
| [Command Isolation](Command-Isolation) | Windows host execution, Linux Bubblewrap and platform boundaries |
| [Memory and History](Memory-and-History) | Project memory, saved conversations and context compaction |
| [Semantic Engine](Semantic-Engine) | Scoped rules, triggers, evaluation and staged edits |
| [Rule Configuration](Rule-Configuration) | `semantic.toml` schema and examples |
| [Troubleshooting](Troubleshooting) | Runtime, model, tool, performance and platform issues |
| [Development](Development) | Building, testing and contributing |

## Capabilities at a glance

- **Project aware editing:** revision aware source reads, exact targeted replacements and visible edit previews.
- **Local inference:** managed `llama.cpp` with GGUF models, or an external OpenAI compatible HTTP endpoint.
- **Agent tools:** file search and inspection, editing, command execution, public web research, repository discovery and diagnostics.
- **Team mode:** Strategist, Practicality and Critic provide bounded specialist investigation while the lead agent retains responsibility for actions.
- **Semantic Engine:** persistent file or directory rules, change and interval triggers, and optional staged edit proposals.
- **Observability:** visible tool activity, runtime logs, context usage, token counts and inference timing.

## Important security boundary

Agenthera is not a universal operating system sandbox. **On Windows, approved commands run natively as the current user without OS process isolation.** On Linux, commands run through an offline Bubblewrap sandbox when the required backend is available. Browser previews run outside the command sandbox. Read [Command Isolation](Command-Isolation) and the repository's [Security Policy](https://github.com/Artithera/Agenthera/blob/main/SECURITY.md) before enabling automatic approvals.

## Project links

- [Source repository](https://github.com/Artithera/Agenthera)
- [README and quick start](https://github.com/Artithera/Agenthera#readme)
- [Collaboration guide](https://github.com/Artithera/Agenthera/blob/main/COLLABORATION.md)
- [Security policy](https://github.com/Artithera/Agenthera/blob/main/SECURITY.md)
- [Report a vulnerability privately](https://github.com/Artithera/Agenthera/security)
