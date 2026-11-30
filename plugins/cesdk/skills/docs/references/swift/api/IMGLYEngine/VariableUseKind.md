# VariableUseKind

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/VariableUseKind`

How a block uses a variable.

```swift
enum VariableUseKind
```

## Members

### init(rawValue:)

```swift
init?(rawValue: Int)
```

### VariableUseKind.binding

```swift
case binding
```

A block property is bound to the variable.

### VariableUseKind.expression

```swift
case expression
```

An expression or a statement of a page title that reads the name, such as `{% if name %}`. [`rename(key:to:)`](../variableapi/rename(key:to:).md) leaves it.

### VariableUseKind.token

```swift
case token
```

A `{{name}}` token of a text or a page title. [`rename(key:to:)`](../variableapi/rename(key:to:).md) rewrites it.
