# EngineChannel

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Engine state outside the block properties that a ChangeBatch can report.

```kotlin
enum EngineChannel : Enum<EngineChannel>
```


## Members

### ACTIVE_SCENE

```kotlin
enum entry ACTIVE_SCENE
```

Another scene became active.

### ASSET_SOURCES

```kotlin
enum entry ASSET_SOURCES
```

An asset source was added, removed or changed its contents.

### BLOCK_STATE

```kotlin
enum entry BLOCK_STATE
```

A block changed between Ready, Pending and Error.

### EDITOR_STATE

```kotlin
enum entry EDITOR_STATE
```

The edit mode or another part of the editor state changed.

### HISTORY

```kotlin
enum entry HISTORY
```

The undo history changed, or another history became active.

### LAYOUT

```kotlin
enum entry LAYOUT
```

The laid-out frame or world transform of a block changed, for example because its parent moved.

### PLAYBACK_TIME

```kotlin
enum entry PLAYBACK_TIME
```

The playback time changed. A playback step is no block update.

### ROLE

```kotlin
enum entry ROLE
```

The editor role changed.

### SELECTION

```kotlin
enum entry SELECTION
```

The set of selected blocks changed.

### SETTINGS

```kotlin
enum entry SETTINGS
```

A setting changed.

### VARIABLES

```kotlin
enum entry VARIABLES
```

A variable, its value or a value set changed.

### ZOOM

```kotlin
enum entry ZOOM
```

The zoom level or another camera property changed.

### entries

```kotlin
val entries: EnumEntries<EngineChannel>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): EngineChannel
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<EngineChannel>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
