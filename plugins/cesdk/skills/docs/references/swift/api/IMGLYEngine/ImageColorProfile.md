# ImageColorProfile

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageColorProfile`

The ICC profile of an image fill. See [`getImageFillColorProfile(_:)`](blockapi/getimagefillcolorprofile(_:).md).

```swift
struct ImageColorProfile
```

## Members

### contentHash

```swift
let contentHash: String
```

SHA-256 of [`data`](data.md), base64 encoded.

### data

```swift
let data: Data
```

A copy of the profile bytes, for `engine.scene.setDocumentColorProfile(_:from:)`.

### name

```swift
let name: String
```

The ICC `desc` tag of the profile. Empty when the profile carries no description.

### source

```swift
let source: ImageColorProfileSource
```

Where the engine found the profile.

### space

```swift
let space: ProfileColorSpace
```

The component space that the profile describes. It names the slot that accepts [`data`](data.md).
