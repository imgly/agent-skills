# PreparedBatch

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/PreparedBatch`

A batch that is queued once and runs many times, each run with its own arguments in the placeholders of [`BatchParameters`](batchparameters.md). [`prepareBatch(oneUndoStep:_:)`](engine/preparebatch(oneundostep:_:).md) makes it. Each run gives the same results, errors, events and undo history as the same single calls. The value that the callback of `prepareBatch` returned holds the results of the latest run, so read them before the next run.

```swift
final class PreparedBatch<R>
```

## Members

### argumentCount

```swift
var argumentCount: Int { get }
```

The number of arguments that each run takes: the highest placeholder index plus one.

### dispose()

```swift
func dispose()
```

Frees the buffers of the batch. A later run throws [`PreparedBatchError.disposed`](../preparedbatcherror/disposed.md).

### run(_:)

```swift
@discardableResult func run(_ arguments: [any PreparedBatchArgument]) throws -> R
```

Runs the batch with `arguments` in its placeholders, in the order of their indices. The value that the callback of `prepareBatch` returned. Read each [`BatchResult`](../batchresult.md) in it with [`value`](../batchresult/value.md).

### runSettled(_:)

```swift
@discardableResult func runSettled(_ arguments: [any PreparedBatchArgument]) throws -> R
```

Runs the batch with `arguments` in its placeholders, as [`run(_:)`](./run(_:).md) does, and continues after a failed operation, as single calls that each catch their error. The value that the callback of `prepareBatch` returned. Read each [`BatchResult`](../batchresult.md) in it with [`result`](../batchresult/result.md).
