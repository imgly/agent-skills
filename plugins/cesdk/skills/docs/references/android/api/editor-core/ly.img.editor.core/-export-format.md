# ExportFormat

- **Module:** `ly.img:editor-core`
- **Package:** `ly.img.editor.core`

A format that the export button of the navigation bar offers, such as PNG, TIFF from the image_tiff_encode trait, MP4 with H.264 or an animated GIF. ly.img.editor.core.component.rememberExport lists the availableExportFormats.

```kotlin
data class ExportFormat(val mimeType: String, val extension: String, val videoCodec: VideoCodec? = null)
```


## Members

### ExportFormat

```kotlin
constructor(mimeType: String, extension: String, videoCodec: VideoCodec? = null)
```

### extension

```kotlin
val extension: String
```

### label

```kotlin
val label: String
```

The name of the format in the export list, such as JPEG XL or MP4 (H.264).

### mimeType

```kotlin
val mimeType: String
```

### videoCodec

```kotlin
val videoCodec: VideoCodec? = null
```

### videoMimeType

```kotlin
val videoMimeType: MimeType
```

The MimeType of a video format or of GIF, for ly.img.engine.BlockApi.exportVideo.
