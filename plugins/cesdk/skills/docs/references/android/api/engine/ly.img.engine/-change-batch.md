# ChangeBatch

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The changes of one engine update that a change subscription receives.

```kotlin
data class ChangeBatch(val revision: Long, val sequence: Long, val created: List<DesignBlock>, val destroyed: List<DesignBlock>, val childrenChanged: List<DesignBlock>, val updated: List<BlockUpdate>, val layoutChanged: List<DesignBlock>, val channels: List<EngineChannel>)
```


## Members

### ChangeBatch

```kotlin
constructor(revision: Long, sequence: Long, created: List<DesignBlock>, destroyed: List<DesignBlock>, childrenChanged: List<DesignBlock>, updated: List<BlockUpdate>, layoutChanged: List<DesignBlock>, channels: List<EngineChannel>)
```

### channels

```kotlin
val channels: List<EngineChannel>
```

### childrenChanged

```kotlin
val childrenChanged: List<DesignBlock>
```

### created

```kotlin
val created: List<DesignBlock>
```

### destroyed

```kotlin
val destroyed: List<DesignBlock>
```

### layoutChanged

```kotlin
val layoutChanged: List<DesignBlock>
```

### revision

```kotlin
val revision: Long
```

### sequence

```kotlin
val sequence: Long
```

### updated

```kotlin
val updated: List<BlockUpdate>
```
