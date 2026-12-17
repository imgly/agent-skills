# ImageCodecError

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodecError`

The failure of an image codec. Any other error thrown by a codec counts as [`ImageCodecError.corrupt`](imagecodecerror/corrupt.md).

```swift
enum ImageCodecError
```

## Members

### ImageCodecError.corrupt

```swift
case corrupt
```

The image is corrupt or truncated.

### ImageCodecError.tooLarge

```swift
case tooLarge
```

The image is too large to decode.

### ImageCodecError.unsupported

```swift
case unsupported
```

The codec does not decode this image, so the engine tries the next codec.

### init(rawValue:)

```swift
init?(rawValue: Int)
```
