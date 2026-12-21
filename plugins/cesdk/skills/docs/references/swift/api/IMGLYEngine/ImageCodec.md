# ImageCodec

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodec`

An image codec written in Swift. The engine calls it from the main actor; both functions must move their work off it. Each call returns once, with a result or an error.

```swift
protocol ImageCodec : Sendable
```

## Members

### decode(_:maxEdge:page:)

```swift
func decode(_ data: Data, maxEdge: Int, page: Int) async throws -> ImageCodecRaster
```

Decodes one page so that its longest side is at most `maxEdge` pixels. `data`

### info(_:)

```swift
func info(_ data: Data) async throws -> ImageCodecInfo
```

Reads the size, orientation, ICC profile and page count of an image. `data`
