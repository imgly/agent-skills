# BrushPoint

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

One sampled point of a brush stroke.

```kotlin
data class BrushPoint(val x: Float, val y: Float, val pressure: Float = 1.0f, val t: Long = 0)
```


## Members

### BrushPoint

```kotlin
constructor(x: Float, y: Float, pressure: Float = 1.0f, t: Long = 0)
```

### pressure

```kotlin
val pressure: Float = 1.0f
```

### t

```kotlin
val t: Long = 0
```

### x

```kotlin
val x: Float
```

### y

```kotlin
val y: Float
```
