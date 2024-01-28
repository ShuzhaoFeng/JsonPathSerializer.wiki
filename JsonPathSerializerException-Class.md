## Class Signature

```csharp
namespace JsonPathSerializer.Exceptions;

class JsonPathSerializerException: SystemException;
```

## Class Properties

### `Path`? : `string`

The path where the exception occurred.

### `Token`? : `JToken`

The token that caused the exception.

### `Value`? : `object`

The value that was being inserted when the exception occurs.

## Supported Versions

<details>
<summary>v0.3.0 and above</summary>
  <ul>
    <li>v0.3.0</li>
  </ul>
</details>
