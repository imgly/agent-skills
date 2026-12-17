# ImageCodecDescriptor

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodecDescriptor`

What an image codec declares about itself. The engine matches images against it without calling the codec.

```swift
struct ImageCodecDescriptor
```

## Members

### extensions

```swift
let extensions: [String]
```

Lowercase file extensions without the dot, such as `tif`.

### formats

```swift
let formats: [ImageCodecPixelFormat]
```

The pixel formats `decode` may return.

### id

```swift
let id: String
```

Unique id such as `imgly.tiff`. Registering an id again replaces the earlier codec.

### init(id:version:mimeTypes:extensions:magic:formats:)

```swift
init(id: String, version: String, mimeTypes: [String], extensions: [String], magic: [ImageCodecMagicPattern], formats: [ImageCodecPixelFormat])
```

### magic

```swift
let magic: [ImageCodecMagicPattern]
```

Magic-byte probes, checked against the first 4096 bytes of a file.

### mimeTypes

```swift
let mimeTypes: [String]
```

Lowercase MIME types such as `image/tiff`.

### version

```swift
let version: String
```

The semantic version of the codec build.
