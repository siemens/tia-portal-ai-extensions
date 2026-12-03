---
name: watch-and-force-tables
description: TIA Portal PLC watch tables and force tables management via Openness. Use when navigating WatchAndForceTableGroup, creating or exporting/importing watch tables, adding entries, or importing force tables.
metadata:
  siemens-depends-on: "openness-base, engineering-objects"
---

# Watch and Force Tables

## Overview

PLC watch tables and force tables live under `PlcSoftware.WatchAndForceTableGroup`, organized into a root system group and optional user groups (`Groups`). Watch tables can be created, exported, imported, and deleted via Openness, whereas force tables can only be found, exported, or imported.

## Required Namespaces

```csharp
using System.IO;
using Siemens.Engineering;
using Siemens.Engineering.SW;
using Siemens.Engineering.SW.WatchAndForceTables;
```

## Required Assemblies

- `Siemens.Engineering.Base.dll`
- `Siemens.Engineering.Step7.dll`

## Common Patterns

### Navigate Watch and Force Table Groups

**Description:** Access the root watch-and-force-table group from `PlcSoftware` and recurse through `Groups` when searching nested folders.

**Example:**

```csharp
var rootGroup = plcSoftware.WatchAndForceTableGroup;
var watchTables = rootGroup.WatchTables;
var forceTables = rootGroup.ForceTables;

PlcWatchTable FindWatchTableRecursive(PlcWatchAndForceTableGroup group, string name)
{
    var found = group.WatchTables.Find(name);
    if (found != null) return found;
    foreach (var subGroup in group.Groups)
    {
        found = FindWatchTableRecursive(subGroup, name);
        if (found != null) return found;
    }
    return null;
}
```

**Key Types and Methods:**
- `PlcSoftware.WatchAndForceTableGroup` — root `PlcWatchAndForceTableSystemGroup`
- `PlcWatchAndForceTableGroup.WatchTables` — `PlcWatchTableComposition`
- `PlcWatchAndForceTableGroup.ForceTables` — `PlcForceTableComposition`
- `PlcWatchAndForceTableGroup.Groups` — nested `PlcWatchAndForceTableUserGroupComposition`

### Create, Export, and Import a Watch Table

**Description:** Create an empty watch table programmatically, or round-trip it as SimaticML XML using `Export` and `Import`.

**Example:**

```csharp
var watchTable = plcSoftware.WatchAndForceTableGroup.WatchTables.Create("Diagnostics_WT");

// Export as SimaticML XML
watchTable.Export(new FileInfo(@"C:\Temp\Diagnostics_WT.xml"), ExportOptions.None);

// Import from SimaticML XML
var imported = plcSoftware.WatchAndForceTableGroup.WatchTables.Import(
    new FileInfo(@"C:\Temp\Diagnostics_WT.xml"),
    ImportOptions.Override);
```

**Key Types and Methods:**
- `PlcWatchTableComposition.Create(name)` — creates a new watch table
- `PlcWatchTable.Export(FileInfo, ExportOptions)` — exports watch table XML
- `PlcWatchTableComposition.Import(FileInfo, ImportOptions)` — imports watch table XML
- `PlcWatchTable.Delete()` — deletes a watch table

### Force Tables Have No `Create()` Method (Verified V21)

**Description:** Unlike `PlcWatchTableComposition`, `PlcForceTableComposition` exposes only `Find(name)` and `Import(FileInfo, ImportOptions)` — it has **no `Create` method**. To create a force table via Openness, import a valid SimaticML force-table XML file.

**Example:**

```csharp
var forceTables = plcSoftware.WatchAndForceTableGroup.ForceTables;
var existing = forceTables.Find("Force table");
existing?.Export(new FileInfo(@"C:\Temp\ForceTable.xml"), ExportOptions.None);

var imported = forceTables.Import(
    new FileInfo(@"C:\Temp\ForceTable.xml"),
    ImportOptions.Override);
```

**Key Types and Methods:**
- `PlcForceTableComposition.Find(name)` — locate an existing force table
- `PlcForceTable.Export(FileInfo, ExportOptions)` — export a force table as SimaticML XML
- `PlcForceTableComposition.Import(FileInfo, ImportOptions)` — import (or create) a force table from XML

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| `plcSoftware.WatchAndForceTableGroup` | Root group for watch and force tables |
| `WatchTables.Create(name)` | Create a new watch table |
| `WatchTables.Import(file, options)` | Import watch table(s) from SimaticML XML |
| `PlcWatchTable.Export(file, options)` | Export watch table to SimaticML XML |
| `ForceTables.Find(name)` / `ForceTables.Import(file, options)` | Find or import force tables (no `Create` method) |
| `PlcForceTable.Export(file, options)` | Export force table to SimaticML XML |

## Related Files

- [`tags-and-tagtables`](../tags-and-tagtables/SKILL.md) — PLC tags monitored in watch tables
- [`blocks`](../blocks/SKILL.md) — DB variables referenced in watch tables
- [`online-and-download`](../online-and-download/SKILL.md) — online PLC connections

## Exception Handling

- `PlcWatchTableComposition.Create` throws `EngineeringException` if a table with the same name already exists in the group.
- `Import` throws if the XML file is malformed or if `ImportOptions.None` encounters an existing table with the same name.
