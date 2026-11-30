---
source: "https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0"
title: "Options pattern in ASP.NET Core"
author: "guardrex"
date_published: "unknown"
date_clipped: "2026-11-30"
category: ".NET Ecosystem"
source_type: "web"
date_updated: "2026-11-03"
---

# Options pattern in ASP.NET Core

Source: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0

Note

This isn't the latest version of this article. For the current release, see the [.NET 11 version of this article](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0&preserve-view=true).

Warning

This version of ASP.NET Core is no longer supported. For more information, see the [.NET and .NET Core Support Policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core). For the current release, see the [.NET 10 version of this article](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-10.0&preserve-view=true).

The options pattern uses classes to provide strongly typed access to groups of related settings. When [configuration settings](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-11.0) are isolated by scenario into separate classes, the app adheres to two important software engineering principles:

- [Encapsulation](https://learn.microsoft.com/en-us/dotnet/standard/modern-web-apps-azure-architecture/architectural-principles#encapsulation): Classes that depend on configuration settings depend only on the configuration settings that they use.
- [Separation of Concerns](https://learn.microsoft.com/en-us/dotnet/standard/modern-web-apps-azure-architecture/architectural-principles#separation-of-concerns): Settings for different parts of the app aren't dependent or coupled to one another.

Options also provide a mechanism to validate configuration data, which is described in the [Options validation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#options-validation) section.

This article provides information on the options pattern in ASP.NET Core. For information on using the options pattern in console apps, see [Options pattern in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/options).

The examples in this article rely on a general understanding of injecting services into classes. For more information, see [Dependency injection in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-11.0). Examples are based on [Blazor's Razor components](https://learn.microsoft.com/en-us/aspnet/core/blazor/?view=aspnetcore-11.0). To see Razor Pages examples, see the [7.0 version of this article](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-7.0&preserve-view=true). The examples in the .NET 8 or later versions of this article use [primary constructors](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/primary-constructors) ([Primary constructors (C# Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/instance-constructors#primary-constructors)) and [nullable reference types (NRTs) with .NET compiler null-state static analysis](https://learn.microsoft.com/en-us/aspnet/core/migration/50-to-60?view=aspnetcore-11.0#nullable-reference-types-nrts-and-net-compiler-null-state-static-analysis).

## How to use the options pattern

Consider the following JSON configuration data from an app settings file (for example, `appsettings.json`), which includes related data for an employee's name and title in an organization's position:

```
"Position": {
  "Name": "Joe Smith",
  "Title": "Editor"
}
```

The following `PositionOptions` options class:

- Is a [POCO](https://wikipedia.org/wiki/Plain_Old_CLR_Object), a simple .NET class with properties. An options class must not be an abstract class.
- Has public read-write properties that match corresponding entries in the configuration data.
- Does ***not*** have its field (`Position`) bound. The `Position` field is used to avoid hardcoding the string `"Position"` in the app when binding the class to a configuration provider.

`PositionOptions.cs`:

```
public class PositionOptions
{
    public const string Position = "Position";

    public string? Name { get; set; }
    public string? Title { get; set; }
}
```

The following example:

- Calls [ConfigurationBinder.Bind](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.bind) to bind the `PositionOptions` class to the `Position` section.
- Displays the `Position` configuration data.

`BasicOptions.razor`:

```
@page "/basic-options"
@inject IConfiguration Config

Name: @positionOptions?.Name<br>
Title: @positionOptions?.Title

@code {
    private PositionOptions? positionOptions;

    protected override void OnInitialized()
    {
        positionOptions = new PositionOptions();
        Config.GetSection(PositionOptions.Position).Bind(positionOptions);
    }
}
```

`BasicOptions.cshtml`:

```
@page
@model RazorPagesSample.Pages.BasicOptionsModel
@{
}
```

`BasicOptions.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

namespace RazorPagesSample.Pages;

public class BasicOptionsModel : PageModel
{
    private readonly IConfiguration _config;

    public BasicOptionsModel(IConfiguration config)
    {
        _config = config;
    }

    public ContentResult OnGet()
    {
        var positionOptions = new PositionOptions();
        _config.GetSection(PositionOptions.Position).Bind(positionOptions);

        return Content(
            $"Name: {positionOptions.Name}\n" +
            $"Title: {positionOptions.Title}");
    }
}
```

Output:

> Name: Joe Smith  
> Title: Editor

After the app has started, changes to the JSON configuration in the app settings file are read. To demonstrate the behavior, change one or both configuration values in the app settings file and reload the page without restarting the app.

[Bind](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.bind) allows an abstract class to be instantiated. Consider the following example that uses the abstract class `AbstractClassWithName`.

`NameTitleOptions.cs`:

```
public abstract class AbstractClassWithName
{
    public abstract string? Name { get; set; }
}

public class NameTitleOptions(int age) : AbstractClassWithName
{
    public const string NameTitle = "NameTitle";

    public override string? Name { get; set; }
    public string? Title { get; set; }
    public int Age { get; set; } = age;
}
```

JSON configuration:

```
"NameTitle": {
  "Name": "Sally Jones",
  "Title": "Writer"
}
```

The following example displays the `NameTitleOptions` configuration values.

`AbstractClassOptions.razor`:

```
@page "/abstract-class-options"
@inject IConfiguration Config

Name: @nameTitleOptions?.Name<br>
Title: @nameTitleOptions?.Title<br>
Age: @nameTitleOptions?.Age

@code {
    private NameTitleOptions? nameTitleOptions;

    protected override void OnInitialized()
    {
        nameTitleOptions = new NameTitleOptions(22);
        Config.GetSection(NameTitleOptions.NameTitle).Bind(nameTitleOptions);
    }
}
```

`AbstractClassOptions.cshtml`:

```
@page
@model RazorPagesSample.Pages.AbstractClassOptionsModel
@{
}
```

`AbstractClassOptions.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

namespace RazorPagesSample.Pages;

public class AbstractClassOptionsModel : PageModel
{
    private readonly IConfiguration _config;

    public AbstractClassOptionsModel(IConfiguration config)
    {
        _config = config;
    }

    public ContentResult OnGet()
    {
        var nameTitleOptions = new NameTitleOptions(22);
        _config.GetSection(NameTitleOptions.NameTitle).Bind(nameTitleOptions);

        return Content(
            $"Name: {nameTitleOptions.Name}\n" +
            $"Title: {nameTitleOptions.Title}\n" +
            $"Age: {nameTitleOptions.Age}");
    }
}
```

Output:

> Name: Sally Jones  
> Title: Writer  
> Age: 22

[ConfigurationBinder.Get](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.get) binds and returns the specified type. The following example shows how to use [Get](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.get) with the `PositionOptions` class.

`GetOptions.razor`:

```
@page "/get-options"
@inject IConfiguration Config

Name: @positionOptions?.Name<br>
Title: @positionOptions?.Title

@code {
    private PositionOptions? positionOptions;

    protected override void OnInitialized() =>
        positionOptions = Config.GetSection(PositionOptions.Position)
            .Get<PositionOptions>();
}
```

`GetOptions.cshtml`:

```
@page
@model RazorPagesSample.Pages.GetOptionsModel
@{
}
```

`GetOptions.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

namespace RazorPagesSample.Pages;

public class GetOptionsModel : PageModel
{
    private readonly IConfiguration _config;

    public GetOptionsModel(IConfiguration config)
    {
        _config = config;
    }

    public ContentResult OnGet()
    {
        var positionOptions = _config.GetSection(PositionOptions.Position)
            .Get<PositionOptions>();

        return Content(
            $"Name: {positionOptions?.Name}\n" +
            $"Title: {positionOptions?.Title}");
    }
}
```

Output:

> Name: Joe Smith  
> Title: Editor

After the app has started, changes to the JSON configuration in the app settings file are read. To demonstrate the behavior, change one or both configuration values in the app settings file and reload the page without restarting the app.

Summary of the differences between [ConfigurationBinder.Bind](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.bind) and [ConfigurationBinder.Get](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.get):

- [Get](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.get) is usually more convenient than using [Bind](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.bind) because [Get](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.get) creates and returns a new instance of the object, while [Bind](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.bind) populates properties of an existing object instance that's typically established by another line of code.
- [Bind](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.bind) allows the concretion of an abstract class, while [Get](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbinder.get) is only able to create a non-abstract instance of the options type.

## Bind options to the dependency injection service container

In the following example, `PositionOptions` is added to the service container with [Configure](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsconfigurationservicecollectionextensions.configure) and bound to configuration.

JSON configuration:

```
"Position": {
  "Name": "Joe Smith",
  "Title": "Editor"
}
```

`PositionOptions.cs`:

```
public class PositionOptions
{
    public const string Position = "Position";

    public string? Name { get; set; }
    public string? Title { get; set; }
}
```

Where services are registered for dependency injection in the app's `Program` file:

```
builder.Services.Configure<PositionOptions>(
    builder.Configuration.GetSection(PositionOptions.Position));
```

```
services.Configure<PositionOptions>(
    builder.Configuration.GetSection(PositionOptions.Position));
```

The following example reads the position options.

`DIOptions.razor`:

```
@page "/di-options"
@using Microsoft.Extensions.Options
@inject IOptions<PositionOptions> Options

Name: @Options.Value.Name<br>
Title: @Options.Value.Title
```

`DIOptions.cshtml`:

```
@page
@model RazorPagesSample.Pages.DIOptionsModel
@{
}
```

`DIOptions.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.Extensions.Options;

namespace RazorPagesSample.Pages;

public class DIOptionsModel : PageModel
{
    private readonly IOptions<PositionOptions> _options;

    public DIOptionsModel(IOptions<PositionOptions> options)
    {
        _options = options;
    }

    public ContentResult OnGet()
    {
        return Content(
            $"Name: {_options.Value.Name}\n" +
            $"Title: {_options.Value.Title}");
    }
}
```

Output:

> Name: Joe Smith  
> Title: Editor

For the preceding code, changes to the JSON configuration in the app settings file after the app has started are ***not*** read. To read changes after the app has started, use [`IOptionsSnapshot`](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#use-ioptionssnapshot-to-read-updated-data).

## Options interfaces

[IOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptions-1):

- Does ***not*** support:
  - Reading of configuration data after the app has started.
  - [Named options](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#specify-a-custom-key-name-for-a-configuration-property-using-configurationkeyname).
- Is registered as a [singleton service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#singleton) and can be injected into any [service lifetime](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes).

[IOptionsSnapshot<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionssnapshot-1):

- Covered later in this article in the [Use `IOptionsSnapshot` to read updated data](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#use-ioptionssnapshot-to-read-updated-data) section.
- Is useful in scenarios where options should be recomputed on every request.
- Is registered as a [scoped service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#scoped), so it can't be injected into a singleton service.
- Supports [named options](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#specify-a-custom-key-name-for-a-configuration-property-using-configurationkeyname).

[IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1):

- Covered later in this article in the [Use `IOptionsMonitor` to read updated data](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#use-ioptionsmonitor-to-read-updated-data) section.
- Is used to retrieve options and manage options notifications for `TOptions` instances.
- Is registered as a [singleton service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#singleton) and can be injected into any [service lifetime](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes).
- Supports:
  - Change notifications.
  - [Named options](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#specify-a-custom-key-name-for-a-configuration-property-using-configurationkeyname).
  - Reloadable configuration.
  - Selective options invalidation ([IOptionsMonitorCache<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitorcache-1)).

[Post-configuration scenarios](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#options-post-configuration) enable setting or changing options after all [IConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigureoptions-1) configuration occurs.

[IOptionsFactory<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsfactory-1) is responsible for creating new options instances. It has a single [Create](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsfactory-1.create) method. The default implementation takes all registered [IConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigureoptions-1) and [IPostConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ipostconfigureoptions-1) and runs all the configurations first, followed by the post-configuration. It distinguishes between [IConfigureNamedOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigurenamedoptions-1) and [IConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigureoptions-1) and only calls the appropriate interface.

## Use `IOptionsSnapshot` to read updated data

Using [IOptionsSnapshot<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionssnapshot-1):

- Options are computed once per request when accessed and cached for the lifetime of the request.
- May incur a significant performance penalty because it's a [scoped service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#scoped) and is recomputed per request. For more information, see [`IOptionsSnapshot` is very slow (`dotnet/runtime` #53793)](https://github.com/dotnet/runtime/issues/53793) and [Improve the performance of configuration binding (`dotnet/runtime` #36130)](https://github.com/dotnet/runtime/issues/36130).
- Changes to the configuration are read after the app starts when using configuration providers that support reading updated configuration values.

The difference between [`IOptionsMonitor`](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#use-ioptionsmonitor-to-read-updated-data) and [IOptionsSnapshot<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionssnapshot-1) is that:

- [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) is a [singleton service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#singleton) that retrieves current option values at any time, which is especially useful in singleton dependencies.
- [IOptionsSnapshot<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionssnapshot-1) is a [scoped service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#scoped) and provides a snapshot of the options at the time the `IOptionsSnapshot<T>` object is constructed. Options snapshots are designed for use with transient and scoped dependencies.

The ASP.NET Core runtime uses [OptionsCache<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionscache-1) to cache the options instance after it's created.

JSON configuration:

```
"Position": {
  "Name": "Joe Smith",
  "Title": "Editor"
}
```

`PositionOptions.cs`:

```
public class PositionOptions
{
    public const string Position = "Position";

    public string? Name { get; set; }
    public string? Title { get; set; }
}
```

The following example uses [IOptionsSnapshot<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionssnapshot-1).

`SnapshotOptions.razor`:

```
@page "/snapshot-options"
@using Microsoft.Extensions.Options
@inject IOptionsSnapshot<PositionOptions> Options

Name: @Options.Value.Name<br>
Title: @Options.Value.Title
```

`SnapshotOptions.cshtml`:

```
@page
@model RazorPagesSample.Pages.SnapshotOptionsModel
@{
}
```

`SnapshotOptions.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.Extensions.Options;

namespace RazorPagesSample.Pages;

public class SnapshotOptionsModel : PageModel
{
    private readonly IOptionsSnapshot<PositionOptions> _options;

    public SnapshotOptionsModel(IOptionsSnapshot<PositionOptions> options)
    {
        _options = options;
    }

    public ContentResult OnGet()
    {
        return Content(
            $"Name: {_options.Value.Name}\n" +
            $"Title: {_options.Value.Title}");
    }
}
```

Where services are registered for dependency injection, the following example registers a configuration instance which `PositionOptions` binds against:

```
builder.Services.Configure<PositionOptions>(
    builder.Configuration.GetSection(PositionOptions.Position));
```

```
services.Configure<PositionOptions>(
    builder.Configuration.GetSection(PositionOptions.Position));
```

Output:

> Name: Joe Smith  
> Title: Editor

After the app has started, changes to the JSON configuration in the app settings file are read. To demonstrate the behavior, change one or both configuration values in the app settings file and reload the page without restarting the app.

## Use `IOptionsMonitor` to read updated data

[IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) is used to retrieve options and manage options notifications for `TOptions` instances.

The difference between [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) and [`IOptionsSnapshot`](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#use-ioptionssnapshot-to-read-updated-data) is that:

- [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) is a [singleton service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#singleton) that retrieves current option values at any time, which is especially useful in singleton dependencies.
- [IOptionsSnapshot<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionssnapshot-1) is a [scoped service](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes#scoped) and provides a snapshot of the options at the time the `IOptionsSnapshot<T>` object is constructed. Options snapshots are designed for use with transient and scoped dependencies.

[IOptionsMonitorCache<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitorcache-1) is used by [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) to cache `TOptions` instances. [IOptionsMonitorCache<TOptions>.TryRemove](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitorcache-1.tryremove) invalidates options instances in the monitor so that the value is recomputed. Values can be manually introduced with [IOptionsMonitorCache<TOptions>.TryAdd](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitorcache-1.tryadd). The [Clear](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitorcache-1.clear) method is used when all named instances should be recreated on demand.

JSON configuration:

```
"Position": {
  "Name": "Joe Smith",
  "Title": "Editor"
}
```

`PositionOptions.cs`:

```
public class PositionOptions
{
    public const string Position = "Position";

    public string? Name { get; set; }
    public string? Title { get; set; }
}
```

Where services are registered for dependency injection, the following example registers a configuration instance which `PositionOptions` binds against:

```
builder.Services.Configure<PositionOptions>(
    builder.Configuration.GetSection(PositionOptions.Position));
```

```
services.Configure<PositionOptions>(
    builder.Configuration.GetSection(PositionOptions.Position));
```

The following example uses [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1).

`MonitorOptions.razor`:

```
@page "/monitor-options"
@using Microsoft.Extensions.Options
@inject IOptionsMonitor<PositionOptions> Options

Name: @Options.CurrentValue.Name<br>
Title: @Options.CurrentValue.Title
```

`MonitorOptions.cshtml`:

```
@page
@model RazorPagesSample.Pages.MonitorOptionsModel
@{
}
```

`MonitorOptions.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.Extensions.Options;

namespace RazorPagesSample.Pages;

public class MonitorOptionsModel : PageModel
{
    private readonly IOptionsMonitor<PositionOptions> _options;

    public MonitorOptionsModel(IOptionsMonitor<PositionOptions> options)
    {
        _options = options;
    }

    public ContentResult OnGet()
    {
        return Content(
            $"Name: {_options.CurrentValue.Name}\n" +
            $"Title: {_options.CurrentValue.Title}");
    }
}
```

Output:

> Name: Joe Smith  
> Title: Editor

After the app has started, changes to the JSON configuration in the app settings file are read. To demonstrate the behavior, change one or both configuration values in the app settings file and reload the page without restarting the app.

## Specify a custom key name for a configuration property using `ConfigurationKeyName`

By default, the property names of the options class are used as the key name in the configuration source. If the property name is `Title`, the key name in the configuration is `Title` as well.

When the names differentiate, you can use the [`[ConfigurationKeyName]` attribute](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationkeynameattribute) to specify the key name in the configuration source. Using this technique, you can map a property in the configuration to one in your code with a different name. This is useful when the property name in the configuration source isn't a valid C# identifier or when you want to use a different name in your code.

For example, consider the following options class.

`PositionKeyName.cs`:

```
public class PositionKeyName
{
    public const string Position = "PositionKeyName";

    [ConfigurationKeyName("PositionName")]
    public string? Name { get; set; }

    [ConfigurationKeyName("PositionTitle")]
    public string? Title { get; set; }
}
```

The `Name` and `Title` class properties are bound to the `PositionName` and `PositionTitle` from the following JSON configuration:

```
"PositionKeyName": {
  "PositionName": "Carlos Diego",
  "PositionTitle": "Director"
}
```

`PositionKeyNameOptions.razor`:

```
@page "/position-key-name-options"
@inject IConfiguration Config

Name: @positionOptions?.Name<br>
Title: @positionOptions?.Title

@code {
    private PositionKeyName? positionOptions;

    protected override void OnInitialized() =>
        positionOptions = Config.GetSection(PositionKeyName.Position)
            .Get<PositionKeyName>();
}
```

`PositionKeyName.cshtml`:

```
@page
@model RazorPagesSample.Pages.PositionKeyNameModel
@{
}
```

`PositionKeyName.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

namespace RazorPagesSample.Pages;

public class PositionKeyNameModel : PageModel
{
    private readonly IConfiguration _config;

    public PositionKeyNameModel(IConfiguration config)
    {
        _config = config;
    }

    public ContentResult OnGet()
    {
        var positionOptions = _config.GetSection(PositionKeyName.Position)
            .Get<PositionKeyName>();

        return Content(
            $"Name: {positionOptions?.Name}\n" +
            $"Title: {positionOptions?.Title}");
    }
}
```

Output:

> Name: Carlos Diego  
> Title: Director

After the app has started, changes to the JSON configuration in the app settings file are read. To demonstrate the behavior, change one or both configuration values in the app settings file and reload the page without restarting the app.

## Named options support using `IConfigureNamedOptions`

Named options:

- Are useful when multiple configuration sections bind to the same properties.
- Are case sensitive.

Consider the following JSON configuration:

```
"TopItem": {
  "Month": {
    "Name": "Green Widget",
    "Model": "GW46"
  },
  "Year": {
    "Name": "Orange Gadget",
    "Model": "OG35"
  }
}
```

Rather than creating two classes to bind `TopItem:Month` and `TopItem:Year`, the following class is used for each section.

`TopItemSettings.cs`:

```
public class TopItemSettings
{
    public const string Month = "Month";
    public const string Year = "Year";

    public string? Name { get; set; }
    public string? Model { get; set; }
}
```

Where services are registered for dependency injection, the following example configures the named options:

```
builder.Services.Configure<TopItemSettings>(TopItemSettings.Month,
    builder.Configuration.GetSection("TopItem:Month"));
builder.Services.Configure<TopItemSettings>(TopItemSettings.Year,
    builder.Configuration.GetSection("TopItem:Year"));
```

```
services.Configure<TopItemSettings>(TopItemSettings.Month,
    builder.Configuration.GetSection("TopItem:Month"));
services.Configure<TopItemSettings>(TopItemSettings.Year,
    builder.Configuration.GetSection("TopItem:Year"));
```

The following example displays the named options:

`NamedOptions.razor`:

```
@page "/named-options"
@using Microsoft.Extensions.Options
@inject IOptionsSnapshot<TopItemSettings> Options

Month: Name: @monthTopItem?.Name Model: @monthTopItem?.Model<br>
Year: Name: @yearTopItem?.Name Model: @yearTopItem?.Model

@code {
    private TopItemSettings? monthTopItem;
    private TopItemSettings? yearTopItem;

    protected override void OnInitialized()
    {
        monthTopItem = Options.Get(TopItemSettings.Month);
        yearTopItem = Options.Get(TopItemSettings.Year);
    }
}
```

`NamedOptions.cshtml`:

```
@page
@model RazorPagesSample.Pages.NamedOptionsModel
@{
}
```

`NamedOptions.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.Extensions.Options;

namespace RazorPagesSample.Pages;

public class NamedOptionsModel : PageModel
{
    private readonly IOptionsSnapshot<TopItemSettings> _options;

    public NamedOptionsModel(IOptionsSnapshot<TopItemSettings> options)
    {
        _options = options;
    }

    public ContentResult OnGet()
    {
        var monthTopItem = _options.Get(TopItemSettings.Month);
        var yearTopItem = _options.Get(TopItemSettings.Year);

        return Content(
            $"Month:Name {monthTopItem.Name}\n" +
            $"Month:Model {monthTopItem.Model}\n" +
            $"Year:Name {yearTopItem.Name}\n" +
            $"Year:Model {yearTopItem.Model}");
    }
}
```

All options are named instances. [IConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigureoptions-1) instances are treated as targeting the `Options.DefaultName` instance, which is `string.Empty`. [IConfigureNamedOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigurenamedoptions-1) also implements [IConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigureoptions-1). The default implementation of the [IOptionsFactory<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsfactory-1) has logic to use each appropriately. The `null` named option is used to target all of the named instances instead of a specific named instance. [ConfigureAll](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsservicecollectionextensions.configureall) and [PostConfigureAll](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsservicecollectionextensions.postconfigureall) use this convention.

Guidance on post-configuring named options is provided in the [Options post-configuration](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#options-post-configuration) section.

## `OptionsBuilder` API

[OptionsBuilder<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1) is used to configure `TOptions` instances. `OptionsBuilder` streamlines creating named options as it's only a single parameter to the initial [`AddOptions<TOptions>(string optionsName)`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsservicecollectionextensions.addoptions) call instead of appearing in all of the subsequent calls. Options validation and the [IConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigureoptions-1) overloads that accept service dependencies are only available via `OptionsBuilder` (see [Use DI services to configure options](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#use-di-services-to-configure-options)).

[OptionsBuilder<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1) is demonstrated in the [Options validation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#options-validation) section.

For information adding a custom repository, see [Get started with the Data Protection APIs in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/using-data-protection?view=aspnetcore-11.0#add-opt).

## Use DI services to configure options

Services can be accessed from dependency injection while configuring options in two ways:

- [Configuration delegate](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#configuration-delegate-approach)
- [Configuration options service](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#configuration-options-service-approach)

### Configuration delegate approach

Where services are registered for dependency injection, pass a configuration delegate to [Configure](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1.configure) on [OptionsBuilder<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1). `OptionsBuilder<TOptions>` provides overloads of [Configure](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1.configure) that allow use of up to five services to configure options:

```
builder.Services.AddOptions<PositionOptions>("optionalName")
    .Configure<Service1, Service2, Service3, Service4, Service5>(
        (o, s, s2, s3, s4, s5) => 
            o.Property = DoSomethingWith(s, s2, s3, s4, s5));
```

```
services.AddOptions<PositionOptions>("optionalName")
    .Configure<Service1, Service2, Service3, Service4, Service5>(
        (o, s, s2, s3, s4, s5) => 
            o.Property = DoSomethingWith(s, s2, s3, s4, s5));
```

### Configuration options service approach

Create a type that implements [IConfigureOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigureoptions-1) or [IConfigureNamedOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigurenamedoptions-1) and register the type as a service.

We recommend passing a configuration delegate to [Configure](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1.configure), since creating a service is more complex. Creating a type is equivalent to what the framework does when calling [Configure](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1.configure). Calling [Configure](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1.configure) registers a transient generic [IConfigureNamedOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iconfigurenamedoptions-1), which has a constructor that accepts the generic service types specified.

## Options validation

Options validation enables the validation of option values.

Consider the following JSON configuration:

```
"KeyOptions": {
  "Key1": "Key One",
  "Key2": 10,
  "Key3": 32
}
```

The following class is used to bind to the `"KeyOptions"` configuration section and applies two data annotations rules, which include a regular expression and range requirement.

`KeyOptions.cs`:

```
public class KeyOptions
{
    public const string Key = "KeyOptions";

    [RegularExpression(@"^[a-zA-Z\s]{1,40}$")]
    public string? Key1 { get; set; }

    [Range(0, 1000, ErrorMessage = "Value for {0} must be between {1} and {2}.")]
    public int Key2 { get; set; }
    public int Key3 { get; set; }
}
```

Where services are registered for dependency injection, the following example:

- Calls [AddOptions](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsservicecollectionextensions.addoptions) to get an [OptionsBuilder<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1) that binds to the `KeyOptions` class.
- Calls [ValidateDataAnnotations](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsbuilderdataannotationsextensions.validatedataannotations) to enable validation.

```
builder.Services.AddOptions<KeyOptions>()
    .Bind(builder.Configuration.GetSection(KeyOptions.Key))
    .ValidateDataAnnotations();
```

```
services.AddOptions<KeyOptions>()
    .Bind(builder.Configuration.GetSection(KeyOptions.Key))
    .ValidateDataAnnotations();
```

The [ValidateDataAnnotations](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsbuilderdataannotationsextensions.validatedataannotations) extension method is defined in the [`Microsoft.Extensions.Options.DataAnnotations` NuGet package](https://www.nuget.org/packages/Microsoft.Extensions.Options.DataAnnotations). For web apps that use the `Microsoft.NET.Sdk.Web` SDK, this package is referenced implicitly from the [shared framework](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/metapackage-app?view=aspnetcore-11.0).

Where services are registered for dependency injection, the following example applies a more complex validation rule using a delegate:

```
builder.Services.AddOptions<KeyOptions>()
        .Bind(builder.Configuration.GetSection(KeyOptions.Key))
        .ValidateDataAnnotations()
    .Validate(options =>
    {
        return options.Key3 > options.Key2;
    }, "Key3 must be > than Key2");
```

```
services.AddOptions<KeyOptions>()
        .Bind(builder.Configuration.GetSection(KeyOptions.Key))
        .ValidateDataAnnotations()
    .Validate(options =>
    {
        return options.Key3 > options.Key2;
    }, "Key3 must be > than Key2");
```

The following example demonstrates how to log options validation exceptions and display an [OptionsValidationException.Message](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsvalidationexception.message#microsoft-extensions-options-optionsvalidationexception-message).

Note

For demonstration purposes, the following example uses a [MarkupString](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.components.markupstring) to format raw HTML. Rendering raw HTML constructed from any untrusted source is a **security risk** and should **always** be avoided. For more information, see [ASP.NET Core Razor components](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/?view=aspnetcore-11.0#raw-html).

`OptionsValidation1.razor`:

```
@page "/options-validation-1"
@inject IOptionsSnapshot<KeyOptions> Options
@inject ILogger<OptionsValidation1> Logger

@if (message is not null)
{
    @((MarkupString)message)
}

@code {
    private string? message;

    protected override void OnInitialized()
    {
        try
        {
            var keyOptions = Options.Value;
        }
        catch (OptionsValidationException ex)
        {
            foreach (var failure in ex.Failures)
            {
                Logger.LogError(failure);
            }
        }

        try
        {
            message = 
                $"Key1: {Options.Value.Key1}<br>" +
                $"Key2: {Options.Value.Key2}<br>" +
                $"Key3: {Options.Value.Key3}";
        }
        catch (OptionsValidationException optValEx)
        {
            message = optValEx.Message;
        }
    }
}
```

The following example demonstrates how to log options validation exceptions in the page model's constructor and display an [OptionsValidationException.Message](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsvalidationexception.message#microsoft-extensions-options-optionsvalidationexception-message) in the page's `OnGet` method.

`OptionsValidation1.cshtml`:

```
@page
@model RazorPagesSample.Pages.OptionsValidation1Model
@{
}
```

`OptionsValidation1.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.Extensions.Options;

namespace RazorPagesSample.Pages;

public class OptionsValidation1Model : PageModel
{
    private readonly IOptionsSnapshot<KeyOptions>? _options;

    public OptionsValidation1Model(IOptionsSnapshot<KeyOptions> options,
        ILogger<OptionsValidation1Model> logger)
    {
        _options = options;

        try
        {
            var keyOptions = _options?.Value;
        }
        catch (OptionsValidationException ex)
        {
            foreach (var failure in ex.Failures)
            {
                logger?.LogError("Validation: {Failure}", failure);
            }
        }
    }

    public ContentResult OnGet()
    {
        string message;

        try
        {
            message =
                $"Key1: {_options?.Value.Key1}\n" +
                $"Key2: {_options?.Value.Key2}\n" +
                $"Key3: {_options?.Value.Key3}";
        }
        catch (OptionsValidationException optValEx)
        {
            return Content(optValEx.Message);
        }

        return Content(message);
    }
}
```

The preceding code displays the configuration values or validation errors:

- Use the code with the preceding app settings configuration to demonstrate no validation errors.
- Change the configuration in the app settings file in one or more ways that violate the data annotations rules. Reload the options validation page to see the rule violations.

In the following example, the page content indicates that the value of `Key2` is out of range if the value of `Key2` in the app settings file is changed to a value below zero or over 1,000:

> DataAnnotation validation failed for 'KeyOptions' members: 'Key2' with the error: 'Value for Key2 must be between 0 and 1000.'.

## Validate options in a dedicated class with `IValidateOptions<TOptions>`

Implement [IValidateOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ivalidateoptions-1) to validate options without the need to maintain validation rules with data annotations or in the app's `Program` file.

In the following example, the data annotations rules and options delegate validation of the preceding examples is moved to a validation class. The Options model class (`KeyOptions2`) doesn't contain data annotations.

Consider the following JSON configuration:

```
"KeyOptions": {
  "Key1": "Key One",
  "Key2": 10,
  "Key3": 32
}
```

`KeyOptions2.cs`:

```
public class KeyOptions2
{
    public const string Key = "KeyOptions";

    public string? Key1 { get; set; }
    public int Key2 { get; set; }
    public int Key3 { get; set; }
}
```

```
public class KeyOptionsValidation : IValidateOptions<KeyOptions2>
{
    public ValidateOptionsResult Validate(string? name, KeyOptions2 options)
    {
        if (options == null)
        {
            return ValidateOptionsResult.Fail("KeyOptions not found.");
        }

        StringBuilder? validationResult = new();
        var rx = new Regex(@"^[a-zA-Z\s]{1,40}$");
        var match = rx.Match(options.Key1!);

        if (string.IsNullOrEmpty(match.Value))
        {
            validationResult.Append($"{options.Key1} doesn't match RegEx<br>");
        }

        if (options.Key2 < 0 || options.Key2 > 1000)
        {
            validationResult.Append($"{options.Key2} doesn't match Range 0 - 1000<br>");
        }

        if (options.Key3 < options.Key2)
        {
            validationResult.Append("Key3 must be > than Key2<br>");
        }

        if (validationResult.Length > 0)
        {
            return ValidateOptionsResult.Fail(validationResult.ToString());
        }

        return ValidateOptionsResult.Success;
    }
}
```

```
public class KeyOptionsValidation : IValidateOptions<KeyOptions2>
{
    public ValidateOptionsResult Validate(string? name, KeyOptions2 options)
    {
        if (options == null)
        {
            return ValidateOptionsResult.Fail("KeyOptions not found");
        }

        StringBuilder? validationResult = new();
        var rx = new Regex(@"^[a-zA-Z\s]{1,40}$");
        var match = rx.Match(options.Key1!);

        if (string.IsNullOrEmpty(match.Value))
        {
            validationResult.Append($"{options.Key1} doesn't match RegEx\n");
        }

        if (options.Key2 < 0 || options.Key2 > 1000)
        {
            validationResult.Append($"{options.Key2} doesn't match Range 0 - 1000\n");
        }

        if (options.Key3 < options.Key2)
        {
            validationResult.Append("Key3 must be > than Key2\n");
        }

        if (validationResult.Length > 0)
        {
            return ValidateOptionsResult.Fail(validationResult.ToString());
        }

        return ValidateOptionsResult.Success;
    }
}
```

Where services are registered for dependency injection and using the preceding code, validation is enabled in `Program.cs` with the following example:

```
builder.Services.Configure<KeyOptions2>(
    builder.Configuration.GetSection(KeyOptions2.Key));

builder.Services.AddSingleton<IValidateOptions<KeyOptions2>, 
    KeyOptionsValidation>();
```

```
services.Configure<KeyOptions>(
    builder.Configuration.GetSection(KeyOptions2.Key));

services.AddSingleton<IValidateOptions<KeyOptions2>, KeyOptionsValidation>();
```

The following example demonstrates how to log options validation exceptions and display an [OptionsValidationException.Message](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsvalidationexception.message#microsoft-extensions-options-optionsvalidationexception-message).

`OptionsValidation2.razor`:

```
@page "/options-validation-2"
@inject IOptionsSnapshot<KeyOptions2> Options
@inject ILogger<OptionsValidation2> Logger

@if (message is not null)
{
    @((MarkupString)message)
}

@code {
    private string? message;

    protected override void OnInitialized()
    {
        try
        {
            var keyOptions = Options.Value;
        }
        catch (OptionsValidationException ex)
        {
            foreach (var failure in ex.Failures)
            {
                Logger.LogError(failure);
            }
        }

        try
        {
            message = 
                $"Key1: {Options.Value.Key1}<br>" +
                $"Key2: {Options.Value.Key2}<br>" +
                $"Key3: {Options.Value.Key3}";
        }
        catch (OptionsValidationException optValEx)
        {
            message = optValEx.Message;
        }
    }
}
```

The following example demonstrates how to log options validation exceptions in the page model's constructor and display an [OptionsValidationException.Message](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsvalidationexception.message#microsoft-extensions-options-optionsvalidationexception-message) in the page's `OnGet` method.

`OptionsValidation2.cshtml`:

```
@page
@model RazorPagesSample.Pages.OptionsValidation2Model
@{
}
```

`OptionsValidation2.cshtml.cs`:

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.Extensions.Options;

namespace RazorPagesSample.Pages;

public class OptionsValidation2Model : PageModel
{
    private readonly IOptionsSnapshot<KeyOptions2>? _options;

    public OptionsValidation2Model(IOptionsSnapshot<KeyOptions2> options,
        ILogger<OptionsValidation2Model> logger)
    {
        _options = options;

        try
        {
            var keyOptions = _options?.Value;
        }
        catch (OptionsValidationException ex)
        {
            foreach (var failure in ex.Failures)
            {
                logger?.LogError("Validation: {Failure}", failure);
            }
        }
    }

    public ContentResult OnGet()
    {
        string message;

        try
        {
            message =
                $"Key1: {_options?.Value.Key1}\n" +
                $"Key2: {_options?.Value.Key2}\n" +
                $"Key3: {_options?.Value.Key3}";
        }
        catch (OptionsValidationException optValEx)
        {
            return Content(optValEx.Message);
        }

        return Content(message);
    }
}
```

## Class-level validation with `IValidatableObject`

Options validation supports [IValidatableObject](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.ivalidatableobject) to perform class-level validation of a class within a class:

- Implement the [IValidatableObject](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.ivalidatableobject) interface and its [Validate](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.ivalidatableobject.validate) method within the class.
- Call [ValidateDataAnnotations](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsbuilderdataannotationsextensions.validatedataannotations) in the `Program` file.

### Run options validation when the app starts with `ValidateOnStart`

Options validation runs the first time a `TOption` instance is created, which is when the first
access to [`IOptionsSnapshot<TOptions>.Value`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionssnapshot-1) occurs in a request pipeline or when
[`IOptionsMonitor<TOptions>.Get(string)`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) is called. Each time options are reloaded, validation runs again.

To run options validation when the app starts, call [ValidateOnStart](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsbuilderextensions.validateonstart) in the `Program` file where services are registered for dependency injection:

```
builder.Services.AddOptions<KeyOptions>()
    .Bind(builder.Configuration.GetSection(KeyOptions.Key))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

### Asynchronous options validation

In ASP.NET Core 11 or later, options validation supports asynchronous validation during app startup. Use asynchronous validation for rules that require I/O, such as checking whether a configured endpoint or resource is available. Call [ValidateOnStart](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsbuilderextensions.validateonstart) so asynchronous validators run during [StartAsync](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihost.startasync) before the app starts.

Register an asynchronous validation delegate with an overload of [Validate](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsbuilder-1.validate) that accepts a [CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) and returns `Task<bool>`:

```
builder.Services.AddOptions<RemoteServiceOptions>()
    .Bind(builder.Configuration.GetSection(RemoteServiceOptions.SectionName))
    .Validate<IEndpointHealthCheck>(
        async (options, healthCheck, cancellationToken) =>
            await healthCheck.IsAvailableAsync(options.Endpoint, cancellationToken),
        "The configured endpoint isn't available.")
    .ValidateOnStart();
```

The asynchronous `Validate` overloads support up to five service dependencies from dependency injection, the same as the synchronous overloads.

To move asynchronous validation logic into a dedicated class, implement [IAsyncValidateOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iasyncvalidateoptions-1). `IAsyncValidateOptions<TOptions>` inherits from [IValidateOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ivalidateoptions-1), so the class must implement both the synchronous `Validate` method and the asynchronous `ValidateAsync` method. Because the validation rule requires asynchronous I/O, the synchronous `Validate` method can't perform the check without blocking on the async call (sync-over-async). The following validator handles only the default-named options instance, returns `ValidateOptionsResult.Skip` for other names, and fails explicitly for matching options when synchronous validation is requested:

```
public sealed class RemoteServiceOptionsValidator(
    IEndpointHealthCheck healthCheck) : IAsyncValidateOptions<RemoteServiceOptions>
{
    public ValidateOptionsResult Validate(string? name, RemoteServiceOptions options) =>
        name is not null && name != Options.DefaultName
            ? ValidateOptionsResult.Skip
            : ValidateOptionsResult.Fail(
                $"Asynchronous validation is required for {nameof(RemoteServiceOptions)}.");

    public async Task<ValidateOptionsResult> ValidateAsync(
        string? name, RemoteServiceOptions options, CancellationToken cancellationToken = default)
    {
        if (name is not null && name != Options.DefaultName)
        {
            return ValidateOptionsResult.Skip;
        }
        return await healthCheck.IsAvailableAsync(options.Endpoint, cancellationToken)
            ? ValidateOptionsResult.Success
            : ValidateOptionsResult.Fail("The configured endpoint isn't available.");
    }
}
```

Register the validator as an `IValidateOptions<TOptions>` service, and call `ValidateOnStart` for the options:

```
builder.Services.AddOptions<RemoteServiceOptions>()
    .Bind(builder.Configuration.GetSection(RemoteServiceOptions.SectionName))
    .ValidateOnStart();

builder.Services.AddSingleton<IValidateOptions<RemoteServiceOptions>,
    RemoteServiceOptionsValidator>();
```

#### Asynchronous validation with data annotations

In ASP.NET Core 11 or later, [ValidateDataAnnotations](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsbuilderdataannotationsextensions.validatedataannotations) registers [DataAnnotationValidateOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.dataannotationvalidateoptions-1), which implements [IAsyncValidateOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iasyncvalidateoptions-1) and [IValidateOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ivalidateoptions-1). When `ValidateDataAnnotations` is combined with `ValidateOnStart`, data annotations validation participates in startup validation.

The asynchronous path uses [TryValidateObjectAsync](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.validator.tryvalidateobjectasync), which evaluates synchronous validation attributes before [AsyncValidationAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.asyncvalidationattribute) derived attributes. It calls [ValidateAsync](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.iasyncvalidatableobject.validateasync) when an options type implements [IAsyncValidatableObject](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.iasyncvalidatableobject). Otherwise, it falls back to the synchronous [class-level validation with `IValidatableObject`](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#class-level-validation-with-ivalidatableobject).

`TryValidateObjectAsync` validates one object and doesn't recursively validate its property values. The startup cancellation token is passed through to the asynchronous validation rules.

#### Source-generated asynchronous validation

The [OptionsValidatorAttribute](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.optionsvalidatorattribute) source generator emits an asynchronous `ValidateAsync` method, in addition to the synchronous `Validate` method, when the partial validator type implements `IAsyncValidateOptions<TOptions>`:

```
[OptionsValidator]
public partial class GeneratedRemoteServiceOptionsValidator :
    IAsyncValidateOptions<RemoteServiceOptions>
{
}
```

The generated `ValidateAsync` method evaluates asynchronous data annotations validation rules, including [AsyncValidationAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.asyncvalidationattribute) derived attributes and [ValidateAsync](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.iasyncvalidatableobject.validateasync) for validated types that implement [IAsyncValidatableObject](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations.iasyncvalidatableobject). A matching hand-written `Validate` or `ValidateAsync` method produces diagnostic `SYSLIB1205` or `SYSLIB1219`, respectively.

Register the generated validator as an `IValidateOptions<TOptions>` service:

```
builder.Services.AddSingleton<IValidateOptions<RemoteServiceOptions>,
    GeneratedRemoteServiceOptionsValidator>();
```

#### Custom asynchronous startup validators

To run custom asynchronous startup validation that isn't tied to a specific options type, implement [IAsyncStartupValidator](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.iasyncstartupvalidator):

```
public sealed class CustomStartupValidator : IAsyncStartupValidator
{
    public async Task ValidateAsync(CancellationToken cancellationToken = default)
    {
        if (!await IsStartupDependencyAvailableAsync(cancellationToken))
        {
            throw new InvalidOperationException(
                "The startup dependency isn't available.");
        }
    }
    private static Task<bool> IsStartupDependencyAvailableAsync(
        CancellationToken cancellationToken)
    {
        cancellationToken.ThrowIfCancellationRequested();
        return Task.FromResult(true);
    }
}
```

Register the validator in dependency injection:

```
builder.Services.AddSingleton<IAsyncStartupValidator, CustomStartupValidator>();
```

The host runs every registered `IAsyncStartupValidator` during [StartAsync](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihost.startasync), alongside the built-in validator that `ValidateOnStart` registers for options validation.

Note

Asynchronous validation runs during host startup through [StartAsync](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.hosting.ihost.startasync). `OptionsFactory.Create()`, `IOptions<TOptions>.Value`, `IOptionsSnapshot<TOptions>`, and configuration reloads observed through `IOptionsMonitor<TOptions>` remain synchronous and don't invoke asynchronous validators. Options that require asynchronous validation can't be validated outside of the `ValidateOnStart` startup path.

## Options post-configuration

Where services are registered for dependency injection, [PostConfigure](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ipostconfigureoptions-1.postconfigure) is available to initialize a particular [named option](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#named-options-support-using-iconfigurenamedoptions). In the following example, only `TopItem:Month:Name` is post-configured:

```
builder.Services.Configure<TopItemSettings>(TopItemSettings.Month,
    builder.Configuration.GetSection("TopItem:Month"));
builder.Services.Configure<TopItemSettings>(TopItemSettings.Year,
    builder.Configuration.GetSection("TopItem:Year"));

builder.Services.PostConfigure<TopItemSettings>(TopItemSettings.Month, options =>
{
    options.Name = "Blue Gizmo";
});
```

```
services.Configure<TopItemSettings>(TopItemSettings.Month,
    builder.Configuration.GetSection("TopItem:Month"));
services.Configure<TopItemSettings>(TopItemSettings.Year,
    builder.Configuration.GetSection("TopItem:Year"));

services.PostConfigure<TopItemSettings>(TopItemSettings.Month, options =>
{
    options.Name = "Blue Gizmo";
});
```

Rendered output from the [named options example](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#named-options-support-using-iconfigurenamedoptions), where only the `TopItem:Month:Name` is post-configured:

> Month: Name: Blue Gizmo Model: GW46  
> Year: Name: Orange Gadget Model: OG35

Where services are registered for dependency injection, use [PostConfigureAll](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsservicecollectionextensions.postconfigureall) to initialize all named instances of the specified options type. In the following example, all instances of `TopItem.Name` are set to `Blue Gizmo`:

```
builder.Services.Configure<TopItemSettings>(TopItemSettings.Month,
    builder.Configuration.GetSection("TopItem:Month"));
builder.Services.Configure<TopItemSettings>(TopItemSettings.Year,
    builder.Configuration.GetSection("TopItem:Year"));

builder.Services.PostConfigureAll<TopItemSettings>(options =>
{
    options.Name = "Blue Gizmo";
});
```

```
services.Configure<TopItemSettings>(TopItemSettings.Month,
    builder.Configuration.GetSection("TopItem:Month"));
services.Configure<TopItemSettings>(TopItemSettings.Year,
    builder.Configuration.GetSection("TopItem:Year"));

services.PostConfigureAll<TopItemSettings>(options =>
{
    options.Name = "Blue Gizmo";
});
```

Rendered output from the [named options example](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-11.0#named-options-support-using-iconfigurenamedoptions), where all `TopItem:Name` options are post-configured:

> Month: Name: Blue Gizmo Model: GW46  
> Year: Name: Blue Gizmo Model: OG35

## Access options in the request processing pipeline

To access [IOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptions-1) or [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) in the request processing pipeline, call [GetRequiredService](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.serviceproviderserviceextensions.getrequiredservice) on [WebApplication.Services](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.webapplication.services#microsoft-aspnetcore-builder-webapplication-services):

```
var name = app.Services.GetRequiredService<IOptionsMonitor<PositionOptions>>()
    .CurrentValue.Name;
```

[IOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptions-1) and [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) can be used in `Startup.Configure`, since services are built before the `Configure` method executes.

In the following example, [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) is injected into the `Startup.Configure` method to obtain `PositionOptions` values:

```
public void Configure(IApplicationBuilder app, 
    IOptionsMonitor<PositionOptions> options)
```

Access the options in the request processing pipeline of `Startup.Configure`:

```
var name = options.CurrentValue.Name;
```

Don't use [IOptions<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptions-1) or [IOptionsMonitor<TOptions>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.options.ioptionsmonitor-1) in `Startup.ConfigureServices`. An inconsistent options state may exist due to the ordering of service registrations.

## Related content

- [ASP.NET Core Blazor configuration: Options configuration](https://learn.microsoft.com/en-us/aspnet/core/blazor/fundamentals/configuration?view=aspnetcore-11.0#options-configuration)
- [View or download sample code (Razor Pages)](https://github.com/dotnet/AspNetCore.Docs.Samples/tree/main/fundamentals/configuration) ([how to download](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/?view=aspnetcore-11.0#how-to-download-a-sample))
