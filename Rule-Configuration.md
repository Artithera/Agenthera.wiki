# Rule Configuration

Semantic Engine rules are stored in `.agenthera/semantic.toml` as TOML. The file uses schema version `1` and contains a `rules` array. The UI is the recommended way to create and edit rules; this page documents the serialized structure for inspection and controlled manual editing.

## Example

```toml
version = 1

[[rules]]
id = "rust-maintainability"
scope = "src"
directory = true
enabled = true
inherit = true
operation = "improve"
objective = "Identify concrete maintainability problems in the Rust source."
behavior = "Prefer small changes. Preserve behavior. Cite the exact files and symbols supporting each finding."
trigger = "manual"
interval_seconds = 3600
propose_edits = false
watch = ["Cargo.toml"]
variable = ""
uses = []

[[rules]]
id = "crate-guidance"
scope = "src/lib.rs"
directory = false
enabled = true
inherit = true
operation = "understand"
objective = "Explain the public crate structure and its key invariants."
behavior = "Use source evidence. Do not propose changes."
trigger = "manual"
interval_seconds = 3600
propose_edits = false
watch = []
variable = "crate_overview"
uses = []
```

The second rule is a read only producer because `propose_edits` is false. A consumer can refer to its variable using `uses = ["crate_overview"]`.

## Top level fields

| Field | Type | Meaning |
| --- | --- | --- |
| `version` | integer | Must be `1`. |
| `rules` | array of tables | The configured rules, each declared with `[[rules]]`. |

At most 128 rules are accepted. Every rule requires a unique, nonempty `id`.

## Rule fields

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Unique identifier for the rule. |
| `scope` | string | Workspace relative file or directory path. Use forward slashes. |
| `directory` | boolean | `true` for a directory scope, `false` for a single file. |
| `enabled` | boolean | Whether the rule is active in the configuration. |
| `inherit` | boolean | Include enabled parent directory behavior when evaluating a nested rule. |
| `operation` | string | One of `understand`, `improve`, `optimize`, `simplify`, `investigate`, `validate` or `transform`. |
| `objective` | string | The rule's concrete goal. |
| `behavior` | string | Additional instructions for how to perform the operation. |
| `trigger` | string | `manual`, `change`, `interval` or `change_or_interval`. |
| `interval_seconds` | integer | Interval used by interval based triggers. Default is 3600 seconds. |
| `propose_edits` | boolean | Whether the rule may stage source edit proposals for review. |
| `watch` | array of strings | Additional workspace relative paths to monitor and include as rule inputs. |
| `variable` | string | Optional variable produced by this read only rule. |
| `uses` | array of strings | Variables produced by other rules that this rule depends on. |

Fields not explicitly set use the application's defaults. Keep the `version` field present so schema changes can be handled deliberately.

## Path restrictions

Paths must be workspace relative and use forward slashes. Absolute paths, parent traversal, drive syntax, symbolic links and redirected paths are rejected. Hidden, generated and sensitive locations are excluded, including `.git`, `.agenthera`, `target`, `node_modules`, `vendor`, `runtime`, `models`, credentials and key material.

Rules are bounded: objective and behavior strings have size limits, watch and uses lists are limited, scanned files are capped, and oversized files or scopes are rejected. Narrow a rule's scope when it exceeds these limits.

## Variable validation

- Variable names must contain only ASCII letters, digits and underscores.
- Variable names must be unique.
- Only read only rules may produce variables. A rule with `propose_edits = true` cannot publish one.
- Every name in `uses` must be provided by a configured rule.
- Dependency cycles are rejected.

## Applying manual edits

After editing `semantic.toml` directly, reload the rules in the application and review them. Reloading pauses automatic triggers. Do not hand edit `semantic-state.json`; it is application managed state and is not the rule configuration file.
