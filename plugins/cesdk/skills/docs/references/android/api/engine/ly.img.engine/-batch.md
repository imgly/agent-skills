# Batch

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The calls that one batch queues, grouped as the engine APIs that hold their single calls. Engine.batch and Engine.batchSettled pass it to their callback.

```kotlin
class Batch
```


## Members

### block

```kotlin
val block: BatchBlockOperations
```

The BlockApi calls that a batch queues.

### editor

```kotlin
val editor: BatchEditorOperations
```

The EditorApi calls that a batch queues.

### scene

```kotlin
val scene: BatchSceneOperations
```

The SceneApi calls that a batch queues.
