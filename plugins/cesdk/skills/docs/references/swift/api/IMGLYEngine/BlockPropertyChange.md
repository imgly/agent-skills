# BlockPropertyChange

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BlockPropertyChange`

The new and the previous value of a watched property key.

```swift
struct BlockPropertyChange
```

## Members

### init(from:)

```swift
init(from decoder: any Decoder) throws
```

### key

```swift
let key: String
```

The property key, for example `"opacity"`.

### previous

```swift
let previous: BlockPropertyValue?
```

The previous value, `nil` when the block had no value for the key before.

### value

```swift
let value: BlockPropertyValue
```

The new value.
