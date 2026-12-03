# BlockUpdate

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The changes of one block in a ChangeBatch.

```kotlin
data class BlockUpdate(val block: DesignBlock, val keys: List<String>, val values: List<BlockPropertyChange>)
```


## Members

### BlockUpdate

```kotlin
constructor(block: DesignBlock, keys: List<String>, values: List<BlockPropertyChange>)
```

### block

```kotlin
val block: DesignBlock
```

### keys

```kotlin
val keys: List<String>
```

### values

```kotlin
val values: List<BlockPropertyChange>
```
