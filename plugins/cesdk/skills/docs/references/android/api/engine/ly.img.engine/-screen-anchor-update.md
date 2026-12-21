# ScreenAnchorUpdate

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The position of one screen anchor in the frame that the engine drew, as BlockApi.onScreenAnchorsChanged emits it.

```kotlin
data class ScreenAnchorUpdate(val anchor: ScreenAnchor, val block: DesignBlock, val x: Float, val y: Float, val rect: RectF, val state: ScreenAnchorUpdate.State)
```


## Members

### ScreenAnchorUpdate

```kotlin
constructor(anchor: ScreenAnchor, block: DesignBlock, x: Float, y: Float, rect: RectF, state: ScreenAnchorUpdate.State)
```

### anchor

```kotlin
val anchor: ScreenAnchor
```

The anchor that BlockApi.addScreenAnchor returned.

### block

```kotlin
val block: DesignBlock
```

The block of the anchor.

### rect

```kotlin
val rect: RectF
```

The axis-aligned screen rectangle of the block, in the same screen space.

### state

```kotlin
val state: ScreenAnchorUpdate.State
```

Where the anchor is in the drawn frame.

### x

```kotlin
val x: Float
```

The anchor point with its offset, in the screen space of BlockApi.getScreenSpaceBoundingBoxRect.

### y

```kotlin
val y: Float
```

The anchor point with its offset, in the same screen space.
