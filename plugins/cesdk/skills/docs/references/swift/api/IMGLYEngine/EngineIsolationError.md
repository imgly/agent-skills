# EngineIsolationError

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EngineIsolationError`

A synchronous engine call ran off the owner of its engine. The call did not reach the engine. An [`Engine`](engine.md) runs on the main actor. An [`EngineActor`](engineactor.md) runs on its own executor, inside its `run`. The Swift 6 language mode rejects such a call when it compiles, so this error reaches code in the Swift 5 mode and code that leaves the checks of the compiler.

```swift
struct EngineIsolationError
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

What went wrong, and where the call belongs.

### isEngineActor

```swift
let isEngineActor: Bool
```

Whether the engine is an [`EngineActor`](../engineactor.md). The main actor owns any other engine.
