# TextArtworkRow

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A line of text with its baseline and optional graphics.

```kotlin
data class TextArtworkRow(val baselineStart: Vector2, val baselineEnd: Vector2, val artwork: List<TextArtworkPiece> = emptyList(), val fillWidth: Boolean? = null)
```


## Members

### TextArtworkRow

```kotlin
constructor(baselineStart: Vector2, baselineEnd: Vector2, artwork: List<TextArtworkPiece> = emptyList(), fillWidth: Boolean? = null)
```

### artwork

```kotlin
val artwork: List<TextArtworkPiece>
```

Graphics for this line in back-to-front order.

### baselineEnd

```kotlin
val baselineEnd: Vector2
```

End of the baseline in fractions of the text block's frame.

### baselineStart

```kotlin
val baselineStart: Vector2
```

Start of the baseline in fractions of the text block's frame.

### fillWidth

```kotlin
val fillWidth: Boolean? = null
```

Whether the line's visible glyphs fill the baseline width. Defaults to false.
