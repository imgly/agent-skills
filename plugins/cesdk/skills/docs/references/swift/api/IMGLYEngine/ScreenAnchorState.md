# ScreenAnchorState

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ScreenAnchorState`

Where a screen anchor is in the frame that the engine drew.

```swift
enum ScreenAnchorState
```

## Members

### ScreenAnchorState.hidden

```swift
case hidden
```

The block or an ancestor is hidden, the block is outside the playback time, a page clips the anchor point away, or the anchor point lies behind the camera plane. Before the first layout of the block and behind the camera plane, `x`, `y` and `rect` are 0. A page clips as a rectangle, also with rounded corners.

### ScreenAnchorState.outsideViewport

```swift
case outsideViewport
```

The engine draws the block, but the anchor point lies outside the viewport. The engine does not lay out a page out of view, so the blocks on such a page keep the position of their last layout. A page that comes into view can wait a few updates for its layout, and its blocks have this state until then.

### ScreenAnchorState.removed

```swift
case removed
```

The block was destroyed or left the scene. The engine sends this state once and then ends the anchor. `x`, `y` and `rect` are 0.

### ScreenAnchorState.visible

```swift
case visible
```

The anchor point lies in the viewport, and the engine draws its block.
