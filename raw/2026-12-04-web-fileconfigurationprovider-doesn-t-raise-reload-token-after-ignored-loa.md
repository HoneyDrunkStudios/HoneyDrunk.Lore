---
source: "https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/11/fileconfigurationprovider-reload-token-load-failure"
title: "FileConfigurationProvider doesn't raise reload token after ignored load failure"
author: "gewarren"
date_published: "unknown"
date_clipped: "2026-12-04"
category: ".NET Ecosystem"
source_type: "web"
source_page_date: "2026-11-10"
---

# FileConfigurationProvider doesn't raise reload token after ignored load failure

[FileConfigurationProvider](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileconfigurationprovider) no longer calls `OnReload` or fires its reload token after [Load()](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileconfigurationprovider.load#microsoft-extensions-configuration-fileconfigurationprovider-load) fails and its [OnLoadException](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileconfigurationsource.onloadexception#microsoft-extensions-configuration-fileconfigurationsource-onloadexception) callback ignores the exception.

## Version introduced

.NET 11

## Previous behavior

Previously, after `Load` failed and the `OnLoadException` callback set [Ignore](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileloadexceptioncontext.ignore#microsoft-extensions-configuration-fileloadexceptioncontext-ignore) to `true`, [FileConfigurationProvider](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileconfigurationprovider) called `OnReload`. The reload token returned by [GetReloadToken()](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration.getreloadtoken#microsoft-extensions-configuration-iconfiguration-getreloadtoken) fired even though the provider didn't load data.

## New behavior

Starting in .NET 11, [FileConfigurationProvider](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileconfigurationprovider) doesn't call `OnReload` after `Load` fails and the `OnLoadException` callback sets [Ignore](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileloadexceptioncontext.ignore#microsoft-extensions-configuration-fileloadexceptioncontext-ignore) to `true`. The reload token doesn't fire because the provider didn't load data.

## Type of breaking change

This change is a [behavioral change](https://learn.microsoft.com/en-us/dotnet/core/compatibility/categories#behavioral-change).

## Reason for change

To avoid a notification when no data changes, [FileConfigurationProvider](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileconfigurationprovider) calls `OnReload` only after it loads data. This behavior resulted from a control-flow fix in [dotnet/runtime#126093](https://github.com/dotnet/runtime/pull/126093).

## Recommended action

Don't depend on the reload token when the provider doesn't load data. If your application must run code after an ignored load failure, call that code from your `OnLoadException` callback.

## Affected APIs

- [Microsoft.Extensions.Configuration.FileConfigurationProvider.Load()](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.fileconfigurationprovider.load#microsoft-extensions-configuration-fileconfigurationprovider-load)
- [Microsoft.Extensions.Configuration.Ini.IniConfigurationProvider.Load(Stream)](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.ini.iniconfigurationprovider.load#microsoft-extensions-configuration-ini-iniconfigurationprovider-load(system-io-stream))
- [Microsoft.Extensions.Configuration.Json.JsonConfigurationProvider.Load(Stream)](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.json.jsonconfigurationprovider.load#microsoft-extensions-configuration-json-jsonconfigurationprovider-load(system-io-stream))
- [Microsoft.Extensions.Configuration.Xml.XmlConfigurationProvider.Load(Stream)](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.xml.xmlconfigurationprovider.load#microsoft-extensions-configuration-xml-xmlconfigurationprovider-load(system-io-stream))
