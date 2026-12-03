---
name: wincc-unified-hmi
description: WinCC Unified HMI engineering via HmiSoftware in TIA Portal Openness. Use when accessing HmiSoftware from a WinCC Unified device, managing screens, HMI tags, connections, text lists, alarms, or exporting/importing HMI tags.
metadata:
  siemens-depends-on: "openness-base, devices-and-hardware, engineering-objects"
---

# WinCC Unified HMI (`HmiSoftware`)

## Overview

WinCC Unified panels and PC Runtime stations expose `HmiSoftware` through their `SoftwareContainer` service (distinct from Classic WinCC `HmiTarget`). `HmiSoftware` provides direct compositions for screens, tags, tag tables, connections, alarms, text/graphic lists, scripts, and runtime settings.

> **Verification required:** Creating or editing WinCC Unified devices requires a valid **WinCC Unified Engineering / Comfort** license (`LicenseNotFoundException` is thrown without it). API signatures below are verified against the TIA Portal V21 `Siemens.Engineering.WinCCUnified` assembly; runtime behaviors should be verified on a licensed WinCC Unified environment.

## Required Namespaces

```csharp
using System.IO;
using System.Linq;
using Siemens.Engineering;
using Siemens.Engineering.HW;
using Siemens.Engineering.HW.Features;
using Siemens.Engineering.HmiUnified;
using Siemens.Engineering.HmiUnified.HmiConnections;
using Siemens.Engineering.HmiUnified.HmiTags;
using Siemens.Engineering.HmiUnified.UI.Screens;
```

## Required Assemblies

- `Siemens.Engineering.Base.dll`
- `Siemens.Engineering.WinCCUnified.dll`

## Common Patterns

### Locate `HmiSoftware` on a WinCC Unified Device

**Description:** Walk `Device.DeviceItems` to find the item exposing `SoftwareContainer` whose `Software` is an `HmiSoftware` instance.

**Example:**

```csharp
HmiSoftware FindHmiSoftware(Device device)
{
    foreach (var item in device.DeviceItems)
    {
        var container = item.GetService<SoftwareContainer>();
        if (container?.Software is HmiSoftware hmiSoftware)
            return hmiSoftware;
    }
    return null;
}
```

**Key Types and Methods:**
- `SoftwareContainer.Software` — returns `HmiSoftware` for WinCC Unified devices
- `HmiSoftware` — root object for WinCC Unified engineering

### Create Connections, Tags, and Screens

**Description:** Access `Connections`, `Tags` / `TagTables`, and `Screens` directly on `HmiSoftware`. When creating PLC-bound HMI tags, establish the `HmiConnection` first before binding tags to PLC addresses/symbols.

**Example:**

```csharp
// 1. Create or find an HMI connection
HmiConnection connection = hmiSoftware.Connections.Find("HMI_Connection_1")
    ?? hmiSoftware.Connections.Create("HMI_Connection_1");

// 2. Create an HMI tag (optionally in a named tag table)
HmiTag tag = hmiSoftware.Tags.Create("MotorSpeed", "Default tag table");

// 3. Create a screen
HmiScreen screen = hmiSoftware.Screens.Create("Overview");
```

**Key Types and Methods:**
- `HmiSoftware.Connections` — `HmiConnectionComposition` (`Create(name)`, `Find(name)`)
- `HmiSoftware.Tags` — `HmiTagComposition` (`Create(name)`, `Create(name, tagTableName)`, `Find(name)`)
- `HmiSoftware.TagTables` / `TagTableGroups` — HMI tag table organization
- `HmiSoftware.Screens` / `ScreenGroups` — `HmiScreenComposition` (`Create(name)`, `Find(name)`)
- `HmiSoftware.DiscreteAlarms`, `AnalogAlarms`, `HmiTextLists`, `HmiGraphicLists`, `Scripts`, `RuntimeSettings`

### Export and Import HMI Tags

**Description:** `HmiTagComposition` exposes `Export` and `Import` methods taking a `DirectoryInfo` (and optional tag name).

**Example:**

```csharp
var exportDir = new DirectoryInfo(@"C:\Temp\HmiTags");
exportDir.Create();

// Export all tags (or pass a tag name as the second argument)
var files = hmiSoftware.Tags.Export(exportDir).ToList();

// Import from directory
bool imported = hmiSoftware.Tags.Import(exportDir);
```

**Key Types and Methods:**
- `HmiTagComposition.Export(DirectoryInfo)` / `Export(DirectoryInfo, string)` — returns `IEnumerable<FileInfo>`
- `HmiTagComposition.Import(DirectoryInfo)` / `Import(DirectoryInfo, string)` — returns `bool`

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| `container.Software as HmiSoftware` | Access WinCC Unified software on a device |
| `hmiSoftware.Connections.Create(name)` | Create an HMI connection |
| `hmiSoftware.Tags.Create(name, tagTableName)` | Create an HMI tag |
| `hmiSoftware.Tags.Export(dir)` / `Import(dir)` | Export or import HMI tags |
| `hmiSoftware.Screens.Create(name)` | Create an HMI screen |
| `hmiSoftware.HmiTextLists` / `DiscreteAlarms` / `Scripts` | Access text lists, alarms, and script modules |

## Related Files

- [`devices-and-hardware`](../devices-and-hardware/SKILL.md) — creating devices and finding `SoftwareContainer`
- [`licensing-and-firewall`](../licensing-and-firewall/SKILL.md) — handling `LicenseNotFoundException`
- [`tags-and-tagtables`](../tags-and-tagtables/SKILL.md) — PLC-side tags referenced by HMI tags

## Exception Handling

- Creating WinCC Unified devices without a WinCC Unified license throws `LicenseNotFoundException` (e.g., `"Necessary license 'WinCC Unified Comfort' is missing"`).
- Avoid blindly reading all dynamic attributes on HMI objects during generic tree walks without defensive exception handling; see [`crash-diagnosis`](../crash-diagnosis/SKILL.md) if an attribute probe terminates TIA Portal.
