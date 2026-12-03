# CaptionMimeType

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The subtitle file formats of BlockApi.exportCaptions.

```kotlin
enum CaptionMimeType : Enum<CaptionMimeType>
```


## Members

### SRT

```kotlin
enum entry SRT
```

A SubRip (SRT) subtitle file.

### VTT

```kotlin
enum entry VTT
```

A WebVTT subtitle file.

### entries

```kotlin
val entries: EnumEntries<CaptionMimeType>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### key

```kotlin
val key: String
```

### valueOf

```kotlin
fun valueOf(value: String): CaptionMimeType
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<CaptionMimeType>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
