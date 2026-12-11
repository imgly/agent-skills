# Color

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/Color`

```swift
enum Color
```

## Members

### cgColor

```swift
var cgColor: CGColor? { get }
```

The color as a `CGColor`. A CMYK color is in `CGColorSpace.genericCMYK`, with its tint as the alpha. A Gray color is its tinted gray in `CGColorSpace.genericGrayGamma2_2`. Neither is the profile that the engine draws with. For the sRGB color that the canvas draws, call `EditorAPI.convertColorToColorSpace(color:colorSpace:)` first. A spot color gives `nil`.

### Color.cmyk(c:m:y:k:tint:)

```swift
case cmyk(c: Float, m: Float, y: Float, k: Float, tint: Float = 1)
```

### Color.gray(gray:tint:)

```swift
case gray(gray: Float, tint: Float = 1)
```

A color of one gray channel, without alpha. `gray` runs from 0 (black) to 1 (white). The tint scales the ink, so the drawn gray is `1 - (1 - gray) * tint`.

### Color.rgba(r:g:b:a:)

```swift
case rgba(r: Float, g: Float, b: Float, a: Float = 1)
```

### Color.spot(name:tint:externalReference:)

```swift
case spot(name: String, tint: Float = 1, externalReference: String = "")
```

### colorSpace

```swift
var colorSpace: ColorSpace { get }
```

### init(cgColor:)

```swift
init?(cgColor: CGColor)
```

`cgColor` A `CGColor` in `sRGB` or `genericCMYK` color space. Any other color space will be converted to `sRGB`.

### init(from:)

```swift
init(from decoder: any Decoder) throws
```

### init(uiColor:)

```swift
init?(uiColor: UIColor)
```

`uiColor` An `UIColor` in `sRGB` or `genericCMYK` color space. Any other color space will be converted to `sRGB`.

### uiColor

```swift
var uiColor: UIColor? { get }
```
