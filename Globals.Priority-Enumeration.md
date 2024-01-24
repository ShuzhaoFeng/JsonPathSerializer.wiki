## Definition

Specifies the priority of a `JsonPathSerializer` operation.

### Values

```csharp
public enum Priority
{
    Low,
    Normal,
    High
}
```

## Usage

### `Priority.Low`

The operation only allows inserting a value to the root without causing data loss on any other existing values.

### `Priority.Normal`

The operation allows inserting a value to the root and allows it to override an existing value of the root, provided that the operation does not cause data loss on other levels of the tree.

### `Priority.High`

The operation can mutate or discard any value on the tree if it prevents the value to be inserted.

### Details and Examples

Below is a reference table with examples of how operations with different priorities behave in different situations:

| Case                                      | Example Tree | Example Operation | priority = `Low` | priority = `Normal` | priority = `High` |
|-------------------------------------------|--------------|-------------------|-------|----------|--------|
| no value exists at `path`                 | {} | Add("$.name", "John", priority); | { "name" : "John" } | { "name" : "John" } | { "name" : "John" } |
| A non-`JContainer` value exists at `path` | { "name" : "Jane" } | Add("$.name", "John", priority); | throws exception | { "name" : "John" } | { "name" : "John" } |
| A `JContainer` value exists at `path` | { <br> &nbsp; "name" : { <br> &nbsp; &nbsp; "first" : "John", <br> &nbsp; &nbsp; "last" : "Doe" <br> &nbsp; } <br> } | Add("$.name", "John", priority); | throws exception | throws exception | { "name" : "John" } |
| A `JValue` is encountered before reaching `path` | { "name" : "Jane" } | Add("$.name.first", "John", priority); | throws exception | throws exception | { <br> &nbsp; "name" : { <br> &nbsp; &nbsp; "first" : "John" <br> &nbsp; } <br> } |
| An unexpected type of `JContainer` is encountered before reaching `path` | { <br> &nbsp; "name" : [ <br> &nbsp; &nbsp; "John", <br> &nbsp; &nbsp; "Doe" <br> &nbsp; ] <br> } | Add("$.name.first", "John", priority); | throws exception | throws exception | { <br> &nbsp; "name" : { <br> &nbsp; &nbsp; "first" : "John" <br> &nbsp; } <br> } |
| Invalid `path`, or unsupported token | {} | Add("$.name.*", "John", priority); | throws exception | throws exception | throws exception |

## Supported Versions

<details>
<summary>v0.3.0 and above</summary>
  <ul>
    <li>v0.3.0</li>
  </ul>
</details>