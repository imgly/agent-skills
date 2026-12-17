# AdjustCropToFillFrameOptions

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/AdjustCropToFillFrameOptions`

The options of `adjustCropToFillFrame(_:options:)`.

```swift
struct AdjustCropToFillFrameOptions
```

## Members

### init(minScaleRatio:keepScale:)

```swift
init(minScaleRatio: Float = 0, keepScale: Bool = false)
```

Creates the options of `adjustCropToFillFrame(_:options:)`.

### keepScale

```swift
var keepScale: Bool
```

Whether the image only moves, as little as it takes to cover the frame, and is never scaled. An image smaller than its frame keeps its size and stays inside the frame, so a gap remains. The default is `false`.

### minScaleRatio

```swift
var minScaleRatio: Float
```

The minimal crop scale ratio to go down to. Unused with `keepScale`. The default is `0`.
