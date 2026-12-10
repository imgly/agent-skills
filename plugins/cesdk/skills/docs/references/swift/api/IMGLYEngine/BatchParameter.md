# BatchParameter

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchParameter`

A placeholder for the run argument at [`index`](batchparameter/index.md) of a prepared batch. [`BatchParameters`](batchparameters.md) makes it. Pass it straight to an operation argument of its type. A block placeholder is a [`BatchBlock`](batchblock.md), and a number or boolean placeholder a [`BatchArgument`](batchargument.md). Each run of the prepared batch writes its argument in its place.

```swift
struct BatchParameter<Value>
```

## Members

### index

```swift
let index: Int
```

The index of the run argument that the placeholder stands for.
