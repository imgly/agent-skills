# RegisteredImageGetContent

- **Module:** `ly.img:editor-core`
- **Package:** `ly.img.editor.core.library.data`

ActivityResultContracts.GetContent that offers the formats the engine can decode instead of every image file. Other filters, such as video, pass through unchanged.

```kotlin
class RegisteredImageGetContent(registeredImageMimeTypes: () -> List<String>) : ActivityResultContracts.GetContent
```


## Members

### RegisteredImageGetContent

```kotlin
constructor(registeredImageMimeTypes: () -> List<String>)
```

### createIntent

```kotlin
open override fun createIntent(context: Context, input: String): Intent
```
