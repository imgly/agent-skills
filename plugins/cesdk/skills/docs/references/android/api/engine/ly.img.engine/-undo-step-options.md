# UndoStepOptions

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The options of EditorApi.addUndoStep.

```kotlin
data class UndoStepOptions(val name: String? = null, val restoreView: Boolean = false)
```


## Members

### UndoStepOptions

```kotlin
constructor(name: String? = null, restoreView: Boolean = false)
```

### name

```kotlin
val name: String? = null
```

The name of the undo step, which undo and redo report. null and the empty string mean no name. The default value is null: the step keeps the name of an engine edit made in the same update.

### restoreView

```kotlin
val restoreView: Boolean = false
```

Whether undoing or redoing this step also restores the camera (position and zoom level). Pass it on the step that records your edit; earlier steps need nothing. Undo moves the camera to where it was before the step, and redo to where it was at the step. The default value is false, which leaves the camera where it is.
