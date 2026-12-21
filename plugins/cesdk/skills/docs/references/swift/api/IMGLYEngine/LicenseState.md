# LicenseState

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/LicenseState`

The state of a license, as [`getLicenseInfo()`](editorapi/getlicenseinfo().md) and [`inspectLicense(_:)`](editorapi/inspectlicense(_:).md) report it.

```swift
@objc enum LicenseState
```

## Members

### init(rawValue:)

```swift
init?(rawValue: _ObjCRawEnum)
```

### LicenseState.expired

```swift
case expired
```

The license expired. [`expiresAt`](../licenseinfo/expiresat.md) holds the date.

### LicenseState.invalid

```swift
case invalid
```

The license does not unlock this engine for another reason. [`errorCode`](../licenseinfo/errorcode.md) names it.

### LicenseState.missing

```swift
case missing
```

No license is unlocked yet.

### LicenseState.pending

```swift
case pending
```

The engine waits for the license server to answer an API key.

### LicenseState.valid

```swift
case valid
```

The license unlocks this engine.
