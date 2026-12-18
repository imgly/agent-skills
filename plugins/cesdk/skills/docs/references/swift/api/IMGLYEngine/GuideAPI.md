# GuideAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/GuideAPI`

Ruler guides: horizontal or vertical lines on the scene or on a page, for alignment and snapping.

```swift
final class GuideAPI
```

## Members

### create(parent:orientation:position:)

```swift
func create(parent: DesignBlockID, orientation: GuideOrientation, position: Float) throws -> GuideID
```

Adds a ruler guide to the scene or to a page in the scene. A scene guide spans the canvas, and a page guide spans its page and moves with it. The engine draws the guides and lets the pointer drag them while `rulerGuides/enabled` is on. A page outside the scene keeps its guides, and the guide functions find them again when the page is back in the scene. `parent`

### delete(_:)

```swift
func delete(_ id: GuideID) throws
```

Removes a ruler guide. A selected or hovered guide is no longer selected or hovered. `id`

### get(_:)

```swift
func get(_ id: GuideID) throws -> Guide
```

Returns a ruler guide with its parent, orientation and position. `id`

### getGuides(_:)

```swift
func getGuides(_ parent: DesignBlockID) throws -> [Guide]
```

Returns the ruler guides of the scene or of a page, in the order in which they were added to it. `parent`

### getHovered()

```swift
func getHovered() throws -> GuideID?
```

Returns the hovered ruler guide. The pointer hovers a guide on the canvas in the [`EditMode.transform`](../editmode/transform.md) edit mode. The ID of the hovered guide, or `nil`, also without a scene. A guide that no longer exists reads as `nil`.

### getSelected()

```swift
func getSelected() throws -> GuideID?
```

Returns the selected ruler guide. The ID of the selected guide, or `nil`, also without a scene. A guide that an undo or a destroyed page removed reads as `nil`.

### getSnapped()

```swift
func getSnapped() throws -> [GuideID]
```

Returns the ruler guides that a dragged or resized block, or a dragged guide, snaps to now. The IDs of the guides, each once. Empty while nothing snaps to a guide.

### getWorldPosition(_:)

```swift
func getWorldPosition(_ id: GuideID) throws -> Float
```

Returns the coordinate of a ruler guide on the perpendicular axis in world space. A scene guide returns its position. A page guide maps its position through the transform of its page. `id`

### setHovered(_:)

```swift
func setHovered(_ id: GuideID?) throws
```

Hovers a ruler guide, or no guide, as a host UI does when it highlights a guide in a list. `id`

### setParent(_:parent:)

```swift
func setParent(_ id: GuideID, parent: DesignBlockID) throws
```

Moves a ruler guide to another parent. The guide keeps its line in world space, so its position changes to the space of the new parent. `id`

### setPosition(_:value:)

```swift
func setPosition(_ id: GuideID, value: Float) throws
```

Moves a ruler guide on its parent. `id`

### setSelected(_:)

```swift
func setSelected(_ id: GuideID?) throws
```

Selects a ruler guide, or no guide. Selecting a guide deselects every block, and selecting a block deselects the guide. A press on a guide on the canvas selects it too. Turning `rulerGuides/enabled` off deselects the guide. `id`
