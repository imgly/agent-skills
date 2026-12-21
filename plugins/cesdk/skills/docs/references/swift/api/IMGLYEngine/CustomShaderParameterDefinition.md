# CustomShaderParameterDefinition

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/CustomShaderParameterDefinition`

An input that each block running the program sets on its own. Each pass reads it as a uniform of its name, which starts with neither `ubq` nor `i` and an upper-case letter. `label` holds a text per language code, such as `en`. The block property is `<block type>/parameter/<type>/<name>`, such as `effect/custom_shader/parameter/float/strength`.

```swift
enum CustomShaderParameterDefinition
```

## Members

### CustomShaderParameterDefinition.color(name:label:red:green:blue:alpha:)

```swift
case color(name: String, label: [String : String] = [:], red: Float, green: Float, blue: Float, alpha: Float = 1)
```

The shader reads a `vec4` in sRGB with straight alpha. Each component lies from 0 to 1.

### CustomShaderParameterDefinition.enumeration(name:label:options:defaultValue:)

```swift
case enumeration(name: String, label: [String : String] = [:], options: [CustomShaderParameterOption], defaultValue: String)
```

The shader reads the `int` index of the option. `defaultValue` is the value of one of the options.

### CustomShaderParameterDefinition.float(name:label:defaultValue:minimum:maximum:)

```swift
case float(name: String, label: [String : String] = [:], defaultValue: Float, minimum: Float, maximum: Float)
```

The shader reads a `float`. `minimum` lies below `maximum`, and the default lies in the inclusive range.

### label

```swift
var label: [String : String] { get }
```

### name

```swift
var name: String { get }
```
