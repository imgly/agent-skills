# InteractionTarget

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/InteractionTarget`

What a press at a screen point starts, as [`findInteractionAtScreenPoint(_:)`](editorapi/findinteractionatscreenpoint(_:).md) returns it.

```swift
struct InteractionTarget
```

## Members

### handle

```swift
var handle: CGPoint
```

For [`InteractionKind.resize`](../interactionkind/resize.md), [`InteractionKind.cropResize`](../interactionkind/cropresize.md) and [`InteractionKind.cropScale`](../interactionkind/cropscale.md), the relative position of the pressed handle, each coordinate 0, 0.5 or 1. Zero otherwise.

### init(kind:handle:)

```swift
init(kind: InteractionKind, handle: CGPoint = .zero)
```

### kind

```swift
var kind: InteractionKind
```

The interaction to pass to [`beginInteraction(_:handle:at:)`](../editorapi/begininteraction(_:handle:at:).md).
