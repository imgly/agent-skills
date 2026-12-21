# Rejected

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The call failed with error, the exception that the single call throws.

```kotlin
data class Rejected(val error: EngineException) : BatchSettled<Nothing>
```


## Members

### Rejected

```kotlin
constructor(error: EngineException)
```

### error

```kotlin
val error: EngineException
```
