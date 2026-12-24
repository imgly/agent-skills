# BrushPoint

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BrushPoint`

One sampled point of a brush stroke.

```swift
struct BrushPoint
```

## Members

### init(x:y:pressure:t:)

```swift
init(x: Float, y: Float, pressure: Float = 1, t: UInt32 = 0)
```

### pressure

```swift
var pressure: Float
```

The pen pressure, from 0 to 1.

### t

```swift
var t: UInt32
```

The time since the stroke started, in ms.

### x

```swift
var x: Float
```

The horizontal position in the content space of the brush fill, in px.

### y

```swift
var y: Float
```

The vertical position in the content space of the brush fill, in px.
