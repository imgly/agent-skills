# State

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Where a screen anchor is in the frame that the engine drew. The order matches the engine.

```kotlin
enum State : Enum<ScreenAnchorUpdate.State>
```


## Members

### HIDDEN

```kotlin
enum entry HIDDEN
```

The block or an ancestor is hidden, the block is outside the playback time, a page clips the anchor point away, or the anchor point lies behind the camera plane. Before the first layout of the block and behind the camera plane, x, y and rect are 0. A page clips as a rectangle, also with rounded corners.

### OUTSIDE_VIEWPORT

```kotlin
enum entry OUTSIDE_VIEWPORT
```

The engine draws the block, but the anchor point lies outside the viewport. The engine does not lay out a page out of view, so the blocks on such a page keep the position of their last layout. A page that comes into view can wait a few updates for its layout, and its blocks have this state until then.

### REMOVED

```kotlin
enum entry REMOVED
```

The block was destroyed or left the scene. The engine sends this state once and then ends the anchor. x, y and rect are 0.

### VISIBLE

```kotlin
enum entry VISIBLE
```

The anchor point lies in the viewport, and the engine draws its block.

### entries

```kotlin
val entries: EnumEntries<ScreenAnchorUpdate.State>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): ScreenAnchorUpdate.State
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<ScreenAnchorUpdate.State>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
