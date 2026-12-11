---
name: performance-and-caching
description: Performance design and caching patterns for TIA Portal Openness applications. Use when an app feels slow, when navigating deep object chains in loops, when minimizing GetHashCode/Equals/GetAttributeInfos/HardwareCatalog.Find IPC round-trips, when designing proxy/path/attribute/catalog caches and invalidation rules, or when reading/writing many attributes at once.
metadata:
  siemens-depends-on: "openness-base"
---

# Performance and Caching

## Overview

TIA Portal Openness has **no built-in cache**. Every method call, property get/set, collection navigation (including indexers like `[0]`), and even `IEngineeringObject.Equals()` (~1.2 ms) and `GetHashCode()` (~3 ms) is a live inter-process `.NET Remoting` call to the TIA Portal process, including serialization and deserialization. Performance is entirely the application's design responsibility: build your own model/cache layer, minimize IPC round-trips, batch reads and writes, and invalidate caches accurately on mutations.

> For reusable, drop-in C# implementations of the caching helpers described below (`ReferenceIdentityComparer`, `ReferenceMemo`, two-tier proxy cache, epoch-tracked `AttributeNameCache`, `OpennessPathCache`, and catalog fingerprinting), see [`references/caching-patterns.md`](references/caching-patterns.md).

## Required Namespaces

```csharp
using Siemens.Engineering;
```

## Common Patterns

### Build Your Own Model and Cache Layer

**Description:** Do not read Openness objects directly from UI/business logic on every access. Walk the tree once, copy the data you need into your own plain model classes, and read from that cache afterward. This also decouples your app from Openness type/version changes and lets you translate technical Openness names into user-friendly labels.

**Example:**

```csharp
// Your own lightweight model, populated once
internal sealed class DeviceModel
{
    public string Name { get; init; }
    public string TypeIdentifier { get; init; }
}

List<DeviceModel> CacheDevices(DeviceComposition devices)
{
    var result = new List<DeviceModel>();
    foreach (Device device in devices)
    {
        result.Add(new DeviceModel { Name = device.Name, TypeIdentifier = device.TypeIdentifier });
    }
    return result; // subsequent reads hit this list, not TIA Portal
}
```

**Key points:**
- Read once per session (or per `ExclusiveAccess` window), then serve reads from your own model.
- Build a **top-down** tree cache: don't re-navigate `Parent` when you already came from the parent — hold the reference instead.
- Keep at most **500,000** .NET references to Openness objects (the maximum supported limit).
- Expect high *reported* RAM usage — managed memory is released on the .NET runtime's own GC schedule, not immediately.

### Cache the Navigation Chain — Don't Chain Live Property Access

**Description:** Compositions and associations (e.g. `Projects`, `Devices`) are live too. Every `.` hop and every `[ ]` indexer is its own inter-process round-trip. A single chained expression can fire many live calls; inside a loop over thousands of objects this dominates runtime.

**Anti-pattern:**

```csharp
// One innocent-looking line = many live IPC calls (one per hop / indexer)
string deviceName = tiaPortal.Projects[0].Devices[0].Name;
```

**Correct pattern:**

```csharp
// Cache each step in a local variable, then read once
ProjectComposition projects = tiaPortal.Projects;
Project project = projects[0];
DeviceComposition devices = project.Devices;
Device device = devices[0];
string deviceName = device.Name;
```

**Key points:**
- Hold each composition and object in a local variable; reuse the cached reference instead of re-walking the tree.
- Avoid LINQ over live Openness collections where possible — each enumeration pass re-queries live (faster since V21 for simple LINQ, but still not free).

### Bulk Read/Write with GetAttributes / SetAttributes

**Description:** Reading or writing properties one at a time (`obj.SomeProperty`) issues one live call per property. `GetAttributes()` and `SetAttributes()` read or write many named attributes of an object in a **single** call.

**Example:**

```csharp
// Instead of: name = obj.GetAttribute("Name"); comment = obj.GetAttribute("Comment"); ...
IDictionary<string, object> values = obj.GetAttributes("Name", "Comment", "Author");

// Instead of: obj.SetAttribute("Name", newName); obj.SetAttribute("Comment", newComment);
obj.SetAttributes(new Dictionary<string, object>
{
    ["Name"] = newName,
    ["Comment"] = newComment,
});
```

**Key Types and Methods:**
- `IEngineeringObject.GetAttributes(params string[])` — bulk attribute read in a single round-trip
- `IEngineeringObject.SetAttributes(IDictionary<string, object>)` — bulk attribute write in a single round-trip

