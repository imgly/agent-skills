# CameraState

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/CameraState`

The camera of a scene, as an overlay needs it. Every length of the viewport is in points, without the device pixel ratio. A scene point maps to the viewport as `viewport = scene * scale + translation`.

```swift
struct CameraState
```

## Members

### init(position:zoomLevel:scale:translation:visibleRect:viewportSize:scrollableRect:)

```swift
init(position: CGPoint, zoomLevel: Float, scale: Float, translation: CGPoint, visibleRect: CGRect, viewportSize: CGSize, scrollableRect: CGRect? = nil)
```

Creates a camera state.

### position

```swift
var position: CGPoint
```

The point of the scene at the centre of the visible area, in design units.

### scale

```swift
var scale: Float
```

The points per design unit. It maps a scene point to the view, and it is a zoom percentage only in a pixel scene: in a millimetre scene it counts points per millimetre. The camera is axis-aligned, so one scale serves both axes.

### scrollableRect

```swift
var scrollableRect: CGRect?
```

The area that the visible area can move in, as `getScrollableRect` returns it, or `nil` when the scene has no position clamp. A change of it alone also emits `onCameraChanged`.

### translation

```swift
var translation: CGPoint
```

The viewport point of the scene origin, in points.

### viewportSize

```swift
var viewportSize: CGSize
```

The size of the viewport in points.

### visibleRect

```swift
var visibleRect: CGRect
```

The visible area in design units.

### zoomLevel

```swift
var zoomLevel: Float
```

The zoom level, as `getZoom()` returns it.
