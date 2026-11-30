---
source: "https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.runasync"
title: "Process.RunAsync Method (System.Diagnostics)"
author: "dotnet-bot"
date_published: "unknown"
date_clipped: "2026-11-30"
category: ".NET Ecosystem"
source_type: "web"
date_updated: "2026-10-16"
canonical_url: "https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.runasync?view=net-11.0"
retrieved_url: "https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.runasync?view=net-11.0"
---

# Process.RunAsync Method (System.Diagnostics)

Source: https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.runasync

## Definition

Namespace:
:   [System.Diagnostics](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-11.0)

Assemblies:
:   netstandard.dll, System.Diagnostics.Process.dll

Important

Some information relates to prerelease product that may be substantially modified before it’s released. Microsoft makes no warranties, express or implied, with respect to the information provided here.

## Overloads

| Name | Description |
| --- | --- |
| [RunAsync(ProcessStartInfo, CancellationToken)](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.runasync?view=net-11.0#system-diagnostics-process-runasync(system-diagnostics-processstartinfo-system-threading-cancellationtoken)) | Asynchronously starts the process described by `startInfo`, waits for it to exit, and returns its exit status. |
| [RunAsync(String, IEnumerable<String>, Boolean, CancellationToken)](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.runasync?view=net-11.0#system-diagnostics-process-runasync(system-string-system-collections-generic-ienumerable((system-string))-system-boolean-system-threading-cancellationtoken)) | Asynchronously starts a process with the specified file name and optional arguments, waits for it to exit, and returns its exit status. |

## RunAsync(ProcessStartInfo, CancellationToken)

Source:
:   [Process.Scenarios.cs](https://github.com/dotnet/dotnet/blob/297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f/src/runtime/src/libraries/System.Diagnostics.Process/src/System/Diagnostics/Process.Scenarios.cs#L170C13-L177C10)

Asynchronously starts the process described by `startInfo`, waits for it to exit, and returns its exit status.

```
[System.Runtime.Versioning.SupportedOSPlatform("maccatalyst")]
[System.Runtime.Versioning.UnsupportedOSPlatform("ios")]
[System.Runtime.Versioning.UnsupportedOSPlatform("tvos")]
public static System.Threading.Tasks.Task<System.Diagnostics.ProcessExitStatus> RunAsync(System.Diagnostics.ProcessStartInfo startInfo, System.Threading.CancellationToken cancellationToken = default);
```

```
[<System.Runtime.Versioning.SupportedOSPlatform("maccatalyst")>]
[<System.Runtime.Versioning.UnsupportedOSPlatform("ios")>]
[<System.Runtime.Versioning.UnsupportedOSPlatform("tvos")>]
static member RunAsync : System.Diagnostics.ProcessStartInfo * System.Threading.CancellationToken -> System.Threading.Tasks.Task<System.Diagnostics.ProcessExitStatus>
```

```
Public Shared Function RunAsync (startInfo As ProcessStartInfo, Optional cancellationToken As CancellationToken = Nothing) As Task(Of ProcessExitStatus)
```

#### Parameters

startInfo
:   [ProcessStartInfo](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo?view=net-11.0)

The [ProcessStartInfo](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo?view=net-11.0) that contains the information used to start the process.

cancellationToken
:   [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken?view=net-11.0)

A token to cancel the asynchronous operation. If the token is canceled, the process is killed.

#### Returns

[Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1?view=net-11.0)<[ProcessExitStatus](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processexitstatus?view=net-11.0)>

A task that represents the asynchronous operation. The value of the task contains the exit status of the process. If the process is killed due to cancellation, [Canceled](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processexitstatus.canceled?view=net-11.0#system-diagnostics-processexitstatus-canceled) is `true`.

Attributes
:   [SupportedOSPlatformAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.versioning.supportedosplatformattribute?view=net-11.0 "System.Runtime.Versioning.SupportedOSPlatformAttribute")

    [UnsupportedOSPlatformAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.versioning.unsupportedosplatformattribute?view=net-11.0 "System.Runtime.Versioning.UnsupportedOSPlatformAttribute")

#### Exceptions

[ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-11.0)

`startInfo` is `null`.

[InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception?view=net-11.0)

[UseShellExecute](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.useshellexecute?view=net-11.0#system-diagnostics-processstartinfo-useshellexecute) is set to `true`.

-or-

[RedirectStandardInput](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.redirectstandardinput?view=net-11.0#system-diagnostics-processstartinfo-redirectstandardinput), [RedirectStandardOutput](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.redirectstandardoutput?view=net-11.0#system-diagnostics-processstartinfo-redirectstandardoutput), or [RedirectStandardError](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.redirectstandarderror?view=net-11.0#system-diagnostics-processstartinfo-redirectstandarderror) is set to `true`. Use the corresponding standard handle properties to supply handles instead.

### Applies to

## RunAsync(String, IEnumerable<String>, Boolean, CancellationToken)

Source:
:   [Process.Scenarios.cs](https://github.com/dotnet/dotnet/blob/297acf930fb0f5c07fd4e51d78e521b4ad2e5d1f/src/runtime/src/libraries/System.Diagnostics.Process/src/System/Diagnostics/Process.Scenarios.cs#L204C13-L212C10)

Asynchronously starts a process with the specified file name and optional arguments, waits for it to exit, and returns its exit status.

```
[System.Runtime.Versioning.SupportedOSPlatform("maccatalyst")]
[System.Runtime.Versioning.UnsupportedOSPlatform("ios")]
[System.Runtime.Versioning.UnsupportedOSPlatform("tvos")]
public static System.Threading.Tasks.Task<System.Diagnostics.ProcessExitStatus> RunAsync(string fileName, System.Collections.Generic.IEnumerable<string>? arguments = default, bool silent = false, System.Threading.CancellationToken cancellationToken = default);
```

```
[<System.Runtime.Versioning.SupportedOSPlatform("maccatalyst")>]
[<System.Runtime.Versioning.UnsupportedOSPlatform("ios")>]
[<System.Runtime.Versioning.UnsupportedOSPlatform("tvos")>]
static member RunAsync : string * seq<string> * bool * System.Threading.CancellationToken -> System.Threading.Tasks.Task<System.Diagnostics.ProcessExitStatus>
```

```
Public Shared Function RunAsync (fileName As String, Optional arguments As IEnumerable(Of String) = Nothing, Optional silent As Boolean = false, Optional cancellationToken As CancellationToken = Nothing) As Task(Of ProcessExitStatus)
```

#### Parameters

fileName
:   [String](https://learn.microsoft.com/en-us/dotnet/api/system.string?view=net-11.0)

The name of the executable to start.

arguments
:   [IEnumerable](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-11.0)<[String](https://learn.microsoft.com/en-us/dotnet/api/system.string?view=net-11.0)>

The command-line arguments to pass to the process. Pass `null` or an empty sequence to start the process without additional arguments.

silent
:   [Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean?view=net-11.0)

When `true`, redirects standard input, output, and error to the null device, ensuring the process produces no visible console output. When `false`, the process inherits standard handles from the parent.

cancellationToken
:   [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken?view=net-11.0)

A token to cancel the asynchronous operation. If the token is canceled, the process is killed.

#### Returns

[Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1?view=net-11.0)<[ProcessExitStatus](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processexitstatus?view=net-11.0)>

A task that represents the asynchronous operation. The value of the task contains the exit status of the process. If the process is killed due to cancellation, [Canceled](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processexitstatus.canceled?view=net-11.0#system-diagnostics-processexitstatus-canceled) is `true`.

Attributes
:   [SupportedOSPlatformAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.versioning.supportedosplatformattribute?view=net-11.0 "System.Runtime.Versioning.SupportedOSPlatformAttribute")

    [UnsupportedOSPlatformAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.versioning.unsupportedosplatformattribute?view=net-11.0 "System.Runtime.Versioning.UnsupportedOSPlatformAttribute")

#### Exceptions

[ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-11.0)

`fileName` is `null`.

[ArgumentException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentexception?view=net-11.0)

`fileName` is empty.

### Applies to
