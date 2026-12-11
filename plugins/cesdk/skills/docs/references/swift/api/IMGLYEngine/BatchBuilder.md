# BatchBuilder

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchBuilder`

The operations a batch accepts, grouped as the engine APIs that hold their single calls.

```swift
@frozen struct BatchBuilder
```

## Members

### block

```swift
var block: BatchBlockOperations { get }
```

The operations of [`block`](../engine/block.md).

### editor

```swift
var editor: BatchEditorOperations { get }
```

The operations of [`editor`](../engine/editor.md).

### scene

```swift
var scene: BatchSceneOperations { get }
```

The operations of [`scene`](../engine/scene.md).
