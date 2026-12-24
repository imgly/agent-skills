# BrushTarget

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

One brush target of a block: the brush fill that holds the strokes of one area.

```kotlin
data class BrushTarget(val area: String, val fill: DesignBlock, val effect: DesignBlock?)
```


## Members

### BrushTarget

```kotlin
constructor(area: String, fill: DesignBlock, effect: DesignBlock?)
```

### area

```kotlin
val area: String
```

### effect

```kotlin
val effect: DesignBlock?
```

### fill

```kotlin
val fill: DesignBlock
```
