---
source: "https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1873"
title: "CA1873: Avoid potentially expensive logging"
author: "gewarren"
date_published: "2026-11-13"
date_clipped: "2026-12-24"
category: ".NET Ecosystem"
source_type: "web"
---

# CA1873: Avoid potentially expensive logging

| Property | Value |
| --- | --- |
| **Rule ID** | CA1873 |
| **Title** | Avoid potentially expensive logging |
| **Category** | [Performance](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/performance-warnings) |
| **Fix is breaking or non-breaking** | Non-breaking |
| **Enabled by default in .NET 10** | As suggestion |
| **Enabled by default in .NET 11** | As suggestion |
| **Applicable languages** | C# and Visual Basic |

In the .NET 10 SDK, CA1873 is enabled as a suggestion with the default analysis level for .NET 10. If you set [`AnalysisLevel`](https://learn.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#analysislevel) to `8` or `9`, the default configuration for that level disables the rule.

## Cause

In many situations, logging is disabled or set to a log level that results in an unnecessary evaluation for logging arguments.

## Rule description

When logging methods are called, their arguments are evaluated regardless of whether the logging level is enabled. This can result in expensive operations being executed even when the log message won't be written. For better performance, guard expensive logging calls with a check to [IsEnabled](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger.isenabled) or use *source-generated logging* with the [LoggerMessageAttribute](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loggermessageattribute) attribute.

## How to fix violations

To fix a violation of this rule, use one of the following approaches:

- Guard the logging call with a check to [IsEnabled](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger.isenabled).
- Use source-generated logging with the [LoggerMessageAttribute](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loggermessageattribute) attribute.
- Ensure expensive operations aren't performed in logging arguments unless necessary.

## Example

The following code snippet shows violations of CA1873:

```csharp
class ViolationExample
{
    private readonly ILogger _logger;

    public ViolationExample(ILogger<ViolationExample> logger)
    {
        _logger = logger;
    }

    public void ProcessData(int[] data)
    {
        // Violation: expensive operation in logging argument.
        _logger.LogDebug($"Processing {string.Join(", ", data)} items");

        // Violation: object creation in logging argument.
        _logger.LogTrace("Data: {Data}", new { Count = data.Length, Items = data });
    }
}
```

```vb
Class ViolationExample
    Private ReadOnly _logger As ILogger

    Public Sub New(logger As ILogger(Of ViolationExample))
        _logger = logger
    End Sub

    Public Sub ProcessData(data As Integer())
        ' Violation: expensive operation in logging argument.
        _logger.LogDebug($"Processing {String.Join(", ", data)} items")

        ' Violation: object creation in logging argument.
        _logger.LogTrace("Data: {Data}", New With {.Count = data.Length, .Items = data})
    End Sub
End Class
```

The following code snippet fixes the violations by using source-generated logging:

```csharp
partial class FixExample
{
    private readonly ILogger _logger;

    public FixExample(ILogger<FixExample> logger)
    {
        _logger = logger;
    }

    public void ProcessData(int[] data)
    {
        // Fixed: use source-generated logging.
        // The data array is passed directly; no expensive operation executed unless log level is enabled.
        LogProcessingData(data);

        // Fixed: use source-generated logging.
        LogTraceData(data.Length, data);
    }

    [LoggerMessage(Level = LogLevel.Debug, Message = "Processing {Data} items")]
    private partial void LogProcessingData(int[] data);

    [LoggerMessage(Level = LogLevel.Trace, Message = "Data: Count={Count}, Items={Items}")]
    private partial void LogTraceData(int count, int[] items);
}
```

```vb
Partial Class FixExample
    Private ReadOnly _logger As ILogger

    Public Sub New(logger As ILogger(Of FixExample))
        _logger = logger
    End Sub

    Public Sub ProcessData(data As Integer())
        ' Fixed: use source-generated logging.
        ' The data array is passed directly; no expensive operation executed unless log level is enabled.
        LogProcessingData(data)

        ' Fixed: use source-generated logging.
        LogTraceData(data.Length, data)
    End Sub

    <LoggerMessage(Level:=LogLevel.Debug, Message:="Processing {Data} items")>
    Private Partial Sub LogProcessingData(data As Integer())
    End Sub

    <LoggerMessage(Level:=LogLevel.Trace, Message:="Data: Count={Count}, Items={Items}")>
    Private Partial Sub LogTraceData(count As Integer, items As Integer())
    End Sub
End Class
```

## When to suppress warnings

It's safe to suppress a warning from this rule if performance isn't a concern or if the logging arguments don't involve expensive operations.

## Suppress a warning

If you just want to suppress a single violation, add preprocessor directives to your source file to disable and then re-enable the rule.

```csharp
#pragma warning disable CA1873
// The code that's violating the rule is on this line.
#pragma warning restore CA1873
```

To disable the rule for a file, folder, or project, set its severity to `none` in the [configuration file](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files).

```ini
[*.{cs,vb}]
dotnet_diagnostic.CA1873.severity = none
```

For more information, see [How to suppress code analysis warnings](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/suppress-warnings).

## See also

- [Performance rules](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/performance-warnings)
- [High-performance logging in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/high-performance-logging)
- [Compile-time logging source generation](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/source-generation)
