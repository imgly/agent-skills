# BatchEditorOperations

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchEditorOperations`

The [`editor`](engine/editor.md) operations a batch accepts. Each one queues the single call of the same name.

```swift
@frozen struct BatchEditorOperations
```

## Members

### addUndoStep()

```swift
@discardableResult func addUndoStep() -> BatchResult<Void>
```

Queues `engine.editor.addUndoStep`. The batch runs it as that single call.

### canRedo()

```swift
func canRedo() -> BatchResult<Bool>
```

Queues `engine.editor.canRedo`. The batch runs it as that single call.

### canUndo()

```swift
func canUndo() -> BatchResult<Bool>
```

Queues `engine.editor.canUndo`. The batch runs it as that single call.

### getSettingBool(_:)

```swift
func getSettingBool(_ keypath: String) -> BatchResult<Bool>
```

Queues `engine.editor.getSettingBool`. The batch runs it as that single call.

### getSettingEnum(_:)

```swift
func getSettingEnum(_ keypath: String) -> BatchResult<String>
```

Queues `engine.editor.getSettingEnum`. The batch runs it as that single call.

### getSettingFloat(_:)

```swift
func getSettingFloat(_ keypath: String) -> BatchResult<Float>
```

Queues `engine.editor.getSettingFloat`. The batch runs it as that single call.

### getSettingInt(_:)

```swift
func getSettingInt(_ keypath: String) -> BatchResult<Int>
```

Queues `engine.editor.getSettingInt`. The batch runs it as that single call.

### getSettingString(_:)

```swift
func getSettingString(_ keypath: String) -> BatchResult<String>
```

Queues `engine.editor.getSettingString`. The batch runs it as that single call.

### redo()

```swift
@discardableResult func redo() -> BatchResult<Void>
```

Queues `engine.editor.redo`. The batch runs it as that single call.

### setSettingBool(_:value:)-60hfo

```swift
@discardableResult func setSettingBool(_ keypath: String, value: Bool) -> BatchResult<Void>
```

Queues `engine.editor.setSettingBool`. The batch runs it as that single call.

### setSettingBool(_:value:)-8xnjs

```swift
@discardableResult func setSettingBool(_ keypath: String, value: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.editor.setSettingBool`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setSettingEnum(_:value:)

```swift
@discardableResult func setSettingEnum(_ keypath: String, value: String) -> BatchResult<Void>
```

Queues `engine.editor.setSettingEnum`. The batch runs it as that single call.

### setSettingFloat(_:value:)-8lpp7

```swift
@discardableResult func setSettingFloat(_ keypath: String, value: Float) -> BatchResult<Void>
```

Queues `engine.editor.setSettingFloat`. The batch runs it as that single call.

### setSettingFloat(_:value:)-rz96

```swift
@discardableResult func setSettingFloat(_ keypath: String, value: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.editor.setSettingFloat`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setSettingInt(_:value:)-3qkf6

```swift
@discardableResult func setSettingInt(_ keypath: String, value: some BatchArgument<Int>) -> BatchResult<Void>
```

Queues `engine.editor.setSettingInt`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setSettingInt(_:value:)-46zwf

```swift
@discardableResult func setSettingInt(_ keypath: String, value: Int) -> BatchResult<Void>
```

Queues `engine.editor.setSettingInt`. The batch runs it as that single call.

### setSettingString(_:value:)

```swift
@discardableResult func setSettingString(_ keypath: String, value: String) -> BatchResult<Void>
```

Queues `engine.editor.setSettingString`. The batch runs it as that single call.

### undo()

```swift
@discardableResult func undo() -> BatchResult<Void>
```

Queues `engine.editor.undo`. The batch runs it as that single call.
