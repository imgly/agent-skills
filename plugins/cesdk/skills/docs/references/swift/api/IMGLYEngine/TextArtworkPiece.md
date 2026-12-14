# TextArtworkPiece

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/TextArtworkPiece`

A graphic associated with a line of text.

```swift
struct TextArtworkPiece
```

## Members

### bounds

```swift
let bounds: SIMD4<Float>
```

The graphic’s bounds as `[x, y, width, height]` in fractions of the text block’s frame.

### cutout

```swift
let cutout: Bool?
```

Cuts the row’s glyphs out of this graphic. Glyphs outside its bounds still draw as text.

### encode(to:)

```swift
func encode(to encoder: any Encoder) throws
```

### fit

```swift
let fit: TextArtworkPiece.Fit?
```

Sizes a URI graphic within its bounds. Defaults to `.stretch`.

### init(from:)

```swift
init(from decoder: any Decoder) throws
```

### Slices-swift.struct.init(from:)

```swift
init(from decoder: any Decoder) throws
```

### Fit-swift.enum.init(rawValue:)

```swift
init?(rawValue: String)
```

### init(source:bounds:cutout:useTextColor:opacity:fit:slices:tint:)

```swift
init(source: TextArtworkPiece.Source, bounds: SIMD4<Float>, cutout: Bool? = nil, useTextColor: Bool? = nil, opacity: Float? = nil, fit: TextArtworkPiece.Fit? = nil, slices: TextArtworkPiece.Slices? = nil, tint: SIMD4<Float>? = nil)
```

### Slices-swift.struct.init(sourceInsets:targetInsetsByWidth:)

```swift
init(sourceInsets: SIMD4<Float>, targetInsetsByWidth: SIMD4<Float>)
```

### opacity

```swift
let opacity: Float?
```

Artwork opacity between zero and one. Defaults to one.

### slices

```swift
let slices: TextArtworkPiece.Slices?
```

### source

```swift
let source: TextArtworkPiece.Source
```

### Slices-swift.struct.sourceInsets

```swift
let sourceInsets: SIMD4<Float>
```

Fractions of the source image’s width (horizontal) or height (vertical).

### Slices-swift.struct.targetInsetsByWidth

```swift
let targetInsetsByWidth: SIMD4<Float>
```

Fractions of the target bounds’ width.

### TextArtworkPiece.Fit

```swift
enum Fit
```

How a URI graphic fills its bounds.

### Fit-swift.enum.TextArtworkPiece.Fit.contain

```swift
case contain
```

### Fit-swift.enum.TextArtworkPiece.Fit.crop

```swift
case crop
```

### Fit-swift.enum.TextArtworkPiece.Fit.stretch

```swift
case stretch
```

### TextArtworkPiece.Slices

```swift
struct Slices
```

Insets for stretching an image while preserving its corners. Insets are left, top, right, bottom.

### TextArtworkPiece.Source

```swift
enum Source
```

### Source-swift.enum.TextArtworkPiece.Source.svg(_:)

```swift
case svg(String)
```

Self-contained SVG markup. Convert SVG text to outlines first.

### Source-swift.enum.TextArtworkPiece.Source.uri(_:)

```swift
case uri(String)
```

A resource URI, including engine-specific URI schemes.

### tint

```swift
let tint: SIMD4<Float>?
```

Fills the graphic with an sRGB `[red, green, blue, alpha]` color, preserving its original alpha.

### useTextColor

```swift
let useTextColor: Bool?
```

Uses the color of the first character in the associated text row.
