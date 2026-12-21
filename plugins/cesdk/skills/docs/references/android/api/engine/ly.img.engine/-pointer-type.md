# PointerType

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The pointer type that the semantic input calls of EditorApi act as.

```kotlin
enum PointerType : Enum<PointerType>
```


## Members

### MOUSE

```kotlin
enum entry MOUSE
```

### TOUCH

```kotlin
enum entry TOUCH
```

Larger hit areas, touch drag and tap thresholds, no hover highlight, and a press stops camera animations.

### entries

```kotlin
val entries: EnumEntries<PointerType>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): PointerType
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<PointerType>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
