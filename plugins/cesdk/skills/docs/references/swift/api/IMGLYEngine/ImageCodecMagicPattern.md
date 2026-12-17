# ImageCodecMagicPattern

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/ImageCodecMagicPattern`

A magic-byte probe. It matches when `(head[offset + i] & mask[i]) == (bytes[i] & mask[i])` for every `i`.

```swift
struct ImageCodecMagicPattern
```

## Members

### bytes

```swift
let bytes: Data
```

The expected bytes.

### init(offset:bytes:mask:)

```swift
init(offset: Int, bytes: Data, mask: Data? = nil)
```

### mask

```swift
let mask: Data?
```

The bits of each byte to compare, the same length as `bytes`. `nil` compares all bits.

### offset

```swift
let offset: Int
```

The position of the first byte in the file.
