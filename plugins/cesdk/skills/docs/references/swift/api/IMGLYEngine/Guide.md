# Guide

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/Guide`

A ruler guide: a horizontal or vertical line on the scene or on a page, as [`get(_:)`](guideapi/get(_:).md) and [`getGuides(_:)`](guideapi/getguides(_:).md) return it.

```swift
struct Guide
```

## Members

### id

```swift
let id: GuideID
```

Unique among the guides of the scene.

### init(id:parent:orientation:position:)

```swift
init(id: GuideID, parent: DesignBlockID, orientation: GuideOrientation, position: Float)
```

Creates a description of a ruler guide. `id`

### orientation

```swift
let orientation: GuideOrientation
```

The axis of the guide.

### parent

```swift
let parent: DesignBlockID
```

The scene or the page that holds the guide.

### position

```swift
let position: Float
```

The coordinate on the perpendicular axis in design units, in the space of `parent`: Y for a horizontal guide, X for a vertical guide.
