# BatchParams

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The placeholders of the run arguments of a prepared batch, which Engine.prepareBatch passes to its callback. Strings and colors are no parameters: they stay the constants of the prepared batch.

```kotlin
class BatchParams
```


## Members

### block

```kotlin
fun block(index: Int): BatchParam<DesignBlock>
```

The block that PreparedBatch.run gets as its argument index, counted from 0.

### bool

```kotlin
fun bool(index: Int): BatchParam<Boolean>
```

The Boolean that PreparedBatch.run gets as its argument index, counted from 0.

### double

```kotlin
fun double(index: Int): BatchParam<Double>
```

The Double that PreparedBatch.run gets as its argument index, counted from 0.

### float

```kotlin
fun float(index: Int): BatchParam<Float>
```

The Float that PreparedBatch.run gets as its argument index, counted from 0.

### int

```kotlin
fun int(index: Int): BatchParam<Int>
```

The Int that PreparedBatch.run gets as its argument index, counted from 0.
