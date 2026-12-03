# BlockPropertyChange

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The new and the previous value of a watched property key.

```kotlin
data class BlockPropertyChange(val key: String, val value: String, val previous: String?)
```


## Members

### BlockPropertyChange

```kotlin
constructor(key: String, value: String, previous: String?)
```

### key

```kotlin
val key: String
```

### previous

```kotlin
val previous: String?
```

### value

```kotlin
val value: String
```
