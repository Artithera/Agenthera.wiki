# Semantic Engine

The Semantic Engine applies persistent, scoped instructions to selected workspace files and directories. A rule defines what the agent should do, which files belong to its scope, and when it should run. Evaluation is separate from applying changes: proposed edits can be staged for explicit review.

## Core concepts

Each rule has:

- **Scope:** a workspace relative file or directory.
- **Operation:** Understand, Improve, Optimize, Simplify, Investigate, Validate or Transform.
- **Objective and behavior:** the specific outcome and local guidance for the rule.
- **Trigger:** Manual, On change, Interval or Change or interval.
- **Inheritance:** whether enabled parent directory rules contribute behavior to a nested rule.
- **Watch paths:** additional paths whose changes can trigger or inform a rule.
- **Variable dependencies:** optional read only rules can publish a named variable for other rules to consume.
- **Edit proposals:** an explicit option to permit a rule to stage edits for review.

## Recommended workflow

1. Start with a narrow file or directory scope.
2. Write a concrete objective and behavior that can be evaluated against source evidence.
3. Keep the trigger Manual while tuning the rule.
4. Run the rule and inspect the resulting evidence.
5. Enable change or interval automation only after you understand its cost and output.
6. Enable edit proposals only when you intend to review staged changes.
7. Inspect each proposal and apply or reject it explicitly.

## Evaluation and staged edits

A rule evaluates a bounded snapshot of files in its scope and optional watch paths. The evaluation produces evidence and, when `propose_edits` is enabled, can produce a staged change proposal. The evaluation does not silently write proposed content to source files.

Applying a proposal revalidates the current source against the captured original content and the rule's current scope. If files changed since the proposal was prepared, the operation is rejected and the rule should be run again. This avoids applying stale edits over newer user changes.

## Inheritance

When `inherit = true`, an enabled parent directory rule can contribute its behavior to a nested rule. Inheritance is guidance composition, not permission inheritance. It does not widen the nested rule's filesystem scope or bypass approval.

## Variables and dependencies

A read only rule can publish a variable name. Other rules can list that name in `uses`. Variables must be unique, and dependency cycles or unknown names are rejected. A rule that proposes edits cannot publish a variable, keeping the dependency graph based on read only producers.

## Automatic triggers

- **Manual:** run only when explicitly requested.
- **Change:** run when relevant watched or scoped files change while automatic rules are armed.
- **Interval:** run on the configured interval.
- **Change or interval:** run for either condition.

Automatic triggers are paused when the engine starts. Review the rules and explicitly arm automatic triggers for the current application session. Saving or reloading rules pauses automation so you can review the updated configuration first.

## Scope limits and exclusions

The Semantic Engine is deliberately bounded. It works with UTF-8 source files, limits the number and size of files scanned, and rejects paths that are hidden, generated, redirected or sensitive. Directories such as `.git`, build output, runtime and model directories are not valid semantic scopes. Keep scopes narrow rather than trying to scan an entire large repository.

The rule configuration is stored in `.agenthera/semantic.toml`; persistent job and scan state is stored in `.agenthera/semantic-state.json`. See [Rule Configuration](Rule-Configuration) for the TOML structure.
