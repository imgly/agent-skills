# LicenseInfo

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/LicenseInfo`

What a license allows. The engine builds it on each call and keeps no copy.

```swift
struct LicenseInfo
```

## Members

### errorCode

```swift
let errorCode: String?
```

The error code that explains a state other than [`LicenseState.valid`](../licensestate/valid.md), such as `LICENSE.EXPIRED`.

### errorMessage

```swift
let errorMessage: String?
```

The error text that goes with [`errorCode`](errorcode.md).

### expiresAt

```swift
let expiresAt: Date?
```

The end of the license. `nil` when the license does not expire.

### features

```swift
let features: [String]
```

The optional features that the license enables, such as `fluendo`, sorted by name.

### init(state:errorCode:errorMessage:kind:expiresAt:platforms:features:watermarked:)

```swift
init(state: LicenseState, errorCode: String? = nil, errorMessage: String? = nil, kind: LicenseKind? = nil, expiresAt: Date? = nil, platforms: [String] = [], features: [String] = [], watermarked: Bool = true)
```

### kind

```swift
let kind: LicenseKind?
```

The kind of license. `nil` when the license file could not be read.

### platforms

```swift
let platforms: [String]
```

The platforms or build targets that the license covers, such as `web` or `ios`. `*` covers every one.

### state

```swift
let state: LicenseState
```

The state of the license.

### watermarked

```swift
let watermarked: Bool
```

Whether the engine draws the evaluation watermark with this license.
