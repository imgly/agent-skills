# ImageColorProfile

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The ICC profile of an image fill. See BlockApi.getImageFillColorProfile.

```kotlin
data class ImageColorProfile(val source: ImageColorProfileSource, val space: ProfileColorSpace, val name: String, val contentHash: String, val data: ByteBuffer)
```


## Members

### ImageColorProfile

```kotlin
constructor(source: ImageColorProfileSource, space: ProfileColorSpace, name: String, contentHash: String, data: ByteBuffer)
```

### contentHash

```kotlin
val contentHash: String
```

### data

```kotlin
val data: ByteBuffer
```

### name

```kotlin
val name: String
```

### source

```kotlin
val source: ImageColorProfileSource
```

### space

```kotlin
val space: ProfileColorSpace
```
