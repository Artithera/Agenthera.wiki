Start with the failing activity card. Check **Settings → Runtime logs** for model startup errors and the **Logs** panel for the sequence of tool requests. Retry the smallest failing action after changing one setting.

## The model does not load

| Symptom | Check |
| --- | --- |
| Empty model list | Confirm the library path, put a GGUF file in it and select **Scan library**. |
| Server fails to start | Check the executable path and its adjacent libraries. Confirm you installed the right [runtime](https://github.com/Artithera/Agenthera/wiki/Installation). |
| Allocation or cache error | Reduce GPU layers or batch size, then context. Restore both caches to `f16` for compatibility. Try zero GPU layers to isolate GPU issues. |
| Installer cannot select a release | Preview candidates with `-ResolveOnly` and supply a compatible upstream tag with `-Release`. |
| External request rejected | Verify the HTTP base URL, model ID, context window and optional `AGENTHERA_API_KEY`. |

## The model describes a tool without running it

Use a model and template with native tool calling. Try “Use read_file to read README.md and quote the first heading” in a project that contains that file. Look for a completed tool card. If the server returns ordinary JSON, activity can arrive all at once. Disable batching while diagnosing malformed calls.

## A task stops before completion

* **Context error** · Shorten the objective and persistent instructions, request a narrower line range or increase the model context when memory permits. Match an external server's actual capacity.
* **Interrupted generation** · Inspect completed cards before retrying. Request smaller edits. Raise the inactivity timeout only if a healthy model pauses for longer than the configured interval.
* **Repeated results** · After three rounds without new progress, provide new evidence such as a more precise path or a specific error.
* **Stale revision** · Read the current lines again. Refresh the anchors and retry only the rejected ranges.
* **Verification incomplete** · Inspect the checks after the most recent change. A new edit resets previous verification. See [Agent workflow](https://github.com/Artithera/Agenthera/wiki/Agent-Workflow#interpret-the-result).

## Commands or screenshots fail

Check [sandbox prerequisites](https://github.com/Artithera/Agenthera/wiki/Command-Isolation) first. A host executable can be missing inside the guest. Confirm the workspace is narrow enough for preflight, then check `cwd` and the executable path. If Auto Review asks for confirmation, inspect the risk assessment and [approval mode](https://github.com/Artithera/Agenthera/wiki/Approvals-and-Privacy).

For a screenshot, verify a supported browser is installed, the HTML is inside the workspace and its assets load locally. Check page errors separately from startup or image capture errors. A passing text assertion can refer to content outside the crop.

## Rules or history stop updating

* **Rule did not run** · Check model readiness, scope limits, unresolved jobs and **Enable triggers**. An initial scan normally establishes a baseline.
* **Proposal conflict** · Compare the current file with the proposed changes. Rerun the rule against current source.
* **History cannot save** · Check disk space, directory permissions and other running instances. Preserve the [data directory](https://github.com/Artithera/Agenthera/wiki/Memory-and-History#settings-and-conversations) before investigating corruption.

## Report a reproducible issue

Include the OS, app revision, provider, model, relevant settings, smallest reproduction and exact error. Inspect **Copy full chat** output for private data before attaching excerpts. Use [issues](https://github.com/Artithera/Agenthera/issues) for bugs and the [security policy](https://github.com/Artithera/Agenthera/blob/main/SECURITY.md) for vulnerabilities.
