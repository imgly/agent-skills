# ImageInfo

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

What ImageCodec.info reports without decoding pixels.

```kotlin
class ImageInfo(val width: Int, val height: Int, val orientation: Int = 1, val icc: ByteArray = ByteArray(0), val pageCount: Int = 1)
```


## Members

### ImageInfo

```kotlin
constructor(width: Int, height: Int, orientation: Int = 1, icc: ByteArray = ByteArray(0), pageCount: Int = 1)
```

### height

```kotlin
val height: Int
```

### icc

```kotlin
val icc: ByteArray
```

### orientation

```kotlin
val orientation: Int = 1
```

### pageCount

```kotlin
val pageCount: Int = 1
```

### width

```kotlin
val width: Int
```
