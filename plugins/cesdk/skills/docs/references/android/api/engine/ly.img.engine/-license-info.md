# LicenseInfo

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

What a license allows. The engine builds a new instance on each call.

```kotlin
data class LicenseInfo(val state: LicenseState, val errorCode: String?, val errorMessage: String?, val kind: LicenseKind?, val expiresAt: Long?, val platforms: List<String>, val features: List<String>, val watermarked: Boolean)
```


## Members

### LicenseInfo

```kotlin
constructor(state: LicenseState, errorCode: String?, errorMessage: String?, kind: LicenseKind?, expiresAt: Long?, platforms: List<String>, features: List<String>, watermarked: Boolean)
```

### errorCode

```kotlin
val errorCode: String?
```

The error code that explains a state other than LicenseState.VALID, such as LICENSE.EXPIRED.

### errorMessage

```kotlin
val errorMessage: String?
```

The error text that goes with errorCode.

### expiresAt

```kotlin
val expiresAt: Long?
```

The end of the license, in seconds since the Unix epoch. Null when the license does not expire.

### features

```kotlin
val features: List<String>
```

The optional features that the license enables, such as fluendo, sorted by name.

### kind

```kotlin
val kind: LicenseKind?
```

The kind of license. Null when the license file could not be read.

### platforms

```kotlin
val platforms: List<String>
```

The platforms or build targets that the license covers, such as web or android. * covers every one.

### state

```kotlin
val state: LicenseState
```

The state of the license.

### watermarked

```kotlin
val watermarked: Boolean
```

Whether the engine draws the evaluation watermark with this license.
