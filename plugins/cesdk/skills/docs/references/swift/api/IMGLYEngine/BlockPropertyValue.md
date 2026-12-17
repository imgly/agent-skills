# BlockPropertyValue

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BlockPropertyValue`

A property value in a [`ChangeBatch`](changebatch.md).

```swift
enum BlockPropertyValue
```

## Members

### BlockPropertyValue.bool(_:)

```swift
case bool(Bool)
```

### BlockPropertyValue.color(_:)

```swift
case color(Color)
```

### BlockPropertyValue.number(_:)

```swift
case number(Double)
```

### BlockPropertyValue.sources(_:)

```swift
case sources([BlockPropertySource])
```

### BlockPropertyValue.string(_:)

```swift
case string(String)
```

A string, also an enum value.

### BlockPropertyValue.vector(x:y:)

```swift
case vector(x: Double, y: Double)
```

### init(from:)

```swift
init(from decoder: any Decoder) throws
```
