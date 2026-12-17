# UndoStepOptions

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/UndoStepOptions`

The options of `addUndoStep(_:)`.

```swift
struct UndoStepOptions
```

## Members

### init(name:restoreView:)

```swift
init(name: String? = nil, restoreView: Bool = false)
```

Creates the options of an undo step.

### name

```swift
var name: String?
```

The name of the undo step, which undo and redo report. `nil` and the empty string mean no name. The default is `nil`: the step keeps the name of an engine edit made in the same update.

### restoreView

```swift
var restoreView: Bool
```

Whether undoing or redoing this step also restores the camera (position and zoom level). Pass it on the step that records your edit; earlier steps need nothing. The default is `false`, which leaves the camera where it is. Undo moves the camera to where it was before the step, and redo to where it was at the step.
