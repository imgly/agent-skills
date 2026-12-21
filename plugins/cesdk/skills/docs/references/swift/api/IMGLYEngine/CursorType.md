# CursorType

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/CursorType`

```swift
@objc enum CursorType
```

## Members

### CursorType.add

```swift
case add
```

A click adds an item at the pointer, such as a stop on a gradient line.

### CursorType.arrow

```swift
case arrow
```

### CursorType.cell

```swift
case cell
```

The engine does not return this cursor. The case keeps the raw values of the cases below equal to the engine’s.

### CursorType.convert

```swift
case convert
```

Vector bend mode: a click on the hovered anchor toggles it between smooth and corner, and a drag pulls out new handles.

### CursorType.link

```swift
case link
```

Linked text blocks: a click adds a new linked text block at the pointer.

### CursorType.move

```swift
case move
```

### CursorType.moveNotPermitted

```swift
case moveNotPermitted
```

### CursorType.pen

```swift
case pen
```

Vector draw mode: a click places an anchor.

### CursorType.penAdd

```swift
case penAdd
```

Vector editing: a click adds an anchor to the hovered segment.

### CursorType.penClose

```swift
case penClose
```

Vector draw mode: a click on the hovered anchor at the other end of the drawn path closes it.

### CursorType.penContinue

```swift
case penContinue
```

Vector draw mode: a click on the hovered end of an open path continues or joins it.

### CursorType.penRemove

```swift
case penRemove
```

Vector editing: a click removes the hovered anchor.

### CursorType.pointer

```swift
case pointer
```

A click presses the hovered button, such as the port of a text block.

### CursorType.resize

```swift
case resize
```

### CursorType.rotate

```swift
case rotate
```

### CursorType.text

```swift
case text
```

### init(rawValue:)

```swift
init?(rawValue: _ObjCRawEnum)
```
