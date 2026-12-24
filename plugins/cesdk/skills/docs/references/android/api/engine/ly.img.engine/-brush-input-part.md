# BrushInputPart

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A part of BlockApi.exportBrushInputs.

```kotlin
enum BrushInputPart : Enum<BrushInputPart>
```


## Members

### COMPOSITE

```kotlin
enum entry COMPOSITE
```

The block's image with its Retouch and Paint strokes.

### IMAGE

```kotlin
enum entry IMAGE
```

The block's image.

### MASK

```kotlin
enum entry MASK
```

The coverage of the area's target as grey on black.

### PAINT

```kotlin
enum entry PAINT
```

The Paint-mode strokes of the area's target on transparent.

### entries

```kotlin
val entries: EnumEntries<BrushInputPart>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): BrushInputPart
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<BrushInputPart>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
