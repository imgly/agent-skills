# InteractionTarget

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

What a press at a screen point starts, as EditorApi.findInteractionAtScreenPoint returns it.

```kotlin
data class InteractionTarget(val kind: InteractionKind, val handleX: Float, val handleY: Float)
```


## Members

### InteractionTarget

```kotlin
constructor(kind: InteractionKind, handleX: Float, handleY: Float)
```

### handleX

```kotlin
val handleX: Float
```

### handleY

```kotlin
val handleY: Float
```

### kind

```kotlin
val kind: InteractionKind
```
