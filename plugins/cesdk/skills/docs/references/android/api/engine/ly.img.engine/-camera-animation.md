# CameraAnimation

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

How SceneApi.setCameraView animates the camera. A touch, a pinch or another camera change ends the animation.

```kotlin
data class CameraAnimation(val duration: Double = 0.5, val easing: AnimationEasingType = AnimationEasingType.EASE_IN_OUT)
```


## Members

### CameraAnimation

```kotlin
constructor(duration: Double = 0.5, easing: AnimationEasingType = AnimationEasingType.EASE_IN_OUT)
```

### duration

```kotlin
val duration: Double = 0.5
```

### easing

```kotlin
val easing: AnimationEasingType
```
