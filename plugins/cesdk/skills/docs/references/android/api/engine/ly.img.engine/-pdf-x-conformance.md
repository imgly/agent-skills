# PdfXConformance

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The PDF/X level that a PDF export claims. See ExportOptions.pdfxConformance.

```kotlin
enum PdfXConformance : Enum<PdfXConformance>
```


## Members

### NONE

```kotlin
enum entry NONE
```

Claim no PDF/X level.

### X1A

```kotlin
enum entry X1A
```

PDF/X-1a. Unsupported: it needs flattened transparency.

### X3

```kotlin
enum entry X3
```

PDF/X-3. Unsupported: it needs flattened transparency.

### X4

```kotlin
enum entry X4
```

PDF/X-4 (ISO 15930-7).

### entries

```kotlin
val entries: EnumEntries<PdfXConformance>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): PdfXConformance
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### value

```kotlin
val value: Int
```

### values

```kotlin
fun values(): Array<PdfXConformance>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
