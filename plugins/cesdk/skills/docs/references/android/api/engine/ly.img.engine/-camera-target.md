# CameraTarget

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The camera state that SceneApi.setCameraView moves to. A field you leave out keeps its current value. Set at most one of position and centerOn.

```kotlin
data class CameraTarget(val position: PointF? = null, val centerOn: DesignBlock? = null, val zoomLevel: Float? = null)
```


## Members

### CameraTarget

```kotlin
constructor(position: PointF? = null, centerOn: DesignBlock? = null, zoomLevel: Float? = null)
```

### centerOn

```kotlin
val centerOn: DesignBlock? = null
```

### position

```kotlin
val position: PointF? = null
```

### zoomLevel

```kotlin
val zoomLevel: Float? = null
```
