# HistoryEvent

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/HistoryEvent`

One event of the undo/redo history that `onHistoryChanged` delivers.

```swift
struct HistoryEvent
```

## Members

### init(type:stepName:)

```swift
init(type: HistoryEventType, stepName: String? = nil)
```

Creates a history event.

### stepName

```swift
let stepName: String?
```

The name of the undo step for `HistoryEventType/step`, `HistoryEventType/undo` and `HistoryEventType/redo`. `nil` for the other types and for a step without a name. Treat it as an opaque key: engine edits use names such as `action.block.move`, and `addUndoStep(_:)` takes the name that the host gives.

### type

```swift
let type: HistoryEventType
```

What happened.
