# BatchParameters

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchParameters`

Makes the placeholders of a prepared batch. [`prepareBatch(oneUndoStep:_:)`](engine/preparebatch(oneundostep:_:).md) passes it to its callback. The highest index plus one is the number of arguments that each run takes.

```swift
struct BatchParameters
```

## Members

### block(_:)

```swift
func block(_ index: Int) -> BatchParameter<DesignBlockID>
```

A placeholder for the block that the run argument at `index` holds, as a `DesignBlockID`.

### bool(_:)

```swift
func bool(_ index: Int) -> BatchParameter<Bool>
```

A placeholder for the `Bool` that the run argument at `index` holds.

### double(_:)

```swift
func double(_ index: Int) -> BatchParameter<Double>
```

A placeholder for the `Double` that the run argument at `index` holds.

### float(_:)

```swift
func float(_ index: Int) -> BatchParameter<Float>
```

A placeholder for the `Float` that the run argument at `index` holds.

### int(_:)

```swift
func int(_ index: Int) -> BatchParameter<Int>
```

A placeholder for the `Int` that the run argument at `index` holds.
