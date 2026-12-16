# Fit

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

How a URI graphic fills its bounds.

```kotlin
enum Fit : Enum<TextArtworkPiece.Fit>
```


## Members

### CONTAIN

```kotlin
enum entry CONTAIN
```

### CROP

```kotlin
enum entry CROP
```

### STRETCH

```kotlin
enum entry STRETCH
```

### entries

```kotlin
val entries: EnumEntries<TextArtworkPiece.Fit>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): TextArtworkPiece.Fit
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<TextArtworkPiece.Fit>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
