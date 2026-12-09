# MIMEType

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/MIMEType`

```swift
enum MIMEType
```

## Members

### init(rawValue:)

```swift
init?(rawValue: String)
```

### MIMEType.binary

```swift
case binary
```

Raw RGBA pixels, 8 bits per channel. With `features/p3WorkingColorSpace` on, the pixels can hold Display P3 values. The data has no color tag.

### MIMEType.gif

```swift
case gif
```

An animated GIF that loops forever, from `exportVideo`. It has no audio and at most 50 frames per second.

### MIMEType.jpeg

```swift
case jpeg
```

### MIMEType.mp3

```swift
case mp3
```

### MIMEType.mp4

```swift
case mp4
```

### MIMEType.mp4Audio

```swift
case mp4Audio
```

### MIMEType.pdf

```swift
case pdf
```

### MIMEType.png

```swift
case png
```

### MIMEType.svg

```swift
case svg
```

### MIMEType.tga

```swift
case tga
```

### MIMEType.wav

```swift
case wav
```

### MIMEType.webm

```swift
case webm
```

### MIMEType.webmAudio

```swift
case webmAudio
```

### MIMEType.webp

```swift
case webp
```

### MIMEType.zip

```swift
case zip
```

### uniformType

```swift
var uniformType: UTType { get }
```
