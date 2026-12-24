# BlockMatte

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A block that masks another block, and the channel it masks with.

```kotlin
data class BlockMatte(val source: DesignBlock, val mode: MatteMode, val keepSourceVisible: Boolean = false)
```


## Members

### BlockMatte

```kotlin
constructor(source: DesignBlock, mode: MatteMode, keepSourceVisible: Boolean = false)
```

### keepSourceVisible

```kotlin
val keepSourceVisible: Boolean = false
```

Whether the source still draws and is hit on its own, like the base of a Photoshop clipping group.

### mode

```kotlin
val mode: MatteMode
```

The channel of the source that masks the block.

### source

```kotlin
val source: DesignBlock
```

The matte source block.
