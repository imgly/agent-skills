# ImageColorProfileSource

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Where the engine found the ICC profile of an image fill.

```kotlin
enum ImageColorProfileSource : Enum<ImageColorProfileSource>
```


## Members

### EMBEDDED

```kotlin
enum entry EMBEDDED
```

The image file.

### IMPORTED_DEFINITION

```kotlin
enum entry IMPORTED_DEFINITION
```

The definition that an importer attached to the fill.

### entries

```kotlin
val entries: EnumEntries<ImageColorProfileSource>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): ImageColorProfileSource
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<ImageColorProfileSource>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
