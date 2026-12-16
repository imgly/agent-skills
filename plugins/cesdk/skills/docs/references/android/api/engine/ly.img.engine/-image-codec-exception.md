# ImageCodecException

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The failure an ImageCodec reports. Any other exception counts as Kind.CORRUPT.

```kotlin
class ImageCodecException(val kind: ImageCodecException.Kind, message: String? = null) : Exception
```


## Members

### ImageCodecException

```kotlin
constructor(kind: ImageCodecException.Kind, message: String? = null)
```

### kind

```kotlin
val kind: ImageCodecException.Kind
```
