# Kind

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
enum Kind : Enum<ImageEncoderException.Kind>
```


## Members

### INVALID_OPTIONS

```kotlin
enum entry INVALID_OPTIONS
```

IMAGE_ENCODER.INVALID_OPTIONS: an unknown key, or a value of the wrong type or range. Name the key.

### UNSUPPORTED_PIXEL_FORMAT

```kotlin
enum entry UNSUPPORTED_PIXEL_FORMAT
```

IMAGE_ENCODER.UNSUPPORTED_PIXEL_FORMAT: the encoder cannot take the raster.

### entries

```kotlin
val entries: EnumEntries<ImageEncoderException.Kind>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): ImageEncoderException.Kind
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<ImageEncoderException.Kind>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
