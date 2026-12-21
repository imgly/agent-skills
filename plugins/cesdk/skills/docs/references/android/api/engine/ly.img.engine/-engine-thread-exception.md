# EngineThreadException

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A call of an Engine from a thread that does not own it. The main thread owns an engine of Engine.getInstance.

```kotlin
class EngineThreadException : IllegalArgumentException
```
