Build the desktop app once. For local inference, install llama.cpp and download a GGUF model separately. If you already have a compatible server, skip the runtime steps and use [External server](https://github.com/Artithera/Agenthera/wiki/Models-and-Inference#external-server).

## Prepare the source

Install Git and the current [stable Rust toolchain](https://rustup.rs/). Run the commands below in a terminal. Keep the remaining commands in the repository root.

~~~bash
git clone https://github.com/Artithera/Agenthera.git
cd Agenthera
rustup update stable
~~~

## Windows

The runtime installer supports Windows x64. For a CPU installation, run this in PowerShell.

~~~powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend cpu
~~~

For a compatible NVIDIA GPU, use the CUDA 12.4 package instead.

~~~powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend cuda
~~~

The installer selects an upstream release, verifies the archive digests and installs the server and libraries in `runtime/`. It keeps an existing installation unless you request replacement.

~~~powershell
cargo build --release --locked
.\target\release\agenthera.exe
~~~

For CPU inference set **GPU layers** to `0` before loading. For command execution you also need [Windows Sandbox](https://github.com/Artithera/Agenthera/wiki/Command-Isolation#windows). You can test file tools without it.

## Linux

On Debian or Ubuntu install the native libraries used by the [build workflow](https://github.com/Artithera/Agenthera/blob/main/.github/workflows/ci.yml).

~~~bash
sudo apt-get update && sudo apt-get install -y libgl1-mesa-dev libx11-dev libxi-dev libxcursor-dev libxrandr-dev libxkbcommon-dev libwayland-dev
~~~

Extract a compatible [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases) into `runtime/`. Keep the libraries alongside `runtime/llama-server` and make sure it is executable.

~~~bash
cargo build --release --locked
./target/release/agenthera
~~~

Install [Bubblewrap](https://github.com/Artithera/Agenthera/wiki/Command-Isolation#linux) to run commands from chat.

## Where files go

| Location | Contents |
| --- | --- |
| `models/` | GGUF weights and any matching vision projector |
| `runtime/` | `llama-server.exe` on Windows or `llama-server` on Linux, plus its libraries |
| `target/release/` | The compiled desktop app |
| `.agenthera-root` | Marker that lets a Cargo build locate the repository root |
| `.agenthera/` in the selected project | [Project memory](https://github.com/Artithera/Agenthera/wiki/Memory-and-History) and [semantic rules](https://github.com/Artithera/Agenthera/wiki/Rule-Configuration) |

Agenthera looks for the marker above its executable. Without one, it resolves relative runtime and model paths from the executable directory. You can also select absolute paths in **Settings → Models**.

## Update the app

Save local work first. On Windows, `build.bat` checks Git and Cargo, pulls with `--ff-only` and builds without launching. For a manual update use the following commands. Stop if Git reports a conflict.

~~~bash
git pull --ff-only
cargo build --release --locked
~~~

Keep `target/` to reuse previous build artifacts. Updating the app leaves the model and runtime separate.

## Replace the Windows runtime

Unload the model first. Preview the selected release without downloading archives.

~~~powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend cuda -ResolveOnly
~~~

To replace the installed runtime and retain a backup, run the following.

~~~powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend cuda -Force
~~~

Use `-Backend cpu` for the CPU package. Supply `-Release` with a specific upstream tag to pin a build.

**Next** · [Load a model](https://github.com/Artithera/Agenthera/wiki/Models-and-Inference)
