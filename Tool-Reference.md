The model proposes a call and Agenthera validates the arguments, checks permissions and returns the actual result. Each model response uses one round. The default limit is 24 rounds.

| Tool | Purpose |
| --- | --- |
| `list_files` | Inspect entries in a workspace directory |
| `read_file` | Read complete UTF-8 lines with revision and hash anchors |
| `search_files` | Find matching source lines and their anchors |
| `apply_anchored` | Modify existing source using validated revision and line anchors |
| `write_file` | Create a new text file inside the workspace |
| `run_command` | Execute a program with separate arguments and optional workspace relative cwd |
| `screenshot` | Render workspace HTML, check text and inspect a viewport or a cropped region |

## Edit an existing file

1. Use `search_files` with a literal query. Set `path` to `.` for the root, or narrow by directory and extension. Search skips sensitive paths, links and common generated directories.
2. Request complete lines with `read_file`. Line numbers start at 1 and both endpoints are inclusive. Follow `Next line` to continue.
3. Copy the exact revision and `line:hash` anchors into `apply_anchored`. Declare `path`, `language`, `revision` and all `ranges` before `texts`. Each range has one replacement string at the same position in `texts`.
4. Check the reported result. Refresh anchors after a change. A stale revision requires a new read.

For example, the first two calls might use these arguments.

~~~json
{"path":".","query":"Add to cart","extension":"html","max_results":5}
~~~

~~~json
{"path":"index.html","language":"html","start_line":12,"end_line":24}
~~~

Use `replace` for inclusive ranges, an empty replacement to delete lines, or `insert_before` and `insert_after` for a single anchor. Keep ranges disjoint. A full rewrite uses one range. Edits are atomic by default. Reserve `allow_partial: true` for independent changes and retry only rejected ranges.

## Create a file

Use `write_file` for new text files. The tool creates missing parent directories after approval. If another process creates the destination first, creation fails and preserves that file. Inspect it before requesting an edit.

~~~json
{"path":"docs/example.md","language":"markdown","content":"# Example\n"}
~~~

File paths start at the workspace root. A command's `cwd` applies only to that command. See [Command isolation](https://github.com/Artithera/Agenthera/wiki/Command-Isolation) for argument examples and [Agent workflow](https://github.com/Artithera/Agenthera/wiki/Agent-Workflow#check-a-local-web-page) for screenshots.

## Limits

| Resource | Limit |
| --- | --- |
| Source accepted by `read_file` | 8 MiB of UTF8 text |
| Read page | 120 lines by default, up to 500, subject to the context budget of 512 to 32,768 bytes |
| Search | 512 bytes per query, 512 KiB per file, 12,000 entries and a 64 MiB scan budget |
| Search results | 40 by default, up to 100 within the response budget |
| New file or file being edited | 512 KiB |
| Anchored change | 32 ranges and 128 KiB of new text |
| Command capture | 32 KiB each for stdout and stderr |
| Model response | 32 MiB including stream envelopes |
| Tool calls per model request | 16 |

## Batching and retries

By default the agent emits one call per response. **Settings → Agent → Batch multiple tool calls per model response** permits independent file operations to overlap. The default is four workers, configurable from one to eight. Commands, unresolved paths and conflicting writes preserve ordering. Prompts for approval appear one at a time. The model receives results in call order.

A repeated read can reuse an earlier result only when the complete matching range remains in context and the live revision still matches. Commands always run afresh. Identical denials are remembered during the turn. Three consecutive tool rounds without new results stop the loop.

Incomplete arguments cannot execute. If a later call is interrupted, a complete preceding write can still pass through normal validation and approval. Review completed cards before retrying. Interrupted commands are never recovered from partial generation.
