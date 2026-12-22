# ExportOptions

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The export options.

```kotlin
data class ExportOptions(val pngCompressionLevel: Int = 5, val jpegQuality: Float = 0.9f, val webpQuality: Float = 1.0f, val targetWidth: Float? = null, val targetHeight: Float? = null, val exportPdfWithHighCompatibility: Boolean? = null, val exportPdfWithUnderlayer: Boolean = false, val underlayerSpotColorName: String = "", val underlayerOffset: Float = 0.0f, val underlayerRenderRatio: Float = 1.0f, val underlayerMaxError: Float = 2.0f, val underlayerMinFeatureWidth: Float = 0.0f, val allowTextOverhang: Boolean = false, val exportPdfWithCropMarks: Boolean = false, val exportPdfWithRegistrationMarks: Boolean = false, val printMarkOffset: Float = -1.0F, val cropMarkLength: Float = 0.0f, val printMarkWidth: Float = 0.25f, val pdfImageQuality: Float = 1.0f, val pdfChunkSize: Int? = null, val outputColorSpace: ProfileColorSpace = ProfileColorSpace.RGB, val outputProfileMode: OutputProfileMode = OutputProfileMode.OFF, val embedProfiles: Boolean = false, val preserveBlack: Boolean = false, val exportArea: RectF? = null, val exportPdfPageSlices: Boolean = false, val exportPdfWithFoldMarks: Boolean = false, val pdfTitle: String = "", val pdfCreator: String = "", val pdfAuthor: String = "", val pdfSubject: String = "", val pdfKeywords: String = "", val exportSvgWithTextElements: Boolean = false, val includeBleed: Boolean = true, val pdfxConformance: PdfXConformance = PdfXConformance.NONE, val exportPdfWithTags: Boolean = false, val encoderOptions: String = "", val pdfImageMaxDPI: Float? = null, val pdfImageMinDPI: Float? = null, val pdfImageCropToFrame: Boolean = false)
```


## Members

### ExportOptions

```kotlin
constructor(pngCompressionLevel: Int, jpegQuality: Float, webpQuality: Float, targetWidth: Float?, targetHeight: Float?, exportPdfWithHighCompatibility: Boolean, exportPdfWithUnderlayer: Boolean, underlayerSpotColorName: String, underlayerOffset: Float, underlayerRenderRatio: Float, underlayerMaxError: Float, underlayerMinFeatureWidth: Float, allowTextOverhang: Boolean, exportPdfWithCropMarks: Boolean, exportPdfWithRegistrationMarks: Boolean, printMarkOffset: Float, cropMarkLength: Float, printMarkWidth: Float, pdfImageQuality: Float, pdfChunkSize: Int?, outputColorSpace: ProfileColorSpace, outputProfileMode: OutputProfileMode, embedProfiles: Boolean, preserveBlack: Boolean, exportArea: RectF?)
```

```kotlin
constructor(pngCompressionLevel: Int, jpegQuality: Float, webpQuality: Float, targetWidth: Float?, targetHeight: Float?, exportPdfWithHighCompatibility: Boolean, exportPdfWithUnderlayer: Boolean, underlayerSpotColorName: String, underlayerOffset: Float, underlayerRenderRatio: Float, underlayerMaxError: Float, underlayerMinFeatureWidth: Float, allowTextOverhang: Boolean, exportPdfWithCropMarks: Boolean, exportPdfWithRegistrationMarks: Boolean, printMarkOffset: Float, cropMarkLength: Float, printMarkWidth: Float, pdfImageQuality: Float, pdfChunkSize: Int?, outputColorSpace: ProfileColorSpace, outputProfileMode: OutputProfileMode, embedProfiles: Boolean, preserveBlack: Boolean, exportArea: RectF?, exportPdfPageSlices: Boolean, exportPdfWithFoldMarks: Boolean)
```

