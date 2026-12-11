# LicenseKind

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The kind of license, as the license file declares it. The order of the values must stay in sync with ubq::license::LicenseKind on the C++ side.

```kotlin
enum LicenseKind : Enum<LicenseKind>
```


## Members

### COMMERCIAL

```kotlin
enum entry COMMERCIAL
```

A commercial license.

### EVALUATION

```kotlin
enum entry EVALUATION
```

No license key: the engine runs in evaluation mode and draws a watermark.

### TEST

```kotlin
enum entry TEST
```

A license that unlocks only test runs, with the license/acceptTestLicenses setting on.

### TRIAL

```kotlin
enum entry TRIAL
```

A time-limited trial license.

### entries

```kotlin
val entries: EnumEntries<LicenseKind>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): LicenseKind
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<LicenseKind>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
