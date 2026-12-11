# EngineReleasedError

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EngineReleasedError`

An engine call started on an API object that outlived its engine. The call did not reach the engine.

```swift
struct EngineReleasedError
```

## Members

### entry

```swift
let entry: String
```

The engine entry that was called, such as `BlockAPI.create(_:)`.

### errorDescription

```swift
var errorDescription: String? { get }
```

What went wrong, and how to avoid it.
