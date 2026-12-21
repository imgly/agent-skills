# PreparedBatch

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A batch that Engine.prepareBatch queued once, which runs many times with new arguments. Each run gives the same results, errors, events and undo history as the same single calls with those arguments. Each run stores its outcomes in the BatchResults of the prepared shape, so read them before the next run. Close it to free its buffer.

```kotlin
class PreparedBatch<R> : AutoCloseable
```


## Members

### close

```kotlin
open override fun close()
```

Frees the buffer of the batch. A later run or runSettled fails.

### parameterCount

```kotlin
val parameterCount: Int
```

The number of arguments that run and runSettled take.

### runSettled

```kotlin
@MainThread
fun runSettled(vararg args: Any?): R
```

Runs the batch with args as run does, and continues after a failed call, as Engine.batchSettled.

### run

```kotlin
@MainThread
fun run(vararg args: Any?): R
```

Runs the batch with args in place of its placeholders, and stops at the first failed call, as Engine.batch.
