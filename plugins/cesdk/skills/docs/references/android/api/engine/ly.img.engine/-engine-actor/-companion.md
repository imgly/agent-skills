# Companion

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
object Companion
```


## Members

### create

```kotlin
suspend fun create(license: String? = null, userId: String? = null, audioContext: AudioContext = AudioContext.NONE): EngineActor
```

Creates an actor, and starts and unlocks its engine on the engine's own thread. The actor tracks its use as a main engine does. An actor that helps an engine that runs already comes from Engine.createActor instead.
