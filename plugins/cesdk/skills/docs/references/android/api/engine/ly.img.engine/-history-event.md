# HistoryEvent

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

One event of the undo/redo history.

```kotlin
data class HistoryEvent(val type: HistoryEventType, val stepName: String? = null)
```


## Members

### HistoryEvent

```kotlin
constructor(type: HistoryEventType, stepName: String? = null)
```

### stepName

```kotlin
val stepName: String? = null
```

### type

```kotlin
val type: HistoryEventType
```
