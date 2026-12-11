# CustomShaderProgramDefinition

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/CustomShaderProgramDefinition`

Shared GLSL ES source, ordered mainImage passes and at most 32 parameters; excludes GPU resources and feedback.

```swift
@objcMembers final class CustomShaderProgramDefinition
```

## Members

### commonSource

```swift
let commonSource: String
```

### init(commonSource:passes:parameters:)

```swift
init(commonSource: String = "", passes: [CustomShaderPassDefinition] = [], parameters: [CustomShaderParameterDefinition] = [])
```

### init(commonSource:passes:parametersJSON:)

```swift
init(commonSource: String, passes: [CustomShaderPassDefinition], parametersJSON: String)
```

The Objective-C bridge. It passes the parameters as JSON text, because Objective-C has no enum with values.

### isEqual(_:)

```swift
override func isEqual(_ object: Any?) -> Bool
```

### parameters

```swift
let parameters: [CustomShaderParameterDefinition]
```

### passes

```swift
let passes: [CustomShaderPassDefinition]
```
