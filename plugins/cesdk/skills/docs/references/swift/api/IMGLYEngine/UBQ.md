# UBQ

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/UBQ`

```swift
class UBQ
```

## Members

### adaptsCanvasFrameRate

```swift
var adaptsCanvasFrameRate: Bool { get set }
```

### adoptImageCodecs(_:)

```swift
func adoptImageCodecs(_ adopters: UBQImageCodecAdopters)
```

### afterEngineWork

```swift
var afterEngineWork: UBQEngineWork? { get set }
```

### cancelPendingCameraMoves()

```swift
func cancelPendingCameraMoves()
```

### canvasFrameRate(forMaximum:interacting:secondsSincePresent:thermalState:)

```swift
class func canvasFrameRate(forMaximum maximum: Int, interacting: Bool, secondsSincePresent: Double, thermalState: ProcessInfo.ThermalState) -> Int
```

### create(canvas:audioContext:)

```swift
class func create(canvas: MTKView, audioContext: UInt8) throws -> Self
```

### create(size:audioContext:)

```swift
class func create(size: CGSize, audioContext: UInt8) throws -> Self
```

### dispatchToEngine(_:)

```swift
func dispatchToEngine(_ work: @escaping UBQEngineWork)
```

### engineHost

```swift
var engineHost: String { get }
```

### exportArgumentUnsupportedError(_:)

```swift
class func exportArgumentUnsupportedError(_ argument: String) -> any Error
```

### hasPendingWork()

```swift
func hasPendingWork() -> Bool
```

### hasWorkAnUpdateRunsNow()

```swift
func hasWorkAnUpdateRunsNow() -> Bool
```

### imageCodecAdopters()

```swift
func imageCodecAdopters() -> UBQImageCodecAdopters
```

### init(canvas:audioContext:)

```swift
init?(canvas: MTKView, audioContext: UInt8)
```

### init(size:audioContext:)

```swift
init?(size: CGSize, audioContext: UInt8)
```

### isPlaying()

```swift
func isPlaying() -> Bool
```

### lastDrawTime

```swift
var lastDrawTime: CFTimeInterval { get }
```

### markReleased()

```swift
func markReleased()
```

### ownerActor

```swift
weak var ownerActor: AnyObject? { get set }
```

### ownerQueue

```swift
var ownerQueue: dispatch_queue_t? { get }
```

### ownerState

```swift
var ownerState: UnsafePointer<UBQOwnerState> { get }
```

### parkUpdates(wake:context:)

```swift
func parkUpdates(wake: (UnsafeMutableRawPointer?) -> Void, context: UnsafeMutableRawPointer?)
```

### sceneNotValidError()

```swift
class func sceneNotValidError() -> any Error
```

### screenRect(_:)

```swift
func screenRect(_ block: UInt32) -> CGRect
```

### setEngineIdentity(host:)

```swift
func setEngineIdentity(host: String)
```

### supportsTextEditing

```swift
var supportsTextEditing: Bool { get }
```

### test_mark(asClicked:)

```swift
func test_mark(asClicked block: UInt32)
```

### test_pointerDown(_:)

```swift
func test_pointerDown(_ position: CGPoint)
```

### test_pointerMove(_:)

```swift
func test_pointerMove(_ position: CGPoint)
```

### test_pointerUp(_:cancelled:)

```swift
func test_pointerUp(_ position: CGPoint, cancelled: Bool)
```

### test_presentCount()

```swift
func test_presentCount() -> UInt64
```

### textEditingUnsupportedError()

```swift
class func textEditingUnsupportedError() -> any Error
```

### update()

```swift
func update()
```
