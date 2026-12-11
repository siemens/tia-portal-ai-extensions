---
name: opcua-and-prodiag
description: OPC UA server interfaces (OpcUaProvider) and ProDiag supervisions (SupervisionProvider) in TIA Portal Openness. Use when navigating PlcSoftware OPC UA communication groups/server interfaces or exporting and importing ProDiag supervisions via XLSX.
metadata:
  siemens-depends-on: "openness-base, blocks, engineering-objects"
---

# OPC UA and ProDiag (`OpcUaProvider` / `SupervisionProvider`)

## Overview

TIA Portal V21 exposes two STEP 7 option services directly on `PlcSoftware`: `OpcUaProvider` for OPC UA server interface configuration and `SupervisionProvider` for ProDiag supervision export/import in `.xlsx` format (with project-level settings via `SupervisionSettingsProvider`).

## Required Namespaces

```csharp
using System.IO;
using Siemens.Engineering;
using Siemens.Engineering.SW;
using Siemens.Engineering.SW.OpcUa;
using Siemens.Engineering.SW.Supervision;
```

## Required Assemblies

- `Siemens.Engineering.Base.dll`
- `Siemens.Engineering.Step7.dll`

## Common Patterns

### Access OPC UA Server Interfaces (`OpcUaProvider`)

**Description:** Retrieve `OpcUaProvider` from `PlcSoftware` and navigate `CommunicationGroup.ServerInterfaceGroup` to inspect server interfaces, companion specification reference namespaces, SIMATIC interfaces, and access control.

**Example:**

```csharp
var opcUa = plcSoftware.GetService<OpcUaProvider>();
if (opcUa == null) return;

ServerInterfaceGroup serverGroup = opcUa.CommunicationGroup.ServerInterfaceGroup;
foreach (var serverInterface in serverGroup.ServerInterfaces)
{
    // Inspect or export/import serverInterface
}
foreach (var simaticInterface in serverGroup.SimaticInterfaces)
{
    // Inspect SIMATIC server interfaces
}
foreach (var refNamespace in serverGroup.ReferenceNamespaces)
{
    // Inspect companion specification reference namespaces
}
```

**Key Types and Methods:**
- `PlcSoftware.GetService<OpcUaProvider>()` — OPC UA service (verified available on V21 `PlcSoftware`)
- `OpcUaProvider.CommunicationGroup` — `OpcUaCommunicationGroup`
- `ServerInterfaceGroup.ServerInterfaces` — user-defined server interfaces
- `ServerInterfaceGroup.SimaticInterfaces` — SIMATIC server interfaces
- `ServerInterfaceGroup.ReferenceNamespaces` — companion specification namespaces
- `ServerInterfaceGroup.AccessControl` — OPC UA access control configuration

### Export and Import ProDiag Supervisions (`SupervisionProvider`)

**Description:** Retrieve `SupervisionProvider` from `PlcSoftware` to export or import ProDiag supervisions and supervision settings as `.xlsx` files.

**Example:**

```csharp
var supervisionProvider = plcSoftware.GetService<SupervisionProvider>();
if (supervisionProvider == null) return;

// Export supervisions to Excel
SupervisionXlsxResult exportResult = supervisionProvider.ExportSupervisionsToXlsx(
    new FileInfo(@"C:\Temp\Supervisions.xlsx"));

// Import supervisions or supervision settings from Excel
SupervisionXlsxResult importResult = supervisionProvider.ImportSupervisionsFromXlsx(
    new FileInfo(@"C:\Temp\Supervisions.xlsx"),
    ImportOptions.Override);

SupervisionXlsxResult settingsResult = supervisionProvider.ImportSupervisionSettingsFromXlsx(
    new FileInfo(@"C:\Temp\SupervisionSettings.xlsx"),
    ImportOptions.Override);
```

> **Verification required:** Runtime execution of OPC UA server interface imports and ProDiag XLSX import/export depends on the target CPU firmware and installed ProDiag/OPC UA option licenses; verify against the target hardware in a live V21 session.

**Key Types and Methods:**
- `PlcSoftware.GetService<SupervisionProvider>()` — PLC-level supervision service (verified available on V21 `PlcSoftware`)
- `Project.GetService<SupervisionSettingsProvider>()` — project-level supervision settings service
- `SupervisionProvider.ExportSupervisionsToXlsx(FileInfo)` — exports supervisions to `.xlsx`
- `SupervisionProvider.ImportSupervisionsFromXlsx(FileInfo, ImportOptions)` — imports supervisions from `.xlsx`
- `SupervisionProvider.ImportSupervisionSettingsFromXlsx(FileInfo, ImportOptions)` — imports supervision settings from `.xlsx`

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| `plcSoftware.GetService<OpcUaProvider>()` | Obtain OPC UA provider on `PlcSoftware` |
| `opcUa.CommunicationGroup.ServerInterfaceGroup` | Access `ServerInterfaces`, `SimaticInterfaces`, `ReferenceNamespaces`, `AccessControl` |
| `plcSoftware.GetService<SupervisionProvider>()` | Obtain ProDiag supervision provider on `PlcSoftware` |
| `supervisionProvider.ExportSupervisionsToXlsx(file)` | Export ProDiag supervisions to `.xlsx` |
| `supervisionProvider.ImportSupervisionsFromXlsx(file, options)` | Import ProDiag supervisions from `.xlsx` |

## Related Files

- [`blocks`](../blocks/SKILL.md) — PLC blocks/DBs exposed through OPC UA or supervised by ProDiag
- [`libraries-and-alarms`](../libraries-and-alarms/SKILL.md) — alarm classes and alarm text lists
- [`licensing-and-firewall`](../licensing-and-firewall/SKILL.md) — option licensing requirements

## Exception Handling

- `GetService<OpcUaProvider>()` or `GetService<SupervisionProvider>()` returns `null` if the target CPU family/firmware does not support the feature.
- `SupervisionProvider` XLSX methods are forbidden during an active download (`DenyIfDownloading`) and return a `SupervisionXlsxResult` that must be checked for warnings/errors.
