# GuideOrientation

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The axis of a ruler guide.

```kotlin
enum GuideOrientation : Enum<GuideOrientation>
```


## Members

### HORIZONTAL

```kotlin
enum entry HORIZONTAL
```

A guide along the x axis. Its position is a y coordinate.

### VERTICAL

```kotlin
enum entry VERTICAL
```

A guide along the y axis. Its position is an x coordinate.

### entries

```kotlin
val entries: EnumEntries<GuideOrientation>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): GuideOrientation
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### value

```kotlin
val value: Int
```

### values

```kotlin
fun values(): Array<GuideOrientation>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
