---
source: "https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/ziparchive-entry-crc32-validation"
title: "CRC32 validation added when reading ZIP archive entries"
author: "gewarren"
date_published: "unknown"
date_clipped: "2026-12-04"
category: ".NET Ecosystem"
source_type: "web"
source_page_date: "2026-11-10"
---

# CRC32 validation added when reading ZIP archive entries

Starting in .NET 11, the [System.IO.Compression](https://learn.microsoft.com/en-us/dotnet/api/system.io.compression) library validates CRC32 checksums when reading ZIP archive entries. If the computed CRC32 checksum doesn't match the expected value stored in the ZIP file's metadata, an [InvalidDataException](https://learn.microsoft.com/en-us/dotnet/api/system.io.invaliddataexception) is thrown.

## Version introduced

.NET 11

## Previous behavior

Previously, `System.IO.Compression` didn't validate CRC32 checksums when reading ZIP archive entries. Corrupted or tampered ZIP entries could be read without errors, potentially causing silent data corruption.

```
using System.IO.Compression;

using var archive = ZipFile.OpenRead("corrupted.zip");
var entry = archive.GetEntry("file.txt") 
    ?? throw new FileNotFoundException("Entry 'file.txt' not found in archive.");

using var stream = entry.Open();

// Data read without any validation of its integrity.
byte[] buffer = new byte[entry.Length];
stream.ReadExactly(buffer);
```

## New behavior

Starting in .NET 11, the library verifies the integrity of ZIP entries during read operations. If the computed CRC32 checksum doesn't match the expected value from the ZIP file's metadata, an [InvalidDataException](https://learn.microsoft.com/en-us/dotnet/api/system.io.invaliddataexception) is thrown.

## Type of breaking change

This change is a [behavioral change](https://learn.microsoft.com/en-us/dotnet/core/compatibility/categories#behavioral-change).

## Reason for change

This change improves the reliability and security of `System.IO.Compression`. By validating CRC32 checksums, the library detects and prevents use of corrupted or tampered ZIP entries, ensuring applications don't inadvertently process invalid data. For more information, see [dotnet/runtime#124766](https://github.com/dotnet/runtime/pull/124766).

## Recommended action

If your application processes ZIP files that might be corrupted or tampered with, handle [InvalidDataException](https://learn.microsoft.com/en-us/dotnet/api/system.io.invaliddataexception) appropriately:

```
try
{
    using var archive = ZipFile.OpenRead("corrupted.zip");
    var entry = archive.GetEntry("file.txt") 
        ?? throw new FileNotFoundException("Entry 'file.txt' not found in archive.");

    using var stream = entry.Open();

    byte[] buffer = new byte[entry.Length];
    stream.ReadExactly(buffer);
}
catch (InvalidDataException ex)
{
    Console.WriteLine($"Error reading ZIP entry: {ex.Message}");
}
```

## Affected APIs

- [System.IO.Compression.ZipArchiveEntry.Open()](https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.ziparchiveentry.open#system-io-compression-ziparchiveentry-open)
