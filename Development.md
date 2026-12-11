Start with [Installation](https://github.com/Artithera/Agenthera/wiki/Installation) and the [collaboration guide](https://github.com/Artithera/Agenthera/blob/main/COLLABORATION.md). Use a current stable Rust toolchain and keep `Cargo.lock` in sync with dependency changes.

## Build and test

~~~bash
cargo check --locked
cargo test --locked
cargo clippy --locked --all-targets
cargo run --release --locked
~~~

The [CI workflow](https://github.com/Artithera/Agenthera/blob/main/.github/workflows/ci.yml) runs tests and checks the binary on Windows and Linux. Inspect [recent runs](https://github.com/Artithera/Agenthera/actions/workflows/ci.yml) for results.

The browser checks need a supported local browser. The second command below is for a Windows machine with the Sandbox feature and CLI. It launches an isolated guest using a temporary workspace.

~~~bash
cargo test --release --locked smoke -- --ignored --skip guest_powershell_smoke
cargo test --release --locked guest_powershell_smoke -- --ignored
~~~

Use `cargo build --release --locked --timings` to investigate build time. The release profile uses incremental compilation and parallel code generation. For a distribution build with thin LTO and one code generation unit, run `cargo build --profile dist --locked`. Output goes to `target/dist/`.

## How a turn runs

1. The UI selects the workspace and connects to the managed or external model.
2. The agent gathers a bounded inventory and relevant memory. Context accounting reserves space for generation.
3. The stream decoder assembles text and tool arguments. The agent checks paths, policy and dependencies before execution.
4. Approved tools return results in call order. A later model request uses the results to continue or report the outcome.
5. The UI displays events and saves conversation snapshots. Semantic jobs share inference but keep separate history and proposals.

## Source map

| File | Responsibility |
| --- | --- |
| [src/main.rs](https://github.com/Artithera/Agenthera/blob/main/src/main.rs) | Application entry point and native window |
| [src/ui.rs](https://github.com/Artithera/Agenthera/blob/main/src/ui.rs) | Conversation interface, settings, activity timeline and dialogs |
| [src/history.rs](https://github.com/Artithera/Agenthera/blob/main/src/history.rs) | Local conversation snapshots, index, autosave worker and storage locking |
| [src/composer.rs](https://github.com/Artithera/Agenthera/blob/main/src/composer.rs) | Source preserving live Markdown formatting |
| [src/workspace_tree.rs](https://github.com/Artithera/Agenthera/blob/main/src/workspace_tree.rs) | Lazy expandable workspace directory explorer |
| [src/agent.rs](https://github.com/Artithera/Agenthera/blob/main/src/agent.rs) | Agent loop, dependency aware tool execution, approvals and command execution |
| [src/semantic.rs](https://github.com/Artithera/Agenthera/blob/main/src/semantic.rs) | Persistent rules, context hashing, scheduling, variables, scoped proposals and transaction recovery |
| [src/stream.rs](https://github.com/Artithera/Agenthera/blob/main/src/stream.rs) | Incremental response decoding and tool call assembly |
| [src/runtime.rs](https://github.com/Artithera/Agenthera/blob/main/src/runtime.rs) | GGUF discovery, preferences and managed inference process |
| [src/review.rs](https://github.com/Artithera/Agenthera/blob/main/src/review.rs) | Deterministic permission and CLI risk policy |
| [src/review_agent.rs](https://github.com/Artithera/Agenthera/blob/main/src/review_agent.rs) | Independent LLM risk assessment and verdict validation |
| [src/ui/settings.rs](https://github.com/Artithera/Agenthera/blob/main/src/ui/settings.rs) | Provider, sampling, agent, workspace, logs, profile and about pages |
| [src/profile.rs](https://github.com/Artithera/Agenthera/blob/main/src/profile.rs) | User profile image handling |
| [src/context.rs](https://github.com/Artithera/Agenthera/blob/main/src/context.rs) | Prompt estimates and compaction |
| [src/agent_memory.rs](https://github.com/Artithera/Agenthera/blob/main/src/agent_memory.rs) | Project profile and task ledger |
| [src/source.rs](https://github.com/Artithera/Agenthera/blob/main/src/source.rs) · [src/editing.rs](https://github.com/Artithera/Agenthera/blob/main/src/editing.rs) | Search, line anchors, edit validation and patch assembly |
| [src/sandbox.rs](https://github.com/Artithera/Agenthera/blob/main/src/sandbox.rs) · [guest script](https://github.com/Artithera/Agenthera/blob/main/src/sandbox_guest.ps1) | Command isolation and output capture |
| [src/screenshot.rs](https://github.com/Artithera/Agenthera/blob/main/src/screenshot.rs) | Browser launch, page measurements, image capture and text checks |

## Distribution

Review the [license](https://github.com/Artithera/Agenthera/blob/main/LICENSE), [additional terms](https://github.com/Artithera/Agenthera/blob/main/LICENSE-TERMS.md), [attribution](https://github.com/Artithera/Agenthera/blob/main/NOTICE.md), [branding policy](https://github.com/Artithera/Agenthera/blob/main/BRANDING.md) and [font licenses](https://github.com/Artithera/Agenthera/blob/main/assets/fonts/README.md). Check the separate terms for llama.cpp and any model weights you distribute.
