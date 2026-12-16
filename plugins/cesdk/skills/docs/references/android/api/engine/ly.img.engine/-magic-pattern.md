# MagicPattern

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A magic-byte probe. It matches when (head[offset + i] & mask[i]) == (bytes[i] & mask[i]) for every i.

```kotlin
class MagicPattern(val offset: Int, val bytes: ByteArray, val mask: ByteArray = ByteArray(0))
```


## Members

### MagicPattern

```kotlin
constructor(offset: Int, bytes: ByteArray, mask: ByteArray = ByteArray(0))
```

### bytes

```kotlin
val bytes: ByteArray
```

### mask

```kotlin
val mask: ByteArray
```

### offset

```kotlin
val offset: Int
```
