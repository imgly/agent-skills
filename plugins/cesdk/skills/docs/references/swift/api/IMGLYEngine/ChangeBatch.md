# ChangeBatch

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ChangeBatch`

The changes of one engine update that a change subscription receives.

```swift
struct ChangeBatch
```

## Members

### channels

```swift
let channels: [EngineChannel]
```

The channels that changed, sorted.

### childrenChanged

```swift
let childrenChanged: [DesignBlockID]
```

The blocks whose children were added, removed or reordered, sorted.

### created

```swift
let created: [DesignBlockID]
```

The created blocks, sorted.

### destroyed

```swift
let destroyed: [DesignBlockID]
```

The destroyed blocks, sorted.

### init(from:)

```swift
init(from decoder: any Decoder) throws
```

### layoutChanged

```swift
let layoutChanged: [DesignBlockID]
```

The blocks whose laid-out frame or world transform changed. Filled only for the `layout` channel.

### revision

```swift
let revision: UInt64
```

The change revision of the engine. It increases by one for each update that changed anything.

### sequence

```swift
let sequence: UInt64
```

The number of this batch in its subscription. It increases by one per batch, so a gap is a lost batch.

### updated

```swift
let updated: [BlockUpdate]
```

The updated blocks. A created or destroyed block has no update in the same batch.
