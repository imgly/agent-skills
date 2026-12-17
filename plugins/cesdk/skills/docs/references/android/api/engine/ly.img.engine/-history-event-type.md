# HistoryEventType

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The type of a history event, as EditorApi.onHistoryChanged reports it. More types can come, so handle a type that you do not know with the else branch of a when.

```kotlin
enum HistoryEventType : Enum<HistoryEventType>
```


## Members

### ACTIVATED

```kotlin
enum entry ACTIVATED
```

EditorApi.setActiveHistory switched the active history, also when it set the history that was already active.

### CHANGED

```kotlin
enum entry CHANGED
```

Any other change of EditorApi.canUndo or EditorApi.canRedo, such as an open or closed undo transaction, EditorApi.removeUndoStep, or an undo or redo inside a text edit session.

### REDO

```kotlin
enum entry REDO
```

EditorApi.redo stepped forward over one undo step.

### STEP

```kotlin
enum entry STEP
```

A new undo step was recorded.

### UNDO

```kotlin
enum entry UNDO
```

EditorApi.undo stepped back over one undo step.

### entries

```kotlin
val entries: EnumEntries<HistoryEventType>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): HistoryEventType
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### value

```kotlin
val value: Int
```

### values

```kotlin
fun values(): Array<HistoryEventType>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
