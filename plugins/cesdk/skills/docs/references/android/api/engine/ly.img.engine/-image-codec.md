# ImageCodec

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

An image codec implemented in Kotlin. The engine calls it on the engine thread; move heavy work off that thread. An export's background engine calls the same instance on its own thread, also while the main engine does, so it must be thread-safe.

```kotlin
interface ImageCodec
```


## Members

### decode

```kotlin
abstract suspend fun decode(bytes: ByteBuffer, maxEdge: Int, page: Int): Raster
```

Decodes one page so that its longest side is at most maxEdge pixels.

### info

```kotlin
abstract suspend fun info(bytes: ByteBuffer): ImageInfo
```

Reads size, orientation, ICC profile and page count from the encoded bytes.
