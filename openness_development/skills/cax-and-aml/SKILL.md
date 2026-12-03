---
name: cax-and-aml
description: CAx / AutomationML (AML) hardware export and import via CaxProvider in TIA Portal Openness. Use when exporting a project or device to AutomationML, importing an AML file with CaxImportOptions, or inspecting CAx transfer logs.
metadata:
  siemens-depends-on: "openness-base, devices-and-hardware, engineering-objects"
---

# CAx and AutomationML (`CaxProvider`)

## Overview

`CaxProvider` enables exchanging hardware configuration data between TIA Portal and ECAD/CAx tools in AutomationML (`.aml`) format. It is obtained as a service on `Project` and supports exporting a full project or a single device, and importing an `.aml` file with explicit conflict-handling options.

## Required Namespaces

```csharp
using System.IO;
using Siemens.Engineering;
using Siemens.Engineering.Cax;
using Siemens.Engineering.HW;
```

## Required Assemblies

- `Siemens.Engineering.Base.dll`
- `Siemens.Engineering.Step7.dll`

## Common Patterns

### Export a Project or Device to AutomationML

**Description:** Obtain `CaxProvider` from `Project` and call `Export` with the target `.aml` path (and optional log file path).

**Example:**

```csharp
var caxProvider = project.GetService<CaxProvider>();
var amlFile = new FileInfo(@"C:\Temp\Export.aml");
var logFile = new FileInfo(@"C:\Temp\Export.log");

// Export entire project (returns bool; overload without logFile returns TransferResult)
bool ok = caxProvider.Export(project, amlFile, logFile);

// Or export a single device
TransferResult deviceResult = caxProvider.Export(device, new FileInfo(@"C:\Temp\Device.aml"));
```

**Key Types and Methods:**
- `Project.GetService<CaxProvider>()` — retrieves the CAx service (verified available on V21 `Project`)
- `CaxProvider.Export(ProjectBase, FileInfo)` — returns `TransferResult`
- `CaxProvider.Export(Project, FileInfo, FileInfo)` — writes log file and returns `bool`
- `CaxProvider.Export(Device, FileInfo)` / `(Device, FileInfo, FileInfo)` — exports a single device

### Import an AutomationML File

**Description:** Call `CaxProvider.Import` with a `CaxImportOptions` strategy. **Do not call `CaxProvider.Import` inside an `ExclusiveAccess` block** — the V21 SDK marks `Import` with `DenyIfExclusiveAccess`.

**Example:**

```csharp
var caxProvider = project.GetService<CaxProvider>();
var amlFile = new FileInfo(@"C:\Temp\Import.aml");
var logFile = new FileInfo(@"C:\Temp\Import.log");

// Must NOT be inside tiaPortal.ExclusiveAccess()
bool ok = caxProvider.Import(amlFile, logFile, CaxImportOptions.MoveToParkingLot);
```

| `CaxImportOptions` value | Behavior on conflicting existing TIA device |
|---|---|
| `MoveToParkingLot` | Moves the conflicting existing device to the parking lot |
| `OverwriteTiaDevice` | Overwrites the existing device with the imported AML definition |
| `RetainTiaDevice` | Keeps the existing TIA device and skips overwriting it |

**Key Types and Methods:**
- `CaxProvider.Import(FileInfo, CaxImportOptions)` — returns `TransferResult`
- `CaxProvider.Import(FileInfo, FileInfo, CaxImportOptions)` — writes log file and returns `bool`
- `CaxImportOptions` — `MoveToParkingLot`, `OverwriteTiaDevice`, `RetainTiaDevice`

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| `project.GetService<CaxProvider>()` | Access CAx export/import service |
| `caxProvider.Export(project, amlFile, logFile)` | Export project hardware to `.aml` with log |
| `caxProvider.Export(device, amlFile)` | Export a single device to `.aml` |
| `caxProvider.Import(amlFile, logFile, options)` | Import `.aml` (must be outside `ExclusiveAccess`) |

## Related Files

- [`devices-and-hardware`](../devices-and-hardware/SKILL.md) — programmatic device and network creation
- [`engineering-objects`](../engineering-objects/SKILL.md) — `ExclusiveAccess` and service discovery rules

## Exception Handling

- Calling `CaxProvider.Import(...)` while holding `ExclusiveAccess` throws an exception (`DenyIfExclusiveAccess`). Release exclusive access before calling `Import`.
- Always inspect the returned `TransferResult` or written `logFile` even when `Import`/`Export` returns without throwing, because partial device or module skips are reported in the CAx log.
