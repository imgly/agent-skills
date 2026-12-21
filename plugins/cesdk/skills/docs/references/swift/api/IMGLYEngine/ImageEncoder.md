# ImageEncoder

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageEncoder`

An image encoder written in Swift. The engine calls it from the main actor when an export targets one of its MIME types; it must move its work off the main actor and return once, with the file or an error.

```swift
protocol ImageEncoder : Sendable
```

## Members

### encode(_:optionsJSON:)

```swift
func encode(_ raster: ImageCodecRaster, optionsJSON: String) async throws -> Data
```

Encodes one whole image. `raster`
