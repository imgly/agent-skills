# BlockChangeFilter

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Selects the changes that EventApi.subscribeChanges delivers.

```kotlin
data class BlockChangeFilter(val kinds: List<BlockChangeKind> = emptyList(), val blocks: List<DesignBlock> = emptyList(), val subtrees: List<DesignBlock> = emptyList(), val types: List<String> = emptyList(), val excludeBlocks: List<DesignBlock> = emptyList(), val excludeTypes: List<String> = emptyList(), val keys: List<String> = emptyList(), val excludeKeys: List<String> = emptyList(), val reportOnOwner: Boolean = true, val channels: List<EngineChannel> = emptyList(), val playbackTimeInterval: Double = 0.0)
```


## Members

### BlockChangeFilter

```kotlin
constructor(kinds: List<BlockChangeKind> = emptyList(), blocks: List<DesignBlock> = emptyList(), subtrees: List<DesignBlock> = emptyList(), types: List<String> = emptyList(), excludeBlocks: List<DesignBlock> = emptyList(), excludeTypes: List<String> = emptyList(), keys: List<String> = emptyList(), excludeKeys: List<String> = emptyList(), reportOnOwner: Boolean = true, channels: List<EngineChannel> = emptyList(), playbackTimeInterval: Double = 0.0)
```

### blocks

```kotlin
val blocks: List<DesignBlock>
```

### channels

```kotlin
val channels: List<EngineChannel>
```

### excludeBlocks

```kotlin
val excludeBlocks: List<DesignBlock>
```

### excludeKeys

```kotlin
val excludeKeys: List<String>
```

### excludeTypes

```kotlin
val excludeTypes: List<String>
```

### keys

```kotlin
val keys: List<String>
```

### kinds

```kotlin
val kinds: List<BlockChangeKind>
```

### playbackTimeInterval

```kotlin
val playbackTimeInterval: Double = 0.0
```

### reportOnOwner

```kotlin
val reportOnOwner: Boolean = true
```

### subtrees

```kotlin
val subtrees: List<DesignBlock>
```

### types

```kotlin
val types: List<String>
```
