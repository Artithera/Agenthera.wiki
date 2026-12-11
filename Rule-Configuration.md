Rules live in `.agenthera/semantic.toml` in the selected project. You can edit them through [Semantic Activity](https://github.com/Artithera/Agenthera/wiki/Semantic-Engine) or maintain the TOML in version control. Review imported rules before enabling triggers.

## Example with a shared variable

This example assumes a `src/` folder. The workspace rule supplies coding conventions. A second rule summarizes the source into `architecture`. A third uses that value to check consistency after changes or once an hour.

Use the complete example in an empty configuration. If you already have rules, keep the existing `version` line and merge only the new `[[rules]]` entries with unique IDs.

~~~toml
version = 1

[[rules]]
id = "workspace-behavior"
scope = "."
directory = true
enabled = true
inherit = true
operation = "understand"
objective = "Understand the project architecture."
behavior = "Preserve existing behavior. Prefer simple, efficient Rust."
trigger = "manual"
propose_edits = false

[[rules]]
id = "architecture-summary"
scope = "src"
directory = true
enabled = true
inherit = true
operation = "understand"
objective = "Summarize module responsibilities and dependencies."
trigger = "change"
variable = "architecture"
propose_edits = false

[[rules]]
id = "source-validation"
scope = "src"
directory = true
enabled = true
inherit = true
operation = "validate"
objective = "Identify inconsistencies with the current architecture."
trigger = "change_or_interval"
interval_seconds = 3600
uses = ["architecture"]
propose_edits = false
~~~

Choose **Semantic → Reload TOML**. Run the summary rule first, inspect the variable and then run validation. Select **Enable triggers** when ready.

## Field guide

| Field | Meaning |
| --- | --- |
| `id` | Unique, nonempty rule identifier |
| `scope` and `directory` | Workspace relative path using forward slashes. Use `.` for the root and `false` for a single file. |
| `enabled` and `inherit` | Enable execution and inherit behavior from enabled ancestor folders in order from the root |
| `operation` and `objective` | Choose a task and describe the evidence or result you need |
| `behavior` | Persistent instructions. Inheritance leaves the child objective and permissions intact. |
| `trigger` | `manual`, `change`, `interval` or `change_or_interval` |
| `interval_seconds` | Delay for scheduled rules in seconds |
| `watch` | Array of up to 32 additional context paths with read access only |
| `variable` | Unique output name using ASCII letters, digits or underscores. The producer must leave `propose_edits` off. |
| `uses` | Array of up to 32 variable names. Every producer must exist and cycles are rejected. |
| `propose_edits` | Allows reviewable edits to existing files within scope |

## Resource limits

| Semantic resource | Limit |
| --- | ---: |
| Rules per workspace | 128 |
| Files per context scan | 512 |
| Total content hashing per scan | 16 MiB |
| Initial retrieved context | 24,000 bytes, with per file excerpts |
| Individual semantic source file | 64 KiB |
| Files per edit proposal | 16 |
| Retained jobs | 128, subject to unresolved jobs |
| Persistent state | 64 MiB |
| Interval | 60 to 31,536,000 seconds |

The objective and behavior fields each allow up to 8192 bytes. Narrow the scope if the initial context omits relevant source.

## Keep state private

`.agenthera/semantic-state.json` holds jobs, variables and potentially complete source snapshots. Keep this file and `.agenthera/semantic.lock` out of version control. The lock protects against simultaneous writers. After restart, review interrupted jobs and retry them explicitly.
