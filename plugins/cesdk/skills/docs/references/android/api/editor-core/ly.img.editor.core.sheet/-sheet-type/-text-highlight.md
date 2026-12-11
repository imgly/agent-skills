# TextHighlight

- **Module:** `ly.img:editor-core`
- **Package:** `ly.img.editor.core.sheet`

A sheet that is used to control the highlight color of a text or caption block: the color drawn behind the selected text, or behind the whole text when no text is selected.

```kotlin
class TextHighlight(val style: SheetStyle = SheetStyle()) : SheetType
```


## Members

### TextHighlight

```kotlin
constructor(style: SheetStyle = SheetStyle())
```

### style

```kotlin
open override val style: SheetStyle
```
