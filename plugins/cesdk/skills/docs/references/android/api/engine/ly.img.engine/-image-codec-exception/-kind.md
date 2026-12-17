# Kind

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
enum Kind : Enum<ImageCodecException.Kind>
```


## Members

### CORRUPT

```kotlin
enum entry CORRUPT
```

The file is damaged.

### TOO_LARGE

```kotlin
enum entry TOO_LARGE
```

The image is larger than the codec decodes.

### UNSUPPORTED

```kotlin
enum entry UNSUPPORTED
```

The codec does not decode this file; the engine offers it to the next matching codec.

### entries

```kotlin
val entries: EnumEntries<ImageCodecException.Kind>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): ImageCodecException.Kind
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<ImageCodecException.Kind>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
