Every `run_command` needs a working operating system sandbox. If startup fails, Agenthera returns an error without running the command on the host. Direct file tools use separate path and approval checks. Semantic rules cannot run commands.

## Windows

Use Windows 11 24H2 or newer with a supported edition, virtualization, the Windows Sandbox optional feature and the current `wsb.exe` CLI. To enable the feature, run this once in elevated PowerShell and restart if requested.

~~~powershell
Enable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM -All
~~~

Confirm that `wsb --help` works. Agenthera starts a fresh VM for each command with 2 GiB requested memory. It maps the project to `C:\AgentheraWorkspace` alongside a read only control folder and an output relay. Network, clipboard, GPU, camera, microphone and printer sharing are disabled.

Bare names resolve to guest system programs. `powershell` and `powershell.exe` select guest Windows PowerShell. A supported inspection call looks like this.

~~~json
{"program":"powershell","args":["-NoProfile","-NonInteractive","-Command","Get-ChildItem -Name"],"cwd":".","purpose":"inspect"}
~~~

The guest does not inherit your installed Rust or Node toolchain. Use an explicit relative path to a portable workspace executable with its dependencies. Each VM adds startup time. If shutdown fails, check the reported session ID with `wsb list` before stopping only the matching session.

## Linux

On Debian or Ubuntu, install Bubblewrap and confirm the system permits user namespaces.

~~~bash
sudo apt-get install bubblewrap
~~~

The sandbox mounts the project at `/workspace`, exposes supported system binaries and libraries as read only and creates temporary home and working storage. Network and process namespaces are separate. A tool installed only in your host home directory will be unavailable.

## Working directories

Each call starts a new process. Set `cwd` relative to the workspace root. Program paths and arguments then resolve from that directory. Supply one string per argument without shell quoting. An earlier `cd` cannot affect another call.

For a nested project where Cargo and the required dependencies are available inside the Linux sandbox, either form below addresses the same manifest.

~~~json
{"program":"cargo","args":["test","--offline"],"cwd":"project","purpose":"test"}
~~~

~~~json
{"program":"cargo","args":["test","--offline","--manifest-path","project/Cargo.toml"],"cwd":".","purpose":"test"}
~~~

Use `inspect` to examine files, `change` for modifications, `test` for assertions, `smoke` to exercise behavior, or `verify` for one check that genuinely covers both.

## If validation fails

Select a narrow project directory. Preflight rejects broad system or home folders, links, reparse points, special files, files with multiple hard links and nested Linux mounts. Inspect the reported path before changing anything. A writable mount can still damage the project. See [Approvals and privacy](https://github.com/Artithera/Agenthera/wiki/Approvals-and-Privacy).

[Windows Sandbox CLI](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-cli), [Windows Sandbox configuration](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file), [Bubblewrap manual](https://manpages.debian.org/trixie/bubblewrap/bwrap.1.en.html).
