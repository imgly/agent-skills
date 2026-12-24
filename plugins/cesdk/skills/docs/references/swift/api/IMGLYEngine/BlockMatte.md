# BlockMatte

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BlockMatte`

A block that masks another block, and the channel it masks with.

```swift
struct BlockMatte
```

## Members

### init(source:mode:keepSourceVisible:)

```swift
init(source: DesignBlockID, mode: MatteMode, keepSourceVisible: Bool = false)
```

Creates a matte description. `source`

### keepSourceVisible

```swift
let keepSourceVisible: Bool
```

Whether the source still draws and is hit on its own, like the base of a Photoshop clipping group.

### mode

```swift
let mode: MatteMode
```

The channel of the source that masks the block.

### source

```swift
let source: DesignBlockID
```

The matte source block.
