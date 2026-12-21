# EnumParameter

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The shader reads the int index of the option. defaultValue is the value of one of the options.

```kotlin
data class EnumParameter(val name: String, val label: Map<String, String> = emptyMap(), val options: List<CustomShaderParameterOption>, val defaultValue: String) : CustomShaderParameterDefinition
```


## Members

### EnumParameter

```kotlin
constructor(name: String, label: Map<String, String> = emptyMap(), options: List<CustomShaderParameterOption>, defaultValue: String)
```

### defaultValue

```kotlin
val defaultValue: String
```

### label

```kotlin
open override val label: Map<String, String>
```

### name

```kotlin
open override val name: String
```

### options

```kotlin
val options: List<CustomShaderParameterOption>
```