### Bulk attribute reads — prefer per-name batching

**Description:** For snapshot-style or inspection-style bulk reads, the safest high-throughput pattern is: discover names with `GetAttributeInfos()`, then issue **one** `GetAttributes(names)` call per object and cache that result **per instance**.

**Recommended pattern:**
- Build the attribute-name list from `GetAttributeInfos()`.
- Batch-read those names with `GetAttributes(names)`.
- Cache the resulting values per object instance and reuse that cache for later attribute lookups.
- If one name faults, fall back only for that name instead of abandoning batching for the whole object.
- **Attribute-first ordering**: Populate the per-instance attribute cache *before* computing IDs that read `Name` and `TypeIdentifier`, so both come from memory instead of extra `GetAttribute` IPC calls.
- **Fixed-name leaf batching**: For high-cardinality drive parameter leaves (`DriveParameter`, `ReadDriveParameter`), skip `GetAttributeInfos()` and call `GetAttributes(new[] { "Name", "Number", "Value" })` directly (with fallback on error) to avoid reading 7 static catalog-metadata attributes per parameter.
- **Narrow leaf allowlist for `GetAttributes(AttributeAccessOptions)`**: While banned for general and hardware objects (see below), `GetAttributes(AttributeAccessOptions)` is empirically safe on verified non-hardware leaf types without `IsBuiltIn`/`Parent` crash-risk attributes (`DriveParameter`, `SW.Blocks.Interface.Member`) — **provided** you skip `InstanceRepresentation<IObjectContract>` wrapper values (such as BiCo targets) instead of letting them trigger a full `GetAttributeInfos()` + `GetAttributes(names)` fallback.

**Important rules:**
- Do **not** cache attribute-name lists per CLR type. Different instances of the same runtime type can legitimately expose different attribute sets, so a per-type cache is a correctness bug.
- **Never skip `TypeIdentifier` on `Siemens.Engineering.HW.Subnet`**: When building absent-probe skip lists for `TypeIdentifier` (safe for types like `DriveParameter`, `HW.Address`, `HW.Node`, `NetworkInterface`, `PlcSoftware`, PLC blocks/tags/types, and provider services), never include `HW.Subnet` — it exposes a real `TypeIdentifier` (e.g., `System:Subnet.Ethernet`). Verify every skip-list entry empirically on live TIA Portal.
- Device-specific hard-crash exclusions and the evidence required before adding them are documented in [`crash-diagnosis`](../crash-diagnosis/SKILL.md); per-name `GetAttributes(names)` remains the recommended snapshot pattern.
- When diagnosing crash-risk services or attributes on specific device families, keep the skip-list / breadcrumb strategy from [`crash-diagnosis`](../crash-diagnosis/SKILL.md) alongside your batching logic.

### Do NOT use `GetAttributes(AttributeAccessOptions)` for general/hardware snapshots

`IEngineeringObject.GetAttributes(AttributeAccessOptions)` (`[Flags]` `None`, `ReadOnly`, `WriteOnly`, `ReadWrite`) returns names and values in one call and looks like the ideal fast path. Measured on a TIA V21 project and diffed against a known-good snapshot, it is **not** a safe bulk-read path for general or hardware objects (use it only on the narrow verified leaf allowlist above):

1. With `None`, attributes are dropped (lossy).
2. The output is not equivalent to `GetAttributes(names)`:
   - Enum values such as `Access`, `MemoryLayout`, `ProgrammingLanguage` and `Classification` are serialized differently.
   - The attribute set differs: it adds navigators (`Container`, `Items`, `Ports`, `Nodes`, `IoSystems`, `Interface`, `CommentML`) and drops others (`SharedDeviceAssignmentTarget`).
3. On general/hardware objects it gives no net speedup and can trigger device-specific crashes (e.g., G120C); matching the correct attribute set still requires `GetAttributeInfos()`, which is what the overload was meant to avoid.

### Validate every read optimization by output parity

Diff any change meant to speed up reads against a known-good snapshot of the same project. A faster read that changes the output is a regression, not an optimization. For example, a per-CLR-type attribute-name cache looked faster but was slower, because batch faults triggered per-attribute fallback, and it produced wrong output.

Measured on one V21 project:
- Batched per-object `GetAttributes(names)` cut wall-clock time by about 38%.
- A per-instance `Name`/`TypeIdentifier` memo removed about half of the calls.

