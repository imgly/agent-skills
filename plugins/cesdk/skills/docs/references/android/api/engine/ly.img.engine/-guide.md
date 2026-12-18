# Guide

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A ruler guide: a horizontal or vertical line on the scene or on a page, as GuideApi.get and GuideApi.getGuides return it.

```kotlin
data class Guide(val id: GuideId, val parent: DesignBlock, val orientation: GuideOrientation, val position: Float)
```


## Members

### Guide

```kotlin
constructor(id: GuideId, parent: DesignBlock, orientation: GuideOrientation, position: Float)
```

### id

```kotlin
val id: GuideId
```

### orientation

```kotlin
val orientation: GuideOrientation
```

### parent

```kotlin
val parent: DesignBlock
```

### position

```kotlin
val position: Float
```
