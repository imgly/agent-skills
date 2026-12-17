# EventApi

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
interface EventApi
```


## Members

### subscribeChanges

```kotlin
abstract fun subscribeChanges(filter: BlockChangeFilter = BlockChangeFilter()): Flow<ChangeBatch>
```

Subscribe to the property-level changes of each engine update. The engine sends one batch at the end of each update that changed anything the filter selects.

### subscribe

```kotlin
abstract fun subscribe(blocks: List<DesignBlock> = emptyList()): Flow<List<DesignBlockEvent>>
```

Subscribe to block life-cycle events
