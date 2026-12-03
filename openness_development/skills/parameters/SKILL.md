---
name: parameters
description: Drive parameters for SINAMICS drives. Use when reading/writing parameters, BiCo wiring, accessing parameters by index or name, and manipulating parameter bits.
metadata:
  siemens-depends-on: "openness-base, drive-objects"
---

# Parameters

## Overview

Drive parameters in SINAMICS drives are accessed through the `Parameters` collection on a `DriveObject`. Parameters can be retrieved by numeric index, by string name (e.g., `"r945[2]"`), or via `Find(index, subindex)` for BiCo wiring. Parameter bits provide granular control, enabling individual bit toggling for safety activation and feature flags.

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
2. Retry name-based lookup with the `r` identifier. Some native backends normalize
   both prefixes to the same numeric lookup; do not describe that retry as an
   independent lookup if the backend does not distinguish them.
3. If native access is unavailable and a trusted ParameterProvider is already
   configured, check its read/advanced-parameter lookup with the `r` identifier.
   The provider may expose read access unavailable through the native lookup,
   but success is not guaranteed. Do not silently install, enable, or reconfigure
   a provider.
4. Report the identifier, backend, lookup result, and readable value separately
   from writability. If the provider was unavailable or not queried, say so;
   native lookup failure alone is not proof of absence from the drive.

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

## Quick Reference

| Method/Pattern | Purpose |
|---|---|
| `Parameter.Value` (read) | Read the current value of a parameter |
| `Parameters.Find(index, subindex)` | Locate BiCo parameter by numeric address |
| `Parameters[index]` | Direct index access to a parameter |
| `Parameters.Find("r945[2]")` | Find parameter by string name |
| Missing `p` identifier -> read lookup of the corresponding `r` identifier | Applies to all parameter numbers/subindices; optionally use a configured ParameterProvider; does not establish writability |
| `Parameter.Bits.Single(x => x.Name == "p9603.1").Value` | Access and set individual parameter bits |
| `Parameter.Value = bit` | Assign a BiCo wiring connection |

## Related Files

- [`drive-objects`](../drive-objects/SKILL.md) — obtaining the `DriveObject` whose `Parameters` collection you access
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
