---
name: parameters
description: Drive parameters for SINAMICS drives. Use when reading/writing parameters, BiCo wiring, accessing parameters by index or name, and manipulating parameter bits.
metadata:
  siemens-depends-on: "openness-base, drive-objects"
---

# Parameters

## Overview

Drive parameters in SINAMICS drives are accessed through two collections on a `DriveObject`:
- **`Parameters`** (`DriveParameterComposition`): all accessible and writable `DriveParameter` objects (plus BiCo connector sources assignable to `.Value`).
- **`ReadParameters`** (`ReadDriveParameterComposition`): all readable `ReadDriveParameter` objects, including read-only `p`-parameters (e.g., configuration parameters not exposed as writable in `Parameters`) and `r`-parameters.

Parameters can be retrieved by numeric index, by string name (e.g., `"r945[2]"`), or via `Find(index, subindex)` for BiCo wiring. Parameter bits provide granular control, enabling individual bit toggling for safety activation and feature flags.

## Required Namespaces

```csharp
using System.Linq;
using Siemens.Engineering;
using Siemens.Engineering.MC.Drives;
```

## Required Assemblies

- `Siemens.Engineering.Base.dll`
- `Siemens.Engineering.Step7.dll`
- `Siemens.Engineering.Startdrive.dll`

## Common Patterns

### BiCo Parameter Wiring

**Description:** Find a BiCo parameter by index and subindex, locate a target parameter bit, and assign the bit as the BiCo value. This creates a cross-wiring connection between parameters.

**Example:**

```csharp
var bicoParameter = redAxis.GetService<DriveObjectContainer>()
    .DriveObjects.First()
    .Parameters.Find(840, 0);

var connectedParameter = parameterBits.First(
    x => x.Name.Substring(x.Name.IndexOf('.') + 1) == "7");

bicoParameter.Value = connectedParameter;
```

**Key Types and Methods:**
- `Parameters.Find(index, subindex)` — locate a BiCo-capable parameter by numeric address
- `Parameter.Value` — assign a `ParameterBit` reference as the BiCo source
- `ParameterBits` — collection of available bit references for wiring

### Read Parameter Value

**Description:** Read the current value of a drive parameter by accessing its `.Value` property. This is the most common parameter operation — retrieving the current setting of a parameter like `r945` (motor rated current) or any other read/writable parameter.

**Example:**

```csharp
var parameter = driveObject.Parameters.Find("r945[2]");
if (parameter != null)
{
    var currentValue = parameter.Value;
    Console.WriteLine($"Parameter {parameter.Name} = {currentValue}");
}
```

**Key Types and Methods:**
- `Parameter.Value` — get the current value of the parameter
- `Parameter.Name` — the SINAMICS parameter name (e.g., `"r945[2]"`)

### Parameter Access by Index

**Description:** Access a drive parameter via numeric index from the `Parameters` collection. Direct index access is the fastest way to retrieve a known parameter.

**Example:**

```csharp
var parameters = driveObject.Parameters;
var parameterViaIndexAccess = parameters[100];
```

**Key Types and Methods:**
- `Parameters[index]` — indexer to retrieve a parameter by numeric ID
- `Parameter` — the returned parameter object with `.Value`, `.Name`, `.Bits`

### Parameter Access by String Name

**Description:** Find a parameter using `Parameters.Find(string)` with the parameter name, e.g., `"r945[2]"` for read-only parameters or `"p999"` for writable ones.

**Example:**

```csharp
var parameterViaStringAccess = parameters.Find("r945[2]");
```

**Key Types and Methods:**
- `Parameters.Find(name)` — locate parameter by SINAMICS naming convention
- Read parameters use `"r"` prefix; write parameters use `"p"` prefix

### `Parameters` vs. `ReadParameters`

| Collection | Element Type | Contains | Writable? |
|---|---|---|---|
| `driveObject.Parameters` | `DriveParameter` | Accessible & writable parameters (and BiCo connector sources) | Yes (for writable `p`-parameters) |
| `driveObject.ReadParameters` | `ReadDriveParameter` | All readable parameters (superset: includes read-only `p`-parameters and `r`-parameters) | No (read-only) |