### Re-fetch Objects Fast — ObjectIdentifierProvider (V21+)

**Description:** `ObjectIdentifierProvider` gives each engineering object a stable, project-unique ID. Use it to re-fetch the same object later — even after closing and reopening the project — instead of re-walking the whole tree to relocate it.

**Example:**

```csharp
ObjectIdentifierProvider idProvider = someObject.GetService<ObjectIdentifierProvider>();
string stableId = idProvider.GetIdentifier();

// ... later, possibly after reopening the project ...
IEngineeringObject sameObject = idProvider.GetObject(stableId, project);
```

**Key Types and Methods:**
- `ObjectIdentifierProvider` — service exposing a stable, project-unique identifier per object
- Available since TIA Portal V21

### Skip the Search Index During Bulk Changes

**Description:** The TIA Portal setting `SearchInProject` builds the in-project search index on every change, behind the GUI. During massive programmatic project changes this adds significant overhead. Disable it for the duration of bulk operations via Openness, or let the user control it.

**Key points:**
- Toggle the setting via Openness before bulk edits and restore it afterward (or leave the choice to the user).
- Re-enabling it triggers a (one-time) index rebuild.

### Proxy Identity, `GetHashCode()` / `Equals()` IPC, and Two-Tier Caching

**Description:** `IEngineeringObject.GetHashCode()` (~3 ms) and `Equals()` (~1.2 ms) are remote IPC calls, and Openness CLR proxies are **not canonical** (two distinct proxy instances can represent the same underlying TIA Portal object). A standard `Dictionary<IEngineeringObject, T>` with the default comparer can be as slow as the remote reads it tries to cache, while blindly replacing `Equals()` with `ReferenceEquals()` breaks when proxies alias.

**Recommended patterns:**
- **Single-pass read-only memos**: Key caches with a reference-identity comparer (`RuntimeHelpers.GetHashCode` + `ReferenceEquals`) when proxy references are stable within one pass.
- **Two-tier alias-safe cache (`byRef` + `byValue`)**: Pair a fast reference-keyed front dictionary (`0` IPC on hit) with a value-equality backing dictionary (resolves aliased proxies and promotes them into `byRef`). On invalidation, remove the key from `byValue` **and clear `byRef`** so aliased proxies never observe stale data.
- **Keyed bucketing before remote `Equals()`**: Always short-circuit `ReferenceEquals(a, b)` first. When matching large sets of objects (such as channels, addresses, or device items), partition candidates by cheap invariant keys (e.g., `("Ch", channel.Number, ownerName)`, `("Ad", address.IoType, ownerName)`, `("Di", item.Name)`) and memoize known-different pairs so remote `Equals()` runs only within the same bucket. On large projects, keyed bucketing can cut matching time by an order of magnitude (measured up to ~60×).
- **Composite proxy hashing & leaf-map scoping**: When wrapping proxies in value-keyed maps, combine `(Name, TypeIdentifier, IEngineeringObject.GetHashCode())` so same-named services do not collide into $O(N^2)$ `Equals()` buckets and feature facades (`UmacDevice`, `ModuleAccessPoint`) do not collide with their owning `Device`/`DeviceItem`. Never register high-cardinality leaves (`DriveParameter`, `SW.Blocks.Interface.Member`, UDT members) in global `IEngineeringObject`-keyed identity maps.

### Typed Property Fast Paths Over Generic `GetAttribute()`

**Description:** Generic `TryGetAttribute("Name", ...)` / `TryGetAttribute("Label", ...)` probes attribute metadata remotely even on types that expose a direct `.Name` property or never support `Name`/`Label`.

**Recommended pattern:**
- Short-circuit known non-applicable types immediately (e.g., `Channel`, `Address`, `IEngineeringComposition` have no `Name`; `Project`, `Device`, `DeviceGroup`, `Subnet`, `Node`, `IoSystem`, `IoController`, `IoConnector`, `PlcBlock`, `PlcType`, `PlcTagTable`, `PlcSoftware`, `PlcUnit` have no `Label`).
- Pattern-match concrete SDK types (`Project`, `Device`, `DeviceItem`, `Subnet`, `Node`, `IoSystem`, `PlcBlock`, `PlcType`, `PlcTagTable`, `PlcSoftware`, `PlcUnit`, etc.) to read `.Name` directly.
- Fall back to `GetAttribute()` only for unknown/generic `IEngineeringObject` types.

### Pre-Filter Candidates, Cache Services, and Epoch-Track Attribute Writes

