# LicenseState

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The state of a license, as EditorApi.getLicenseInfo and EditorApi.inspectLicense report it. The order of the values must stay in sync with ubq::license::LicenseState on the C++ side.

```kotlin
enum LicenseState : Enum<LicenseState>
```


## Members

### EXPIRED

```kotlin
enum entry EXPIRED
```

The license expired. LicenseInfo.expiresAt holds the date.

### INVALID

```kotlin
enum entry INVALID
```

The license does not unlock this engine for another reason. LicenseInfo.errorCode names it.

### MISSING

```kotlin
enum entry MISSING
```

No license is unlocked yet.

### PENDING

```kotlin
enum entry PENDING
```

The engine waits for the license server to answer an API key.

### VALID

```kotlin
enum entry VALID
```

The license unlocks this engine.

### entries

```kotlin
val entries: EnumEntries<LicenseState>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): LicenseState
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<LicenseState>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
