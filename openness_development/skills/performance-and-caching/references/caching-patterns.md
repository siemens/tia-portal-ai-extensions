# Reusable C# Caching Patterns for TIA Portal Openness

Drop-in, project-agnostic C# reference implementations for the patterns summarized in [`SKILL.md`](../SKILL.md). All examples target .NET Framework 4.8 (`net48`) with TIA Portal Openness.

---

## 1. Reference-Identity Comparer & Single-Pass Memo

Avoids remote `IEngineeringObject.GetHashCode()` (~3 ms) and `Equals()` (~1.2 ms) IPC calls when keys are Openness proxies within a read-only pass.

```csharp
using System;
using System.Collections.Generic;
using System.Runtime.CompilerServices;

internal sealed class ReferenceIdentityComparer<T> : IEqualityComparer<T> where T : class
{
    public static readonly ReferenceIdentityComparer<T> Instance = new ReferenceIdentityComparer<T>();

    private ReferenceIdentityComparer() { }

    public bool Equals(T? x, T? y) => ReferenceEquals(x, y);

    public int GetHashCode(T obj) => obj == null ? 0 : RuntimeHelpers.GetHashCode(obj);
}

internal sealed class ReferenceMemo<TKey, TValue> where TKey : class
{
    private readonly Func<TKey, TValue> _factory;
    private readonly Dictionary<TKey, TValue> _values =
        new Dictionary<TKey, TValue>(ReferenceIdentityComparer<TKey>.Instance);

    public ReferenceMemo(Func<TKey, TValue> factory)
    {
        _factory = factory ?? throw new ArgumentNullException(nameof(factory));
    }

    public TValue Get(TKey key)
    {
        if (!_values.TryGetValue(key, out var value))
        {
            value = _factory(key);
            _values.Add(key, value);
        }
        return value;
    }

    public void Set(TKey key, TValue value) => _values[key] = value;
    public void Invalidate(TKey key) => _values.Remove(key);
    public void Clear() => _values.Clear();
}
```

---

## 2. Two-Tier Alias-Safe Cache (`byRef` + `byValue`)

Openness proxies are not canonical: two distinct CLR references can represent the same TIA Portal object. Use a `byRef` front dictionary for zero-IPC hits and a `byValue` backing dictionary to recognize aliases. On invalidation, remove from `byValue` **and clear `byRef`** so aliased proxies never observe stale data.

```csharp
using System;
using System.Collections.Generic;

internal sealed class TwoTierProxyCache<TKey, TValue> where TKey : class
{
    private readonly Func<TKey, TValue> _loader;
    private readonly Dictionary<TKey, TValue> _byRef =
        new Dictionary<TKey, TValue>(ReferenceIdentityComparer<TKey>.Instance);
    private readonly Dictionary<TKey, TValue> _byValue =
        new Dictionary<TKey, TValue>();

    public TwoTierProxyCache(Func<TKey, TValue> loader)
    {
        _loader = loader ?? throw new ArgumentNullException(nameof(loader));
    }

    public TValue Get(TKey key)
    {
        if (_byRef.TryGetValue(key, out var value) || _byValue.TryGetValue(key, out value))
        {
            _byRef[key] = value; // promote alias into zero-IPC front tier
            return value;
        }

        value = _loader(key);
        _byRef[key] = value;
        _byValue[key] = value;
        return value;
    }

    public void Invalidate(TKey key)
    {
        _byValue.Remove(key);
        _byRef.Clear(); // clears any other CLR proxy aliases for the same TIA object
    }

    public void Clear()
    {
        _byRef.Clear();
        _byValue.Clear();
    }
}
```

---

## 3. Keyed Bucketing Before Remote `Equals()`

When checking whether candidate Openness objects match or overlap an assigned set, partition by cheap invariant properties first and short-circuit `ReferenceEquals` before calling remote `Equals()`.

```csharp
using Siemens.Engineering;
using Siemens.Engineering.HW;

static bool IsSameObjectFast(IEngineeringObject? a, IEngineeringObject? b)
{
    if (ReferenceEquals(a, b))
    {
        return true;
    }
    if (a == null || b == null)
    {
        return false;
    }
    return a.Equals(b); // remote IPC fallback only for non-identical references
}

// Example invariant bucket key for read-only matching passes:
// - Channel  -> ("Ch", channel.Number, parentName)
// - Address  -> ("Ad", address.IoType, parentName)
// - Device   -> ("Dv", device.Name)
// - DeviceItem -> ("Di", deviceItem.Name)
// Only pairs sharing the same non-null bucket key invoke IsSameObjectFast().
```

---

## 4. Epoch-Tracked `AttributeNameCache`

Caches `GetAttributeInfos()` per object instance between writes. Always call `Clear()` before any write attempt because writing one attribute in TIA Portal can dynamically add or remove attributes on the same or sibling objects. Track `Version` in multi-candidate loops so later candidates re-verify availability if an earlier candidate mutated the project.

```csharp
using System;
using System.Collections.Generic;

internal sealed class AttributeNameCache<TObject> where TObject : class
{
    private readonly Func<TObject, IEnumerable<string>> _loadAttributeNames;
    private readonly Dictionary<TObject, HashSet<string>> _attributeNames =
        new Dictionary<TObject, HashSet<string>>(ReferenceIdentityComparer<TObject>.Instance);

    public int Version { get; private set; }

    public AttributeNameCache(Func<TObject, IEnumerable<string>> loadAttributeNames)
    {
        _loadAttributeNames = loadAttributeNames ?? throw new ArgumentNullException(nameof(loadAttributeNames));
    }

    public bool HasAttribute(TObject obj, string attributeName)
    {
        if (!_attributeNames.TryGetValue(obj, out var names))
        {
            names = new HashSet<string>(_loadAttributeNames(obj), StringComparer.Ordinal);
            _attributeNames.Add(obj, names);
        }
        return names.Contains(attributeName);
    }

    public void Clear()
    {
        _attributeNames.Clear();
        Version++;
    }
}
```

