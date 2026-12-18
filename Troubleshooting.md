# Troubleshooting

This page covers common runtime, model, tool and workspace failures. Start by identifying which layer failed: desktop build, runtime startup, model loading, inference request, tool execution or visual preview.

## Agenthera does not build

Run the checks from the repository root:

```bash
rustc --version
cargo --version
cargo check
```

Confirm that stable Rust is installed and that the platform's native desktop build dependencies are present. On Linux, check the X11/Wayland development libraries required by the desktop stack. Review the first compiler error rather than treating every subsequent diagnostic as an independent failure.

## Managed llama.cpp runtime not found

On Windows, rerun the runtime setup script from the repository root:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend auto
```

Check that `runtime/llama-server.exe` exists, or inspect the configured backend-specific executable path. In **Settings → Models**, confirm the runtime executable path and model path. If you installed a side by side backend, select that backend's executable rather than assuming it replaced the default one.

On Linux, Agenthera does not run the Windows setup script. Place a compatible `llama-server` build in `runtime/` and configure the executable path.

## Model will not load

- Confirm that the selected file is a valid GGUF model, not an archive or a projector file.
- Check that the model architecture and quantization are supported by the installed llama.cpp build.
- Confirm that the model path points to the actual file and that the current account can read it.
- If the model requires a vision projector, configure the matching `mmproj` file or check automatic projector discovery.
- Reduce context size or GPU offload if the runtime reports allocation failure.
- Inspect runtime logs for the first underlying error.

## External server connection fails

Check the API base URL, server port, model identifier and any required API key. Confirm that the server is listening and accepts the OpenAI compatible Chat Completions request format.

A connection that generates text but fails when Agenthera requests tools may indicate incomplete or incompatible tool calling support. Check server logs and test with a model/runtime combination known to support structured tool calls.

The current external transport uses HTTP. A remote endpoint should be used only across a network you trust.

## Tool calls are malformed or ignored

Tool calling depends on both the model's training/template and the inference server's implementation. A model can produce fluent prose while still being unreliable at emitting structured function calls.

Try a model with known tool calling support, confirm that the server advertises compatible tool handling, and simplify the task. Ask the agent to inspect one file or call one tool at a time. Do not interpret ordinary text that describes a tool action as evidence that the tool actually ran.

## Context errors or slow responses

- Lower the context capacity if the model cannot allocate the configured window.
- Avoid loading large files when a small line range or literal search will answer the question.
- Ask the agent to inspect only relevant folders and files.
- Start a new conversation for a distinct task when old context is no longer useful.
- Check prompt evaluation and cached prompt metrics separately from generation speed.

Context compaction changes the model request, not the visible transcript. When an older file detail matters, read the current file again.

## GPU errors or out of memory

- Confirm that the installed runtime supports the GPU architecture and driver.
- Check selected devices and runtime logs.
- Reduce GPU layers, context or batch size.
- Try CPU inference to distinguish a model problem from a GPU backend problem.
- Test an alternate supported backend such as Vulkan when compatible.
- Do not assume CUDA 13 supports older NVIDIA generations; the project setup notes CUDA 12.4 for Pascal generation hardware.

## Commands are disabled on Linux

Linux command execution requires Bubblewrap (`bwrap`) and compatible kernel support. Install Bubblewrap through the distribution's package manager. If the backend cannot be validated, Agenthera fails closed and leaves commands disabled.

Do not try to work around this by changing the command to run directly on the host. The missing isolation backend is a security prerequisite.

## A Windows command cannot find a tool

Use `environment_info` to inspect available tools and package managers, then `discover_tools` to resolve a program. Do not assume the GUI's process inherited a newly edited PATH. `register_tool_path` can add an existing directory under the Agenthera tool cache to future native command PATH after approval.

Remember that Windows commands execute natively as your current user. A missing tool is not a reason to run an untrusted installer or script without reviewing it.

## Browser preview or screenshot is wrong

Browser previews run outside the command sandbox. Check the actual rendered pixels, viewport size, browser console and CSS/layout diagnostics. The screenshot tool may report a failed check while still returning an image; inspect it. Visible text checks search for actual visible phrases, not HTML tags.

Grant screenshot permission only to trusted workspaces. When vision is enabled, screenshots may be sent to the configured inference model.

## Still stuck?

Open an issue with the Agenthera version or commit, operating system, reproduction steps, expected behavior, actual behavior and sanitized diagnostic output. Include the model, runtime and backend when inference is involved. Never publish credentials, private source files or unredacted logs containing secrets.

For suspected vulnerabilities, follow the [private security reporting process](https://github.com/Artithera/Agenthera/security) instead of opening a public issue.
