# ImageCodecDescriptor

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

What an image codec declares about itself. The engine matches images against it without calling the codec.

```kotlin
class ImageCodecDescriptor(val id: String, val version: String, val mimeTypes: List<String>, val extensions: List<String>, val magic: List<MagicPattern> = emptyList(), val formats: List<PixelFormat> = listOf(PixelFormat.RGBA8))
```


## Members

### ImageCodecDescriptor

```kotlin
constructor(id: String, version: String, mimeTypes: List<String>, extensions: List<String>, magic: List<MagicPattern> = emptyList(), formats: List<PixelFormat> = listOf(PixelFormat.RGBA8))
```

### extensions

```kotlin
val extensions: List<String>
```

### formats

```kotlin
val formats: List<PixelFormat>
```

### id

```kotlin
val id: String
```

### magic

```kotlin
val magic: List<MagicPattern>
```

### mimeTypes

```kotlin
val mimeTypes: List<String>
```

### version

```kotlin
val version: String
```
