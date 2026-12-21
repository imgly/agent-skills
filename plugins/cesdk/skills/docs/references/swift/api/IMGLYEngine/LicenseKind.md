# LicenseKind

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/LicenseKind`

The kind of license, as the license file declares it.

```swift
@objc enum LicenseKind
```

## Members

### init(rawValue:)

```swift
init?(rawValue: _ObjCRawEnum)
```

### LicenseKind.commercial

```swift
case commercial
```

A commercial license.

### LicenseKind.evaluation

```swift
case evaluation
```

No license key: the engine runs in evaluation mode and draws a watermark.

### LicenseKind.test

```swift
case test
```

A license that unlocks only test runs, with the `license/acceptTestLicenses` setting on.

### LicenseKind.trial

```swift
case trial
```

A time-limited trial license.
