# Slices

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Insets for stretching an image while preserving its corners.

```kotlin
data class Slices(val sourceInsets: TextArtworkPiece.Insets, val targetInsetsByWidth: TextArtworkPiece.Insets)
```


## Members

### Slices

```kotlin
constructor(sourceInsets: TextArtworkPiece.Insets, targetInsetsByWidth: TextArtworkPiece.Insets)
```

### sourceInsets

```kotlin
val sourceInsets: TextArtworkPiece.Insets
```

Fractions of the source image's width (horizontal) or height (vertical).

### targetInsetsByWidth

```kotlin
val targetInsetsByWidth: TextArtworkPiece.Insets
```

Fractions of the target bounds' width.
