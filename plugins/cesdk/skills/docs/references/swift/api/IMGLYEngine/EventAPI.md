# EventAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EventAPI`

```swift
final class EventAPI
```

## Members

### changesPublisher(_:)

```swift
func changesPublisher(_ filter: BlockChangeFilter = .init()) throws -> AnyPublisher<ChangeBatch, Never>
```

Subscribe to the property-level changes of each engine update. `filter`

### publisher(blocks:)

```swift
func publisher(blocks: [DesignBlockID]) -> AnyPublisher<[BlockEvent], Never>
```

Subscribe to block life-cycle events. `blocks`

### subscribe(to:)

```swift
func subscribe(to blocks: [DesignBlockID]) -> AsyncStream<[BlockEvent]>
```

Subscribe to block life-cycle events. `blocks`

### subscribeChanges(_:)

```swift
func subscribeChanges(_ filter: BlockChangeFilter = .init()) throws -> AsyncStream<ChangeBatch>
```

Subscribe to the property-level changes of each engine update. `filter`
