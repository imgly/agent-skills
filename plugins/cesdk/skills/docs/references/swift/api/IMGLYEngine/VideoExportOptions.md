# VideoExportOptions

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/VideoExportOptions`

```swift
@objcMembers final class VideoExportOptions
```

## Members

### allowTextOverhang

```swift
let allowTextOverhang: Bool
```

### audioBitrate

```swift
let audioBitrate: Int32
```

### audioCodec

```swift
let audioCodec: AudioCodec
```

### av1EncodingMode

```swift
let av1EncodingMode: AV1EncodingMode
```

How an AV1 export trades speed for quality. Other codecs ignore it.

### backgroundTask

```swift
@nonobjc let backgroundTask: BackgroundExportTask?
```

Lets the export continue in the background on iOS 26 and later. See [`BackgroundExportTask`](../backgroundexporttask.md).

### coverTimeOffset

```swift
@nonobjc let coverTimeOffset: Double?
```

Cover time in seconds from the beginning of the exported video. Nil uses the page cover time when `playback/coverTimeEnabled` is true, else the page playback position at export start. Either is clamped to the exported frames. A scene uses its first frame. An explicit value must be finite and within [0, duration). The frame containing that time becomes a PNG cover. The image preserves the export aspect ratio, with both dimensions at most 512 pixels.

### coverTimeOffsetNumber

```swift
var coverTimeOffsetNumber: NSNumber? { get }
```

Engine bridge form of [`coverTimeOffset`](covertimeoffset.md).

### duration

```swift
let duration: Double
```

### exportAlpha

```swift
let exportAlpha: Bool
```

### fitSourceSet

```swift
let fitSourceSet: Bool
```

### framerate

```swift
let framerate: Float?
```

### h264Level

```swift
let h264Level: Int32
```

### h264Profile

```swift
let h264Profile: H264Profile
```

### init(h264Profile:h264Level:videoBitrate:audioBitrate:timeOffset:duration:framerate:targetWidth:targetHeight:allowTextOverhang:)

```swift
convenience init(h264Profile: H264Profile, h264Level: Int32, videoBitrate: Int32, audioBitrate: Int32, timeOffset: Double, duration: Double, framerate: Float, targetWidth: Float, targetHeight: Float, allowTextOverhang: Bool)
```

Objective-C-compatible initializer retaining the existing construction selector.

### init(h264Profile:h264Level:videoBitrate:audioBitrate:timeOffset:duration:framerate:targetWidth:targetHeight:allowTextOverhang:videoCodec:audioCodec:exportAlpha:coverTimeOffset:av1EncodingMode:backgroundTask:fitSourceSet:)-25aai

```swift
@nonobjc convenience init(h264Profile: H264Profile = .main, h264Level: Int32 = 52, videoBitrate: VideoBitrate, audioBitrate: Int32 = 0, timeOffset: Double = 0, duration: Double = 0, framerate: Float? = nil, targetWidth: Float = 0, targetHeight: Float = 0, allowTextOverhang: Bool = false, videoCodec: VideoCodec = .auto, audioCodec: AudioCodec = .auto, exportAlpha: Bool = false, coverTimeOffset: Double? = nil, av1EncodingMode: AV1EncodingMode = .realtime, backgroundTask: BackgroundExportTask? = nil, fitSourceSet: Bool = false)
```

The video export options. `h264Profile`

### init(h264Profile:h264Level:videoBitrate:audioBitrate:timeOffset:duration:framerate:targetWidth:targetHeight:allowTextOverhang:videoCodec:audioCodec:exportAlpha:coverTimeOffset:av1EncodingMode:backgroundTask:fitSourceSet:)-9qbsa

```swift
@nonobjc init(h264Profile: H264Profile = .main, h264Level: Int32 = 52, videoBitrate: Int32 = 0, audioBitrate: Int32 = 0, timeOffset: Double = 0, duration: Double = 0, framerate: Float? = nil, targetWidth: Float = 0, targetHeight: Float = 0, allowTextOverhang: Bool = false, videoCodec: VideoCodec = .auto, audioCodec: AudioCodec = .auto, exportAlpha: Bool = false, coverTimeOffset: Double? = nil, av1EncodingMode: AV1EncodingMode = .realtime, backgroundTask: BackgroundExportTask? = nil, fitSourceSet: Bool = false)
```

The video export options. `h264Profile`

### targetHeight

```swift
let targetHeight: Float
```

### targetWidth

```swift
let targetWidth: Float
```

### timeOffset

```swift
let timeOffset: Double
```

### videoBitrate

```swift
let videoBitrate: Int32
```

### videoCodec

```swift
let videoCodec: VideoCodec
```
