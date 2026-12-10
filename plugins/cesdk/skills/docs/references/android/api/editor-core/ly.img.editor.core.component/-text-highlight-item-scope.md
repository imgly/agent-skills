# TextHighlightItemScope

- **Module:** `ly.img:editor-core`
- **Package:** `ly.img.editor.core.component`

Scope of the rememberTextHighlight button in the inspector bar.

```kotlin
@Stable
open class TextHighlightItemScope(parentScope: EditorScope, icon: EditorIcon) : InspectorBar.ItemScope
```


## Members

### TextHighlightItemScope

```kotlin
constructor(parentScope: EditorScope, icon: EditorIcon)
```

### icon

```kotlin
val EditorContext.icon: EditorIcon
```

The icon state of the text highlight button. Used in the InspectorBar.Button.rememberTextHighlight button implementation.
