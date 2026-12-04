# CameraMoveResult

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/CameraMoveResult`

How a camera move of `setCameraView(_:target:animation:)` or an animated `zoom(to:)` ended.

```swift
enum CameraMoveResult
```

## Members

### CameraMoveResult.finished

```swift
case finished
```

The camera arrived at the target.

### CameraMoveResult.interrupted

```swift
case interrupted
```

Something else set the camera first, such as a call, an input or `stopCameraAnimation(_:)`.
