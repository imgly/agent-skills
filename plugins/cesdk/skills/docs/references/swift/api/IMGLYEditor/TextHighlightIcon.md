# TextHighlightIcon

- **Module:** `IMGLYEditor`
- **DocC identifier:** `/documentation/IMGLYEditor/TextHighlightIcon`

A view that displays the highlight colors of a text.

```swift
@MainActor struct TextHighlightIcon
```

## Members

### body

```swift
@MainActor var body: some View { get }
```

### init(id:)

```swift
@MainActor init(id: DesignBlockID)
```

Creates a highlight color icon for a design block. The icon shows the highlight colors of the selected characters while the text is edited, and of the whole text otherwise. Several colors show as stripes. The icon shows no color unless every character has its highlight on. `id`
