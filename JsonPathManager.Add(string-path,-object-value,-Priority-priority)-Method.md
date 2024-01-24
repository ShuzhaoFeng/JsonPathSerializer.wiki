## Definition

Add a value to the JsonPathManager tree.

### Method Signature

```csharp
JsonPathManager.Add(string path, object value, Priority priority);
```

## Usage

```csharp
JsonPathManager instance = new JsonPathManager();

instance.Add("$.path.to.location", "value", Priority.Normal);
```

## Parameters

### `path` : `string`

The path to the location where the value should be added.

#### Supported Path Syntax

See [JsonPathSerializer Supported Paths](./Supported-Paths).

### `value` : `object`

The value to add at the location specified by the path.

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