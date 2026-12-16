# ImageEncoder

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

An image encoder implemented in Kotlin. The engine calls it on the engine thread; move heavy work off that thread. An export's background engine calls the same instance on its own thread, also while the main engine does, so it must be thread-safe.

```kotlin
interface ImageEncoder
```


## Members

### encode

```kotlin
abstract suspend fun encode(raster: Raster, optionsJson: String): ByteBuffer
```

Encodes one whole image.
