# GuideApi

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Manages the ruler guides of a scene and its pages. A ruler guide is a horizontal or vertical line. A scene guide spans the canvas, and a page guide spans its page and moves with it. The scene saves its guides, and undo reverts their changes.

```kotlin
interface GuideApi
```


## Members

### create

```kotlin
abstract fun create(parent: DesignBlock, orientation: GuideOrientation, position: Float): GuideId
```

Add a ruler guide to the scene or to a page in the scene. A scene guide spans the canvas, and a page guide spans its page and moves with it.

### delete

```kotlin
abstract fun delete(id: GuideId)
```

Remove a ruler guide. A selected or hovered guide is no longer selected or hovered.

### getGuides

```kotlin
abstract fun getGuides(parent: DesignBlock): List<Guide>
```

Get the ruler guides of the scene or of a page, in the order in which they were added to it.

### getHovered

```kotlin
abstract fun getHovered(): GuideId?
```

Get the hovered ruler guide. The mouse hovers a guide on the canvas in the Transform edit mode.

### getSelected

```kotlin
abstract fun getSelected(): GuideId?
```

Get the selected ruler guide.

### getSnapped

```kotlin
abstract fun getSnapped(): List<GuideId>
```

Get the ruler guides that a dragged or resized block, or a dragged guide, snaps to now.

### getWorldPosition

```kotlin
abstract fun getWorldPosition(id: GuideId): Float
```

Get the coordinate of a ruler guide on the perpendicular axis in world space. A scene guide returns its position. A page guide maps its position through the transform of its page. Note that this runs an internal update when the layout of the page of the guide has pending changes.

### get

```kotlin
abstract fun get(id: GuideId): Guide
```

Get a ruler guide with its parent, orientation and position.

### setHovered

```kotlin
abstract fun setHovered(id: GuideId?)
```

Hover a ruler guide, or no guide, as a list of guides does when it highlights one on the canvas. Note that the next pointer move over the canvas replaces the hovered guide.

### setParent

```kotlin
abstract fun setParent(id: GuideId, parent: DesignBlock)
```

Move a ruler guide to another parent. The guide keeps its line in world space, so its position changes to the space of the new parent. Note that this runs an internal update when the layout of the old or the new parent page has pending changes.

### setPosition

```kotlin
abstract fun setPosition(id: GuideId, position: Float)
```

Move a ruler guide on its parent.

### setSelected

```kotlin
abstract fun setSelected(id: GuideId?)
```

Select a ruler guide, or no guide. Selecting a guide deselects every block, and selecting a block deselects the guide. A press on a guide on the canvas selects it too. Turning the rulerGuides/enabled setting off deselects the guide. Note that a change of the selected guide emits on the flow of BlockApi.onSelectionChanged.