```kotlin
constructor(pngCompressionLevel: Int, jpegQuality: Float, webpQuality: Float, targetWidth: Float?, targetHeight: Float?, exportPdfWithHighCompatibility: Boolean, exportPdfWithUnderlayer: Boolean, underlayerSpotColorName: String, underlayerOffset: Float, underlayerRenderRatio: Float, underlayerMaxError: Float, underlayerMinFeatureWidth: Float, allowTextOverhang: Boolean, exportPdfWithCropMarks: Boolean, exportPdfWithRegistrationMarks: Boolean, printMarkOffset: Float, cropMarkLength: Float, printMarkWidth: Float, pdfImageQuality: Float, pdfChunkSize: Int?, outputColorSpace: ProfileColorSpace, outputProfileMode: OutputProfileMode, embedProfiles: Boolean, preserveBlack: Boolean, exportArea: RectF?, exportPdfPageSlices: Boolean, exportPdfWithFoldMarks: Boolean, pdfTitle: String, pdfCreator: String, pdfAuthor: String, pdfSubject: String, pdfKeywords: String, exportSvgWithTextElements: Boolean, includeBleed: Boolean, pdfxConformance: PdfXConformance, exportPdfWithTags: Boolean)
```

```kotlin
constructor(pngCompressionLevel: Int, jpegQuality: Float, webpQuality: Float, targetWidth: Float?, targetHeight: Float?, exportPdfWithHighCompatibility: Boolean, exportPdfWithUnderlayer: Boolean, underlayerSpotColorName: String, underlayerOffset: Float, underlayerRenderRatio: Float, underlayerMaxError: Float, underlayerMinFeatureWidth: Float, allowTextOverhang: Boolean, exportPdfWithCropMarks: Boolean, exportPdfWithRegistrationMarks: Boolean, printMarkOffset: Float, cropMarkLength: Float, printMarkWidth: Float, pdfImageQuality: Float, pdfChunkSize: Int?, outputColorSpace: ProfileColorSpace, outputProfileMode: OutputProfileMode, embedProfiles: Boolean, preserveBlack: Boolean, exportArea: RectF?, exportPdfPageSlices: Boolean, exportPdfWithFoldMarks: Boolean, pdfTitle: String, pdfCreator: String, pdfAuthor: String, pdfSubject: String, pdfKeywords: String, exportSvgWithTextElements: Boolean, includeBleed: Boolean, pdfxConformance: PdfXConformance, exportPdfWithTags: Boolean, encoderOptions: String)
```

```kotlin
constructor(pngCompressionLevel: Int = 5, jpegQuality: Float = 0.9f, webpQuality: Float = 1.0f, targetWidth: Float? = null, targetHeight: Float? = null, exportPdfWithHighCompatibility: Boolean? = null, exportPdfWithUnderlayer: Boolean = false, underlayerSpotColorName: String = "", underlayerOffset: Float = 0.0f, underlayerRenderRatio: Float = 1.0f, underlayerMaxError: Float = 2.0f, underlayerMinFeatureWidth: Float = 0.0f, allowTextOverhang: Boolean = false, exportPdfWithCropMarks: Boolean = false, exportPdfWithRegistrationMarks: Boolean = false, printMarkOffset: Float = -1.0F, cropMarkLength: Float = 0.0f, printMarkWidth: Float = 0.25f, pdfImageQuality: Float = 1.0f, pdfChunkSize: Int? = null, outputColorSpace: ProfileColorSpace = ProfileColorSpace.RGB, outputProfileMode: OutputProfileMode = OutputProfileMode.OFF, embedProfiles: Boolean = false, preserveBlack: Boolean = false, exportArea: RectF? = null, exportPdfPageSlices: Boolean = false, exportPdfWithFoldMarks: Boolean = false, pdfTitle: String = "", pdfCreator: String = "", pdfAuthor: String = "", pdfSubject: String = "", pdfKeywords: String = "", exportSvgWithTextElements: Boolean = false, includeBleed: Boolean = true, pdfxConformance: PdfXConformance = PdfXConformance.NONE, exportPdfWithTags: Boolean = false, encoderOptions: String = "", pdfImageMaxDPI: Float? = null, pdfImageMinDPI: Float? = null, pdfImageCropToFrame: Boolean = false)
```

The constructor without exportPdfPageSlices, so that a call that passes all these arguments, from Java for example, keeps working. It sets exportPdfPageSlices to false. The constructor without pdfImageMaxDPI and pdfImageMinDPI, so that a call that passes all these arguments, from Java for example, keeps working. It leaves both options unset.

### allowTextOverhang

```kotlin
val allowTextOverhang: Boolean = false
```

If true, the export will include text bounding boxes that account for glyph overhangs. When enabled, text blocks with glyphs that extend beyond their frame (e.g., decorative fonts with swashes) will be exported with the full glyph bounds visible, preventing text clipping. The default value is false.

### cropMarkLength

