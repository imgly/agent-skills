# Gray

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A Gray asset color. Applying it gives tint 1.

```kotlin
data class Gray(@FloatRange(from = 0.0, to = 1.0)val gray: Float) : AssetColor
```


## Members

### Gray

```kotlin
constructor(@FloatRange(from = 0.0, to = 1.0)gray: Float)
```

### gray

```kotlin
val gray: Float
```

The gray in the range of 0 (black) to 1 (white).
