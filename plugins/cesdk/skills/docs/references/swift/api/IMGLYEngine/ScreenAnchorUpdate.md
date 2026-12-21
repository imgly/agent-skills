# ScreenAnchorUpdate

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ScreenAnchorUpdate`

The position of one screen anchor in the frame that the engine drew.

```swift
struct ScreenAnchorUpdate
```

## Members

### anchor

```swift
let anchor: ScreenAnchor
```

The anchor that [`addScreenAnchor(_:x:y:offsetX:offsetY:)`](../blockapi/addscreenanchor(_:x:y:offsetx:offsety:).md) returned.

### block

```swift
let block: DesignBlockID
```

The block of the anchor.

### point

```swift
let point: CGPoint
```

The anchor point with its offset, in the screen space of [`getScreenSpaceBoundingBox(containing:)`](../blockapi/getscreenspaceboundingbox(containing:).md).

### rect

```swift
let rect: CGRect
```

The axis-aligned screen rectangle of the block, in the same screen space.

### state

```swift
let state: ScreenAnchorState
```

Where the anchor is in the drawn frame.
