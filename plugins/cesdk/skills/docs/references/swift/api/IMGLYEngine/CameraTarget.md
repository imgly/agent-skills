# CameraTarget

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/CameraTarget`

The camera state that `setCameraView(_:target:animation:)` moves to. A field left `nil` keeps its current value.

```swift
struct CameraTarget
```

## Members

### centerOn

```swift
var centerOn: DesignBlockID?
```

A block whose bounding box the camera centres on. Not with `position`.

### init(position:centerOn:zoomLevel:)

```swift
init(position: CGPoint? = nil, centerOn: DesignBlockID? = nil, zoomLevel: Float? = nil)
```

Creates a camera target. A target with both `position` and `centerOn` makes `setCameraView` throw.

### position

```swift
var position: CGPoint?
```

The point of the scene at the centre of the visible area, in design units. Not with `centerOn`.

### zoomLevel

```swift
var zoomLevel: Float?
```

The zoom level in the unit of `getZoom()`.
