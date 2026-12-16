# ImageEncoderException

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A failure an ImageEncoder reports with its own error code.

```kotlin
class ImageEncoderException(val kind: ImageEncoderException.Kind, message: String) : Exception
```


## Members

### ImageEncoderException

```kotlin
constructor(kind: ImageEncoderException.Kind, message: String)
```

### kind

```kotlin
val kind: ImageEncoderException.Kind
```
