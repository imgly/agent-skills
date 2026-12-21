# ColorParameter

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The shader reads a vec4 in sRGB with straight alpha.

```kotlin
data class ColorParameter(val name: String, val label: Map<String, String> = emptyMap(), val defaultValue: RGBAColor) : CustomShaderParameterDefinition
```


## Members

### ColorParameter

```kotlin
constructor(name: String, label: Map<String, String> = emptyMap(), defaultValue: RGBAColor)
```

### defaultValue

```kotlin
val defaultValue: RGBAColor
```

### label

```kotlin
open override val label: Map<String, String>
```

### name

```kotlin
open override val name: String
```
