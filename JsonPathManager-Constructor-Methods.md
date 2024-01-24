## Definition

Creates a new `JsonPathManager` instance. The instance will store a `JToken` root, then the user can call methods to update the root.

### Method Signature

```csharp
JsonPathManager();
```

### Overloads

```csharp
JsonPathManager(JToken root);
```

```csharp
JsonPathManager(string root);
```

## Usage

```csharp
JsonPathManager instance = new JsonPathManager();
```

## Parameters

The root is initially uninitialized if no argument is provided. Reading from an uninitialized root will give an empty `JObject`.

### `root` : `JToken`

The `JToken` root to initialize the instance to.

### `root` : `string`

The string JSON root to initialize the instance to, which will be serialized into a `JToken`.

Throws `JsonReaderException` if the input is not a valid JSON string.

## Methods

```csharp
public IJEnumerable<JToken> Value { get; }
```

```csharp
public void Add(string path, object value);
```

```csharp
public string Build();
```

```csharp
public void Clear();
```

```csharp
public void Force(string path, object value); // v0.2.0 and above
```

```csharp
public JToken? Remove(string path); // v0.2.0 and above
```

```csharp
public void Add(string path, object value, Priority priority); // v0.3.0 and above
```

```csharp
public void Append(string path, object value, Priority priority); // v0.3.0 and above
```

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