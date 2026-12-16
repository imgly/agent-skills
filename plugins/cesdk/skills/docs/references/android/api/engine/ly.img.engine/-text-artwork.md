# TextArtwork

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Graphics and their text areas on a regular text block. This API is experimental.

```kotlin
data class TextArtwork(val rows: List<TextArtworkRow>, val artworkCoversAllRows: Boolean? = null)
```


## Members

### TextArtwork

```kotlin
constructor(rows: List<TextArtworkRow>, artworkCoversAllRows: Boolean? = null)
```

### artworkCoversAllRows

```kotlin
val artworkCoversAllRows: Boolean? = null
```

Whether artwork on the first row applies to all text lines. Defaults to false.

### rows

```kotlin
val rows: List<TextArtworkRow>
```

At least one row, in the order of the text lines.
