# TextArtwork

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/TextArtwork`

Graphics and their text areas on a regular text block.

```swift
struct TextArtwork
```

## Members

### artworkCoversAllRows

```swift
let artworkCoversAllRows: Bool?
```

Whether artwork on the first row applies to all text lines. Defaults to `false`.

### init(from:)

```swift
init(from decoder: any Decoder) throws
```

### init(rows:artworkCoversAllRows:)

```swift
init(rows: [TextArtworkRow], artworkCoversAllRows: Bool? = nil)
```

### rows

```swift
let rows: [TextArtworkRow]
```

At least one row, in the order of the text lines.
