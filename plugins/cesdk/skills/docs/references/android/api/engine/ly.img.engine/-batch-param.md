# BatchParam

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A placeholder for a run argument of a prepared batch. A call of the batch takes it in place of a value of type T. It is valid only in the batch that BatchParams belongs to.

```kotlin
class BatchParam<T> : BatchValue<T>
```
