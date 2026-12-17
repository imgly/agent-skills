# ArchiveFile

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ArchiveFile`

A file that [`saveToArchive(options:isolation:)`](sceneapi/savetoarchive(options:isolation:).md) adds to the archive, such as a cover image or a storyboard.

```swift
struct ArchiveFile
```

## Members

### data

```swift
var data: Data
```

The file content, stored uncompressed.

### init(path:data:)

```swift
init(path: String, data: Data)
```

Initialize an archive file.

### path

```swift
var path: String
```

The entry name in the archive, such as `previews/cover.webp`. It starts with `previews/`, uses `/` as separator, and has no empty, `.` or `..` segment.
