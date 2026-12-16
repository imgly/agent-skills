# Start

- **Module:** `ly.img:editor-core`
- **Package:** `ly.img.editor.core.event`

An event for starting an export process. This event triggers the ly.img.editor.EngineConfiguration.onExport callback.

```kotlin
class Start(val format: ExportFormat? = null) : EditorEvent
```


## Members

### Start

```kotlin
constructor(format: ExportFormat? = null)
```

### format

```kotlin
val format: ExportFormat? = null
```
