# ly.img.editor.core

- **Module:** `ly.img:editor-core`
- **Package:** `ly.img.editor.core`
- **Module catalog:** [`ly.img:editor-core`](<../../indexes/editor-core.md>)

## Top-level declarations

### GIF_EXPORT_FRAME_RATE

```kotlin
const val GIF_EXPORT_FRAME_RATE: Float = 15.0f
```

The frame rate of a GIF from the export list, as the web editor's Export GIF button uses. Pass it to ly.img.engine.ExportVideoOptions.frameRate together with ExportFormat.GIF: without a frame rate, the engine plays a GIF at the scene frame rate, and 15 fps keeps the file small.

### LocalEditorScope

```kotlin
val LocalEditorScope: ProvidableCompositionLocal<EditorScope>
```

Composition local containing currently active EditorScope. Avoid using this composition local at all cost.

### availableExportFormats

```kotlin
fun Engine.availableExportFormats(kind: ExportFormat.Kind? = null): List<ExportFormat>
```

The formats of kind that the engine can export now: for ExportFormat.Kind.VIDEO, the video formats whose codec the engine reports as supported, then GIF; for ExportFormat.Kind.IMAGE, PNG, JPEG, WebP, PDF and the formats of the registered image encoders. Without a kind, the scene decides: a video scene lists the video formats. Read it when the list opens: encoders can be registered at any time.

### currentLanguageCode

```kotlin
val EditorContext.currentLanguageCode: String
```

The current language code derived from the Activity's configuration (e.g., "en", "de").

### exportsChosenFormat

```kotlin
fun exportsChosenFormat(kind: ExportFormat.Kind, onExport: suspend EditorScope.() -> Unit): suspend EditorScope.() -> Unit
```

Marks onExport as one that exports the format chosen in the export list, such as with ly.img.editor.core.state.EditorState.exportFormat. While it is the editor's onExport, ly.img.editor.core.component.rememberExport lists the formats of kind. The starter kits mark their onExport, so an onExport that replaces it is not marked, and the button starts it with one tap.

### getDisplayDescription

```kotlin
fun EngineException.getDisplayDescription(context: Context): String?
```

Resolves this structured engine error to the customer-facing body copy to display below getDisplayMessage, or null when there is nothing to show. The longer-form companion to getDisplayMessage, mirroring the description half of the Web resolver and the engine's own message/hint split. Looks up the authored ly_img_engine_error_<code>_description string resource, interpolating any {{name}} placeholders with the matching args, and falling back to the engine's English hint when no copy is authored. Returns null when no copy is authored and the catalog declares no hint, so a surface can omit the line instead of showing a blank.

### getDisplayMessage

```kotlin
fun EngineException.getDisplayMessage(context: Context): String
```

Resolves this structured engine error to the customer-facing message to display. Looks up the authored ly_img_engine_error_<code> string resource for this exception's code, interpolating any {{name}} placeholders with the matching args, and falling back to the engine's English message when no copy is authored — so a surface never shows a blank or a raw code.

### gifExportTargetHeight

```kotlin
fun Engine.gifExportTargetHeight(block: DesignBlock): Float?
```

The targetHeight for a GIF export of block, as the web editor's Export GIF button uses: 720 pixels for a block that is taller, so the file stays small, else null for the block's own height. Pass it to ly.img.engine.ExportVideoOptions.targetHeight together with ExportFormat.GIF.
