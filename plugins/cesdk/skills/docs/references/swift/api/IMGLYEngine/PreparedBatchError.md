# PreparedBatchError

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/PreparedBatchError`

An error of a run of a [`PreparedBatch`](preparedbatch.md).

```swift
enum PreparedBatchError
```

## Members

### description

```swift
var description: String { get }
```

### PreparedBatchError.disposed

```swift
case disposed
```

The prepared batch was disposed, so it cannot run.

### PreparedBatchError.wrongArgumentCount(expected:actual:)

```swift
case wrongArgumentCount(expected: Int, actual: Int)
```

The run got `actual` arguments, and the batch takes `expected`. No operation ran.

### PreparedBatchError.wrongArgumentType(index:expected:)

```swift
case wrongArgumentType(index: Int, expected: String)
```

The run argument at `index` is not of the type `expected` of its placeholder. The operations before the one that takes it ran; that operation failed with this error, as a refused argument of its single call.
