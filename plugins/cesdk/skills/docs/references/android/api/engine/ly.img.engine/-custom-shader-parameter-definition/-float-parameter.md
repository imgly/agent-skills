# FloatParameter

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The shader reads a float. minimum lies below maximum, and the default lies in the inclusive range.

```kotlin
data class FloatParameter(val name: String, val label: Map<String, String> = emptyMap(), val defaultValue: Float, val minimum: Float, val maximum: Float) : CustomShaderParameterDefinition
```


## Members

### FloatParameter

```kotlin
constructor(name: String, label: Map<String, String> = emptyMap(), defaultValue: Float, minimum: Float, maximum: Float)
```

### defaultValue

```kotlin
val defaultValue: Float
```

### label

```kotlin
open override val label: Map<String, String>
```

### maximum

```kotlin
val maximum: Float
```

### minimum

```kotlin
val minimum: Float
```

### name

```kotlin
open override val name: String
```
