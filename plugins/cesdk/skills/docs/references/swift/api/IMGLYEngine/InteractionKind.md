# InteractionKind

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/InteractionKind`

The edit that an interaction performs on the selected blocks, as a drag of the matching handle would.

```swift
@objc enum InteractionKind
```

## Members

### init(rawValue:)

```swift
init?(rawValue: Int32)
```

### InteractionKind.cropMove

```swift
case cropMove
```

Moves the content inside the crop frame. Needs the Crop edit mode.

### InteractionKind.cropResize

```swift
case cropResize
```

Resizes the crop frame, as an inner crop handle does. Needs the Crop edit mode.

### InteractionKind.cropScale

```swift
case cropScale
```

Scales the content inside the crop frame, as an outer crop handle does. Needs the Crop edit mode.

### InteractionKind.gesture

```swift
case gesture
```

A one- or two-finger press, as a pointer press of the current pointer type would. The engine decides what it does from the press point, the selection, `touch/pinchAction`, `touch/rotateAction` and `touch/singlePointPanning`: a tap, a block move or transform, a scroll, or a camera pan and zoom. Ignores the handle position. Use [`updateGestureInteraction(at:scale:rotation:)`](../editorapi/updategestureinteraction(at:scale:rotation:).md) for two fingers.

### InteractionKind.move

```swift
case move
```

### InteractionKind.resize

```swift
case resize
```

### InteractionKind.rotate

```swift
case rotate
```

### InteractionKind.scale

```swift
case scale
```

Scales the one selected block around its center, as a pinch does. The factor is the distance from the block’s center to the pointer, divided by that distance at the press. Ignores the handle position.

### InteractionKind.selectRect

```swift
case selectRect
```

A marquee drag that selects the blocks in its rectangle and shows the rectangle. Needs a press on the empty canvas. Ignores the handle position.

### InteractionKind.textSelect

```swift
case textSelect
```

A text selection drag in the edited text block. Needs the text edit mode. Ignores the handle position.
