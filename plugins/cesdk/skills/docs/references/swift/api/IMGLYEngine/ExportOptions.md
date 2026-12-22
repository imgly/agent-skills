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

> **Deprecated:** Use 'pdfImageMaxDPI', 'pdfImageMinDPI' and 'pdfImageCropToFrame' instead. To be removed.

```swift
@nonobjc var exportPdfWithHighCompatibility: Bool? { get }
```

Deprecated. Use `pdfImageMaxDPI`, `pdfImageMinDPI` and `pdfImageCropToFrame` instead. Will be removed in a future version.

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

### init(pngCompressionLevel:jpegQuality:webpQuality:targetWidth:targetHeight:exportPdfWithHighCompatibility:pdfImageMaxDPI:pdfImageMinDPI:pdfImageCropToFrame:exportPdfWithUnderlayer:underlayerSpotColorName:underlayerOffset:underlayerRenderRatio:underlayerMaxError:underlayerMinFeatureWidth:includeBleed:allowTextOverhang:exportPdfWithCropMarks:exportPdfWithFoldMarks:exportPdfWithRegistrationMarks:exportPdfPageSlices:exportPdfWithTags:printMarkOffset:cropMarkLength:printMarkWidth:pdfImageQuality:pdfTitle:pdfCreator:pdfAuthor:pdfSubject:pdfKeywords:pdfChunkSize:outputColorSpace:outputProfileMode:embedProfiles:pdfxConformance:preserveBlack:exportArea:exportSvgWithTextElements:encoderOptions:)

> **Deprecated:** Use 'pdfImageMaxDPI', 'pdfImageMinDPI' and 'pdfImageCropToFrame' instead. To be removed.

```swift
convenience init(pngCompressionLevel: Int = 5, jpegQuality: Float = 0.9, webpQuality: Float = 1.0, targetWidth: Float = 0, targetHeight: Float = 0, exportPdfWithHighCompatibility: Bool?, pdfImageMaxDPI: Float? = nil, pdfImageMinDPI: Float? = nil, pdfImageCropToFrame: Bool = false, exportPdfWithUnderlayer: Bool = false, underlayerSpotColorName: String = "", underlayerOffset: Float = 0.0, underlayerRenderRatio: Float = 1.0, underlayerMaxError: Float = 2.0, underlayerMinFeatureWidth: Float = 0.0, includeBleed: Bool = true, allowTextOverhang: Bool = false, exportPdfWithCropMarks: Bool = false, exportPdfWithFoldMarks: Bool = false, exportPdfWithRegistrationMarks: Bool = false, exportPdfPageSlices: Bool = false, exportPdfWithTags: Bool = false, printMarkOffset: Float = -1.0, cropMarkLength: Float = 0.0, printMarkWidth: Float = 0.25, pdfImageQuality: Float = 1.0, pdfTitle: String = "", pdfCreator: String = "", pdfAuthor: String = "", pdfSubject: String = "", pdfKeywords: String = "", pdfChunkSize: UInt32 = 0, outputColorSpace: ProfileColorSpace = .rgb, outputProfileMode: OutputProfileMode = .off, embedProfiles: Bool = false, pdfxConformance: PdfXConformance = .none, preserveBlack: Bool = false, exportArea: CGRect? = nil, exportSvgWithTextElements: Bool = false, encoderOptions: String = "")
```

The export options with the deprecated `exportPdfWithHighCompatibility`. The other parameters are those of the initializer without it. `exportPdfWithHighCompatibility` is deprecated, use `pdfImageMaxDPI`, `pdfImageMinDPI` and `pdfImageCropToFrame` instead. It will be removed in a future version. `true` rasterizes every image at the scene DPI, and every non-solid fill except an opaque linear or radial gradient. `false` embeds every image at its own resolution, which is what `nil` does. A tiled image fill reaches the PDF as pixels at the scene DPI. A gray image in it stays an image, unless this or `pdfImageCropToFrame` is `true`. When `outputProfileMode` is not `.off`, or with `embedProfiles`…

### init(pngCompressionLevel:jpegQuality:webpQuality:targetWidth:targetHeight:pdfImageMaxDPI:pdfImageMinDPI:pdfImageCropToFrame:exportPdfWithUnderlayer:underlayerSpotColorName:underlayerOffset:underlayerRenderRatio:underlayerMaxError:underlayerMinFeatureWidth:includeBleed:allowTextOverhang:exportPdfWithCropMarks:exportPdfWithFoldMarks:exportPdfWithRegistrationMarks:exportPdfPageSlices:exportPdfWithTags:printMarkOffset:cropMarkLength:printMarkWidth:pdfImageQuality:pdfTitle:pdfCreator:pdfAuthor:pdfSubject:pdfKeywords:pdfChunkSize:outputColorSpace:outputProfileMode:embedProfiles:pdfxConformance:preserveBlack:exportArea:exportSvgWithTextElements:encoderOptions:)

```swift
convenience init(pngCompressionLevel: Int = 5, jpegQuality: Float = 0.9, webpQuality: Float = 1.0, targetWidth: Float = 0, targetHeight: Float = 0, pdfImageMaxDPI: Float? = nil, pdfImageMinDPI: Float? = nil, pdfImageCropToFrame: Bool = false, exportPdfWithUnderlayer: Bool = false, underlayerSpotColorName: String = "", underlayerOffset: Float = 0.0, underlayerRenderRatio: Float = 1.0, underlayerMaxError: Float = 2.0, underlayerMinFeatureWidth: Float = 0.0, includeBleed: Bool = true, allowTextOverhang: Bool = false, exportPdfWithCropMarks: Bool = false, exportPdfWithFoldMarks: Bool = false, exportPdfWithRegistrationMarks: Bool = false, exportPdfPageSlices: Bool = false, exportPdfWithTags: Bool = false, printMarkOffset: Float = -1.0, cropMarkLength: Float = 0.0, printMarkWidth: Float = 0.25, pdfImageQuality: Float = 1.0, pdfTitle: String = "", pdfCreator: String = "", pdfAuthor: String = "", pdfSubject: String = "", pdfKeywords: String = "", pdfChunkSize: UInt32 = 0, outputColorSpace: ProfileColorSpace = .rgb, outputProfileMode: OutputProfileMode = .off, embedProfiles: Bool = false, pdfxConformance: PdfXConformance = .none, preserveBlack: Bool = false, exportArea: CGRect? = nil, exportSvgWithTextElements: Bool = false, encoderOptions: String = "")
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

### pdfImageCropToFrame

```swift
let pdfImageCropToFrame: Bool
```

Whether an exported PDF holds only the part of each image that its frame and the page show.

### pdfImageMaxDPI

```swift
@nonobjc let pdfImageMaxDPI: Float?
```

The highest resolution, in DPI on the page, at which an image is embedded in an exported PDF. The downscale is lossless unless `pdfImageQuality` is below 1, so it can be larger than the original JPEG. The export keeps the resamples for later pages in one cache of 64 MiB. When a new resample does not fit, the cache drops the oldest first. It never keeps a resample above 64 MiB. The export resamples a dropped or unkept image again on each page that shows it. The PDF then holds it once per page. So a long document that repeats large images can get larger with this option or with `pdfImageMinDPI`. On an iOS device, a resample that the free memory does not hold fails the export with `ENCODE.PDF_…

### pdfImageMinDPI

```swift
@nonobjc let pdfImageMinDPI: Float?
```

The lowest resolution, in DPI on the page, at which an image is embedded in an exported PDF. An upscale grows the file size with the square of the scale, and the export decodes the full image first, so peak memory grows.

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
