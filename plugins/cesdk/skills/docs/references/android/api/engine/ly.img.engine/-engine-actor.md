# EngineActor

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

An offscreen Engine on a thread of its own, so that its work never blocks the main thread. The engine is reachable only inside run, which runs its body on the thread of the engine. Each call of run waits for the calls before it, so a body with no suspension point runs as one step. At a suspension point inside a body, such as an export, the other bodies of the same actor can run.

```kotlin
class EngineActor
```


## Members

### close

```kotlin
suspend fun close()
```

Stops the engine, frees its memory and ends its thread. A body of run or a flow that runs or waits throws EngineClosedException: its engine operation is cancelled first. Calling it again does nothing.

### flow

```kotlin
fun <T> flow(block: (Engine) -> Flow<T>): Flow<T>
```

Returns a flow that subscribes with block on the thread of the engine, for example engine.event.subscribe. The flow runs its subscription on the engine thread, so it can be collected on any thread. A close ends the collection with EngineClosedException.

### run

```kotlin
suspend fun <T> run(block: suspend (Engine) -> T): T
```

Runs block on the thread of the engine, and returns its result. It suspends the caller and never blocks its thread. A cancel of the caller cancels the engine operation that block waits for. Do not keep the Engine or one of its API objects after block returns: a call of it from another thread throws EngineThreadException.
