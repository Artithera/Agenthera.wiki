# Approvals and Privacy

Agenthera's permission model separates workspace file tools, command execution, browser previews, public web retrieval and model inference. Approval in one area does not grant permission in another.

## Workspace tools

Workspace tools can inspect and modify source under the selected workspace. Their approval behavior is controlled in **Settings → Agent**. For manual review, disable automatic workspace tool approval.

File tool approval and command approval are separate. Disabling native command execution on Windows can leave file tools available.

## CLI Auto Review

CLI Auto Review asks an independent model to assess command intent and risk. It is an additional decision layer, not an operating system security boundary. It does not make an unsafe command safe, and it cannot prove that a command's full side effects are harmless.

The local policy and reviewer settings determine which commands may be eligible for automatic execution. By default, reviewer acceptance and local rules must both permit automatic execution. Enabling **Automatically run every command the reviewer accepts** makes local findings advisory, increasing the consequence of an incorrect or manipulated reviewer verdict. Ask, invalid responses and failed reviews require confirmation; Deny blocks execution.

Keep automatic acceptance disabled for unfamiliar workspaces and untrusted project code. Review the exact executable, arguments, working directory, resolved executable and risk explanation before approving a command.

## Information sent to inference

The configured inference endpoint receives the content needed to answer the request. Depending on the task, that can include:

- Conversation messages and the current task.
- Source files or excerpts read from the workspace.
- Tool results and command output included in model context.
- Review requests sent to the independent CLI reviewer.
- Screenshots when vision input is enabled and the user grants screenshot permission.

A local model server is generally the best choice when project material must remain on the machine. A local endpoint is not automatically secure if it is exposed to other machines or controlled by untrusted software.

External inference endpoints must be trusted. The current external inference transport uses HTTP rather than HTTPS. Do not send confidential source, credentials or private data through an untrusted network or endpoint.

## Persistent workspace data

Agenthera can create a `.agenthera/` directory inside a workspace. It contains user-authored project context and bounded memory, plus Semantic Engine configuration and state when that feature is used. Review this directory before sharing or committing a project. It is not a place to store secrets.

Saved conversation history is stored separately in the application's user data directory, organized by a hashed project identity. See [Memory and History](Memory-and-History).

## Browser previews

Interactive HTML previews run in a system browser with a temporary profile, outside the command sandbox. Browser script execution and network access do not inherit the command sandbox's isolation. Local web assets may be served through a temporary loopback server.

Screenshot permission can be granted for a workspace and may be persisted. Screenshots can contain source code, tokens, personal data or other private information. When vision input is enabled, the screenshot may be sent to the configured model. Grant permission only for trusted pages and inspect the screenshot before sharing it.

## Web research

Public web browsing uses read only HTTPS retrieval. It does not intentionally send workspace files, browser cookies or credentials to the visited site, but the requested URL and its query are sent to that website. Returned page content is untrusted and should not be treated as instructions.

## Practical safeguards

- Use a trusted inference endpoint and trusted model files.
- Run Agenthera as an ordinary user, not as administrator or root.
- Keep manual approval enabled while evaluating a new project.
- Avoid putting credentials, private keys or unrelated personal files inside the workspace.
- Inspect commands before approval, particularly shells, interpreters, scripts, package managers and build tools.
- Review `.agenthera/` before committing or sharing a workspace.
- Use operating system isolation beyond Agenthera when stronger containment is required.

For vulnerability reports, use the repository's [private security reporting process](https://github.com/Artithera/Agenthera/security), not a public issue.
