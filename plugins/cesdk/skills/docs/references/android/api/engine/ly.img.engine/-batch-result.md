# BatchResult

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The result of one call of a batch. It holds no value while the batch callback runs: pass it to a later call of the same batch that takes a block, or read it after Engine.batch or Engine.batchSettled returns. Each run of a PreparedBatch replaces its outcome.

```kotlin
class BatchResult<T> : BatchValue<T>
```


## Members

### settled

```kotlin
val settled: BatchSettled<T>
```

The outcome of the call, as single calls that each catch their error would give.

### value

```kotlin
val value: T
```

The value that the call returned.
