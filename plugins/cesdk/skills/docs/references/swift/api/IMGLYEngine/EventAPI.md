# EventAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EventAPI`

```swift
final class EventAPI
```

## Members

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
