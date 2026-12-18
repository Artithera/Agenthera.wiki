# Command Isolation

Command execution has different security properties on Windows and Linux. These differences are intentional and must be understood before approving commands.

## Windows: native host execution

On Windows, approved commands run natively as the current Windows user. They are **not** run inside Windows Sandbox, a container or another operating system isolation boundary.

A command can potentially access:

- Files and directories outside the selected workspace.
- User profile data and credentials readable by the current account.
- Installed development tools and package managers.
- The network and other resources available to the user.

Workspace relative `cwd` and path validation help the agent operate predictably, but they do not restrict the permissions of a native process. A command such as a shell, script interpreter, project build or package manager can execute arbitrary code. Treat approval as permission to run that code with your user privileges.

If you need file editing without native command execution, disable native command execution in **Settings → Agent**. Use a separately managed VM or operating system sandbox when stronger command containment is required.

## Linux: Bubblewrap

On Linux, commands run through Bubblewrap (`bwrap`) with isolated user, process, network, IPC and UTS namespaces. The sandbox:

- Disables network access.
- Drops Linux capabilities and clears the child environment.
- Exposes standard system directories read only.
- Maps the selected workspace to `/workspace` as read only or read/write according to the configured workspace write policy.
- Uses a temporary sandbox home and temporary directory.
- Requires Bubblewrap and compatible host kernel support.

If Bubblewrap is missing or a supported backend cannot be created, commands are disabled. Agenthera does not silently fall back to direct host command execution on Linux.

Before launch, Agenthera performs workspace preflight checks. It rejects broad or protected roots, redirected paths, symbolic links, special files, multiply linked files and nested Linux mounts. These checks reduce risk but are not a defense against a concurrent hostile process that replaces files after validation.

The sandbox exposes a limited set of host system programs and libraries read only. A project executable can be run from the workspace. An external tool must be located in an exposed system tool directory; arbitrary host paths, user caches and unexposed tools are not automatically available.

## Unsupported platforms

On platforms without a supported command backend, command execution is disabled. File and other non-command tools may still be available, subject to their own policies.

## CLI Auto Review is not isolation

The independent reviewer assesses command intent and risk. It does not constrain what a process can do after it starts. A mistaken Accept verdict does not reduce the operating system permissions of the process.

See [Approvals and Privacy](Approvals-and-Privacy) for the approval settings and [SECURITY.md](https://github.com/Artithera/Agenthera/blob/main/SECURITY.md) for the full security model.

## Recommended operating practice

- Do not use elevated administrator or root privileges for routine agent work.
- Use only workspaces and dependencies you trust.
- Read the executable, resolved path, arguments and working directory before approval.
- Treat project build scripts and package manager hooks as executable code.
- Do not rely on the workspace path as a security boundary on Windows.
- Use a separate VM or OS level policy when hostile code must be contained.
