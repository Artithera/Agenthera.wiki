Choose the smallest project folder that contains the files needed for your task. Open **Settings → Agent → Tool approval** before sending the first request.

## Choose a mode

| Mode | Settings | Result |
| --- | --- | --- |
| Workspace trust, the default | **Automatically approve workspace tools** on | Validated project writes and sandboxed commands proceed without a separate reviewer. Scripts and configuration can change. |
| Manual | Workspace approval off and **Auto Review** off | The app asks before each file write and command. |
| Auto Review | Workspace approval off and **Auto Review** on | Local rules and a separate model request assess commands. File edits have their own permission. |

Ordinary reads and directory listings run automatically after validation. Direct reads of recognized sensitive paths, including resolved targets, require confirmation. Filename checks cannot find every secret. Screenshots require approval in all modes. Semantic proposals have a separate **Approve and apply** step.

> [!WARNING]
> Commands can change or delete project files by default. Under **Command isolation**, clear **Allow commands to modify the selected workspace** for a read only command mount. This setting applies to commands. To review direct file edits as well, use manual mode.

## How Auto Review decides

A separate worker uses the loaded model and receives the executable, arguments, working directory, objective and local risk findings. It has no tools. This adds inference time and token usage. Expand the review card for its reasoning and verdict, then check the command card for the final decision.

| Permission in review mode | Default | Scope |
| --- | --- | --- |
| Ordinary workspace source edits | Off | Eligible file edits after local checks |
| Low risk CLI verdicts | On | Locally eligible commands with a matching reviewer acceptance |
| Trusted Rust project commands | Off | Recognized moderate risk operations such as `cargo test` |

Unknown or high risk commands, unavailable reviewers, invalid verdicts and disagreements require manual approval. Windows guest executable identity cannot be verified through host PATH, so Windows commands require confirmation when workspace trust is off. See [Command isolation](https://github.com/Artithera/Agenthera/wiki/Command-Isolation).

## What leaves the project

* **Managed model** · Agenthera starts llama.cpp on loopback with an ephemeral key. The generated key stays out of saved preferences.
* **External server** · The configured server receives prompts, selected files, tool results, review requests and any enabled vision inputs over HTTP. Use a trusted local service.
* **Browser preview** · Page scripts run outside the command sandbox. Approve only trusted pages.
* **Saved data** · [Chat history and memory](https://github.com/Artithera/Agenthera/wiki/Memory-and-History) can contain source or private objectives. Semantic state can contain whole proposed files. Review exports before sharing.

Report suspected vulnerabilities through the [security policy](https://github.com/Artithera/Agenthera/blob/main/SECURITY.md).
