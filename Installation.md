# Installation

This page covers building Agenthera from source and preparing its inference runtime. Agenthera is a native Rust desktop application for Windows x64 and Linux.

## Requirements

- Git.
- Stable Rust installed through [rustup](https://rustup.rs/).
- A compatible desktop environment and graphics stack for the platform.
- A GGUF model and a compatible `llama.cpp` runtime, or an external OpenAI compatible model server.

The repository's [README](https://github.com/Artithera/Agenthera#readme) is the canonical quick start. Runtime binaries and model weights are distributed and licensed separately from Agenthera's source.

## Get the source

```bash
git clone https://github.com/Artithera/Agenthera.git
cd Agenthera
```

## Windows x64

Open PowerShell in the repository root. The setup script detects available NVIDIA, AMD and Intel adapters and installs the selected `llama.cpp` backend into the runtime directory.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend auto
cargo run --release --locked
```

To add a Vulkan runtime alongside the existing runtime:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./setup-runtime.ps1 -Backend vulkan -SideBySide
```

Backend compatibility depends on the GPU, driver and runtime build:

- CUDA 12.4 supports older NVIDIA GPUs, including Pascal generation hardware.
- CUDA 13 targets newer supported NVIDIA hardware.
- Vulkan can be used with compatible NVIDIA, AMD and Intel GPUs.
- ROCm and SYCL depend on supported hardware, drivers and operating system versions.
- CPU inference remains available when GPU acceleration is unsuitable.

Do not assume that a backend is supported merely because its installer completed. Check the runtime logs and verify that the server selected the intended device.

## Linux

Install stable Rust and the native development packages required by the desktop stack on your distribution. The application is built with the `eframe`/`egui` desktop stack and enables X11 and Wayland support. Package names vary by distribution, so use the platform's package manager and the current upstream `eframe` Linux build prerequisites.

The repository does not use the Windows PowerShell runtime installer on Linux. Place or extract a compatible `llama.cpp` build under the repository's `runtime/` directory, then launch:

```bash
cargo run --release --locked
```

Linux command execution requires Bubblewrap (`bwrap`). Install it using the system package manager. If Bubblewrap is unavailable, Agenthera disables command execution rather than silently running commands without the supported isolation backend.

You can skip the managed runtime and [connect an external model server](Models-and-Inference#external-openai-compatible-server).

## Build verification

For a release build:

```bash
cargo build --release --locked
```

For tests and a faster compile check:

```bash
cargo test
cargo check
```

A successful build proves that the code compiled for the current target. It does not prove that a model loads, that GPU acceleration is active, or that live inference and visual previews work correctly.

## Runtime and model directories

The application root contains the runtime and model directories used by the managed setup:

```text
Agenthera/
├── runtime/
│   └── llama-server[.exe]
├── models/
│   └── your-model.gguf
└── .agenthera-root
```

The exact backend executable path may differ when using a side by side backend. Configure the executable and model paths in **Settings → Models**. Paths may be absolute or relative to the application root.

## Updating

Update the source with Git, review the change, then rebuild. Keep the model files and the runtime that you have intentionally installed. When replacing runtime binaries, use a build compatible with your operating system, GPU architecture, driver and model features.
