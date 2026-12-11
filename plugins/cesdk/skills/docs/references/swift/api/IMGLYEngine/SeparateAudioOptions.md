# SeparateAudioOptions

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/SeparateAudioOptions`

```swift
@objcMembers final class SeparateAudioOptions
```

## Members

### alwaysOnTop

```swift
let alwaysOnTop: Bool
```

If true, the audio blocks stay above every other child of `parent`, as with [`setAlwaysOnTop(_:enabled:)`](../blockapi/setalwaysontop(_:enabled:)-f3wn.md).

### index

```swift
@nonobjc let index: Int?
```

The child index of the first audio block in `parent`. The next tracks follow at the next indices. The audio blocks are appended when nil.

### init(trackIndex:parent:index:name:alwaysOnTop:)

```swift
init(trackIndex: Int? = nil, parent: DesignBlockID? = nil, index: Int? = nil, name: String = "", alwaysOnTop: Bool = false)
```

The audio separation options. `trackIndex`

### name

```swift
let name: String
```

The name of the audio blocks. With several tracks, the name of each block ends with its track number, starting at 1, such as “Audio 2”. The blocks have no name when it is empty.

### parent

```swift
@nonobjc let parent: DesignBlockID?
```

The block that the audio blocks go into. The page of the clip when nil.

### trackIndex

```swift
@nonobjc let trackIndex: Int?
```

The audio track to separate, 0-based. Every track is separated when nil.
