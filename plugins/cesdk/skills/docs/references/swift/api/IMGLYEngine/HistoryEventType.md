# HistoryEventType

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/HistoryEventType`

The type of a history event, as `onHistoryChanged` reports it. The raw values are the same on every platform. More types can come, so switch over it with `@unknown default`.

```swift
@objc enum HistoryEventType
```

## Members

### HistoryEventType.activated

```swift
case activated
```

`setActiveHistory(_:)` switched the active history, also when it set the history that was already active.

### HistoryEventType.changed

```swift
case changed
```

Any other change of `canUndo()` or `canRedo()`, such as an open or closed undo transaction, `removeUndoStep()`, or an undo or redo inside a text edit session.

### HistoryEventType.redo

```swift
case redo
```

`redo()` stepped forward over one undo step.

### HistoryEventType.step

```swift
case step
```

A new undo step was recorded.

### HistoryEventType.undo

```swift
case undo
```

`undo()` stepped back over one undo step.

### init(rawValue:)

```swift
init?(rawValue: _ObjCRawEnum)
```
