# BatchResult

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchResult`

The result of one operation in a batch. It holds no value while the batch callback runs. Pass it to a later operation of the same batch, or keep it and read it once the batch returns: [`value`](batchresult/value.md) after [`batch(oneUndoStep:_:)`](engine/batch(oneundostep:_:).md), [`result`](batchresult/result.md) after [`batchSettled(oneUndoStep:_:)`](engine/batchsettled(oneundostep:_:).md). The result of a [`PreparedBatch`](preparedbatch.md) holds the outcome of its latest run.

```swift
@frozen struct BatchResult<Value>
```

## Members

### result

```swift
var result: Result<Value, any Error> { get }
```

The outcome of the operation, once the batch returned: its value, or the error that its single call throws.

### value

```swift
var value: Value { get }
```

The value of the operation, once [`batch(oneUndoStep:_:)`](../engine/batch(oneundostep:_:).md) returned.
