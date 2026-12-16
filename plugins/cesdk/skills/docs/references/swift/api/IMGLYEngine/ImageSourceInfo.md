# ImageSourceInfo

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageSourceInfo`

The size of an image as the engine displays it.

```swift
struct ImageSourceInfo
```

## Members

### height

```swift
let height: Int
```

The height in pixels, after the EXIF orientation.

### init(width:height:orientation:pageCount:)

```swift
init(width: Int, height: Int, orientation: Int, pageCount: Int)
```

### orientation

```swift
let orientation: Int
```

The EXIF orientation 1-8 that the source declares. The engine applies it.

### pageCount

```swift
let pageCount: Int
```

The number of pages. The engine shows the first.

### width

```swift
let width: Int
```

The width in pixels, after the EXIF orientation.
