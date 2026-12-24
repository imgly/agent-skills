# BrushTarget

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BrushTarget`

One brush target of a block: the brush fill that holds the strokes of one area.

```swift
struct BrushTarget
```

## Members

### area

```swift
var area: String
```

The area: `"Paint"`, `"Mask"`, `"Adjust"` or `"Retouch"`.

### effect

```swift
var effect: DesignBlockID?
```

For `"Adjust"`, the effect or the blur that the strokes limit. `nil` for the other areas.

### fill

```swift
var fill: DesignBlockID
```

The brush fill that holds the strokes.

### init(area:fill:effect:)

```swift
init(area: String, fill: DesignBlockID, effect: DesignBlockID? = nil)
```
