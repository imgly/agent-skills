# ImageCodecPixelFormat

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodecPixelFormat`

The pixel layout of a decoded raster.

```swift
@objc enum ImageCodecPixelFormat
```

## Members

### ImageCodecPixelFormat.cmyk8

```swift
case cmyk8
```

Four 8-bit samples per pixel: cyan, magenta, yellow, black.

### ImageCodecPixelFormat.cmyka16

```swift
case cmyka16
```

Five 16-bit samples per pixel: cyan, magenta, yellow, black, alpha.

### ImageCodecPixelFormat.rgba16

```swift
case rgba16
```

Four 16-bit native-endian samples per pixel.

### ImageCodecPixelFormat.rgba8

```swift
case rgba8
```

Four 8-bit samples per pixel: red, green, blue, alpha.

### ImageCodecPixelFormat.rgbaF16

```swift
case rgbaF16
```

Four 16-bit float samples per pixel, scene-linear.

### ImageCodecPixelFormat.rgbaF32

```swift
case rgbaF32
```

Four 32-bit float samples per pixel, scene-linear.

### init(rawValue:)

```swift
init?(rawValue: Int)
```
