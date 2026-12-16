# TextArtworkPiece

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A graphic associated with a line of text.

```kotlin
data class TextArtworkPiece
```


## Members

### TextArtworkPiece

```kotlin
constructor(source: TextArtworkPiece.Source, bounds: TextArtworkPiece.Bounds, cutout: Boolean? = null, useTextColor: Boolean? = null, opacity: Float? = null, fit: TextArtworkPiece.Fit? = null, slices: TextArtworkPiece.Slices? = null, tint: RGBAColor? = null)
```

### bounds

```kotlin
val bounds: TextArtworkPiece.Bounds
```

### cutout

```kotlin
val cutout: Boolean?
```

Cuts the row's glyphs out of this graphic. Glyphs outside its bounds still draw as text.

### fit

```kotlin
val fit: TextArtworkPiece.Fit?
```

Sizes a URI graphic within its bounds. Defaults to Fit.STRETCH.

### opacity

```kotlin
val opacity: Float?
```

Artwork opacity between zero and one. Defaults to one.

### slices

```kotlin
val slices: TextArtworkPiece.Slices?
```

### source

```kotlin
val source: TextArtworkPiece.Source
```

### tint

```kotlin
val tint: RGBAColor?
```

Fills the graphic with an sRGB color, preserving its original alpha.

### useTextColor

```kotlin
val useTextColor: Boolean?
```

Uses the color of the first character in the associated text row.
