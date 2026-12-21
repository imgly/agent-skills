# ImageCodecRaster

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodecRaster`

A raster an image codec decoded, before orientation and color management.

```swift
struct ImageCodecRaster
```

## Members

### format

```swift
let format: ImageCodecPixelFormat
```

The layout of `pixels`.

### height

```swift
let height: Int
```

The height in pixels.

### icc

```swift
let icc: Data?
```

The ICC profile of the pixels, or `nil` for untagged pixels.

### init(format:width:height:stride:premultiplied:pixels:icc:)

```swift
init(format: ImageCodecPixelFormat, width: Int, height: Int, stride: Int, premultiplied: Bool = false, pixels: Data, icc: Data? = nil)
```

### pixels

```swift
let pixels: Data
```

At least `stride * height` bytes.

### premultiplied

```swift
let premultiplied: Bool
```

Whether the color samples are premultiplied by alpha.

### stride

```swift
let stride: Int
```

The bytes per row, at least `width` times the pixel size of `format`.

### width

```swift
let width: Int
```

The width in pixels.
