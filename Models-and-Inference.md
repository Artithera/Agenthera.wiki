# Models and Inference

Agenthera communicates with models through an OpenAI compatible Chat Completions interface. It supports a managed `llama.cpp` runtime for local GGUF models and external compatible HTTP servers.

## Managed llama.cpp runtime

The managed runtime launches `llama-server` and exposes it locally to Agenthera. On Windows, use the repository's setup script to install a backend:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend auto
```

The setup script can detect NVIDIA, AMD and Intel adapters. Use **Settings → Models** to select the runtime executable, model directory and GGUF model, then load the model. Runtime logs are the authoritative place to confirm device discovery and startup errors.

The model must be a compatible GGUF model. Vision capable models may also require a matching `mmproj` projector file. Agenthera can discover a compatible projector automatically when supported, or use an explicitly configured projector.

## External OpenAI compatible server

You can use an existing local inference server instead of the managed runtime. Configure the endpoint and model in Agenthera's model settings, and disable managed runtime usage for that connection.

The endpoint must support the Chat Completions request and tool calling behavior Agenthera uses. A server that can generate ordinary text is not necessarily compatible with structured tool calls. Verify the server's API base URL, model identifier, authentication requirements and tool calling support.

The current external inference transport is HTTP, not HTTPS. Use a trusted local endpoint or trusted network and do not send confidential project data to an endpoint you do not control or trust. See [Approvals and Privacy](Approvals-and-Privacy).

## GPU and memory tuning

Inference settings expose several llama.cpp controls. Their usefulness depends on the model architecture and the backend:

| Setting | Purpose |
| --- | --- |
| GPU layers | Controls how much of the model is offloaded to accelerator memory. |
| Device selection | Selects runtime devices; an empty selection uses automatic device selection and `none` selects CPU only. |
| Context | Sets the model context capacity. Larger context consumes more memory. |
| Automatic fit | Lets the runtime choose a fit based on available memory and the configured margin. |
| Expert placement | Controls placement for mixture of experts models. |
| CPU KV | Places the key/value cache on the CPU when supported. |
| K/V cache type | Selects cache precision or quantization. Lower precision can reduce memory use but may affect compatibility or output quality. |
| Flash attention | Enables the backend's flash attention path when supported. |
| Micro batch and batch | Control prompt processing and batching. Values that are too large can increase memory pressure. |
| Prompt and generation threads | Tune CPU work for prompt evaluation and token generation. |
| MTP | Enables supported multi token prediction/speculative decoding behavior. |

Make one change at a time and compare the same model, prompt and workload. A setting that improves throughput may increase memory use or reduce compatibility. Check runtime logs after changing device, cache, projector or expert settings.

## Practical tuning sequence

1. Start with the runtime's automatic device selection.
2. Load the target model and confirm the selected device in logs.
3. Set a context size that fits available RAM and VRAM, leaving room for the operating system and desktop.
4. Increase GPU offload only while the model loads reliably and memory headroom remains.
5. If memory is constrained, test a smaller quantization, fewer GPU layers, CPU KV cache or a supported cache quantization.
6. Change batching and thread counts only after establishing a stable baseline.

For mixture of experts models, expert placement and expert cache settings can materially change the memory and performance profile. Do not copy settings between unrelated model architectures without testing.

## Streaming presentation

Agenthera exposes three chat streaming styles:

- **Standard:** ordinary streamed text.
- **Sequential:** displays token alternatives in sequence when the model provides suitable probability metadata.
- **Convergence:** presents candidate alternatives converging toward the selected token when suitable probability metadata is available.

Sequential and Convergence are presentation modes, not alternate decoding algorithms. They do not make the model generate faster or change the selected output. If compatible token probability metadata is unavailable or invalid, the experience falls back to standard streaming behavior.

## Inference metrics

When the server returns usable usage or timing data, Agenthera can display input and generated token counts, cached and evaluated prompt tokens, prompt evaluation time, time to first output, generation time and total request time. Some providers omit fields, so unavailable metrics are shown as unavailable rather than estimated as exact measurements.

## Troubleshooting model connections

See [Troubleshooting](Troubleshooting) for model loading, endpoint, context, tool calling and accelerator diagnostics.
