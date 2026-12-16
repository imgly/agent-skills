# ImageCodecDetection

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodecDetection`

The decoder that the engine picks for an image.

```swift
struct ImageCodecDetection
```

## Members

### codecID

```swift
let codecID: String?
```

The id of the registered codec, such as `imgly.raw`. `nil` for a format the engine decodes itself.

### init(codecID:mimeType:)

```swift
init(codecID: String?, mimeType: String)
```

### mimeType

```swift
let mimeType: String
```

The MIME type of the image: one the codec lists, or the sniffed type of a built-in format.
