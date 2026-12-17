# AssetBlockToCreate

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/AssetBlockToCreate`

The block that the engine’s default apply creates from an asset.

```swift
@objcMembers final class AssetBlockToCreate
```

## Members

### fillType

```swift
let fillType: String?
```

The fully qualified type of the block’s fill, such as `//ly.img.ubq/fill/image`. `nil` when the block has no fill.

### init(type:fillType:kind:)

```swift
init(type: String, fillType: String? = nil, kind: String? = nil)
```

Initializes the block that the default apply creates from an asset. `type`

### isEqual(_:)

```swift
override func isEqual(_ object: Any?) -> Bool
```

### kind

```swift
let kind: String?
```

The kind of the created block, such as `image`. `nil` when the block has none.

### type

```swift
let type: String
```

The fully qualified block type, such as `//ly.img.ubq/graphic`.