- Always query `Parameters` for writes and BiCo assignments (`ReadDriveParameter` cannot be written or assigned as a BiCo value).
- When `Parameters.Find(...)` returns `null` during a write, check `ReadParameters.Find(...)` to distinguish **exists/readable but not writable via `Parameters`** (e.g., read-only configuration `p`-parameters) from **absent on this drive object**.
- Because `ReadParameters` is typically larger than `Parameters` (e.g., ~7,000 vs. ~6,500 on S120; ~7,350 vs. ~6,090 on G220; ~4,450 vs. ~3,220 on S210), avoid enumerating it eagerly when only a few misses occur.

### Read Fallback When a `p` Identifier Is Missing

This fallback applies to **all `p` drive-parameter identifiers**, not only `p9`.
When a `p` identifier cannot be found, also try the corresponding `r` identifier
for **read access**, preserving the parameter number and any subindex:
`p<number>` -> `r<number>`, or `p<number>[<index>]` ->
`r<number>[<index>]`. For example, `p9[0]` -> `r9[0]`. This is a lookup sequence,
not a claim that both forms exist on every drive.

1. Use a read-capable API or collection, such as `ReadParameters`; absence from
   a writable-parameter collection alone does not establish that the parameter
   cannot be read.
2. Retry name-based lookup with the `r` identifier. Some Openness lookups
   normalize both prefixes to the same numeric lookup; do not treat that retry
   as an independent lookup if the API does not distinguish them.
3. Report the identifier, lookup result, and readable value separately from
   writability; lookup failure alone does not establish that a parameter is
   writable or absent from the drive.

**A successful `r` lookup does not resolve a failed write to the `p` identifier.**
Do not substitute the read-only result as a writable parameter, attempt a write
through it, or report the requested setting as applied. Preserve the unavailable
or failed-write diagnostic until a supported writable route is verified.

### Parameter Bit Access by Name

**Description:** Access a specific bit of a parameter via the `.Bits` collection and filter by the fully qualified bit name (e.g., `"p9603.1"`). Setting bit values enables individual features like safety functions.

**Example:**

```csharp
parameters.Find("p9603").Bits
    .Single(x => x.Name == "p9603.1")
    .Value = 1;
```

**Key Types and Methods:**
- `Parameter.Bits` — collection of individual bits within a parameter
- `Bit.Name` — fully qualified name in `"parameter.bit"` format
- `Bit.Value` — set or read the bit value (0 or 1)

### Lookup & IPC Performance (TIA Portal V21)

Empirically verified on TIA Portal V21 Startdrive (`S120`, `G220`, `S210`):

