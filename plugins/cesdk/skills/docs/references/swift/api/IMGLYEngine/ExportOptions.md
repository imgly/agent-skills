# ExportOptions

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ExportOptions`

```swift
@objcMembers final class ExportOptions
```

## Members

### allowTextOverhang

```swift
let allowTextOverhang: Bool
```

### cropMarkLength

```swift
let cropMarkLength: Float
```

### embedProfiles

```swift
let embedProfiles: Bool
```

### encoderOptions

```swift
let encoderOptions: String
```

### exportArea

```swift
let exportArea: CGRect?
```

### exportPdfPageSlices

```swift
let exportPdfPageSlices: Bool
```

### exportPdfWithCropMarks

```swift
let exportPdfWithCropMarks: Bool
```

### exportPdfWithFoldMarks

```swift
let exportPdfWithFoldMarks: Bool
```

### exportPdfWithHighCompatibility

```swift
let exportPdfWithHighCompatibility: Bool
```

### exportPdfWithRegistrationMarks

```swift
let exportPdfWithRegistrationMarks: Bool
```

### exportPdfWithTags

```swift
let exportPdfWithTags: Bool
```

### exportPdfWithUnderlayer

```swift
let exportPdfWithUnderlayer: Bool
```

### exportSvgWithTextElements

```swift
let exportSvgWithTextElements: Bool
```

### includeBleed

```swift
let includeBleed: Bool
```

### init(pngCompressionLevel:jpegQuality:webpQuality:targetWidth:targetHeight:exportPdfWithHighCompatibility:exportPdfWithUnderlayer:underlayerSpotColorName:underlayerOffset:underlayerRenderRatio:underlayerMaxError:underlayerMinFeatureWidth:includeBleed:allowTextOverhang:exportPdfWithCropMarks:exportPdfWithFoldMarks:exportPdfWithRegistrationMarks:exportPdfPageSlices:exportPdfWithTags:printMarkOffset:cropMarkLength:printMarkWidth:pdfImageQuality:pdfTitle:pdfCreator:pdfAuthor:pdfSubject:pdfKeywords:pdfChunkSize:outputColorSpace:outputProfileMode:embedProfiles:pdfxConformance:preserveBlack:exportArea:exportSvgWithTextElements:encoderOptions:)

```swift
init(pngCompressionLevel: Int = 5, jpegQuality: Float = 0.9, webpQuality: Float = 1.0, targetWidth: Float = 0, targetHeight: Float = 0, exportPdfWithHighCompatibility: Bool = true, exportPdfWithUnderlayer: Bool = false, underlayerSpotColorName: String = "", underlayerOffset: Float = 0.0, underlayerRenderRatio: Float = 1.0, underlayerMaxError: Float = 2.0, underlayerMinFeatureWidth: Float = 0.0, includeBleed: Bool = true, allowTextOverhang: Bool = false, exportPdfWithCropMarks: Bool = false, exportPdfWithFoldMarks: Bool = false, exportPdfWithRegistrationMarks: Bool = false, exportPdfPageSlices: Bool = false, exportPdfWithTags: Bool = false, printMarkOffset: Float = -1.0, cropMarkLength: Float = 0.0, printMarkWidth: Float = 0.25, pdfImageQuality: Float = 1.0, pdfTitle: String = "", pdfCreator: String = "", pdfAuthor: String = "", pdfSubject: String = "", pdfKeywords: String = "", pdfChunkSize: UInt32 = 0, outputColorSpace: ProfileColorSpace = .rgb, outputProfileMode: OutputProfileMode = .off, embedProfiles: Bool = false, pdfxConformance: PdfXConformance = .none, preserveBlack: Bool = false, exportArea: CGRect? = nil, exportSvgWithTextElements: Bool = false, encoderOptions: String = "")
```

The export options. `pngCompressionLevel`

### jpegQuality

```swift
let jpegQuality: Float
```

### outputColorSpace

```swift
let outputColorSpace: ProfileColorSpace
```

### outputProfileMode

```swift
let outputProfileMode: OutputProfileMode
```

### pdfAuthor

```swift
let pdfAuthor: String
```

### pdfChunkSize

```swift
let pdfChunkSize: UInt32
```

### pdfCreator

```swift
let pdfCreator: String
```

### pdfImageQuality

```swift
let pdfImageQuality: Float
```

### pdfKeywords

```swift
let pdfKeywords: String
```

### pdfSubject

```swift
let pdfSubject: String
```

### pdfTitle

```swift
let pdfTitle: String
```

### pdfxConformance

```swift
let pdfxConformance: PdfXConformance
```

### pngCompressionLevel

```swift
let pngCompressionLevel: Int
```

### preserveBlack

```swift
let preserveBlack: Bool
```

### printMarkOffset

```swift
let printMarkOffset: Float
```

### printMarkWidth

```swift
let printMarkWidth: Float
```

### targetHeight

```swift
let targetHeight: Float
```

### targetWidth

```swift
let targetWidth: Float
```

### underlayerMaxError

```swift
let underlayerMaxError: Float
```

### underlayerMinFeatureWidth

```swift
let underlayerMinFeatureWidth: Float
```

### underlayerOffset

```swift
let underlayerOffset: Float
```

### underlayerRenderRatio

```swift
let underlayerRenderRatio: Float
```

### underlayerSpotColorName

```swift
let underlayerSpotColorName: String
```

### webpQuality

```swift
let webpQuality: Float
```
