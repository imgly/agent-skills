# ImageEncoderDescriptor

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

What an image encoder declares about itself.

```kotlin
class ImageEncoderDescriptor(val id: String, val mimeTypes: List<String>, val extension: String, val optionsSchemaJson: String = "")
```


## Members

### ImageEncoderDescriptor

```kotlin
constructor(id: String, mimeTypes: List<String>, extension: String, optionsSchemaJson: String = "")
```

### extension

```kotlin
val extension: String
```

### id

```kotlin
val id: String
```

### mimeTypes

```kotlin
val mimeTypes: List<String>
```

### optionsSchemaJson

```kotlin
val optionsSchemaJson: String
```