- **`Find(string)` and `Find(int, int)` are both O(N) linear scans** (~7–62 ms per call depending on parameter number, drive size, and hit/miss). `Find(int, int)` offers no asymptotic advantage over `Find(string)`.
- **Hybrid threshold for bulk writes**: Enumerating `Parameters` via `foreach` into a `Dictionary<string, DriveParameter>` costs ~3.7–8.9 s once, after which lookups are O(1) (< 0.1 ms for 400 parameters). Use direct `Find(...)` below ~200 lookups so small/medium batches do not regress, and build the dictionary only at ≥ 200 lookups. Index `ReadParameters` only lazily after repeated misses when enough lookups remain.
- **Read IPC properties once**: Cache `string name = parameter.Name;` inside `foreach` loops (reading `parameter.Name` twice doubles dictionary-build time) and cache `object currentValue = parameter.Value;` before comparing and inspecting `currentValue.GetType()` (~50% faster than reading `.Value` twice).
- **Avoid unnecessary per-write `DriveObjectContainer` re-fetches**: Re-fetching `doDeviceItem.GetService<DriveObjectContainer>().DriveObjects.SingleOrDefault()` costs ~10 ms/call. Cached `DriveObject` / `DriveParameter` proxies stay valid across ordinary scalar parameter writes; however, there is **no exhaustive Openness list** of structural parameters that rebuild or invalidate the parameter set (examples include commissioning, activation, motor-calculation, telegram, and factory-reset parameters such as `p10`, `p105`, `p340`, `p922`, `p970`). Invalidate and re-fetch after known structural/mode/telegram/reset writes, and re-fetch as a fallback if a cached proxy throws a stale/disposed error on subsequent access.
- **Choose the smallest readout scope & avoid double sweeps**: Use `Parameters` when only writable/configurable parameters are needed, or `ReadParameters` when all readable (`p*` and `r*`) parameters are needed. Do **not** enumerate `Parameters` on top of `ReadParameters` in full-read mode — the second sweep costs tens of seconds per project for almost no additional data.
- **Deduplicate identical `DriveObject` proxies within a session**: Multiple sub-`DeviceItem`s under a drive station can expose `DriveObjectContainer` pointing to the same underlying `DriveObject` (`.Equals(...)` is `true` within the same session). Cache materialized parameters per `DriveObject` proxy and reuse them for secondary references (never poison the cache on fault, and never use `.Equals(...)` across separate TIA Portal processes).
- **O(1) BiCo target resolution**: BiCo values are `InstanceRepresentation` references to another parameter (e.g., `r722.0`). Never call `IEngineeringObject.Parent` on them (its getter can crash TIA Portal). Instead:
  1. Index enumerated parameter nodes in a `Dictionary<string, ...>` (`OrdinalIgnoreCase`) during the sweep so plain targets (`p1000`, `r52[0]`) resolve in O(1).
  2. Short-circuit negative misses immediately when `ReadParameters` was already enumerated.
  3. For dotted bit targets (`r722.0`), split into base name (`r722`) + bit suffix (`0`), look up the cached base parameter, and inspect its `.Bits` instead of scanning the full parameter list.
  4. In writable-only mode, cache `ReadParameters.Find(baseName)` per `(driveObject, baseName)` (including negative misses) so repeated references to `r722.0`, `r722.1`, … hit memory.

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| `driveObject.Parameters` | Accessible & writable `DriveParameter`s (plus BiCo sources) |
| `driveObject.ReadParameters` | All readable `ReadDriveParameter`s (superset; read-only) |
| `Parameter.Value` (read) | Read the current value of a parameter (cache in a local variable) |
| `Parameters.Find(index, subindex)` | Locate BiCo parameter by numeric address (O(N) linear scan) |
| `Parameters[index]` | Direct index access to a parameter |
| `Parameters.Find("r945[2]")` | Find parameter by string name (O(N) linear scan) |
| Missing `p` identifier -> read lookup of the corresponding `r` identifier | Applies to all parameter numbers/subindices; does not establish writability |
| `Parameter.Bits.Single(x => x.Name == "p9603.1").Value` | Access and set individual parameter bits |
| `Parameter.Value = bit` | Assign a BiCo wiring connection |

## Related Files

- [`drive-objects`](../drive-objects/SKILL.md) — obtaining the `DriveObject` whose `Parameters` collection you access
- [`performance-and-caching`](../performance-and-caching/SKILL.md) — general Openness IPC batching and caching patterns
- [`safety-commissioning`](../safety-commissioning/SKILL.md) — uses parameter bit writes (e.g., `p9603`, `p9604`) to activate safety functions
- [`telegrams`](../telegrams/SKILL.md) — telegram configuration interacts with parameter-based addressing
- [`hardware-and-modules`](../hardware-and-modules/SKILL.md) — hardware projection sets configuration entries that map to parameters

## Exception Handling

- `Parameters.Find(string)` returns `null` if the parameter name does not exist. Always check for null before accessing properties.
- For a missing `p` identifier, follow the read-only `r` fallback above before concluding that no read access exists.
- `Parameters[index]` throws `IndexOutOfRangeException` for invalid parameter numbers.
- `Parameter.Bits.Single()` throws `InvalidOperationException` if the bit name is not found. Use `FirstOrDefault()` with null checks for robust code.
- Writing to read-only parameters (e.g., `"r..."` prefix) throws `EngineeringException`. Only `"p..."` parameters are writable.
- BiCo wiring requires both source and target to support BiCo. Verify BiCo capability before assignment.
