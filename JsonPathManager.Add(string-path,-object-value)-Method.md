## Definition

Add a value to the JsonPathManager tree.

If you're using v0.3.0 and above, this method is equivalent to `JsonPathManager.Add(string path, object value, Priority priority)` with `Priority.Normal`.

### Method Signature

```csharp
JsonPathManager.Add(string path, object value);
```

## Usage

```csharp
JsonPathManager instance = new JsonPathManager();

instance.Add("$.path.to.location", "value");
```

## Parameters

### `path` : `string`

The path to the location where the value should be added.

#### Supported Path Syntax

See [JsonPathSerializer Supported Paths](./Supported-Paths).

### `value` : `object`

The value to add at the location specified by the path.

## Supported Versions

<details>
<summary>v0.1.0 (unstable) and above</summary>
  <ul>
    <li>v0.3.0</li>
    <li>v0.2.0</li>
    <li>v0.1.2</li>
    <li>v0.1.0 (unstable)</li>
  </ul>
</details>