# CustomShaderProgramDefinition

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Shared GLSL ES source, ordered passes and at most 32 parameters. GPU resources and feedback are excluded.

```kotlin
data class CustomShaderProgramDefinition(val commonSource: String = "", val passes: List<CustomShaderPassDefinition> = emptyList(), val parameters: List<CustomShaderParameterDefinition> = emptyList())
```


## Members

### CustomShaderProgramDefinition

```kotlin
constructor(commonSource: String, passes: List<CustomShaderPassDefinition>)
```

```kotlin
constructor(commonSource: String = "", passes: List<CustomShaderPassDefinition> = emptyList(), parameters: List<CustomShaderParameterDefinition> = emptyList())
```

A definition without parameters, for Java and for code that passes both arguments.

### commonSource

```kotlin
val commonSource: String
```

### parameters

```kotlin
val parameters: List<CustomShaderParameterDefinition>
```

### passes

```kotlin
val passes: List<CustomShaderPassDefinition>
```
