# GrayColor

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A color of one gray channel. It has no alpha.

```kotlin
data class GrayColor : Color
```


## Members

### gray

```kotlin
val gray: Float
```

The gray in the range of 0 (black) to 1 (white).

### tint

```kotlin
val tint: Float = 1.0f
```

The tint component in the range of 0 to 1. It scales the ink, so the drawn gray is 1 - (1 - gray) * tint.
