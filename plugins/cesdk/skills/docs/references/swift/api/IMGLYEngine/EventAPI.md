# EventAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EventAPI`

```swift
@MainActor final class EventAPI
```

## Members

### changesPublisher(_:)

```swift
@MainActor func changesPublisher(_ filter: BlockChangeFilter = .init()) throws -> AnyPublisher<ChangeBatch, Never>
```

Subscribe to the property-level changes of each engine update. `filter`

### publisher(blocks:)

```swift
@MainActor func publisher(blocks: [DesignBlockID]) -> AnyPublisher<[BlockEvent], Never>
```

Subscribe to block life-cycle events. `blocks`

### subscribe(to:)

```swift
@MainActor func subscribe(to blocks: [DesignBlockID]) -> AsyncStream<[BlockEvent]>
```

Subscribe to block life-cycle events. `blocks`

### subscribeChanges(_:)

```swift
@MainActor func subscribeChanges(_ filter: BlockChangeFilter = .init()) throws -> AsyncStream<ChangeBatch>
```

Subscribe to the property-level changes of each engine update. `filter`
