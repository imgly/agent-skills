# PixelFormat

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The pixel layout of a decoded raster. The ordinal equals the engine's ubq_pixel_format.

```kotlin
enum PixelFormat : Enum<PixelFormat>
```


## Members

### CMYKA16

```kotlin
enum entry CMYKA16
```

### CMYK8

```kotlin
enum entry CMYK8
```

### RGBAF16

```kotlin
enum entry RGBAF16
```

### RGBAF32

```kotlin
enum entry RGBAF32
```

### RGBA16

```kotlin
enum entry RGBA16
```

### RGBA8

```kotlin
enum entry RGBA8
```

### entries

```kotlin
val entries: EnumEntries<PixelFormat>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): PixelFormat
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<PixelFormat>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
