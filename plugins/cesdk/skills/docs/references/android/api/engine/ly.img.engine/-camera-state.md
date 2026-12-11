# CameraState

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The camera of a scene, as an overlay needs it. Every length is in viewport units: dp on Android, without the device pixel ratio.

```kotlin
data class CameraState(val position: PointF, val zoomLevel: Float, val scale: Float, val translation: PointF, val visibleRect: RectF, val viewportSize: SizeF)
```


## Members

### CameraState

```kotlin
constructor(position: PointF, zoomLevel: Float, scale: Float, translation: PointF, visibleRect: RectF, viewportSize: SizeF)
```

### position

```kotlin
val position: PointF
```

### scale

```kotlin
val scale: Float
```

### translation

```kotlin
val translation: PointF
```

### viewportSize

```kotlin
val viewportSize: SizeF
```

### visibleRect

```kotlin
val visibleRect: RectF
```

### zoomLevel

```kotlin
val zoomLevel: Float
```
