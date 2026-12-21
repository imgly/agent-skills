# BatchArgument

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchArgument`

A number or boolean argument of a batch operation: a value, or a placeholder of a prepared batch. `Bool`, `Int`, `Float` and `Double` conform, so an operation that takes a placeholder also takes a value. Swift gives an integer literal the type `Int` there, so pass `Float(100)` beside a placeholder, not `100`.

```swift
protocol BatchArgument<Value>
```

## Members

### Value

```swift
associatedtype Value
```