```kotlin
val cropMarkLength: Float = 0.0f
```

Length of one crop mark line and of one fold mark line, in design units. It shares the unit of printMarkOffset, because the exported sheet grows by the sum of the two. Values <= 0 fall back to the equivalent of 15 pt. Only used when exportPdfWithCropMarks or exportPdfWithFoldMarks is true.

### embedProfiles

```kotlin
val embedProfiles: Boolean = false
```

Write the color profiles into the PDF: the Output profile of outputColorSpace as the OutputIntent with the condition Custom. /DefaultCMYK names the document CMYK profile that the DeviceCMYK values are written in. The file has none when that profile is the Output profile, or when outputProfileMode is not OutputProfileMode.OFF in a CMYK output. Then the OutputIntent describes the DeviceCMYK values. An RGB output without print marks has none either. sRGB becomes /DefaultRGB, except in an RGB export whose outputProfileMode is not OutputProfileMode.OFF. The file makes no PDF/X conformance claim unless pdfxConformance sets one. With outputProfileMode, each image keeps its samples. A tagged image…

### encoderOptions

```kotlin
val encoderOptions: String
```

The options of a registered image encoder (EditorApi.registerImageEncoder, or an encoder trait), as a JSON object such as {"quality":0.8}. The engine passes it to the encoder verbatim; each encoder documents its keys and rejects an unknown key with IMAGE_ENCODER.INVALID_OPTIONS. Ignored for the formats the engine encodes itself. Empty, the default, gives the encoder's defaults.

### exportArea

```kotlin
val exportArea: RectF? = null
```

The rectangle of the block to export instead of the whole block, in design units. For PDF, the rectangle is the trim of the one page: the page bleed and the printer's marks grow around it. A PDF export with a rectangle that gives several pages fails. The rectangle is in the block's own space, before rotation. (0, 0) is the block's top-left corner. For a scene, the rectangle is in scene coordinates. Its width and height must be greater than 0. The export composes the rectangle like a full export of the block. The rectangle may reach outside the block. The block's margin, stroke and allowTextOverhang do not enlarge it. The output has the aspect ratio of the rectangle, at the export resolution…

### exportPdfPageSlices

```kotlin
val exportPdfPageSlices: Boolean = false
```

Export each page slice of a page as its own PDF page, in reading order. Applies to the PDF export of a scene or of one page. Each PDF page holds the part of the page inside the page slice. It has the bleed of the page on all four sides. With a bleed or printer's marks, it has a TrimBox and a BleedBox, as a page has. At a fold, the bleed strip shows the content across the fold. A hidden page slice gets no PDF page. It keeps its room in the layout, and the content it owns shows in no PDF page. A page or page slice that is not included in the export gets no PDF page. Its content shows in no PDF page. When every page slice in the export is hidden, the pages export whole. A PDF export fails when…

### exportPdfWithCropMarks

```kotlin
val exportPdfWithCropMarks: Boolean = false
```

Draw crop marks outside the bleed on every exported PDF page. Crop marks are the four pairs of corner lines that show a print shop where to cut. They are painted in the PDF registration colorant All, so they appear on every separation. Crop marks draw no fold marks: exportPdfWithFoldMarks asks for those. This grows the PDF MediaBox to the trim plus printMarkOffset + cropMarkLength on each side, because the marks live outside the bleed. The page content, the TrimBox and the BleedBox keep describing the same physical rectangles. A page whose trim is not a rectangle, so a page with page/marginScale above 1, gets no marks and no larger page. The default value is false.

### exportPdfWithFoldMarks

```kotlin
val exportPdfWithFoldMarks: Boolean = false
```

Draw fold marks outside the bleed on each exported PDF page of a page with page slices. A fold is at the start of each visible page slice that follows another visible page slice. A fold mark is a line on the extension of the fold, one on each side of the page. It is drawn as a crop mark line, with the offset, weight and length of the crop marks, in the PDF registration colorant All. A fold never moves or removes a registration mark. At a fold in the middle of a page edge, the fold mark lies over the registration mark. This grows the PDF MediaBox of a page with folds on the same terms as exportPdfWithCropMarks. A page without folds, and a PDF page of one page slice, gets no fold marks and no…

### exportPdfWithHighCompatibility

```kotlin
val exportPdfWithHighCompatibility: Boolean? = null
```
> **Deprecated:** Use pdfImageMaxDPI, pdfImageMinDPI and pdfImageCropToFrame instead. Will be removed in a future version. Setting this logs a warning.

