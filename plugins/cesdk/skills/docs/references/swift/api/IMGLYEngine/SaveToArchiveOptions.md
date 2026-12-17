# SaveToArchiveOptions

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/SaveToArchiveOptions`

Options for saving a scene to an archive.

```swift
struct SaveToArchiveOptions
```

## Members

### additionalFiles

```swift
var additionalFiles: [ArchiveFile]
```

Files to add to the archive, each under `previews/` with a distinct path. A load skips them, so an archive that is loaded and saved again keeps them only when you pass them again. Defaults to none.

### compression

```swift
var compression: CompressionOptions?
```

Optional compression settings for the scene inside the archive. Without them, the scene is compressed with Zstd at the default level.

### init(compression:additionalFiles:)

```swift
init(compression: CompressionOptions? = nil, additionalFiles: [ArchiveFile] = [])
```

Initialize archive save options with default values.
