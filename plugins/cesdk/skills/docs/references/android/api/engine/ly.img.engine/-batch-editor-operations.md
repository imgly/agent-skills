# BatchEditorOperations

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The EditorApi calls that a batch queues. Each one has the name and the parameters of its single call. A block parameter also takes the BatchResult of an earlier call of the same batch that returns a block. In a prepared batch, a block or fixed-width parameter also takes a BatchParam.

```kotlin
class BatchEditorOperations
```


## Members

### addUndoStep

```kotlin
fun addUndoStep(): BatchResult<Unit>
```

Queues EditorApi.addUndoStep, which the batch runs as the single call.

### canRedo

```kotlin
fun canRedo(): BatchResult<Boolean>
```

Queues EditorApi.canRedo, which the batch runs as the single call.

### canUndo

```kotlin
fun canUndo(): BatchResult<Boolean>
```

Queues EditorApi.canUndo, which the batch runs as the single call.

### getEditMode

```kotlin
fun getEditMode(): BatchResult<String>
```

Queues EditorApi.getEditMode, which the batch runs as the single call.

### getSettingBoolean

```kotlin
fun getSettingBoolean(keypath: String): BatchResult<Boolean>
```

Queues EditorApi.getSettingBoolean, which the batch runs as the single call.

### getSettingEnum

```kotlin
fun getSettingEnum(keypath: String): BatchResult<String>
```

Queues EditorApi.getSettingEnum, which the batch runs as the single call.

### getSettingFloat

```kotlin
fun getSettingFloat(keypath: String): BatchResult<Float>
```

Queues EditorApi.getSettingFloat, which the batch runs as the single call.

### getSettingInt

```kotlin
fun getSettingInt(keypath: String): BatchResult<Int>
```

Queues EditorApi.getSettingInt, which the batch runs as the single call.

### getSettingString

```kotlin
fun getSettingString(keypath: String): BatchResult<String>
```

Queues EditorApi.getSettingString, which the batch runs as the single call.

### redo

```kotlin
fun redo(): BatchResult<Unit>
```

Queues EditorApi.redo, which the batch runs as the single call.

### setSettingBoolean

```kotlin
fun setSettingBoolean(keypath: String, value: Boolean): BatchResult<Unit>
```

```kotlin
fun setSettingBoolean(keypath: String, value: BatchParam<Boolean>): BatchResult<Unit>
```

Queues EditorApi.setSettingBoolean, which the batch runs as the single call.

### setSettingEnum

```kotlin
fun setSettingEnum(keypath: String, value: String): BatchResult<Unit>
```

Queues EditorApi.setSettingEnum, which the batch runs as the single call.

### setSettingFloat

```kotlin
fun setSettingFloat(keypath: String, value: Float): BatchResult<Unit>
```

```kotlin
fun setSettingFloat(keypath: String, value: BatchParam<Float>): BatchResult<Unit>
```

Queues EditorApi.setSettingFloat, which the batch runs as the single call.

### setSettingInt

```kotlin
fun setSettingInt(keypath: String, value: Int): BatchResult<Unit>
```

```kotlin
fun setSettingInt(keypath: String, value: BatchParam<Int>): BatchResult<Unit>
```

Queues EditorApi.setSettingInt, which the batch runs as the single call.

### setSettingString

```kotlin
fun setSettingString(keypath: String, value: String): BatchResult<Unit>
```

Queues EditorApi.setSettingString, which the batch runs as the single call.

### undo

```kotlin
fun undo(): BatchResult<Unit>
```

Queues EditorApi.undo, which the batch runs as the single call.