Deprecated. Use pdfImageMaxDPI, pdfImageMinDPI and pdfImageCropToFrame instead. Will be removed in a future version. true rasterizes every image at the scene DPI, and every non-solid fill except an opaque linear or radial gradient. false embeds every image at its own resolution, which is what leaving this unset does. pdfImageMaxDPI or pdfImageMinDPI overrides this option when either is set, and so does a truepdfImageCropToFrame. A tiled image fill reaches the PDF as pixels at the scene DPI. A gray image in it stays an image, unless this or pdfImageCropToFrame is true. When outputProfileMode is not OutputProfileMode.OFF, or with embedProfiles, a rasterized image converts or is tagged from it…

### exportPdfWithRegistrationMarks

```kotlin
val exportPdfWithRegistrationMarks: Boolean = false
```

Draw registration marks outside the bleed on every exported PDF page. A registration mark is the bullseye target a press operator aligns the plates by. One sits at the middle of each page edge, and each is painted in the PDF registration colorant All, so they appear on every separation. This grows the PDF MediaBox on the same terms as exportPdfWithCropMarks, and a page whose trim is not a rectangle gets no marks either. A registration mark has one fixed size, so there is no knob for it. The default value is false.

### exportPdfWithTags

```kotlin
val exportPdfWithTags: Boolean = false
```

Write a tagged PDF: a structure tree that gives screen readers, copy and search the reading order. Linked text blocks are one Art element with one P per linked block, in the order of the links. Every other text block and every caption is one P, in page order. The pages follow the document order. On a page, the blocks go from the back layer to the front layer. Images, shapes and printer's marks are artifacts, which screen readers skip. The document language is the most common text/languageTag; text without a tag votes for no language. Linked text blocks count once. The vote counts each text item of the exported pages that the user did not hide. This includes text off the page, drawn as pixel…

### exportPdfWithUnderlayer

```kotlin
val exportPdfWithUnderlayer: Boolean = false
```

Export the PDF document with an underlayer. An underlayer is generated by adding a graphics block behind the existing elements of the shape of the elements on the page.

### exportSvgWithTextElements

```kotlin
val exportSvgWithTextElements: Boolean = false
```

If true, an SVG export writes text as <text> elements, so that other tools can edit it. If false, it writes the glyph outlines as paths. Ignored for other formats. The file names each font by family, weight and style. It holds no font data, so the font must be available where the file is opened. The default value is false.

### includeBleed

```kotlin
val includeBleed: Boolean = true
```

If false, a page exports at its trim, without its bleed. The scene is not changed. With printer's marks, the content of a PDF page is clipped at the trim. Video export ignores this option. The default value is true.

### jpegQuality

```kotlin
val jpegQuality: Float = 0.9f
```

The JPEG quality to use when encoding to JPEG. Valid values are (0-1], higher means better quality. Ignored for other encodings. The default value is 0.9.

### outputColorSpace

```kotlin
val outputColorSpace: ProfileColorSpace
```

The component space that a PDF, PNG or JPEG export writes its colors in, and the Output profile slot it reads with SceneApi.setDocumentColorProfile. With ProfileColorSpace.RGB, the default, colors are written as DeviceRGB. With ProfileColorSpace.CMYK, every CMYK color is written as DeviceCMYK, and every spot color with CMYK values as a named Separation with a DeviceCMYK alternate. RGB colors stay DeviceRGB until outputProfileMode converts them. A JPEG export with CMYK writes the inks of one CMYK JPEG file and renders nothing. The block must show one upright CMYK JPEG at its own pixel size, with no crop, effect, opacity or content above it. Otherwise the export fails with EngineErrorCode.ENC…

### outputProfileMode

```kotlin
val outputProfileMode: OutputProfileMode
```

What a PDF export does with the document's Output profile of outputColorSpace. OutputProfileMode.OFF writes the colors as they are. OutputProfileMode.CONVERT converts every solid color into the Output profile: fills, strokes, text and the alternate of each spot color. OutputProfileMode.ASSIGN keeps the values of every solid color in the space of the Output profile. Those are CMYK colors in a CMYK output and RGB colors in an RGB output. It converts the other colors as OutputProfileMode.CONVERT does. With embedProfiles, the Output profile in the file labels the kept values. Without it, they stay device values, as the converted values of OutputProfileMode.CONVERT do. An RGB or CMYK output writ…