**Description:** Attribute and service discovery loops often waste most of their IPC calls on objects that will be discarded anyway.

**Recommended patterns:**
- **Evaluate cheap local exclusions before remote calls**: Reject excluded types (such as `IEngineeringService` or transient/online/action-only/tool-status services like `OnlineProvider`, `RHOnlineProvider`, `DownloadProvider`, `RHDownloadProvider`, `ICompilable`, `SafetyAcceptanceTestProvider`, `SafetyPrintout`, `ParameterUploadProvider`, `StationUploadProvider`, `GsdExportProvider`, `FingerprintDataProvider`, `OnlineDriveObjectContainer`, `ModuleDescriptionUpdater`, `SubnetOwner`, `LibraryTypeInstanceInfo`) *before* calling `GetAttributeInfos()` or `GetService<T>()`. Filtering first cut remote attribute-name loads by ~58% on a large project.
- **Cache `GetService<T>()` and `GetServiceInfos()` per node**: Cache `GetService<T>()` results per proxy during read-only passes (e.g., `CustomIdentityProvider`, `NetworkInterface`), and retain the `Type` descriptors returned by `GetServiceInfos()` alongside their names so `GetServiceByTypeName` never re-issues `GetServiceInfos()` IPC on every lookup.
- **Epoch-tracked per-instance `AttributeNameCache`**: Cache `GetAttributeInfos()` per object instance between writes, and call `Clear()` (incrementing a `Version` counter) before every write attempt—because setting one attribute in TIA Portal can dynamically add or remove attributes on the same or sibling objects. In multi-candidate loops, re-verify attribute availability whenever `Version` changed since filtering.

### Single-Walk Tree Indexes, Shared Path Memoization, and Scoped Invalidation

**Description:** Repeatedly calling `DeviceItems`, `Channels`, `Addresses`, or `Parents()` inside loops causes quadratic remote traversals.

**Recommended patterns:**
- **Never double-enumerate lazy Openness queries**: Avoid `if (items.Any()) list.AddRange(items);`—materialize once. Walk `Device.DeviceItems` once per device into a relation index storing flat `AllItems`, parent links, descendant slices, and `HasDeviceItems`.
- **Shared ancestor-chain path memoization**: Cache `(Parent, Segment, FullChain)` per object so sibling items walk upward only until hitting a cached ancestor; clear before any `Name` write or hierarchy mutation.
- **Station-scoped, write-aware invalidation**: Scope container/service memos (`DeviceItems`, `Channels`, `Addresses`, `Services`) per top-level station/device rather than globally. Skip container invalidation on proven non-structural scalar writes:
  - Metadata: `Name`, `Label`, `Comment`, `Author` (invalidate only name/label/path caches)
  - `Node` network scalars: `Address`, `SubnetMask`, `UseRouter`, `RouterAddress`, `PnDeviceName`, `PnDeviceNameAutoGeneration`, `UseIsoProtocol`, `MacAddress`, `UseMacAddress`
  - `Address.StartAddress` and `Channel` attributes
- **Coupled renames**: Renaming a CPU can implicitly rename its `PlcSoftware` or affect aliased proxies. Invalidate cached names and disable cached-name skips within a station once a rename succeeds.

### Hardware Plugging and Network Pass Caching

- **Plugging (`CanPlugNew` / `PlugNew`)**:
  - On single-rack stations, probe the direct rack/mounting rail first while keeping other containers as fallbacks.
  - Track occupied concrete slot positions per container, **excluding virtual slot `65535`** ("next free" in drive/Startdrive configurations—never mark `65535` as occupied).
  - Invalidate the container's cached plug locations and rejections on every successful plug (and clear all on virtual-slot, implicit-rack, or multi-axis mutations).
- **Network passes**:
  - Cache `NetworkInterface` collections (`Nodes`, `IoControllers`, `IoConnectors`) in a write-through state wrapper for the duration of a network-connection pass.
  - Cache `IoSystem` lookups by the owning `IoController` (via `IoController.IoSystem`) on multi-PLC subnets, since two controllers on one shared subnet can own distinct `IoSystem`s with identical `Name` and `Number = 100` (see [`networks-and-drivecliq`](../networks-and-drivecliq/SKILL.md)). Only key by `(Subnet, IoSystemName, UseFirstForDefault)` when IO-system names are guaranteed unique per subnet, and record the **actual** `IoSystem.Name` returned after creation.

### Hardware Catalog Caching (In-Memory + Opt-In Persistent Disk Cache)

