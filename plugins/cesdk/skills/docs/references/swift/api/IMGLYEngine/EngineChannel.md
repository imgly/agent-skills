# EngineChannel

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EngineChannel`

Engine state outside the block properties that a [`ChangeBatch`](changebatch.md) can report.

```swift
enum EngineChannel
```

## Members

### EngineChannel.activeScene

```swift
case activeScene
```

Another scene became active.

### EngineChannel.assetSources

```swift
case assetSources
```

An asset source was added, removed or changed its contents.

### EngineChannel.blockState

```swift
case blockState
```

A block changed between `Ready`, `Pending` and `Error`.

### EngineChannel.editorState

```swift
case editorState
```

The edit mode or another part of the editor state changed.

### EngineChannel.history

```swift
case history
```

The undo history changed, or another history became active.

### EngineChannel.layout

```swift
case layout
```

The laid-out frame or world transform of a block changed, for example because its parent moved.

### EngineChannel.playbackTime

```swift
case playbackTime
```

The playback time changed. A playback step is no block update.

### EngineChannel.role

```swift
case role
```

The editor role changed.

### EngineChannel.selection

```swift
case selection
```

The set of selected blocks changed.

### EngineChannel.settings

```swift
case settings
```

A setting changed.

### EngineChannel.variables

```swift
case variables
```

A variable, its value or a value set changed.

### EngineChannel.zoom

```swift
case zoom
```

The zoom level or another camera property changed.

### init(rawValue:)

```swift
init?(rawValue: String)
```
