# EngineActor

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EngineActor`

An offscreen engine without audio playback that runs on a serial executor of its own, off the main thread. Each instance is one engine and an actor of its own, so its API is reachable only inside its isolation. The type is not a global actor, so no `@EngineActor` attribute exists. `run` is its one entry point, for a body with or without an `await`. An [`Engine`](engine.md) runs on the main actor instead.

```swift
actor EngineActor
```

## Members

### api

```swift
lazy var api: EngineAPI { get set }
```

The seven API objects of the engine, for a helper that serves [`Engine`](../engine.md) and [`EngineActor`](../engineactor.md) alike.

### asset

```swift
var asset: AssetAPI { get }
```

The asset API of the engine.

### block

```swift
var block: BlockAPI { get }
```

The block API of the engine.

### editor

```swift
var editor: EditorAPI { get }
```

The editor API of the engine.

### event

```swift
var event: EventAPI { get }
```

The event API of the engine.

### guide

```swift
var guide: GuideAPI { get }
```

The ruler guide API of the engine.

### init(joining:)

```swift
convenience init(joining engine: Engine) async throws
```

Creates an actor engine that works for a running engine: it uses the license of `engine` and counts its usage in the session of `engine`, so it starts no session of its own. `engine`

### init(license:userID:buildHost:)

```swift
convenience init(license: String? = nil, userID: String? = nil, buildHost: String = "") async throws
```

Creates an actor engine. `license`

### run(_:)-12api

```swift
func run<T>(_ body: @Sendable (isolated EngineActor) throws -> T) rethrows -> T where T : Sendable
```

Runs a batch of synchronous engine calls as one unit. `body` has no `await`, so it is atomic: no update and no other caller of the engine runs inside it. `body`

### run(_:)-6llnl

```swift
func run<T>(_ body: @Sendable (isolated EngineActor) async throws -> T) async rethrows -> T where T : Sendable
```

Runs engine work that awaits. `body` stays on the executor of the engine, also after each `await`. Each `await` in `body` is a point where other work on the actor can run, such as an update or another caller. A body with no `await` is atomic. `body`

### scene

```swift
var scene: SceneAPI { get }
```

The scene API of the engine.

### unownedExecutor

```swift
nonisolated var unownedExecutor: UnownedSerialExecutor { get }
```

The serial executor of the engine. An actor that returns it as its own executor shares the isolation of the engine. Such an actor keeps the engine, not only this value: the API objects fail with `EngineReleasedError` after the release of the engine.

### variable

```swift
var variable: VariableAPI { get }
```

The variable API of the engine.