- **Per-run in-memory cache**: Cache `HardwareCatalog.Find()` results in memory for the duration of a run (safe by default).
- **Persistent on-disk cache (opt-in only)**:
  - Keep disabled by default and restrict strictly to **new-project** workflows (existing projects can contain project-local embedded GSDs that differ from the global catalog).
  - Exclude ambiguous multi-hit GSD resolutions.
  - Fingerprint the environment with SHA-256 over `SchemaVersion`, TIA major version, **calling assembly `ModuleVersionId` (MVID)** (so rebuilds/bugfixes automatically invalidate stale positive or negative entries), Openness assembly version/size/mtime, TIA global catalog/HSP/Data directories, HKLM `SOFTWARE\Siemens\Automation\_InstalledSW`, and normalized project GSD folders.
  - **Fail closed**: If fingerprinting hits any I/O or registry error, return `null` and disable disk caching.

### Multi-Instance Parallel Readout

- A single TIA Portal instance executes operations strictly one after another; calling one `TiaPortal` instance from multiple threads will not speed up readouts.
- To parallelize large project readouts, launch independent **MTA** worker threads (see [`threading-and-concurrency`](../threading-and-concurrency/SKILL.md) — background STA threads have no message pump and stall Openness IPC) or separate worker processes, each backed by its own **separate TIA Portal process** opening a **separate on-disk copy** of the project, then merge results deterministically using **canonical path identities** (never `.Equals()` across processes).
- Run benchmarks in **Release** mode with **no debugger attached** (an attached debugger adds CLR remoting/notification overhead that distorts timings).

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| Own model/cache classes | Avoid repeated live reads; decouple from Openness types/versions |
| Cache navigation chain in locals | Avoid one live call per `.` hop / `[ ]` indexer |
| `ReferenceIdentityComparer` + two-tier cache | Avoid ~3 ms `GetHashCode()` / ~1.2 ms `Equals()` IPC while handling proxy aliases |
| Keyed bucketing + `ReferenceEquals` | Eliminate $O(N \times M)$ remote `Equals()` calls when matching large object sets |
| Typed property fast paths | Read `.Name` directly on concrete SDK types; skip known-absent `Name`/`Label` probes |
| Pre-filter + epoch-tracked `AttributeNameCache` | Skip excluded services before `GetAttributeInfos()`; invalidate on every write attempt |
| Single-walk tree & shared path cache | Traverse `DeviceItems` and `Parents()` once; scope invalidation per station |
| `GetAttributes()` / `SetAttributes()` | Bulk read/write many properties in one round-trip |
| Opt-in fingerprinted catalog cache | Reuse `HardwareCatalog.Find()` safely across runs (new projects only, MVID-fingerprinted) |
| `ObjectIdentifierProvider` | Stable ID to re-fetch an object later, even across sessions |
| `SearchInProject` toggle | Disable index building during massive bulk changes |
| 500,000 references | Maximum supported number of live .NET references to Openness objects |

## Related Files

- [`references/caching-patterns.md`](references/caching-patterns.md) — reusable C# implementations (`ReferenceIdentityComparer`, `ReferenceMemo`, two-tier proxy cache, `AttributeNameCache`, `OpennessPathCache`, catalog fingerprinting)
- [`openness-testing`](../openness-testing/SKILL.md) — NUnit `CallContext` (`ILogicalThreadAffinative`) .NET Remoting 3–5× slowdown in tests and how to strip it
- [`engineering-objects`](../engineering-objects/SKILL.md) — `ExclusiveAccess` and `Transactions`, which should wrap heavy bulk operations
- [`threading-and-concurrency`](../threading-and-concurrency/SKILL.md) — thread-affinity rules that also affect how you structure a cache layer
- [`object-tree-walking`](../object-tree-walking/SKILL.md) — schema-free traversal patterns; combine with caching to walk the tree once
- [`crash-diagnosis`](../crash-diagnosis/SKILL.md) — hard-crash skip-list and localization patterns for crash-prone services or attributes
- [`change-detection`](../change-detection/SKILL.md) — detecting what changed instead of re-reading the whole project

## Exception Handling

- `GetAttributes()` / `SetAttributes()` throw if any requested attribute name does not exist on the object — validate with `GetAttributeInfos()` first when attribute names are dynamic.
- Exceeding practical reference limits (approaching 500,000 live proxies) can cause severe slowdowns or memory pressure; prefer releasing/re-fetching via `ObjectIdentifierProvider` over holding every object for the app's lifetime.
