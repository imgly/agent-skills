# ImageColorProfileSource

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageColorProfileSource`

Where the engine found the ICC profile of an image fill.

```swift
@objc enum ImageColorProfileSource
```

## Members

### ImageColorProfileSource.embedded

```swift
case embedded
```

The image file.

### ImageColorProfileSource.importedDefinition

```swift
case importedDefinition
```

The definition that an importer attached to the fill.

### init(rawValue:)

```swift
init?(rawValue: Int32)
```
