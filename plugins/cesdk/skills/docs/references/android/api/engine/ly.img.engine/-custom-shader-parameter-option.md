# CustomShaderParameterOption

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

An option of an CustomShaderParameterDefinition.EnumParameter, with a label per language code.

```kotlin
data class CustomShaderParameterOption(val value: String, val label: Map<String, String> = emptyMap())
```


## Members

### CustomShaderParameterOption

```kotlin
constructor(value: String, label: Map<String, String> = emptyMap())
```

### label

```kotlin
val label: Map<String, String>
```

### value

```kotlin
val value: String
```
