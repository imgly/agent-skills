# ImageEncoderDescriptor

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageEncoderDescriptor`

What an image encoder declares about itself.

```swift
struct ImageEncoderDescriptor
```

## Members

### fileExtension

```swift
let fileExtension: String
```

The lowercase file extension without the dot, such as `tif`.

### id

```swift
let id: String
```

Unique id such as `imgly.tiff`. Registering an id again replaces the earlier encoder.

### init(id:mimeTypes:fileExtension:optionsSchemaJSON:)

```swift
init(id: String, mimeTypes: [String], fileExtension: String, optionsSchemaJSON: String = "")
```

### mimeTypes

```swift
let mimeTypes: [String]
```

Lowercase MIME types such as `image/tiff`. An export to one of them that the engine does not encode itself reaches this encoder.

### optionsSchemaJSON

```swift
let optionsSchemaJSON: String
```

The option schema as JSON (key, type, range, default per option), or empty for an encoder without options.
