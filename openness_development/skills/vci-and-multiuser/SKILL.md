---
name: vci-and-multiuser
description: Version Control Interface (VCI) workspaces and Multiuser Engineering (LocalSession) in TIA Portal Openness. Use when querying VCI workspace mappings/status, exporting or synchronizing VCI objects, or opening, saving, and committing Multiuser local sessions.
metadata:
  siemens-depends-on: "openness-base, session-and-project, engineering-objects"
---

# Version Control Interface (VCI) and Multiuser Engineering

## Overview

TIA Portal Openness exposes two distinct collaboration surfaces: the **Version Control Interface (VCI)** service (`VersionControlInterface`) on a `Project` for mapping engineering objects to a disk workspace (such as a Git repository), and **Multiuser Engineering** (`TiaPortal.LocalSessions` / `LocalSession`) for working with server-backed multiuser projects.

## Required Namespaces

```csharp
using System.IO;
using System.Linq;
using Siemens.Engineering;
using Siemens.Engineering.Multiuser;
using Siemens.Engineering.VersionControl;
```

## Required Assemblies

- `Siemens.Engineering.Base.dll`

## Common Patterns

### Access VCI Workspaces and Mapped Objects

**Description:** Retrieve `VersionControlInterface` from `Project` via `GetService<T>()`, then inspect configured workspaces and their `MappedObjects`.

**Example:**

```csharp
var vci = project.GetService<VersionControlInterface>();
foreach (var workspace in vci.WorkspaceGroup.Workspaces)
{
    DirectoryInfo rootPath = workspace.RootPath;
    foreach (var mapped in workspace.MappedObjects)
    {
        var status = mapped.GetStatus();
        // Inspect mapped.EngineeringObject, mapped.FileNameWithoutExtension, mapped.FileFormat, status
    }
}
```

**Key Types and Methods:**
- `Project.GetService<VersionControlInterface>()` — VCI entry point (verified available on V21 `Project`)
- `Workspace.RootPath` — `DirectoryInfo` pointing to the workspace folder on disk
- `Workspace.MappedObjects` — collection of `MappedObject` mappings
- `MappedObject.GetStatus()` / `GetChildStatus()` — compares project state against workspace files

### Export, Connect, and Synchronize VCI Objects

**Description:** Query supported formats for an engineering object, export or connect it into a workspace, and synchronize mapped objects explicitly.

**Example:**

```csharp
var formats = workspace.GetSupportedFileFormats(block).ToList();
var relativeDir = new DirectoryInfo("Blocks");

MappedObject mapped = workspace.ExportObject(
    block,
    relativeDir,
    block.Name,
    formats.First());

// Synchronize an existing mapped object (direction set by SynchronizationMode)
mapped.Synchronize(SynchronizationMode.Export);
```

> **Verification required:** Exact workspace synchronization behavior (such as leaf-only mapping rules, rename/move handling, and fail-safe block export format restrictions) depends on workspace configuration and requires live verification in the target V21 project before automating unattended syncs.

**Key Types and Methods:**
- `Workspace.GetSupportedFileFormats(engineeringObject)` — supported VCI formats for that object
- `Workspace.ExportObject(obj, relativeDir, fileNameWithoutExtension, fileFormat)` — exports and maps an object
- `Workspace.ConnectObject(obj, relativeDir, fileNameWithoutExtension, fileFormat)` — links an object to an existing file
- `MappedObject.Synchronize(SynchronizationMode)` — runs a VCI export/import sync

### Work with Multiuser Local Sessions (`LocalSession`)

**Description:** Multiuser local sessions are exposed on `TiaPortal.LocalSessions` rather than `TiaPortal.Projects`. Always check `IsUptoDate()` before committing, and distinguish `Save()` from `Close()`.

**Example:**

```csharp
LocalSession localSession = tiaPortal.LocalSessions.FirstOrDefault();
if (localSession == null) return;

MultiuserProject muProject = localSession.Project;

// Persist local edits to the local session file
localSession.Save();

// Verify the local session is up to date before committing to the server
if (localSession.IsUptoDate())
{
    int revision = localSession.CloseAndCommit("Automated update");
}
```

**Key Types and Methods:**
- `TiaPortal.LocalSessions` — active Multiuser local sessions
- `LocalSession.Project` — the `MultiuserProject` inside the local session
- `LocalSession.MarkingService` — service for managing Multiuser object markings
- `LocalSession.Save()` — saves changes to the local session
- `LocalSession.Close()` — closes the local session **without** saving unsaved changes
- `LocalSession.IsUptoDate()` — checks whether the local session matches the latest server revision
- `LocalSession.CloseAndCommit(comment)` — commits marked changes and closes the local session

> **Verification required:** Multiuser server connectivity, refresh, and marking workflows require a configured TIA Portal Multiuser Server for live verification.

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| `project.GetService<VersionControlInterface>()` | Obtain VCI service on a project |
| `vci.WorkspaceGroup.Workspaces` | Enumerate configured VCI workspaces |
| `workspace.GetSupportedFileFormats(obj)` | List valid VCI export formats for an object |
| `workspace.ExportObject(...)` / `ConnectObject(...)` | Map an engineering object into a workspace |
| `mapped.GetStatus()` / `mapped.Synchronize(...)` | Compare or synchronize mapped VCI objects |
| `tiaPortal.LocalSessions` | Access open Multiuser local sessions |
| `localSession.Save()` / `IsUptoDate()` / `CloseAndCommit(comment)` | Persist, validate, and commit Multiuser work |

## Related Files

- [`session-and-project`](../session-and-project/SKILL.md) — standard single-user `TiaPortal.Projects` lifecycle
- [`simatic-sd`](../simatic-sd/SKILL.md) — SIMATIC SD document format often used alongside VCI

## Exception Handling

- Calling `LocalSession.Close()` without `Save()` discards unsaved local edits silently; always save explicitly when changes must be kept.
- `LocalSession.CloseAndCommit(comment)` fails if the session is out of date (`IsUptoDate() == false`) or if server connectivity is unavailable.
- `Workspace.ExportObject` / `Synchronize` throw `EngineeringException` if the target file format is unsupported for the object or if the workspace path is invalid.
