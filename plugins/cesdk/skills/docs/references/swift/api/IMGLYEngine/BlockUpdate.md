# BlockUpdate

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BlockUpdate`

The changes of one block in a [`ChangeBatch`](changebatch.md).

```swift
struct BlockUpdate
```

## Members

### block

```swift
let block: DesignBlockID
```

The changed block.

### init(from:)

```swift
init(from decoder: any Decoder) throws
```

### keys

```swift
let keys: [String]
```

The changed property keys, sorted. Empty when the change has no property key: read the block again then.

### values

```swift
let values: [BlockPropertyChange]
```

The new and previous values of the watched keys in `keys`.
