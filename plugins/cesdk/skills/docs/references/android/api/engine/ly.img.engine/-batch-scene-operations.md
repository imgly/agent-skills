# BatchSceneOperations

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The SceneApi calls that a batch queues. Each one has the name and the parameters of its single call. A block parameter also takes the BatchResult of an earlier call of the same batch that returns a block. In a prepared batch, a block or fixed-width parameter also takes a BatchParam.

```kotlin
class BatchSceneOperations
```


## Members

### getPages

```kotlin
fun getPages(): BatchResult<List<DesignBlock>>
```

Queues SceneApi.getPages, which the batch runs as the single call.
