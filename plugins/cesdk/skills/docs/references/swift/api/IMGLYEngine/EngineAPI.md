# EngineAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EngineAPI`

The API of one engine: its seven API objects. [`Engine`](engine.md) and [`EngineActor`](engineactor.md) both expose it as `api`. A helper that needs several API objects is written once on it and then serves both engine kinds:

```swift
final class EngineAPI
```

## Members

### asset

```swift
let asset: AssetAPI
```

The asset API of the engine.

### block

```swift
let block: BlockAPI
```

The block API of the engine.

### editor

```swift
let editor: EditorAPI
```

The editor API of the engine.

### event

```swift
let event: EventAPI
```

The event API of the engine.

### guide

```swift
let guide: GuideAPI
```

The ruler guide API of the engine.

### scene

```swift
let scene: SceneAPI
```

The scene API of the engine.

### variable

```swift
let variable: VariableAPI
```

The variable API of the engine.
