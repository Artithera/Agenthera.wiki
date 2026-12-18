# Development

Agenthera is a native Rust application. The repository is organized around a desktop UI, model runtime, agent orchestration, workspace tools, review policy, conversation persistence and Semantic Engine.

## Clone and build

```bash
git clone https://github.com/Artithera/Agenthera.git
cd Agenthera
rustup update stable
cargo build --release --locked
```

For local iteration, `cargo run` is sufficient after dependencies and the runtime are available. Model inference requires a compatible managed or external server; compiling the desktop application does not start or validate inference by itself.

## Verification

Run the relevant checks before submitting a change:

```bash
cargo fmt --all -- --check
cargo test
cargo check
cargo clippy --all-targets
```

Use focused tests for regressions. For UI changes, launch the application and inspect the actual rendered result. For inference changes, record the model, server/runtime version, backend and device used. Do not describe a compile check as proof of working live inference or visual correctness.

The repository's CI workflow runs tests and compilation checks on Windows and Linux. CI results are useful evidence, but they do not replace platform-specific runtime and UI testing.

## Source map

| Area | Source |
| --- | --- |
| Agent orchestration and tool definitions | `src/agent.rs` |
| Specialist team mode | `src/agent/team.rs` |
| Context estimation and compaction | `src/context.rs` |
| Exact source replacement and diff assembly | `src/editing.rs` |
| Project profile and bounded task ledger | `src/agent_memory.rs` |
| Conversation persistence | `src/history.rs` |
| llama.cpp runtime and model configuration | `src/runtime.rs` and `src/runtime/` |
| Command preflight and platform execution | `src/sandbox.rs` |
| Command and file review policy | `src/review.rs` and `src/review_agent.rs` |
| Semantic Engine | `src/semantic.rs` |
| Streaming protocol and token metrics | `src/stream.rs` |
| Public web retrieval | `src/web_browse.rs` |
| Main interface and settings | `src/ui.rs` and `src/ui/` |

Treat model responses, repository files, web pages, command output and imported history as untrusted input. Preserve explicit approval boundaries and fail closed when the relevant execution backend is unavailable.

## Engineering expectations

- Prefer native Rust implementations and minimal dependencies.
- Keep UI rendering responsive; do not block the interface thread with inference or command execution.
- Preserve existing behavior unless the change is intentional and documented.
- Use bounded reads, writes, context and tool output.
- Make cancellation and error handling explicit.
- Reproduce bugs and add focused regression tests.
- Distinguish a successful file write from a successful test or working runtime.
- Document new dependencies, permissions, network access and significant resource costs.

## Pull requests

Keep each pull request focused on one coherent change. Include the problem, intended behavior, implementation summary, tests actually run, known limitations and compatibility implications. Add screenshots for meaningful interface changes. Do not include model weights, runtime binaries, local preferences, credentials, private logs or build artifacts.

Read [COLLABORATION.md](https://github.com/Artithera/Agenthera/blob/main/COLLABORATION.md) for contribution and licensing requirements. Report vulnerabilities privately through the [Security Policy](https://github.com/Artithera/Agenthera/security).
