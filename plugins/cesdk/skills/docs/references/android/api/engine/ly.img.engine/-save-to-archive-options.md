# SaveToArchiveOptions

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Options for saving a scene to an archive.

```kotlin
data class SaveToArchiveOptions(val compression: CompressionOptions? = null, val additionalFiles: List<ArchiveFile> = emptyList())
```


## Members

### SaveToArchiveOptions

```kotlin
constructor(compression: CompressionOptions? = null, additionalFiles: List<ArchiveFile> = emptyList())
```

### additionalFiles

```kotlin
val additionalFiles: List<ArchiveFile>
```

### compression

```kotlin
val compression: CompressionOptions? = null
```
