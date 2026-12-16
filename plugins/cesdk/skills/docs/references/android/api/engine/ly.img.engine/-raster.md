# Raster

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A decoded raster, before orientation and color management.

```kotlin
class Raster(val format: PixelFormat, val width: Int, val height: Int, val stride: Int, val pixels: ByteBuffer, val premultiplied: Boolean = false, val icc: ByteArray = ByteArray(0))
```


## Members

### Raster

```kotlin
constructor(format: PixelFormat, width: Int, height: Int, stride: Int, pixels: ByteBuffer, premultiplied: Boolean = false, icc: ByteArray = ByteArray(0))
```

### format

```kotlin
val format: PixelFormat
```

### height

```kotlin
val height: Int
```

### icc

```kotlin
val icc: ByteArray
```

### pixels

```kotlin
val pixels: ByteBuffer
```

### premultiplied

```kotlin
val premultiplied: Boolean = false
```

### stride

```kotlin
val stride: Int
```

### width

```kotlin
val width: Int
```
