# CustomShaderParameterDefinition

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

An input that each block running the program sets on its own. Each pass reads it as a uniform of its name, which starts with neither ubq nor i and an upper-case letter. label holds a text per language code, such as en. The block property is <block type>/parameter/<type>/<name>, such as effect/custom_shader/parameter/float/strength.

```kotlin
interface CustomShaderParameterDefinition
```


## Members

### label

```kotlin
abstract val label: Map<String, String>
```

### name

```kotlin
abstract val name: String
```
