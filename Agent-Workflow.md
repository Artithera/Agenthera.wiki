Use chat for a specific task and [semantic rules](https://github.com/Artithera/Agenthera/wiki/Semantic-Engine) for recurring work. Both share the same inference slot.

## Start with a small request

Select a trusted project in **Settings → Workspace**. Review [approval defaults](https://github.com/Artithera/Agenthera/wiki/Approvals-and-Privacy) and save settings. Open a new chat and ask a question you can verify.

> Find the entry point, read the function that initializes the app, and explain which settings it loads. Cite the files and leave the code unchanged.

Press **Enter** to send or **Shift + Enter** for another line. Watch the **Files** panel and expand a tool card to compare the reported answer with actual source lines. The initial inventory omits some hidden, generated and sensitive paths, so a missing entry alone cannot establish that a file is absent.

## Make a change

Give the agent a behavior to preserve and a way to check its work. For a local HTML project, try this request.

> In index.html, change the checkout button label to “Add to cart”. Keep its click handler intact. Verify the rendered text at a width of 390 pixels and report any horizontal overflow.

The agent can search for the label, read the current file and submit a targeted edit. The [tool reference](https://github.com/Artithera/Agenthera/wiki/Tool-Reference) explains the revision and line identifiers. Expand the activity to inspect the proposed arguments, review decision and actual result. A streamed preview alone does not mean the change reached disk.

## Check a local web page

Install Chrome, Edge or Chromium. Each preview needs approval. Only approve pages you trust. Scripts run in a fresh browser profile outside the command sandbox, and network restrictions are best effort. A temporary local server serves the page and supported assets. Pages that need a backend or remote resources may render incompletely.

The following `screenshot` call checks a mobile viewport and crops the preview.

```json
{
  "path": "index.html",
  "width": 390,
  "height": 844,
  "scroll_y": 320,
  "crop": { "x": 16, "y": 80, "width": 358, "height": 240 },
  "expect_text": "Add to cart"
}
```

Only `path` is required. The default viewport is 1280 × 800. The crop uses viewport pixels after scrolling. The case sensitive `expect_text` check searches rendered body text across the document, including content outside the crop. Inspect the layout measurements separately.

The chat keeps up to six recent previews until restart. Text models receive measurements. To send pixels, select the matching local vision projector or enable **Send screenshot images to this vision model** for an external provider. Only the latest image goes to the next request. Chat history and workspace memory exclude the pixels.

## Interpret the result

After an interactive change, the agent needs a successful test and a smoke check of the changed behavior. Each new change resets these checks. A successful nonblank browser render with the required assets covers the smoke check. A passing text assertion also counts as a test. A command marked `verify` can cover both when it actually exercises both.

Agenthera checks exit status and the declared purpose. Inspect the command to judge coverage. If the agent answers early, it receives a reminder. Missing checks then produce an incomplete verification report. Read only requests and semantic jobs have separate behavior.

## Follow progress

* Tool cards show arguments, line counts, output and status. Open a collapsed card to inspect earlier work. A `~` marks an estimate.
* Reasoning appears when the provider exposes it. Ordinary JSON responses arrive together. Streaming providers can update text and arguments incrementally.
* Expand directories in **Files** to browse the workspace. If a filesystem notification is missed, use **Settings → Workspace → Refresh workspace**.
* **Stop** requests cancellation. An active network read may wait until the inactivity timeout. Inspect completed actions before retrying.

**Related** · [Troubleshooting](https://github.com/Artithera/Agenthera/wiki/Troubleshooting) · [Memory and history](https://github.com/Artithera/Agenthera/wiki/Memory-and-History)
