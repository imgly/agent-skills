# ImageCodecInfo

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodecInfo`

What an image codec reports about an image without decoding its pixels.

```swift
struct ImageCodecInfo
```

## Members

### height

```swift
let height: Int
```

The height in pixels, as stored.

### icc

```swift
let icc: Data?
```

The embedded ICC profile, or `nil` for an untagged image.

### init(width:height:orientation:icc:pageCount:)

```swift
init(width: Int, height: Int, orientation: Int = 1, icc: Data? = nil, pageCount: Int = 1)
```

### orientation

```swift
let orientation: Int
```

The EXIF orientation 1-8, where 1 means as stored. The engine applies it; codecs never rotate.

### pageCount

```swift
let pageCount: Int
```

The number of pages.

### width

```swift
let width: Int
```

The width in pixels, as stored.
