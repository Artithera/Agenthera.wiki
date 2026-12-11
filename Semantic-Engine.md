A semantic rule gives a file, folder or entire workspace a reusable task. The rule runs independently of your selected chat. Start with one manual run so you can inspect the scope and output before enabling automatic work.

## Try a source review

1. Load a model and open a project with a source folder.
2. In **Files**, right click the folder and choose **Semantic rules…**. To cover the project instead, open **Semantic → New workspace rule**.
3. Select **Understand** and set **Objective** to “List the public entry points in this folder and identify the files that call them. Cite the source for each claim.”
4. Choose **Manual**, leave **Allow staged edits** off, and select **Save rule**.
5. In **Semantic → Rules**, select **Run**. Review the source references and any omissions in **Semantic Activity**.

The activity panel shows the queue, live output, elapsed time, token estimates and bytes read. Chat and semantic work share one inference slot. Stop a running job or wait for it to finish before starting another model task.

## Choose an operation

| Operation | Purpose |
| --- | --- |
| Understand | Explain responsibilities, relationships and behavior |
| Improve | Identify improvements and propose focused changes |
| Optimize | Investigate performance and resource costs |
| Simplify | Reduce complexity while preserving behavior |
| Investigate | Trace causes, compare hypotheses and report evidence |
| Validate | Check source evidence against an objective |
| Transform | Propose the requested change without unrelated edits |

Each operation changes the model instructions. Permission to propose edits is a separate setting.

## Choose when to run

| Trigger | Behavior |
| --- | --- |
| Manual | Run only when explicitly requested |
| On change | Reevaluate after relevant file content or variable values change |
| Interval | Execute at a configured recurring interval |
| Change or interval | Combine both automatic trigger types |

For recurring reviews, edit the rule, choose a trigger and save it. Select **Enable triggers** after reviewing the configuration. Automatic triggers pause at startup and when rules change. They run only while Agenthera is open.

The first change scan establishes a baseline and can initialize missing variables. Modify a relevant file after that scan to test the trigger. Notifications and periodic checks compare content fingerprints. Change scans run at most once every 750 ms. An unresolved job prevents duplicate work for the same rule.

## Review proposed edits

Rules start with read access. Additional context paths expand what the rule can read. They never expand its edit scope. Hidden, sensitive, generated and redirected paths are excluded. Rules cannot run commands or create or delete files.

To request changes, enable **Allow staged edits** and choose an operation such as **Transform**. Compare the original and proposed content in **Semantic Activity**. **Approve and apply** checks that each original still matches, then applies replacements. Reject or rerun a stale proposal.

Agenthera journals each transaction and attempts rollback on failure. Individual file replacements are atomic. A group of files can require recovery after interruption. Inspect the saved contents before approving rollback. Conflicting external edits remain available for inspection.

**Next** · [Configure inheritance, variables and limits](https://github.com/Artithera/Agenthera/wiki/Rule-Configuration)