### pdfAuthor

```kotlin
val pdfAuthor: String
```

The Author in the document information of an exported PDF. Empty, the default, writes no Author.

### pdfChunkSize

```kotlin
val pdfChunkSize: Int? = null
```

Upper bound, in bytes, for a single chunk of a streamed export. It matters most for the streamed BlockApi.export overloads, where this is the memory the caller has to hold for one chunk. A larger value lowers the per-chunk overhead and raises the memory each chunk costs. A smaller value does the opposite. null, the default, uses an engine-chosen size, and so does a value below 1. Any other value is clamped to 4096, 67108864, so an unusable request lowers the quality of the trade rather than failing the export. Note this is a bound and not a chunk size: the encoder also flushes after each page, so the last chunk of a page is normally smaller.

### pdfCreator

```kotlin
val pdfCreator: String
```

The Creator in the document information of an exported PDF: the application that made the content. Empty, the default, writes IMG.LY.

### pdfImageCropToFrame

```kotlin
val pdfImageCropToFrame: Boolean = false
```

Whether an exported PDF holds only the part of each image that its frame and the page show. The default value is false: an embedded image then keeps its whole source, also the part that a crop hides. A JPEG that no DPI option resamples keeps the blocks of the shown part as they are, so it loses no quality and is not encoded again. A block is 8 or 16 pixels wide, so up to 15 pixels past the frame stay in the file, and the PDF clips them. An image is a rectangle, so with a crop rotation the corners that the frame hides stay in the file too. A JPEG that the export cannot cut, such as a damaged file, fails the export. Another image that does not show whole is encoded again, so pdfImageQuality a…

### pdfImageMaxDPI

```kotlin
val pdfImageMaxDPI: Float? = null
```

The highest resolution, in DPI on the page, at which an image is embedded in an exported PDF. An image above the cap is downscaled to it; an image below it is embedded unchanged, and its original file is embedded verbatim where the engine can do that. 0 caps nothing, which is also what leaving this unset does. A set value, 0 included, makes the export ignore exportPdfWithHighCompatibility. A negative value and a value that is not finite are rejected. A fill with an effect or a blur, a video, a stripe fill, a conical or partly transparent gradient, a tiled image fill, the image of a stroke and the image fill of a text reach the PDF at the scene DPI. A tagged PDF keeps text with a partly tran…

### pdfImageMinDPI

```kotlin
val pdfImageMinDPI: Float? = null
```

The lowest resolution, in DPI on the page, at which an image is embedded in an exported PDF. An image below this value is upscaled to it and encoded again, so pdfImageQuality applies. The file size grows with the square of the scale, and peak memory grows, because the export decodes the full image first. The upscale resamples only the part of a fill that shows on the page, and the size check counts that part. An upscaled part above the size limit of a pixel layer fails the export. 0 upscales nothing, which is also what leaving this unset does. A set value, 0 included, makes the export ignore exportPdfWithHighCompatibility. A negative value, a value that is not finite, and a value above a po…

### pdfImageQuality

```kotlin
val pdfImageQuality: Float = 1.0f
```

The encoding quality to use for images that have to be rasterized during PDF export, e.g. images with effects or blurs applied. Valid values are (0-1]. Exactly 1.0 (the default) keeps the lossless encoding, like webpQuality. Any value below 1.0 re-encodes rasterized images as lossy JPEG at the given quality, which produces much smaller files. Only rasterized content that is fully opaque can be re-encoded, because JPEG has no alpha channel. Content that keeps transparency, for example when exporting a block or a page without a background fill, stays losslessly encoded whatever this option is set to. Images whose original JPEG data is embedded directly are never re-encoded and are not affecte…

### pdfKeywords

```kotlin
val pdfKeywords: String
```

The Keywords in the document information of an exported PDF. Empty, the default, writes no Keywords.

### pdfSubject

```kotlin
val pdfSubject: String
```

The Subject in the document information of an exported PDF. Empty, the default, writes no Subject.

### pdfTitle

```kotlin
val pdfTitle: String
```

The Title in the document information of an exported PDF. Empty, the default, uses the name of the exported block.

### pdfxConformance

```kotlin
val pdfxConformance: PdfXConformance
```

