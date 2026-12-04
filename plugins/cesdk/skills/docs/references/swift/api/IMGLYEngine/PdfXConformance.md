# PdfXConformance

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/PdfXConformance`

The PDF/X level that a PDF export claims. See `ExportOptions.pdfxConformance`.

```swift
@objc enum PdfXConformance
```

## Members

### init(rawValue:)

```swift
init?(rawValue: Int32)
```

### PdfXConformance.none

```swift
case none
```

Claim no PDF/X level.

### PdfXConformance.x1a

```swift
case x1a
```

PDF/X-1a. Unsupported: it needs flattened transparency.

### PdfXConformance.x3

```swift
case x3
```

PDF/X-3. Unsupported: it needs flattened transparency.

### PdfXConformance.x4

```swift
case x4
```

PDF/X-4 (ISO 15930-7).
