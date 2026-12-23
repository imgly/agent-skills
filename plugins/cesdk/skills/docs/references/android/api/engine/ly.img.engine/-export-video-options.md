# ExportVideoOptions

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
data class ExportVideoOptions(val h264Profile: Int = 77, val h264Level: Int = 52, val videoBitrate: Int = BITRATE_SYSTEM, val audioBitrate: Int = 0, val frameRate: Float? = null, val targetWidth: Float? = null, val targetHeight: Float? = null, val allowTextOverhang: Boolean = false, val videoCodec: VideoCodec = VideoCodec.AUTO, val audioCodec: AudioCodec = AudioCodec.AUTO, val exportAlpha: Boolean = false, val coverTimeOffset: Double? = null, val timeOffset: Double = 0.0, val duration: Double? = null, val av1EncodingMode: AV1EncodingMode = AV1EncodingMode.REALTIME, val foregroundService: ExportForegroundService? = null, val resumeDirectory: String? = null, val resumeInterval: Double = 10.0)
```


## Members

### ExportVideoOptions

```kotlin
constructor(h264Profile: Int = 77, h264Level: Int = 52, videoBitrate: VideoBitrate, audioBitrate: Int = 0, frameRate: Float? = null, targetWidth: Float? = null, targetHeight: Float? = null, allowTextOverhang: Boolean = false, videoCodec: VideoCodec = VideoCodec.AUTO, audioCodec: AudioCodec = AudioCodec.AUTO, exportAlpha: Boolean = false, coverTimeOffset: Double? = null, av1EncodingMode: AV1EncodingMode = AV1EncodingMode.REALTIME)
```

```kotlin
constructor(h264Profile: Int = 77, h264Level: Int = 52, videoBitrate: Int = BITRATE_SYSTEM, audioBitrate: Int = 0, frameRate: Float? = null, targetWidth: Float? = null, targetHeight: Float? = null, allowTextOverhang: Boolean = false, videoCodec: VideoCodec = VideoCodec.AUTO, audioCodec: AudioCodec = AudioCodec.AUTO, exportAlpha: Boolean = false, coverTimeOffset: Double? = null, timeOffset: Double = 0.0, duration: Double? = null, av1EncodingMode: AV1EncodingMode = AV1EncodingMode.REALTIME)
```

```kotlin
constructor(h264Profile: Int, h264Level: Int, videoBitrate: Int, audioBitrate: Int, frameRate: Float?, targetWidth: Float?, targetHeight: Float?, allowTextOverhang: Boolean, videoCodec: VideoCodec, audioCodec: AudioCodec, exportAlpha: Boolean, coverTimeOffset: Double?, timeOffset: Double, duration: Double?)
```

```kotlin
constructor(h264Profile: Int, h264Level: Int, videoBitrate: Int, audioBitrate: Int, frameRate: Float?, targetWidth: Float?, targetHeight: Float?, allowTextOverhang: Boolean, videoCodec: VideoCodec, audioCodec: AudioCodec, exportAlpha: Boolean, coverTimeOffset: Double?)
```

```kotlin
constructor(h264Profile: Int = 77, h264Level: Int = 52, videoBitrate: Int = BITRATE_SYSTEM, audioBitrate: Int = 0, frameRate: Float? = null, targetWidth: Float? = null, targetHeight: Float? = null, allowTextOverhang: Boolean = false, videoCodec: VideoCodec = VideoCodec.AUTO, audioCodec: AudioCodec = AudioCodec.AUTO, exportAlpha: Boolean = false, coverTimeOffset: Double? = null, timeOffset: Double = 0.0, duration: Double? = null, av1EncodingMode: AV1EncodingMode = AV1EncodingMode.REALTIME, foregroundService: ExportForegroundService? = null, resumeDirectory: String? = null, resumeInterval: Double = 10.0)
```

The video export options with a strongly typed video bitrate. All parameters match the primary constructor, except that videoBitrate selects the bitrate as a VideoBitrate: VideoBitrate.System (the platform encoder uses the shared resolution/framerate default), VideoBitrate.Auto (the same bounded default across platforms) or VideoBitrate.Custom (an explicit bitrate in bits per second). The constructor without foregroundService, resumeDirectory and resumeInterval. Code compiled against the previous release calls it and its default arguments, so it keeps this signature and these defaults. It sets foregroundService and resumeDirectory to null and resumeInterval to 10.

### allowTextOverhang

```kotlin
val allowTextOverhang: Boolean = false
```

If true, the export will include text bounding boxes that account for glyph overhangs. When enabled, text blocks with glyphs that extend beyond their frame (e.g., decorative fonts with swashes) will be exported with the full glyph bounds visible, preventing text clipping. The default value is false.

### audioBitrate

```kotlin
val audioBitrate: Int = 0
```

The audio bitrate in bits per second. If the value is 0, the bitrate is automatically determined by audio (128kbps for stereo AAC stream).

### audioCodec

```kotlin
val audioCodec: AudioCodec
```

The codec to encode the audio with. AudioCodec.AUTO picks AAC for MimeType.MP4 and Opus for MimeType.WEBM. A codec that the file type cannot hold fails the export.

### av1EncodingMode

```kotlin
val av1EncodingMode: AV1EncodingMode
```

How an AV1 export trades speed for quality. Other codecs ignore it. AV1EncodingMode.QUALITY gives a sharper video at the same bitrate, but the export takes about ten times as long and about three times the memory. The default value is AV1EncodingMode.REALTIME.

### copy

```kotlin
fun copy(h264Profile: Int = this.h264Profile, h264Level: Int = this.h264Level, videoBitrate: Int = this.videoBitrate, audioBitrate: Int = this.audioBitrate, frameRate: Float? = this.frameRate, targetWidth: Float? = this.targetWidth, targetHeight: Float? = this.targetHeight, allowTextOverhang: Boolean = this.allowTextOverhang, videoCodec: VideoCodec = this.videoCodec, audioCodec: AudioCodec = this.audioCodec, exportAlpha: Boolean = this.exportAlpha, coverTimeOffset: Double? = this.coverTimeOffset, timeOffset: Double = this.timeOffset, duration: Double? = this.duration, av1EncodingMode: AV1EncodingMode = this.av1EncodingMode): ExportVideoOptions
```

The copy without foregroundService, resumeDirectory and resumeInterval, so that code compiled against the previous release keeps linking. It keeps the foregroundService, resumeDirectory and resumeInterval of these options.

### coverTimeOffset

```kotlin
val coverTimeOffset: Double? = null
```

Cover time in seconds from the beginning of the exported video. Null uses the page cover time when playback/coverTimeEnabled is true, else the page playback position at export start. Either is clamped to the exported frames. A scene uses its first frame. An explicit value must be finite and within [0, export duration). The frame containing that time is embedded as a PNG, preserving the export aspect ratio with both dimensions at most 512 pixels.

### duration

```kotlin
val duration: Double? = null
```

The duration in seconds of the final video. Null exports the duration of the page or the scene, starting at timeOffset, like the other platforms. Read by the BlockApi.exportVideo overloads that take no duration parameter.

### exportAlpha

```kotlin
val exportAlpha: Boolean = false
```

Keep the transparency of the page in the video, as a second stream. Only VideoCodec.VP8 and VideoCodec.VP9 in MimeType.WEBM keep it, and any other codec fails the export. A GIF keeps 1-bit transparency; a GIF of a block that is not a page always keeps it. The default value is false.

### foregroundService

```kotlin
val foregroundService: ExportForegroundService? = null
```

Runs the export in a foreground service with a progress notification, so that it continues while the app is in the background. The default value is null: the export runs as before, and Android can stop it when the user leaves the app. Note that the app must declare the permissions that ExportForegroundService names.

### frameRate

```kotlin
val frameRate: Float? = null
```

The target frame rate of the exported video in Hz, greater than 0 and at most 240. The default value is null: the video uses the scene's scene/frameRate, the frame that the preview motion blur shows, or 30 when that is not a positive number. A GIF takes at most 50.

### h264Level

```kotlin
val h264Level: Int = 52
```

Controls the H.264 encoding level. This relates to parameters used by the encoder such as bit rate, timings and motion vectors. Defined by the spec are levels 1.0 up to 6.2. To arrive at an integer value, the level is multiplied by ten. E.g. to get level 5.2, pass a value of 52. The default value is 52.

### h264Profile

```kotlin
val h264Profile: Int = 77
```

Determines the encoder feature set and in turn the quality, size and speed of the encoding process. The default value is 77 (Main Profile).

### resumeDirectory

```kotlin
val resumeDirectory: String? = null
```

A directory where the export keeps its progress, so the same export after a crash or a cancel resumes there. The export writes only files whose names start with ubq-resume-, and removes them when it succeeds. BlockApi.exportVideo of a page, or of a block in a page, to video/mp4, video/webm or image/gif takes a directory. exportAlpha works only with video/webm and image/gif. A scene, another file type and transparency in an MP4 fail with EngineErrorCode.ENCODE_EXPORT_RESUME_UNSUPPORTED. A changed scene, block, time range or option fails with EngineErrorCode.ENCODE_EXPORT_RESUME_MISMATCH. Files of another engine version or another video encoder do not count, so the export starts again from th…

### resumeInterval

```kotlin
val resumeInterval: Double = 10.0
```

With a resumeDirectory, the export keeps a checkpoint before the first key frame after each interval, in seconds of the exported video. A crash or a cancel loses at most the frames since the last checkpoint, and each checkpoint costs a new encoder. A resume with an interval that gives another frame count fails with EngineErrorCode.ENCODE_EXPORT_RESUME_MISMATCH. It must be finite and at least 1, otherwise the export fails with EngineErrorCode.ENCODE_RESUME_INTERVAL_INVALID. The default value is 10.

### targetHeight

```kotlin
val targetHeight: Float? = null
```

An optional target height. If used, the block will be rendered large enough that it fills the target size entirely while maintaining its aspect ratio. Without a target width, the width follows from that aspect ratio.

### targetWidth

```kotlin
val targetWidth: Float? = null
```

An optional target width. If used, the block will be rendered large enough that it fills the target size entirely while maintaining its aspect ratio. Without a target height, the height follows from that aspect ratio.

### timeOffset

```kotlin
val timeOffset: Double = 0.0
```

The time offset in seconds of the page's timeline from which the video starts. For a scene, the timeline of all its pages. For a block on a page, the timeline of that page. Read by the BlockApi.exportVideo overloads that take no timeOffset parameter. The default value is 0.

### videoBitrate

```kotlin
val videoBitrate: Int
```

The video bitrate in bits per second. Pass a positive value for an explicit bitrate, or one of the automatic modes BITRATE_SYSTEM (default) or BITRATE_AUTO. On Android there is no encoder-internal default, so both modes resolve to the same bounded resolution/framerate default. Prefer the constructor taking a VideoBitrate to select these modes by name.

### videoCodec

```kotlin
val videoCodec: VideoCodec
```

The codec to encode the video with. VideoCodec.AUTO picks H.264 for MimeType.MP4 and VP9 for MimeType.WEBM. A codec that the file type cannot hold fails the export.
