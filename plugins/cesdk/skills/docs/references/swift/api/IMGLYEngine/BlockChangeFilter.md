# BlockChangeFilter

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BlockChangeFilter`

Selects the changes that [`subscribeChanges(_:)`](eventapi/subscribechanges(_:).md) delivers. Every field is optional.

```swift
struct BlockChangeFilter
```

## Members

### blocks

```swift
var blocks: [DesignBlockID]?
```

The blocks to deliver. When `blocks` and `subtrees` are both empty, every block matches.

### channels

```swift
var channels: [EngineChannel]?
```

The engine channels to deliver. `nil` or empty delivers no channel.

### excludeBlocks

```swift
var excludeBlocks: [DesignBlockID]?
```

Blocks that never match.

### excludeKeys

```swift
var excludeKeys: [String]?
```

Property keys that an update never names.

### excludeTypes

```swift
var excludeTypes: [String]?
```

Block types or kinds that never match.

### init(kinds:blocks:subtrees:types:excludeBlocks:excludeTypes:keys:excludeKeys:reportOnOwner:channels:playbackTimeInterval:)

```swift
init(kinds: [BlockChangeKind]? = nil, blocks: [DesignBlockID]? = nil, subtrees: [DesignBlockID]? = nil, types: [String]? = nil, excludeBlocks: [DesignBlockID]? = nil, excludeTypes: [String]? = nil, keys: [String]? = nil, excludeKeys: [String]? = nil, reportOnOwner: Bool? = nil, channels: [EngineChannel]? = nil, playbackTimeInterval: Double? = nil)
```

### keys

```swift
var keys: [String]?
```

The property keys to watch. An update then names only these keys, only when their value changed, and carries the new and the previous value. `nil` or empty names every changed key and carries no values.

### kinds

```swift
var kinds: [BlockChangeKind]?
```

The kinds of block changes to deliver. `nil` or empty delivers every kind.

### playbackTimeInterval

```swift
var playbackTimeInterval: Double?
```

The shortest time in seconds between two `playbackTime` channels while a page plays. `nil` or 0 delivers each step. A held step arrives with the next batch that has another change, so the last playback time always arrives.

### reportOnOwner

```swift
var reportOnOwner: Bool?
```

Whether a change of a fill, shape, effect, blur or stroke fill block is also reported on each block that uses it. Such an update names no key: read the owner again. `nil` means `true`.

### subtrees

```swift
var subtrees: [DesignBlockID]?
```

Blocks whose descendants match too, also descendants that are added later. A block that moves out shows as a children change of its old parent and reports no later change, not even its destroy.

### types

```swift
var types: [String]?
```

Block types, short or long (`"graphic"`, `"//ly.img.ubq/graphic"`), or block kinds. Empty allows every type.
