# VariableUseKind

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

How a block uses a variable. The order matches the engine values.

```kotlin
enum VariableUseKind : Enum<VariableUseKind>
```


## Members

### BINDING

```kotlin
enum entry BINDING
```

A block property is bound to the variable.

### EXPRESSION

```kotlin
enum entry EXPRESSION
```

An expression or a statement of a page title that reads the name, such as {% if name %}. VariableApi.rename leaves it.

### TOKEN

```kotlin
enum entry TOKEN
```

A {{name}} token of a text or a page title. VariableApi.rename rewrites it.

### entries

```kotlin
val entries: EnumEntries<VariableUseKind>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): VariableUseKind
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<VariableUseKind>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
