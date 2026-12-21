# TextArtworkRow

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/TextArtworkRow`

A line of text with its baseline and optional graphics.

```swift
struct TextArtworkRow
```

## Members

### artwork

```swift
let artwork: [TextArtworkPiece]
```

Graphics for this line in back-to-front order.

### baseline

```swift
let baseline: SIMD4<Float>
```

The baseline start and end as `[x1, y1, x2, y2]` in fractions of the text block’s frame.

### fillWidth

```swift
let fillWidth: Bool?
```

Whether the line’s visible glyphs fill the baseline width. Defaults to `false`.

### init(baseline:artwork:fillWidth:)

```swift
init(baseline: SIMD4<Float>, artwork: [TextArtworkPiece] = [], fillWidth: Bool? = nil)
```

### init(from:)

```swift
init(from decoder: any Decoder) throws
```
