# ImageEncoderError

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageEncoderError`

The failure of an image encoder that the export reports as such. Any other error thrown by an encoder becomes `IMAGE_ENCODER.FAILED` with the error’s description.

```swift
enum ImageEncoderError
```

## Members

### ImageEncoderError.invalidOptions(_:)

```swift
case invalidOptions(String)
```

The export’s `encoderOptions` are invalid. The message names the key.

### ImageEncoderError.unsupportedPixelFormat(_:)

```swift
case unsupportedPixelFormat(String)
```

The encoder cannot take the raster’s pixel format.
