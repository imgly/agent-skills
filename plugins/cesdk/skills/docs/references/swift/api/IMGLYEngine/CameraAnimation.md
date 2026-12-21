# CameraAnimation

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/CameraAnimation`

How `setCameraView(_:target:animation:)` animates the camera. A touch, a pinch or another camera change ends the animation.

```swift
struct CameraAnimation
```

## Members

### duration

```swift
var duration: TimeInterval
```

The duration in seconds.

### easing

```swift
var easing: AnimationEasing
```

The easing curve of the animation.

### init(duration:easing:)

```swift
init(duration: TimeInterval = 0.5, easing: AnimationEasing = .easeInOut)
```

Creates a camera animation. The default runs 0.5 seconds with `.easeInOut`.
