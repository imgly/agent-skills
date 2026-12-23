# Kind

- **Module:** `ly.img:editor-core`
- **Package:** `ly.img.editor.core`

What an onExport exports, and so which formats the export list offers.

```kotlin
enum Kind : Enum<ExportFormat.Kind>
```


## Members

### IMAGE

```kotlin
enum entry IMAGE
```

PNG, JPEG, WebP, PDF and the formats of the registered image encoders.

### VIDEO

```kotlin
enum entry VIDEO
```

The MP4 and WebM formats that this device encodes, then GIF. A GIF of a block that is not a page keeps the area outside the block transparent.

### entries

```kotlin
val entries: EnumEntries<ExportFormat.Kind>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): ExportFormat.Kind
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<ExportFormat.Kind>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
