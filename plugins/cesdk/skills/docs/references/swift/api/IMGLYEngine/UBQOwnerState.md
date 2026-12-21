# UBQOwnerState

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/UBQOwnerState`

```swift
struct UBQOwnerState
```

## Members

### init(token:released:updateParked:wakeUpdate:wakeContext:)

```swift
init(token: UnsafeRawPointer, released: ObjCBool, updateParked: ObjCBool, wakeUpdate: ((UnsafeMutableRawPointer?) -> Void)?, wakeContext: UnsafeMutableRawPointer?)
```

### released

```swift
var released: ObjCBool
```

### token

```swift
var token: UnsafeRawPointer
```

### updateParked

```swift
var updateParked: ObjCBool
```

### wakeContext

```swift
var wakeContext: UnsafeMutableRawPointer?
```

### wakeUpdate

```swift
var wakeUpdate: ((UnsafeMutableRawPointer?) -> Void)?
```
