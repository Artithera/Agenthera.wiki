Use **Settings → Models** to choose where inference runs. Both providers need a model and chat template that support native tool calls for file and command tasks.

## Local model

1. Put a GGUF model in `models/` or browse to your model library.
2. Select **Local · llama.cpp** and **Scan library**. Choose the model weights. If you use a vision model, choose its matching projector separately.
3. Set **GPU layers** to `0` for CPU use. For GPU use, start with a model that fits your available memory.
4. Choose **Load model** and wait for **Model ready**. Open **Runtime logs** if loading fails.
5. Choose a project under **Workspace** and select **Save settings**.

You can also select a model in the chat footer and send a task to load it on demand. **Unload / cancel** releases the managed server. Unload before changing load settings. Closing Agenthera stops its own server.

## External server

Select **External server** and enter the exact **Model ID** and HTTP base URL. The default is `http://127.0.0.1:1234/v1`. Agenthera appends `/chat/completions`. Match **Model context capacity** to the server window.

Set `AGENTHERA_API_KEY` in the environment before launching if required. Use a trusted local endpoint. This client supports HTTP only. Chat content, file results, review requests and any enabled image inputs go to that server. See [Approvals and privacy](https://github.com/Artithera/Agenthera/wiki/Approvals-and-Privacy).

## Tune performance

| Symptom | First adjustment | Tradeoff |
| --- | --- | --- |
| Loading exceeds GPU memory | Reduce GPU layers, then batch size | More CPU work or slower prompt processing |
| Long conversations exceed memory | Reduce context or choose smaller K and V caches | Less history or lower cache precision |
| Replies end before a tool finishes | Check remaining context and request a smaller edit | More rounds may be needed |
| Slow but continuous generation | Check generation rate and model size | A longer timeout only helps during inactivity |
| Extra round trips for small file operations | Enable batching under **Agent** for models that handle multiple calls | Independent file operations can overlap. Model generation stays sequential. |

Both caches default to `f16`. Compressed V caches automatically request flash attention. Return to `f16` if the runtime or hardware cannot load the selected combination.

## Defaults

| Parameter | Default |
| --- | ---: |
| Context tokens | 4096 |
| GPU layers | 99 |
| CPU threads | Half of available logical parallelism, minimum 1 |
| Batch size | 256 |
| Force flash attention | Off |
| Temperature | 0.2 |
| Top P | 0.95 |
| Top K | 40 |
| Min P | 0.05 |
| Repetition penalty | 1.05 |
| Maximum output tokens | 2048 |
| Maximum tool rounds | 24 |
| Parallel file tools | 4 (1 to 8) |
| Batch multiple tool calls per response | Off |
| Model inactivity timeout | 300 seconds of inactivity |
| Command timeout | 300 seconds (configurable, 10 to 3600 seconds) |

Under **Inference**, **Unlimited (-1)** removes the configured output cap. The remaining context still bounds each request. A model inactivity timeout applies to a stalled connection. A healthy stream can run longer.

Sampling uses a new random seed for each request, including retries and reviews. A fixed seed between `0` and `2147483647` can help compare prompts. Providers can ignore the seed, and results can vary with runtime and context. Managed mode also sends llama.cpp specific sampling options.

**Next** · [Run a first task](https://github.com/Artithera/Agenthera/wiki/Agent-Workflow)