The PDF/X level that a PDF export claims. PdfXConformance.X4 needs embedProfiles, otherwise the export fails with EngineErrorCode.ENCODE_PDFX_OUTPUT_PROFILE_REQUIRED. Its OutputIntent names the printing condition, transparency stays live, and every page gets a TrimBox. PdfXConformance.X1A and PdfXConformance.X3 need flattened transparency, which the engine does not write, so the export fails with EngineErrorCode.ENCODE_PDFX_LEVEL_UNSUPPORTED. A file conforms only when the Output profile is a printer profile, such as a CMYK press profile. Other exports ignore this option. The default value is PdfXConformance.NONE.

### pngCompressionLevel

```kotlin
val pngCompressionLevel: Int = 5
```

The PNG compression level to use, when exporting to PNG. Valid values are 0 to 9, higher means smaller, but slower. Quality is not affected. Ignored for other encodings. The default value is 5.

### preserveBlack

```kotlin
val preserveBlack: Boolean = false
```

Keep black as black ink where outputProfileMode converts a color. With CMYK output, an exact RGB black becomes 0/0/0/100 K instead of a rich black. With RGB output, a K-only CMYK black becomes exact RGB black, and an exact RGB black stays exact. Images and PNG and JPEG exports ignore this option. Ignored when outputProfileMode is OutputProfileMode.OFF. The default value is false. In a Gray output, an exact RGB black and a K-only CMYK black become gray 0.

### printMarkOffset

```kotlin
val printMarkOffset: Float
```

Distance from the trim to the nearest edge of any printer's mark, in design units. Every mark type shares it, so it is comparable with the page bleed without converting. A negative value falls back to the equivalent of 6 pt. Zero is a real offset that places a mark on the trim edge. A mark may reach into the bleed, which the knife removes anyway, and every mark carries a white knockout underneath so it stays legible over artwork. Only used when a PDF export draws printer's marks.

### printMarkWidth

```kotlin
val printMarkWidth: Float = 0.25f
```

Stroke width of any printer's mark, in points. Every mark type shares it, and a print shop calls it the weight. Points, not design units, because a weight is a print measure that never meets the page geometry. Must be 0. Values <= 0 fall back to 0.25, a hairline. Only used when a PDF export draws printer's marks.

### targetHeight

```kotlin
val targetHeight: Float? = null
```

An optional target height. If used, the block will be rendered large enough that it fills the target size entirely while maintaining its aspect ratio. Without a target width, the width follows from that aspect ratio.

### targetWidth

```kotlin
val targetWidth: Float? = null
```

An optional target width. If used, the block will be rendered large enough that it fills the target size entirely while maintaining its aspect ratio. Without a target height, the height follows from that aspect ratio.

### underlayerMaxError

```kotlin
val underlayerMaxError: Float = 2.0f
```

Maximum acceptable curve-fit error, in pixels, when vectorising the underlayer contour. Smaller values produce tighter fits at the cost of more path complexity. Useful together with underlayerRenderRatio for small text on large pages. Must be 0. Values <= 0 fall back to 2.0. Defaults to 2.0 for backward compatibility.

### underlayerMinFeatureWidth

```kotlin
val underlayerMinFeatureWidth: Float = 0.0f
```

The width that a part of the underlayer keeps at least when a negative underlayerOffset shrinks it, in the same unit as underlayerOffset. A part that the shrink would make thinner keeps this width along its middle, and a part that is already thinner keeps its own shape. No effect when underlayerOffset is 0 or more. Values <= 0 turn it off. Defaults to 0.

### underlayerOffset

```kotlin
val underlayerOffset: Float = 0.0f
```

The adjustment in size of the shape of the underlayer.

### underlayerRenderRatio

```kotlin
val underlayerRenderRatio: Float = 1.0f
```

Resolution multiplier for the raster pass that extracts the underlayer contour. Higher values produce sharper underlayer outlines at the cost of memory and export time. Useful for small text on large pages, where the 1.0 default can miss fine glyph details. Must be 0. Values <= 0 fall back to 1.0. Defaults to 1.0 for backward compatibility.

### underlayerSpotColorName

```kotlin
val underlayerSpotColorName: String
```

The name of the spot color to be used for the underlayer's fill.

### webpQuality

```kotlin
val webpQuality: Float = 1.0f
```

The WebP quality to use when encoding to WebP. Valid values are (0-1], higher means better quality. WebP uses a special lossless encoding that usually produces smaller file sizes than PNG. Ignored for other encodings. Defaults to 1.0.