**Multi-candidate loop guard:**

```csharp
// Filter cheap local exclusions BEFORE calling attributeNameCache.HasAttribute(...)
int filterVersion = attributeNameCache.Version;
foreach (var candidate in filteredCandidates)
{
    bool unchangedSinceFilter = attributeNameCache.Version == filterVersion;
    if (!unchangedSinceFilter && !attributeNameCache.HasAttribute(candidate, attributeName))
    {
        continue;
    }

    attributeNameCache.Clear(); // bumps Version before mutating TIA Portal
    candidate.SetAttribute(attributeName, value);
}
```

---

## 5. Shared Ancestor-Chain Path Memoization

Walks the parent chain only until hitting an already-cached ancestor, so sibling items share ancestor reads. Clear before any `Name` write or hierarchy mutation.

```csharp
using System;
using System.Collections.Generic;

internal sealed class OpennessPathCache<TObject> where TObject : class
{
    private sealed class Node
    {
        public Node(Node? parent, string? segment)
        {
            Parent = parent;
            Segment = segment;
            var chain = new List<string>(parent?.Chain ?? (IReadOnlyList<string>)Array.Empty<string>());
            if (!string.IsNullOrEmpty(segment))
            {
                chain.Add(segment!);
            }
            Chain = chain;
        }

        public Node? Parent { get; }
        public string? Segment { get; }
        public IReadOnlyList<string> Chain { get; }
    }

    private readonly Func<TObject, TObject?> _getParent;
    private readonly Func<TObject, string?> _getSegment;
    private readonly Dictionary<TObject, Node> _byRef =
        new Dictionary<TObject, Node>(ReferenceIdentityComparer<TObject>.Instance);
    private readonly Dictionary<TObject, Node> _byValue = new Dictionary<TObject, Node>();

    public OpennessPathCache(Func<TObject, TObject?> getParent, Func<TObject, string?> getSegment)
    {
        _getParent = getParent ?? throw new ArgumentNullException(nameof(getParent));
        _getSegment = getSegment ?? throw new ArgumentNullException(nameof(getSegment));
    }

    public IReadOnlyList<string> GetSegments(TObject obj) => GetNode(obj).Chain;

    public void Clear()
    {
        _byRef.Clear();
        _byValue.Clear();
    }

    private Node GetNode(TObject obj)
    {
        if (_byRef.TryGetValue(obj, out var cached) || _byValue.TryGetValue(obj, out cached))
        {
            _byRef[obj] = cached;
            return cached;
        }

        var uncached = new Stack<(TObject Obj, string? Segment)>();
        Node? parentNode = null;
        TObject? current = obj;
        while (current != null)
        {
            if (_byRef.TryGetValue(current, out parentNode) || _byValue.TryGetValue(current, out parentNode))
            {
                _byRef[current] = parentNode;
                break;
            }
            uncached.Push((current, _getSegment(current)));
            current = _getParent(current);
        }

        Node node = parentNode!;
        while (uncached.Count > 0)
        {
            var (item, segment) = uncached.Pop();
            node = new Node(parentNode, segment);
            _byRef[item] = node;
            _byValue[item] = node;
            parentNode = node;
        }
        return node;
    }
}
```

---

## 6. Hardware Catalog Disk Cache Fingerprinting Checklist

When implementing an **opt-in** persistent on-disk cache for `HardwareCatalog.Find()` (new-project workflows only), compute a SHA-256 fingerprint from **all** of the following inputs and **fail closed** (return `null` and disable the disk cache) if any I/O or registry read fails:

1. `SchemaVersion` (integer bumped whenever cache format or resolution semantics change).
2. TIA Portal major version (e.g. `20`, `21`).
3. **Caller assembly `ModuleVersionId`**: `typeof(MyCatalogResolver).Module.ModuleVersionId` — ensures any recompiled binary automatically invalidates prior cached entries (especially negative/unresolved sentinels).
4. Openness SDK assembly (`typeof(TiaPortal).Assembly.Location`): `FileVersion`, `ProductVersion`, file length, and UTC `LastWriteTimeUtc.Ticks`.
5. Recursive file listings (relative path, size, UTC mtime) of TIA Portal global catalog directories:
   - `%ProgramData%\Siemens\Automation\Portal V{N}\Data\hwcn`
   - `%ProgramData%\Siemens\Automation\Portal V{N}\Data\xdd`
   - `%ProgramData%\Siemens\Automation\Portal V{N}\Data\xddint`
   - `%ProgramFiles%\Siemens\Automation\Portal V{N}\Data\Hsp`
6. Overview of `%ProgramFiles%\Siemens\Automation\Portal V{N}\Data` subdirectories (names, child counts, UTC mtimes).
7. Installed Siemens software releases under `HKLM\SOFTWARE\Siemens\Automation\_InstalledSW` (64-bit registry view).
8. Recursive file listings of any normalized project GSD folders (sorted ordinally, case-insensitive).

**Do not persist:**
- Lookups performed against an existing project (which may contain project-local embedded GSDs).
- Ambiguous multi-hit GSD resolutions.
