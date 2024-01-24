## Definition

Append a value to the JsonPathManager tree, and the end of the array specified by the path.

### Method Signature

```csharp
JsonPathManager.Append(string path, object value, Priority priority);
```

## Usage

```csharp
JsonPathManager instance = new JsonPathManager();

instance.Append("$.path.to.location", "value", Priority.Normal);
```

## Parameters

### `path` : `string`

The path to the `JArray` where the value should be appended.

#### Supported Path Syntax

See [JsonPathSerializer Supported Paths](./Supported-Paths).

### `value` : `object`

The value to append at the end of the array specified by the path.

### `priority` : `JsonPathSerializer.Globals.Priority`

The priority of the operation.

For more information about priorities, see [JsonPathSerializer Globals.Priority Enumeration](./Globals.Priority-Enumeration)

## Supported Versions

<details>
<summary>v0.3.0 and above</summary>
  <ul>
    <li>v0.3.0</li>
  </ul>
</details>