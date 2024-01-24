## Definition

Remove a value or child from the JsonPathManager root at the specified path, then return the removed value(s).

### Method Signature

```csharp
JsonPathManager.Remove(string path);
```

### Returns

A `JToken` object containing all values removed from the root, `null` if nothing has been removed due to value does not exist at the path specified.

If multiple values at different locations were removed (e.g. due to the path contains an index span or multiple indexes at a level), the removed values will be put into a `JArray` and the array will be returned.

## Usage

```csharp
JsonPathManager instance = new JsonPathManager();

instance.Remove("$.path.to.location");
```

## Parameters

### `path` : `string`

The path to the location where the value should be removed.

#### Supported Path Syntax

See [JsonPathSerializer Supported Paths](./Supported-Paths).

## Supported Versions

<details>
<summary>v0.1.2 and above</summary>
  <ul>
    <li>v0.3.0</li>
    <li>v0.2.0</li>
    <li>v0.1.2</li>
  </ul>
</details>