# ArchiveFile

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A file that SceneApi.saveToArchive adds to the archive, such as a cover image or a storyboard.

```kotlin
data class ArchiveFile(val path: String, val data: ByteBuffer)
```


## Members

### ArchiveFile

```kotlin
constructor(path: String, data: ByteBuffer)
```

### data

```kotlin
val data: ByteBuffer
```

### path

```kotlin
val path: String
```
