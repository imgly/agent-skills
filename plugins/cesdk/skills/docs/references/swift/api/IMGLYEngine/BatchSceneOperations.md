# BatchSceneOperations

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchSceneOperations`

The [`scene`](engine/scene.md) operations a batch accepts. Each one queues the single call of the same name.

```swift
@frozen struct BatchSceneOperations
```

## Members

### getPages()

```swift
func getPages() -> BatchResult<[DesignBlockID]>
```

Queues `engine.scene.getPages`. The batch runs it as that single call.
