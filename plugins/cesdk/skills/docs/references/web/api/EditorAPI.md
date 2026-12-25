# EditorAPI

## System Information

### getLicenseInfo()

Describes the license that the engine runs with: its state, kind, expiry, platforms and features.
```javascript
const info = engine.editor.getLicenseInfo();
if (info.state === 'Valid' && info.expiresAt) {
  console.log(`The license runs until ${info.expiresAt.toISOString()}`);
}
```
Note that a license that the engine rejected reports its state and error code, but no expiry or
features. Call {@link EditorAPI.inspectLicense} with the license file to read them.

```typescript
getLicenseInfo(): LicenseInfo
```

**Returns:** The license description. While the engine waits for the license server, the state is `Pending`.

### inspectLicense()

Reads and checks a license file for this engine, without unlocking the engine.
```javascript
const info = engine.editor.inspectLicense(licenseFile);
if (info.state !== 'Valid') {
  console.warn(info.errorCode, info.errorMessage);
}
```
Note that the check runs offline. An API key needs the license server, so it gives the `Invalid`
state; unlock the engine with it and call {@link EditorAPI.getLicenseInfo} instead.

```typescript
inspectLicense(license: string): LicenseInfo
```

**Parameters:**
- `license` - The license file contents.

**Returns:** The license description, with the error code of the first check that fails.

### getAvailableMemory()

Get the currently available memory.

```typescript
getAvailableMemory(): number
```

**Returns:** The available memory in bytes.

### getUsedMemory()

Get the engine's current memory usage.

```typescript
getUsedMemory(): number
```

**Returns:** The current memory usage in bytes.

### releaseMemory()

Free the memory that the engine can build again without a download.
The engine frees the decoded images that the canvas did not draw last, and the video thumbnails. It also frees
the files that no block uses, and the unused GPU textures. The files that blocks use stay, so no file downloads
again. The next frames decode the freed images again when they need them.
```javascript
engine.editor.releaseMemory();
```

```typescript
releaseMemory(): void
```

### getMaxExportSize()

Get the export size limit in pixels on the current device. It bounds
each image, gradient and effect that a PDF export draws as pixels at the scene DPI, not the page. Both sides must be below or equal to it.
An export might still fail for other reasons, such as memory. The limit is at most 23170 px, the side of the largest
square export whose pixels fit in 2 GiB. A PNG, JPEG, WebP, TGA or raw export, with or without a color mask, renders in strips, so this limit does
not bound it. Only the side limit of its format does: JPEG 65500, WebP 16383 and TGA 65535 px. A buffered export must
also give a file under 4 GiB. A PNG, JPEG or WebP export with `outputProfileMode` or `embedProfiles` renders in one
surface, so this limit bounds it.

```typescript
getMaxExportSize(): number
```

**Returns:** The upper export size limit in pixels.

## Event Subscriptions

### onStateChanged()

Subscribe to editor state changes.

```typescript
onStateChanged(callback: () => void): () => void
```

**Parameters:**
- `callback` - Function called when the editor state changes.

**Returns:** A method to unsubscribe from the event.

### onHistoryUpdatedWithKind() *(deprecated)*

Subscribe to undo/redo history changes.
The callback receives a {@link HistoryUpdate} describing what kind of update happened so consumers can
distinguish a real change to the active history's snapshots (e.g. an edit, undo, or redo) from a pure activation
via `setActiveHistory`.
```javascript
const unsubscribe = engine.editor.onHistoryUpdatedWithKind((kind) => {
  if (kind === 'Activated') {
    // The active history was switched; no scene change happened on this event.
    return;
  }
  const canUndo = engine.editor.canUndo();
  const canRedo = engine.editor.canRedo();
  console.log('History updated', { canUndo, canRedo });
});
```

```typescript
onHistoryUpdatedWithKind(callback: (kind: HistoryUpdate) => void): () => void
```

**Parameters:**
- `callback` - Function called when the undo/redo history changes. The argument describes the kind of update.

**Returns:** A method to unsubscribe from the event.

### onHistoryChanged()

Subscribe to what changes in the undo/redo history.
The callback runs once for each event, in the order the events happened, at the end of the engine update. An undo
and a redo in one update give two calls. The event has a `type`:
- `Step`: a new undo step was recorded, by `addUndoStep` or an engine edit.
- `Undo` and `Redo`: `undo` or `redo` stepped over one undo step.
- `Activated`: `setActiveHistory` switched the active history, also when it set the history that was already
  active.
- `Changed`: any other change of `canUndo` or `canRedo`, such as an open or closed undo
  transaction, `removeUndoStep`, or an undo or redo inside a text edit session.
For `Step`, `Undo` and `Redo`, `stepName` is the name of the step. It is absent for the other types and for a
step without a name. Treat it as an opaque key: engine edits use names such as `action.block.move`, and
`addUndoStep({ name })` sets the name that the host gives.
The event says what happened. Read `canUndo()` and `canRedo()` for the state of the history; both are reactive
reads, so a UI that reads them updates without this event.
More types can come, so handle a type that you do not know.
```javascript
const unsubscribe = engine.editor.onHistoryChanged(
  ({ type, stepName }) => {
    switch (type) {
      case 'Undo':
      case 'Redo':
        console.log(type, stepName);
        break;
      default:
        break;
    }
  }
);
```

```typescript
onHistoryChanged(callback: (event: HistoryEvent) => void): () => void
```

**Parameters:**
- `callback` - Function called with each event of the history.

**Returns:** A method to unsubscribe from the event.

### onSettingsChanged()

Subscribe to editor settings changes.

```typescript
onSettingsChanged(callback: () => void): () => void
```

**Parameters:**
- `callback` - Function called when editor settings change.

**Returns:** A method to unsubscribe from the event.

### onRoleChanged()

Subscribe to editor role changes.
Allows reacting to role changes and updating engine settings accordingly.
The callback is triggered immediately after role changes and default settings are applied.

```typescript
onRoleChanged(callback: (role: RoleString) => void): () => void
```

**Parameters:**
- `callback` - Function called when the user role changes.

**Returns:** A method to unsubscribe from the event.

## Edit Mode Management

### setEditMode()

Set the editor's current edit mode.
Edit modes represent different tools or interaction states within the editor. Common ones, are "Crop" while the crop tool is shown or "Text" when inline-editing text.
```javascript
engine.editor.setEditMode('Crop');
// With a base mode
engine.editor.setEditMode('CustomMode', 'Crop');
```
In "Brush", a pointer drag paints one brush stroke on the selected block, and the `brush/preset` setting picks
what the stroke does. Leaving "Brush" during a drag keeps a stroke of 2 or more points and drops a shorter one.
Note that on a block with a compound shape, "Vector" edits the path of the active subshape. Without one, it makes
the first subshape that it can edit active. A subshape that is not a vector path becomes one in its place. A nested
compound shape and a vector path with keyframes of its path are not edited. Neither is another subshape with keyframes
or modifiers, or a block without the "shape/change" scope.
Note that with draw mode turned on in another edit mode right before, "Vector" on a combination edits no part. The
pen then draws a new block right above the combination. A second call before the first click turns draw mode off
and edits a part, see `setVectorEditDrawMode`.
Note that "Handles" edits the gradient fill of the one selected block with handles on the canvas, see
`setEditHandleTarget`. Without a selected block that has a linear, radial or conical gradient fill, the mode is
"Transform" again.

```typescript
setEditMode(mode: EditMode, baseMode?: string): void
```

**Parameters:**
- `mode` - "Transform", "Crop", "Text", "Playback", "Trim", "Vector", "Handles", "CornerPin", "Brush" or a custom value.
- `baseMode` - Optional base mode from which the custom mode will inherit the settings.

### getEditMode()

Get the editor's current edit mode.
Edit modes represent different tools or interaction states within the editor. Common ones, are "Crop" while the crop tool is shown or "Text" when inline-editing text.

```typescript
getEditMode(): EditMode
```

**Returns:** "Transform", "Crop", "Text", "Playback", "Trim", "Vector", "Handles", "CornerPin", "Brush" or a custom value.

### getCursorType()

Get the cursor type that should be displayed.
In vector editing, `Pen` places an anchor, `PenAdd` adds one to a segment, `PenRemove` removes one,
`PenClose` closes the path, `PenContinue` continues or joins an open path, and `Convert` bends an anchor. The
engine does not return `Cell`. `Link` shows that a click adds a new linked text block at the pointer.
`Pointer` shows that a click presses the hovered button, such as the port of a text block. `Add` shows that a
click adds an item at the pointer, such as a stop on a gradient line.

```typescript
getCursorType(): | 'Arrow'
    | 'Move'
    | 'MoveNotPermitted'
    | 'Resize'
    | 'Rotate'
    | 'Text'
    | 'Cell'
    | 'Pen'
    | 'PenAdd'
    | 'PenRemove'
    | 'PenClose'
    | 'PenContinue'
    | 'Convert'
    | 'Link'
    | 'Pointer'
    | 'Add'
```

**Returns:** The cursor type.

### getCursorRotation()

Get the cursor rotation angle.

```typescript
getCursorRotation(): number
```

**Returns:** The angle in radians.

### getTextCursorPositionInScreenSpaceX()

Get the text cursor's x position in screen space.

```typescript
getTextCursorPositionInScreenSpaceX(): number
```

**Returns:** The text cursor's x position in screen space.

### getTextCursorPositionInScreenSpaceY()

Get the text cursor's y position in screen space.

```typescript
getTextCursorPositionInScreenSpaceY(): number
```

**Returns:** The text cursor's y position in screen space.

## Gradient Edit

### setEditHandleTarget()

Edit a gradient of the selected block with handles on the canvas, and enter the "Handles" edit mode.
The handles move the start and end points of a linear gradient, and the center and radius of a radial
gradient. They also move the color stops of both. A click on another block edits the same part of that block.
A block without that part, or a selection of several blocks or none, sets the edit mode to "Transform".
On the enabled radial, linear or mirrored blur of the block, they move its center and radius, its two control
points, or its band center, direction and band size. A uniform blur is no target, because it covers the whole
fill. A blur of a solid color fill is no target either, because it changes no pixel.
```javascript
engine.editor.setEditHandleTarget(engine.block.getFill(block));
```

```typescript
setEditHandleTarget(target: DesignBlockId): void
```

**Parameters:**
- `target` - The fill, the stroke fill or the enabled radial, linear or mirrored blur of the selected block. A
  fill must be a linear, radial or conical gradient fill.

### getEditHandleTarget()

Get the gradient fill or blur that the "Handles" edit mode edits.

```typescript
getEditHandleTarget(): DesignBlockId | null
```

**Returns:** The fill, stroke fill or blur, or null outside the "Handles" edit mode.

### setSelectedGradientStop()

Select the color stop that the canvas handles and the color controls edit.
Note that a write of another number of stops to the gradient, such as `setGradientColorStops`, selects the
first stop.
```javascript
engine.editor.setSelectedGradientStop(0);
```

```typescript
setSelectedGradientStop(index: number): void
```

**Parameters:**
- `index` - The index of the stop in the color stops of the edit handle target.

### getSelectedGradientStop()

Get the selected color stop of the edit handle target.

```typescript
getSelectedGradientStop(): number
```

**Returns:** The index of the stop, or -1 outside the "Handles" edit mode. In the mode one stop is always selected.

### removeSelectedGradientStop()

Remove the selected color stop of the edit handle target, as one undo step.

```typescript
removeSelectedGradientStop(): void
```

## Experimental

### unstable_isInteractionHappening()

Check if a user interaction is currently happening.
Detects active interactions like resize edits with drag handles, touch gestures, and content
dragged over the canvas.

```typescript
unstable_isInteractionHappening(): boolean
```

**Returns:** True if an interaction is happening.

### unstable_registerImageCodec()

Registers an image codec, so the engine can load an image format it does not decode itself.
The engine uses the codec for an image when no built-in format (JPEG, PNG, WebP, GIF, BMP, APNG, SVG) matches and
one of the codec's magic patterns, MIME types or extensions does. A codec you register comes before the codecs of
the image format traits, so it takes over a format that a trait also decodes. If it rejects an image as
unsupported, the next codec that matches tries it. A descriptor that lists the MIME type or extension of
one other than BMP is rejected with `IMAGE_CODEC.BUILT_IN_FORMAT`. Registering a codec id again replaces the earlier codec.
The codec's functions must move their work off the main thread, for example into a worker.

```typescript
unstable_registerImageCodec(descriptor: ImageCodecDescriptor,
    codec: HostImageCodec): ImageCodecHandle
```

**Parameters:**
- `descriptor` - What the codec declares: id, version, MIME types, extensions, magic and pixel formats.
- `codec` - The codec.

**Returns:** A handle. Call `dispose()` on it to unregister the codec.

### unstable_getRegisteredImageCodecs()

Lists the descriptors of all registered image codecs.

```typescript
unstable_getRegisteredImageCodecs(): ImageCodecDescriptor[]
```

**Returns:** The descriptors, in registration order.

### unstable_registerImageEncoder()

Registers an image encoder, so `block.export` can write an image format the engine does not encode itself.
An export whose `mimeType` is one of the encoder's MIME types, and that no built-in format (PNG, JPEG, WebP,
TGA, SVG, PDF) handles, reaches the encoder with the page's unpremultiplied RGBA8 pixels and the export's
`encoderOptions`. Registering a MIME type again replaces the earlier encoder for it until the later one is
disposed. The encoder's function must move its work off the main thread, for example into a worker, and must
copy `raster.pixels` before its first `await`.

```typescript
unstable_registerImageEncoder(descriptor: ImageEncoderDescriptor,
    encoder: HostImageEncoder): ImageEncoderHandle
```

**Parameters:**
- `descriptor` - What the encoder declares: id, MIME types, file extension and options.
- `encoder` - The encoder.

**Returns:** A handle. Call `dispose()` on it to unregister the encoder.

### unstable_getRegisteredImageEncoders()

Lists the descriptors of all registered image encoders.

```typescript
unstable_getRegisteredImageEncoders(): ImageEncoderDescriptor[]
```

**Returns:** The descriptors, in registration order.

### unstable_detectImageCodec()

Detects which decoder the engine uses for an image, with the same routing as decoding: magic bytes, then the
declared MIME type, then the file extension. Calls no codec.
For a URI the engine loads the resource and also reads its declared type (an HTTP `Content-Type`, a `blob:`
URL's `Blob.type`, a `data:` media type). After a codec declined an image and the next one took it, the result
names the codec that decodes it now. For bytes, pass at least the first 4096 bytes and, when known, the file
extension and MIME type: without them a format without magic bytes (TGA) is not detected.

```typescript
unstable_detectImageCodec(source: Uint8Array | string,
    options?: DetectImageCodecOptions): Promise<ImageCodecDetection | null>
```

**Parameters:**
- `source` - The image URI, or its leading bytes.
- `options` - For bytes: the `mimeType` the source declares and the file `extension`.

**Returns:** The codec id and MIME type; `codecId` is `null` for a format the engine decodes itself (JPEG, PNG,
WebP, GIF, BMP, APNG, SVG). `null` when no decoder takes the image.

### unstable_getImageInfo()

Reads the size, orientation and page count of an image without decoding its pixels. Works for the built-in
formats and for registered image codecs.
Width and height are as displayed: the EXIF orientation is applied, so orientations 5 to 8 swap them.

```typescript
unstable_getImageInfo(uri: string): Promise<ImageSourceInfo>
```

**Parameters:**
- `uri` - The image URI. The resource is loaded if needed.

**Returns:** The info. Rejects with `IMAGE_CODEC.UNSUPPORTED` when no decoder takes the image, with
`IMAGE_CODEC.TRAIT_NOT_ENABLED` when only a trait that is off decodes it, with
`FETCH.RESOURCE_FAILED` when it does not load, or with the codec's error.

### unstable_createImageThumbnail()

Renders a PNG thumbnail of an image with the engine, for formats the browser cannot display. A codec image is
decoded at the small size, with its orientation and color management applied.

```typescript
unstable_createImageThumbnail(uri: string, maxEdge: number): Promise<Blob>
```

**Parameters:**
- `uri` - The image URI. The resource is loaded if needed.
- `maxEdge` - The longest side in pixels, clamped to 1-4096 and to the `maxImageSize` setting.
A smaller image keeps its size.

**Returns:** A PNG `Blob`. Rejects with the same errors as `unstable_getImageInfo`.

## Interaction

### beginInteraction()

Start an interaction on the selected blocks, as a press on one of their handles would.
Snapping, constraints, reparenting and the undo history behave as for a pointer drag. Points are in
the screen space of `findBlocksAtScreenPoint`: CSS pixels from the top left of the canvas. It commits
pending edits as an undo step first, so that `cancelInteraction` reverts only this interaction.

```typescript
beginInteraction(kind: InteractionKind,
    handleX: number,
    handleY: number,
    x: number,
    y: number): void
```

**Parameters:**
- `kind` - The edit to perform.
- `handleX` - For `Resize`, `CropResize` and `CropScale`, the relative x position of the dragged
handle: 0, 0.5 or 1. Ignored otherwise.
- `handleY` - For `Resize`, `CropResize` and `CropScale`, the relative y position of the dragged
handle: 0, 0.5 or 1. Ignored otherwise.
- `x` - The x coordinate of the press.
- `y` - The y coordinate of the press.

### updateInteraction()

Move the pointer of the running interaction, as a pointer drag would, and apply the edit.
A selection change, a deleted block or an edit mode change cancels the interaction.

```typescript
updateInteraction(x: number,
    y: number,
    modifiers?: InteractionModifiers | null): void
```

**Parameters:**
- `x` - The x coordinate of the pointer.
- `y` - The y coordinate of the pointer.
- `modifiers` - The modifier keys held during this update. None by default.

### commitInteraction()

End the running interaction, as a pointer release would, and add its edit as one undo step.

```typescript
commitInteraction(): void
```

### cancelInteraction()

End the running interaction and revert its edit, with no undo step.

```typescript
cancelInteraction(): void
```

### isInteractionActive()

Query whether an interaction started by `beginInteraction` runs.

```typescript
isInteractionActive(): boolean
```

**Returns:** True if an interaction runs.

### updateGestureInteraction()

Update the running Gesture interaction with the state of two fingers.
The first call starts the two-finger part and cancels the one-finger press, as a second finger does. A later
`updateInteraction` ends the two-finger part, as lifting one finger does. The remaining finger then moves
nothing until the next press. The next engine update applies the update.

```typescript
updateGestureInteraction(x: number,
    y: number,
    scale: number,
    rotation: number): void
```

**Parameters:**
- `x` - The x coordinate of the centroid of the two fingers.
- `y` - The y coordinate of the centroid of the two fingers.
- `scale` - The distance between the fingers divided by that distance when this two-finger part began.
- `rotation` - The turn of the fingers since this two-finger part began, in radians.

### findInteractionAtScreenPoint()

Find what a press at a screen point starts, as a pointer press of the current pointer type there would.
A handle of the selection comes first, then the selected block (`Move`, or `TextSelect` in the Text edit
mode), then `SelectRect` on the empty canvas for the Mouse pointer type. Every other press is a `Gesture`.
Points are in the screen space of `findBlocksAtScreenPoint`: CSS pixels from the top left of the canvas.

```typescript
findInteractionAtScreenPoint(x: number, y: number): InteractionTarget
```

**Parameters:**
- `x` - The x coordinate of the press.
- `y` - The y coordinate of the press.

**Returns:** The kind and the handle position to pass to `beginInteraction`.

### tapAtScreenPoint()

Tap or click at a screen point, as a press and a release of the current pointer type there would.
The selection rules apply as for a pointer: scopes, pages, groups, and entering a group on the second tap.
A tap on the empty canvas deselects. A second tap within 500 ms counts as a double tap, so it enters the
Text or Crop edit mode or places the text cursor. Points are in the screen space of
`findBlocksAtScreenPoint`.

```typescript
tapAtScreenPoint(x: number, y: number): DesignBlockId[]
```

**Parameters:**
- `x` - The x coordinate of the tap.
- `y` - The y coordinate of the tap.

**Returns:** The selected blocks afterwards.

### setPointerType()

Set the pointer type that the semantic input calls act as.
`Touch` makes hit areas larger, uses the touch drag and tap thresholds, shows no hover highlight, and lets
a press stop camera animations. It applies to `findBlocksAtScreenPoint`, `findInteractionAtScreenPoint`,
`tapAtScreenPoint` and the interactions. A pointer event of the platform input sets the pointer type of its
own device until this is called again. `Mouse` by default.

```typescript
setPointerType(type: PointerType): void
```

**Parameters:**
- `type` - The pointer type.

### getPointerType()

Query the pointer type that the semantic input calls act as.

```typescript
getPointerType(): PointerType
```

**Returns:** The pointer type.

## Vector Edit

### hasSelectedVectorNode()

Check whether a vector anchor node is currently selected in vector edit mode.

```typescript
hasSelectedVectorNode(): boolean
```

**Returns:** True if a vector anchor node is selected.

### addVectorNode()

Add a new vertex by splitting the segment after the currently selected vector node.

```typescript
addVectorNode(): void
```

### deleteVectorNode()

Delete the currently selected vector node from the path.
A path that the delete leaves with fewer than two nodes goes. The last path of the edited shape keeps its two
nodes. A text baseline has one path, so it keeps its two nodes too.

```typescript
deleteVectorNode(): void
```

### selectAllVectorNodes()

Select every anchor node of the path in vector edit mode, and deselect its control points.
When the pen waits for its first click on a selection, the call starts the path edit, as turning bend mode on does.
It edits the path of the one selected block, or the picked part of a combination. It then turns draw mode off, and
the next update selects every anchor of that path. When a path is edited already, draw mode stays as it is.

```typescript
selectAllVectorNodes(): void
```

### hasSelectedVectorControlPoint()

Check whether a vector control point handle is currently selected.

```typescript
hasSelectedVectorControlPoint(): boolean
```

### deleteSelectedVectorControlPoints()

Delete (reset) the currently selected vector control point handles.
Removes the bezier handle from the node, converting that side to a straight line.
If the node has two handles, only the selected one is removed.

```typescript
deleteSelectedVectorControlPoints(): void
```

### hasSelectedVectorSegment()

Check whether a path segment is currently selected in vector edit mode.
A click on a segment selects it. Also true on a text baseline, whose segments `deleteSelectedVectorSegment` refuses.

```typescript
hasSelectedVectorSegment(): boolean
```

**Returns:** True if a path segment is selected.

### deleteSelectedVectorSegment()

Delete the currently selected path segment, as one undo step. Nothing is selected afterwards.
A closed contour opens at the segment, and no point is removed.
An open contour splits into two contours of the same block.
At the end of an open contour, the end point that is left alone is removed too.
A contour with fewer than two points left is removed.
In the same undo step, the call removes the animation track `shape/vector_path/path` of the path, because it
cannot keep the deleted segment. The other animation tracks of the block stay.

```typescript
deleteSelectedVectorSegment(): void
```

### reverseVectorPathDirection()

Reverse the direction of the path in vector edit mode, as one undo step. The points of the path stay. Only the
overlaps that the fill rule `NonZero` fills, the dashes, the caps of the line and the modifiers `trim` and `zigzag`
change.
The call reverses each contour with a selected anchor, control point or segment. Without a selection, it reverses
every contour. A closed contour keeps its start point. The selection stays on the same points, and a path that is
being drawn goes on at the same point.
The keyframes of the animation track `shape/vector_path/path` hold the first contour. So when the call reverses
that contour, it reverses the track too, in the same undo step.
On a text baseline, the call toggles the direction of the text, see `setTextOnPathFlipped`, and the points stay.
When the pen waits for its first click on a selection, the call starts the path edit as `selectAllVectorNodes`
does. It turns draw mode off, and the next update reverses every contour of that path.

```typescript
reverseVectorPathDirection(): void
```

### toggleSelectedVectorNodeSmooth()

Toggle the currently selected vector node between smooth (bezier handles)
and corner (no handles).

```typescript
toggleSelectedVectorNodeSmooth(): void
```

### setVectorEditBendMode()

Enable or disable bend mode for vector editing.
When bend mode is active, clicking an anchor node automatically toggles
it between smooth (bezier handles) and corner (no handles).

```typescript
setVectorEditBendMode(active: boolean): void
```

**Parameters:**
- `active` - true to enable bend mode, false to return to normal move mode.

### getVectorEditBendMode()

Check whether vector edit bend mode is currently active.

```typescript
getVectorEditBendMode(): boolean
```

**Returns:** true if bend mode is active.

### setVectorEditAddMode()

Enable or disable add mode for vector editing.
When add mode is active, clicking on a path segment inserts a new anchor
point at the click position. Mutually exclusive with bend, delete and draw modes.

```typescript
setVectorEditAddMode(active: boolean): void
```

**Parameters:**
- `active` - true to enable add mode, false to return to normal move mode.

### getVectorEditAddMode()

Check whether vector edit add mode is currently active.

```typescript
getVectorEditAddMode(): boolean
```

**Returns:** true if add mode is active.

### setVectorEditDeleteMode()

Enable or disable delete mode for vector editing.
When delete mode is active, clicking an anchor node instantly deletes it
from the path. Mutually exclusive with bend, add and draw modes.

```typescript
setVectorEditDeleteMode(active: boolean): void
```

**Parameters:**
- `active` - true to enable delete mode, false to return to normal move mode.

### getVectorEditDeleteMode()

Check whether vector edit delete mode is currently active.

```typescript
getVectorEditDeleteMode(): boolean
```

**Returns:** true if delete mode is active.

### setVectorEditDrawMode()

Enable or disable draw (pen tool) mode for vector editing.
When draw mode is active, a click on the canvas places a corner anchor, and a click-drag pulls out symmetric bezier
handles. A click on the other end of the drawn path closes it, also where an anchor of another path is on the same
spot. A click on an end of an open path continues that path, or joins it to the drawn path. Unlike the other vector
edit sub-modes, draw mode can be on without an edited element. With an empty selection in vector edit mode, the
first click creates a new vector path block. A global `editor/add` scope of Deny refuses that block.
A text baseline can grow at either end, but it never gets another path. Draw mode turns off bend, add and delete
mode, and each of them turns off draw mode.
Turning draw mode on looks at the selected points of the edited path, except on a text baseline. When the only
selected point is an end of an open path, the drawing goes on from it. When the only selected point is another
point, the next click draws a new path from that point.
With blocks selected, turn draw mode on in another edit mode. Then set the "Vector" edit mode before the next
update. The pen then edits no selected block. Its first click creates the path block right above the topmost
selected block, in the parent of that block. With a part of a combination picked, the path goes right above the
combination. Before the first click, turning draw mode off edits the path of the one selected block when it is a
vector path. Turning bend, add or delete mode on does the same, as does `selectAllVectorNodes`. A combination
edits its active part. Setting the "Vector" edit mode again then turns draw mode off and edits that path.
Note that the pen does not wait on a selection with a page. The path block goes on top of the page under the click,
as without a selection, in three cases. These are a block of an instance, a parent that is no page or group, and a
first click on another page.
Note that draw mode needs vector edit mode. Outside it, the call succeeds, and the next update turns draw mode off
again.
Note that turning draw mode off ends the drawing, which drops a path of one anchor. A block that the pen created is
destroyed when it is left without a path. Another block is destroyed too, unless the `lifecycle/destroy` scope
keeps it. When a block is destroyed, the next update leaves vector edit mode.

```typescript
setVectorEditDrawMode(active: boolean): void
```

**Parameters:**
- `active` - true to enable draw mode, false to return to normal move mode.

### getVectorEditDrawMode()

Check whether vector edit draw mode is currently active.

```typescript
getVectorEditDrawMode(): boolean
```

**Returns:** true if draw mode is active.

### hasVectorDrawPathInProgress()

Check whether a vector path is currently being drawn in draw mode.

```typescript
hasVectorDrawPathInProgress(): boolean
```

**Returns:** true if an in-progress draw path exists.

### finishVectorDrawPath()

Finish the in-progress draw path, keeping it open.
A path of two or more anchors stays, and only the drawing ends.
Ending a drawing drops a path of one anchor. A block that the pen created is destroyed when it is left without
a path. Another block is destroyed too, unless the `lifecycle/destroy` scope keeps it.

```typescript
finishVectorDrawPath(): void
```

### removeLastVectorDrawNode()

Remove the most recently placed anchor of the in-progress draw path.
Removing the only anchor of a new path ends the drawing. A path that the drawing continues keeps the anchors
that it had before.
Ending a drawing drops a path of one anchor. A block that the pen created is destroyed when it is left without
a path. Another block is destroyed too, unless the `lifecycle/destroy` scope keeps it.

```typescript
removeLastVectorDrawNode(): void
```

### setSelectedVectorNodeMirrorMode()

Set the bezier handle mirror mode for the currently selected vector node.
Mirror modes control how the opposite handle behaves when one handle is dragged:
- 0 (None): handles move independently
- 1 (AngleAndLength): the opposite handle mirrors both angle and length
- 2 (AngleOnly): the opposite handle mirrors the angle but keeps its own length

```typescript
setSelectedVectorNodeMirrorMode(mode: number): void
```

**Parameters:**
- `mode` - The mirror mode (0, 1, or 2).

### getSelectedVectorNodeMirrorMode()

Get the bezier handle mirror mode of the currently selected vector node.

```typescript
getSelectedVectorNodeMirrorMode(): number
```

**Returns:** The mirror mode as a number (0 = None, 1 = AngleAndLength, 2 = AngleOnly).

## History Management

### createHistory()

Create a new undo/redo history stack.
Multiple histories can exist, but only one can be active at a time.
```javascript
const newHistory = engine.editor.createHistory();
```

```typescript
createHistory(): HistoryId
```

**Returns:** The handle of the created history.

### destroyHistory()

Destroy a history stack and free its resources.
```javascript
engine.editor.destroyHistory(oldHistory);
```

```typescript
destroyHistory(history: HistoryId): void
```

**Parameters:**
- `history` - The history handle to destroy.

### setActiveHistory()

Set a history as the active undo/redo stack.
All other histories lose their active state. Undo/redo operations only apply to the active history.
A new history starts from the current scene, including edits without an undo step and the selection;
returning to a history restores its last undo step.
Setting a history that is not new as active, also the active one, discards edits
without an undo step.
Edits with an undo step stay in the history they were made in.
```javascript
engine.editor.setActiveHistory(newHistory);
```

```typescript
setActiveHistory(history: HistoryId): void
```

**Parameters:**
- `history` - The history handle to make active.

### getActiveHistory()

Get the currently active history handle.
Creates a new history if none exists.
```javascript
const oldHistory = engine.editor.getActiveHistory();
```

```typescript
getActiveHistory(): HistoryId
```

**Returns:** The handle of the active history.

### addUndoStep()

Add a new undo step to the undo stack.
A call adds a step also when nothing changed since the last step. Undoing such an empty step
changes nothing, so call it only after an undoable change. On a history with no steps yet, such
as a new one, the first call records the starting point, not a step. The step is taken at the
engine's next update (its next frame). Edits made after the call until then join it, and calls
before that update share one step. To give two edits their own steps, let a frame pass between
them. `undo`, `redo` and `setActiveHistory` take a pending step at once.
A pending first step of a history is the exception: `undo` changes nothing until the next `update`.
The `name` is what undo and redo report for the step. The last name given before the step is taken wins.
The empty string and `null` mean no name, and a step without one keeps the name of an engine edit made in the
same update. An engine edit made after the call can replace the name. With `restoreView`, undoing or redoing this
step also restores the camera (position and zoom level). Pass it on the step that records your edit; earlier steps
need nothing. Once set, it stays for that step.
Undo moves the camera to where it was before the step, and redo to where it was at the step.
```javascript
  engine.editor.addUndoStep();
  engine.editor.addUndoStep({ name: 'my.edit', restoreView: true });
```

```typescript
addUndoStep(options?: UndoStepOptions): void
```

**Parameters:**
- `options` - The name of the step and whether undo and redo restore the camera view.

### beginUndoTransaction()

Open an undo transaction, so the edits of many calls and engine updates become one undo step.
Undo steps that `addUndoStep` or an engine action requests wait until the outermost transaction ends.
Transactions nest: only the outermost `endUndoTransaction` commits the step. `undo`, `redo`,
`removeUndoStep` and `setActiveHistory` throw while a transaction is open. Close each transaction in a
`finally` block, or the history takes no further steps.
`canUndo` and `canRedo` return false while a transaction is open.
```javascript
engine.editor.beginUndoTransaction();
try {
  engine.block.setPositionX(block, 10);
  engine.editor.addUndoStep();
} finally {
  engine.editor.endUndoTransaction();
}
```

```typescript
beginUndoTransaction(): void
```

### endUndoTransaction()

Close the innermost undo transaction.
Closing the outermost transaction commits the requested undo step at once, so edits after this call
start a new step. Throws without an open transaction.

```typescript
endUndoTransaction(): void
```

### removeUndoStep()

Remove the last history state from the undo stack.
Removes the most recent undo step if available.
```javascript
  engine.editor.removeUndoStep();
```

```typescript
removeUndoStep(): void
```

### undo()

Undo one step in the active history if an undo step is available.
Scene edits made since the last undo step are discarded. Call addUndoStep first, so that
redo can restore them.
In the Text edit mode, undo steps through the text edits of the session. At the session start, it ends the Text edit mode.
```javascript
engine.editor.undo();
```

```typescript
undo(): void
```

### redo()

Redo one step in the active history if a redo step is available.
Scene edits made since the last undo step are discarded. Call addUndoStep first
to keep them, which clears the redo steps.
In the Text edit mode, redo reapplies only the text edits of the session that undo reverted.
```javascript
engine.editor.redo();
```

```typescript
redo(): void
```

### cancelBrushSession()

Revert every change since the Brush edit mode was entered, in one step, and drop the redo steps.
Strokes, brush targets, property edits and undos of the session are all taken back, and a drag in progress is
dropped. The mode stays on, and its session starts again from the reverted scene. Leaving the mode with
`setEditMode` keeps the changes instead.
```javascript
  engine.editor.cancelBrushSession();
  engine.editor.setEditMode('Transform');
```

```typescript
cancelBrushSession(): void
```

### canUndo()

Check if an undo step is available.
```javascript
if (engine.editor.canUndo()) {
  engine.editor.undo();
}
```

```typescript
canUndo(): boolean
```

**Returns:** True if an undo step is available.

### canRedo()

Check if a redo step is available.
```javascript
if (engine.editor.canRedo()) {
  engine.editor.redo();
}
```

```typescript
canRedo(): boolean
```

**Returns:** True if a redo step is available.

## Editor Settings

### setSetting<K extends SettingKey>()

Set a setting value using the unified API.
The value type is automatically validated based on the key.

```typescript
setSetting<K extends SettingKey>(keypath: OptionalPrefix<K>,
    value: SettingValueType<K>): void
```

**Parameters:**
- `keypath` - The setting key from Settings
- `value` - The value to set (type-safe based on key)

### getSetting<K extends SettingKey>()

Get a setting value using the unified API.
The return type is automatically inferred from the key.

```typescript
getSetting<K extends SettingKey>(keypath: OptionalPrefix<K>): SettingValueType<K>
```

**Parameters:**
- `keypath` - The setting key from Settings

**Returns:** The value of the setting (type-safe based on key)

### setSettingBool()

Set a boolean setting value.

```typescript
setSettingBool(keypath: SettingsBool, value: boolean): void
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `doubleClickToCropEnabled`.
- `value` - The boolean value to set.

### getSettingBool()

Get a boolean setting value.

```typescript
getSettingBool(keypath: SettingsBool): boolean
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `doubleClickToCropEnabled`.

**Returns:** The boolean value of the setting.

### setSettingInt()

Set an integer setting value.

```typescript
setSettingInt(keypath: SettingsInt, value: number): void
```

**Parameters:**
- `keypath` - The settings keypath.
- `value` - The integer value to set.

### getSettingInt()

Get an integer setting value.

```typescript
getSettingInt(keypath: SettingsInt): number
```

**Parameters:**
- `keypath` - The settings keypath.

**Returns:** The integer value of the setting.

### setSettingFloat()

Set a float setting value.

```typescript
setSettingFloat(keypath: SettingsFloat, value: number): void
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `positionSnappingThreshold`.
- `value` - The float value to set.

### getSettingFloat()

Get a float setting value.

```typescript
getSettingFloat(keypath: SettingsFloat): number
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `positionSnappingThreshold`.

**Returns:** The float value of the setting.

### setSettingDouble()

Set a double setting value without reducing its precision.

```typescript
setSettingDouble(keypath: OptionalPrefix<SettingsDouble>,
    value: number): void
```

**Parameters:**
- `keypath` - The setting key, such as `clip/defaultDurationValue` (seconds).
- `value` - The finite double value to set.

### getSettingDouble()

Get a double setting value.

```typescript
getSettingDouble(keypath: OptionalPrefix<SettingsDouble>): number
```

**Parameters:**
- `keypath` - The setting key, such as `clip/defaultDurationValue` (seconds).

**Returns:** The setting value with double precision.

### setSettingString()

Set a string setting value.

```typescript
setSettingString(keypath: SettingsString, value: string): void
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `license`.
- `value` - The string value to set.

### getSettingString()

Get a string setting value.

```typescript
getSettingString(keypath: SettingsString): string
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `license`.

**Returns:** The string value of the setting.

### setSettingColor()

Set a color setting.

```typescript
setSettingColor(keypath: SettingsColor, value: Color): void
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `highlightColor`.
- `value` - The The value to set.

### getSettingColor()

Get a color setting.

```typescript
getSettingColor(keypath: SettingsColor): Color
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `highlightColor`.

### setSettingEnum<T extends keyof SettingEnumType>()

Set an enum setting.

```typescript
setSettingEnum<T extends keyof SettingEnumType>(keypath: T,
    value: SettingEnumType[T]): void
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `doubleClickSelectionMode`.
- `value` - The enum value as string.

### getSettingEnum<T extends keyof SettingEnumType>()

Get an enum setting.

```typescript
getSettingEnum<T extends keyof SettingEnumType>(keypath: T): SettingEnumType[T]
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `doubleClickSelectionMode`.

**Returns:** The value as string.

### getSettingEnumOptions<T extends keyof SettingEnumType>()

Get the possible enum options for a given enum setting.

```typescript
getSettingEnumOptions<T extends keyof SettingEnumType>(keypath: T): SettingEnumType[T][]
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `doubleClickSelectionMode`.

**Returns:** The possible enum options as strings.

### findAllSettings()

Returns a list of all the settings available.

```typescript
findAllSettings(): string[]
```

**Returns:** A list of settings keypaths.

### getSettingType()

Returns the type of a setting.

```typescript
getSettingType(keypath: string): SettingType
```

**Parameters:**
- `keypath` - The settings keypath, e.g. `doubleClickSelectionMode`.

**Returns:** The setting type.

### setTypefaceResolver()

Sets a font provider. A later provider replaces the previous one; null or undefined
restores registered-source lookup. When the provider returns undefined or a result that
the engine cannot read, throws or rejects, the engine uses the default font, and the
request reports `substituted`.
The engine ignores stale completions after replacement, edits or disposal.
Without a resolver, the engine searches registered local asset sources. Identical requests share pending
lookups. Each source is limited to 100 pages. Set `assetSourceId` to query an external source explicitly.
Call `setTypefaceResolver` again to retry unresolved requests after registering a source.

```typescript
setTypefaceResolver(resolver?: TypefaceResolver | null): void
```

### setURIResolver()

Sets a custom URI resolver.
This function can be called more than once. Subsequent calls will overwrite previous calls.
To remove a previously set resolver, pass `null` or `undefined`.
`setURIResolver` and `setURIResolverAsync` share one resolver slot, so a
call to either one replaces the resolver set by the other.
The given function must return an absolute path with a scheme and cannot be asynchronous. The input is allowed to be an invalid URI, e.g., due to placeholders.
```javascript
// Replace all .jpg files with the IMG.LY logo
engine.editor.setURIResolver((uri) => {
  if (uri.endsWith('.jpg')) {
    return 'https://img.ly/static/ubq_samples/imgly_logo.jpg';
  }
  // Make use of the default URI resolution behavior.
  return engine.editor.defaultURIResolver(uri);
});
```

```typescript
setURIResolver(resolver?: SyncURIResolver | null): void
```

**Parameters:**
- `resolver` - Custom resolution function. The resolution function
                  should not reference variables outside of its scope.
                  It receives the default URI resolver as its second argument

### setURIResolverAsync()

Sets a custom async URI resolver.
This function can be called more than once. Subsequent calls will overwrite previous calls.
To remove a previously set resolver, pass `null` or `undefined`.
`setURIResolver` and `setURIResolverAsync` share one resolver slot, so a
call to either one replaces the resolver set by the other.
The given function must return an absolute path with a scheme. The input is allowed to be invalid URI, e.g., due
to placeholders.

```typescript
setURIResolverAsync(resolverOrModule?: AsyncURIResolver | URIResolverModule | null): void
```

**Parameters:**
- `resolverOrModule` - Custom async resolution function, or a `{ moduleUrl, exportName, config }` module reference.
                  An export worker imports the module form itself, and calls a function back on this engine.

### defaultURIResolver()

This is the default implementation for the URI resolver.
It resolves the given path relative to the `basePath` setting.
```javascript
engine.editor.defaultURIResolver(uri);
```

```typescript
defaultURIResolver(relativePath: string): string
```

**Parameters:**
- `relativePath` - The relative path that should be resolved.

**Returns:** The resolved absolute URI.

### getAbsoluteURI()

Resolves the given path asynchronously.
If a custom resolver has been set with `setURIResolverAsync` (or `setURIResolver`), it invokes it with the given
path. Else, it resolves it as relative to the `basePath` setting.
This performs NO validation of whether a file exists at the specified location.
**Breaking change:** This method now returns a `Promise<string>` instead
of a plain `string`. Callers must `await` the result.

```typescript
getAbsoluteURI(relativePath: string): Promise<string>
```

**Parameters:**
- `relativePath` - A relative path string

**Returns:** Promise resolving to the resolved absolute uri or rejecting if an invalid path was given.

## Role & Scope Management

### setRole()

Set the user role and apply role-dependent defaults.
Automatically configures scopes and settings based on the specified role.

```typescript
setRole(role: RoleString): void
```

**Parameters:**
- `role` - The role to assign to the user.

### getRole()

Get the current user role.

```typescript
getRole(): RoleString
```

**Returns:** The current role of the user.

### findAllScopes()

Get all available global scope names.

```typescript
findAllScopes(): Scope[]
```

**Returns:** The names of all available global scopes.

### setGlobalScope()

Set a global scope permission level.

```typescript
setGlobalScope(key: Scope, value: 'Allow' | 'Deny' | 'Defer'): void
```

**Parameters:**
- `key` - The scope to configure.
- `value` - `Allow` always allows, `Deny` always denies, `Defer` defers to block-level.

### getGlobalScope()

Get a global scope's permission level.

```typescript
getGlobalScope(key: Scope): 'Allow' | 'Deny' | 'Defer'
```

**Parameters:**
- `key` - The scope to query.

**Returns:** `Allow`, `Deny`, or `Defer` indicating the scope's permission level.

## Resource Management

### resolveFontRequest()

Loads the face that `block.setFontRequest` would select, including the default fallback,
without creating or changing a block. Pass the URI to `getFontMetrics` to measure the face.
Replacing the scene or the typeface resolver cancels pending queries.

```typescript
resolveFontRequest(request: FontRequest,
    options?: AbortOptions): Promise<string>
```

**Parameters:**
- `request` - The font identity accepted by `block.setFontRequest`.
- `options` - An optional signal that cancels the query.

**Returns:** The loaded font URI, including the selected font instance.

### createBuffer()

Create a resizable buffer for arbitrary data.
```javascript
const buffer = engine.editor.createBuffer();
// Reference the buffer resource from the audio block
engine.block.setString(audioBlock, 'audio/fileURI', buffer);
```

```typescript
createBuffer(): string
```

**Returns:** A URI to identify the created buffer.

### destroyBuffer()

Destroy a buffer and free its resources.
```javascript
engine.editor.destroyBuffer(buffer);
```

```typescript
destroyBuffer(uri: string): void
```

**Parameters:**
- `uri` - The URI of the buffer to destroy.

### setBufferData()

Set the data of a buffer at a given offset.
```javascript
// Generate 10 seconds of stereo 48 kHz audio data
const samples = new Float32Array(10 * 2 * 48000);
for (let i = 0; i < samples.length; i += 2) {
  samples[i] = samples[i + 1] = Math.sin((440 * i * Math.PI) / 48000);
}
// Assign the audio data to the buffer
engine.editor.setBufferData(buffer, 0, new Uint8Array(samples.buffer));
```

```typescript
setBufferData(uri: string, offset: number, data: Uint8Array): void
```

**Parameters:**
- `uri` - The URI of the buffer to update.
- `offset` - The offset in bytes at which to start writing.
- `data` - The data to write.

### getBufferData()

Get the data of a buffer at a given offset.
```javascript
engine.editor.findAllTransientResources().forEach((resource) => {
  const bufferURI = resource.URL;
  const length = engine.editor.getBufferLength(buffer);
  const data = engine.editor.getBufferData(buffer, 0, length);
  const blob = new Blob([data]);
})
```

```typescript
getBufferData(uri: string, offset: number, length: number): Uint8Array
```

**Parameters:**
- `uri` - The URI of the buffer to query.
- `offset` - The offset in bytes at which to start reading.
- `length` - The number of bytes to read.

**Returns:** The data at the given offset.

### setBufferLength()

Set the length of a buffer.
```javascript
// Reduce the buffer to half its length
const currentLength = engine.editor.getBufferLength(buffer);
engine.editor.setBufferLength(buffer, currentLength / 2);
```

```typescript
setBufferLength(uri: string, length: number): void
```

**Parameters:**
- `uri` - The URI of the buffer to update.
- `length` - The new length of the buffer in bytes.

### getBufferLength()

Get the length of a buffer.
```javascript
const length = engine.editor.getBufferLength(buffer);
```

```typescript
getBufferLength(uri: string): number
```

**Parameters:**
- `uri` - The URI of the buffer to query.

**Returns:** The length of the buffer in bytes.

### getFileFormats()

Lists native image, audio and video formats available in this runtime.
The MIME types of the registered image codecs, such as the image format
traits, follow the native formats.
Reflects current features, license and measured codec families. Starts no
downloads or codec probes. Use `checkFileSupport` to inspect a concrete file.
Host-provided editable document importers and fonts are outside this catalog.

```typescript
getFileFormats(): FileSupport[]
```

**Returns:** Native format support at the `format` inspection level.

### checkFileSupport()

Inspects a resource's header/container and reports its native media uses.
Downloads through the resource registry when needed; buffer URIs accept
caller-provided bytes. Does not create blocks or fully decode media. A
supported result confirms known format/codec-family support, not every
profile or a later import. Starts no codec probes; unmeasured families
remain unchecked. Host-provided editable document importers are separate.
Engine updates drive pending work. A call that still waits when the engine
is disposed rejects with an `EngineError` of code `ASYNC.OPERATION_CANCELLED`.

```typescript
checkFileSupport(uri: string, options?: AbortOptions): Promise<FileSupport>
```

**Parameters:**
- `uri` - Resource URI, including an existing engine buffer URI.
- `options` - An `abortSignal` that stops the download and the inspection of the resource.

**Returns:** Support at the `metadata` inspection level, including unsupported formats.

### getMimeType()

Get the MIME type of a resource.
Downloads the resource if not already cached.

```typescript
getMimeType(uri: string, options?: AbortOptions): Promise<string>
```

**Parameters:**
- `uri` - The URI of the resource.
- `options` - An `abortSignal` that stops the download of the resource.

**Returns:** Promise resolving to the resource's MIME type.

### getFontMetrics()

Gets the font metrics for a given font file URI.
If the font is not yet loaded, it will be fetched asynchronously.
The returned metrics are in the font's design units coordinate space.
Missing or zero underline metrics use the defaults documented in {@link FontMetrics}.
```javascript
const metrics = await engine.editor.getFontMetrics('/extensions/ly.img.cesdk.fonts/fonts/Roboto/Roboto-Regular.ttf');
console.log(metrics.ascender, metrics.descender, metrics.unitsPerEm);
console.log(metrics.lineGap);
console.log(metrics.capHeight, metrics.xHeight);
console.log(metrics.underlineOffset, metrics.underlineSize, metrics.strikeoutOffset, metrics.strikeoutSize);
```

```typescript
getFontMetrics(fontFileUri: string,
    options?: AbortOptions): Promise<FontMetrics>
```

**Parameters:**
- `fontFileUri` - The URI of the font file to get metrics from.
- `options` - An `abortSignal` that stops the download of the font.

**Returns:** A promise resolving to the font metrics.

### getFontInfo()

Gets the names, weight, style, variation axes and OpenType features of a font file.
The call loads the font when it is not loaded yet. The result describes the default instance of a variable font,
and the call ignores a fragment that names axis values, such as `#wght=700`. Use the result to register an
uploaded font on a typeface asset source.
```javascript
const info = await engine.editor.getFontInfo('https://example.com/fonts/Inter-SemiBold.otf');
console.log(info.family, info.subFamily); // "Inter", "Semi Bold"
console.log(info.weight, info.fontWeight, info.style); // 600, "semiBold", "normal"
console.log(info.isVariable, info.variationAxes);
console.log(info.openTypeFeatures); // e.g. ['kern', 'ss01', 'tnum']
```

```typescript
getFontInfo(fontFileUri: string, options?: AbortOptions): Promise<FontInfo>
```

**Parameters:**
- `fontFileUri` - The URI of a TTF, OTF, WOFF or WOFF2 file.
- `options` - An `abortSignal` that stops the download of the font.

**Returns:** A promise resolving to the font info. It rejects with `EDITOR.FONT_LOAD_FAILED` when the file does not
load, and with `EDITOR.FONT_INFO_EXTRACT_FAILED` when the file is not a font.

### findAllTransientResources()

Get all transient resources that would be lost during export.
Useful for identifying resources that need relocation (e.g., to a CDN) before export,
as these resources are not included in the exported scene.

```typescript
findAllTransientResources(): TransientResource[]
```

**Returns:** The URLs and sizes of transient resources.

### findAllMediaURIs()

Get all media URIs referenced by blocks in the scene.
Returns URIs from image fills, video fills, and audio blocks, including their source sets.
Only returns valid media URIs (http://, https://, file://), excluding transient resources
like buffer URIs. Useful for determining which media files are referenced by a scene
(e.g., for cleanup operations, CDN management, or file system tracking).

```typescript
findAllMediaURIs(): string[]
```

**Returns:** The URLs of all media resources referenced in the scene, deduplicated.

### findAllResourceURIs()

Get the URIs of all resources that the scene references, fonts included.
Unlike {@link findAllMediaURIs}, this covers every block type and every URI scheme: images,
videos, audio, the font files of the typefaces that text blocks use, and the color profiles. Buffer and bundle URIs
are included, so filter by scheme where only remote files matter. Every listed URI can be moved
with {@link relocateResource}, for example to move a scene from a staging to a production
server. The fonts of the engine settings are not listed, because `relocateResource` does not
move them.

```typescript
findAllResourceURIs(): string[]
```

**Returns:** The URIs, deduplicated and sorted.

### getResourceData()

Provides the data of a resource at the given URL.

```typescript
getResourceData(uri: string,
    chunkSize: number,
    onData: (result: Uint8Array) => boolean): void
```

**Parameters:**
- `uri` - The URL of the resource.
- `chunkSize` - The size of the chunks in which the resource data is provided.
- `onData` - The callback function that is called with the resource data or an error if an error occurred.
The callback will be called as long as there is data left to provide and the callback returns `true`.

### relocateResource()

Changes the URL associated with a resource.
This function can be used change the URL of a resource that has been relocated (e.g., to a CDN).
Relocating the URL of a document color profile also repoints the profile. A
`setDocumentColorProfile` request for that URL that is still loading commits the new URL once
it loads.
With `rewriteHistory`, the undo and redo steps of every history also name the new URL, so an undo
no longer brings back the old one. The relocation adds no undo step, and uncommitted edits stay
uncommitted. Without it, each undo and redo step keeps the URL it recorded.

```typescript
relocateResource(currentUrl: string,
    relocatedUrl: string,
    options?: {
      rewriteHistory?: boolean;
    } | null): void
```

**Parameters:**
- `currentUrl` - The current URL of the resource.
- `relocatedUrl` - The new URL of the resource.
- `options` - `rewriteHistory` moves the recorded undo history to the new URL too. Defaults to `false`.

## Text

### getHyphenationLanguages()

Get the languages that text hyphenation has a dictionary for. A text block whose `text/hyphens` is `Auto`
hyphenates by the dictionary of its `text/languageTag`.

```typescript
getHyphenationLanguages(): string[]
```

**Returns:** The BCP 47 language tags, lowercase and sorted, such as `de` and `en-us`.

## Color Management

### findAllSpotColors()

Get all spot color names currently defined.

```typescript
findAllSpotColors(): string[]
```

**Returns:** The names of all defined spot colors.

### getSpotColorRGBA()

Queries the RGB representation set for a spot color.
If the value of the queried spot color has not been set yet, returns the default RGB representation (of magenta).
The alpha value is always 1.0.

```typescript
getSpotColorRGBA(name: string): RGBA
```

**Parameters:**
- `name` - The name of a spot color.

**Returns:** A result holding a float array of the four color components.

### getSpotColorCMYK()

Queries the CMYK representation set for a spot color.
If the value of the queried spot color has not been set yet, returns the default CMYK representation (of magenta).

```typescript
getSpotColorCMYK(name: string): CMYK
```

**Parameters:**
- `name` - The name of a spot color.

**Returns:** A result holding a float array of the four color components.

### setSpotColorRGB()

Sets the RGB representation of a spot color.
Use this function to both create a new spot color or update an existing spot color.

```typescript
setSpotColorRGB(name: string, r: number, g: number, b: number): void
```

**Parameters:**
- `name` - The name of a spot color.
- `r` - The red color component in the range of 0 to 1.
- `g` - The green color component in the range of 0 to 1.
- `b` - The blue color component in the range of 0 to 1.

### setSpotColorCMYK()

Sets the CMYK representation of a spot color.
Use this function to both create a new spot color or update an existing spot color.

```typescript
setSpotColorCMYK(name: string,
    c: number,
    m: number,
    y: number,
    k: number): void
```

**Parameters:**
- `name` - The name of a spot color.
- `c` - The cyan color component in the range of 0 to 1.
- `m` - The magenta color component in the range of 0 to 1.
- `y` - The yellow color component in the range of 0 to 1.
- `k` - The key color component in the range of 0 to 1.

### removeSpotColor()

Removes a spot color from the list of set spot colors.

```typescript
removeSpotColor(name: string): void
```

**Parameters:**
- `name` - The name of a spot color.

**Returns:** An empty result on success, an error otherwise.

### setSpotColorForCutoutType()

Set the spot color assign to a cutout type.
All cutout blocks of the given type will be immediately assigned that spot color.

```typescript
setSpotColorForCutoutType(type: CutoutType, color: string): void
```

**Parameters:**
- `type` - The cutout type.
- `color` - The spot color name to assign.

### getSpotColorForCutoutType()

Get the name of the spot color assigned to a cutout type.

```typescript
getSpotColorForCutoutType(type: CutoutType): string
```

**Parameters:**
- `type` - The cutout type.

**Returns:** The color spot name.

### setSoftProofEnabled()

Turn soft proofing of the live canvas on or off.
With proofing on, the artwork inside the visible page trims shows the colors of the output
profile of {@link getSoftProofColorSpace}. Exports, thumbnails, bleed and editor decorations
stay unproofed. The state is not saved with the scene, and undo does not change it. Creating
or loading a scene, or applying a template, turns proofing off and sets the color space to CMYK.
A {@link setActiveHistory} call that switches to another scene does the same
by the next update.
A change notifies the {@link onStateChanged} subscribers.
```javascript
engine.editor.setSoftProofColorSpace('CMYK');
engine.editor.setSoftProofEnabled(true);
```

```typescript
setSoftProofEnabled(enabled: boolean): void
```

**Parameters:**
- `enabled` - Whether to proof the live canvas. Defaults to false.

### isSoftProofEnabled()

Check whether soft proofing of the live canvas is on.

```typescript
isSoftProofEnabled(): boolean
```

**Returns:** True when the live canvas is proofed.

### setSoftProofColorSpace()

Set the color space that soft proofing simulates.
The proof uses the Output profile of that space, then its Default profile, then the fallback
profile. The fallback of Gray is a built-in gamma 2.2 gray profile, which no export uses.
Creating or loading a scene, or applying a template, sets the color space to CMYK.
A {@link setActiveHistory} call that switches to another scene does the same
by the next update.
A change notifies the {@link onStateChanged} subscribers.

```typescript
setSoftProofColorSpace(colorSpace: SoftProofColorSpace): void
```

**Parameters:**
- `colorSpace` - `'RGB'`, `'CMYK'` or `'Gray'`. Defaults to `'CMYK'`.

### getSoftProofColorSpace()

Get the color space that soft proofing simulates.

```typescript
getSoftProofColorSpace(): SoftProofColorSpace
```

**Returns:** `'RGB'`, `'CMYK'` or `'Gray'`.

### convertColorToColorSpace()

Converts a color to the given color space.
In Managed scenes, converting sRGB colors or RGB-only spot approximations to CMYK
uses the document or fallback CMYK profile.
While the required profile loads from a URI, this conversion throws `COLOR.PROFILE_NOT_LOADED`.
Await {@link loadColorProfiles} first. RGB-to-CMYK conversion uses a simple formula
if the profile only converts CMYK to RGB or cannot load.
A Gray color converts its tinted gray through the Default Gray profile in Managed scenes.
Without that profile, the gray has the sRGB curve. A conversion to Gray drops the alpha and sets the tint to 1.
Pure black sRGB keeps its alpha as the tint instead, as in a conversion to CMYK.
A Gray color converts to Gray unchanged, with its tint.
A conversion from Gray to CMYK gives black ink only, `k = (1 - gray) * tint`, and reads no profile.
While the Default Gray profile loads, a conversion of another color to Gray, or of a Gray color to sRGB, throws
`COLOR.PROFILE_NOT_LOADED`.
A conversion through RGB can lose gamut.

```typescript
convertColorToColorSpace(color: Color, colorSpace: 'sRGB'): RGBAColor
```

**Parameters:**
- `color` - The color to convert.
- `colorSpace` - The color space to convert to.

**Returns:** The converted color.

### loadCMYKProfile() *(deprecated)*

Loads the CMYK profile used for managed color conversion and preview.
The profile is a resource, and a resource takes several update cycles to arrive, so a
conversion that needs it can fail right after the engine starts. Await this once and every later
{@link convertColorToColorSpace} answers without handling `COLOR.PROFILE_NOT_LOADED`.
Loads the profile the document names, otherwise the one the `fallbackCMYKProfileUri` setting
names, which is the bundled default profile while that setting is unset. Call it again after
changing either, so the new profile is loaded before the next conversion.
```javascript
await engine.editor.loadColorProfiles();
const rgb = engine.editor.convertColorToColorSpace(cmyk, 'sRGB');
```

```typescript
loadCMYKProfile(options?: AbortOptions): Promise<void>
```

**Parameters:**
- `options` - An `abortSignal` that ends the wait. The download of the profile goes on, because the
document keeps its profile loaded for its color conversions.

**Returns:** A promise that resolves once the profile is loaded, and rejects with
`COLOR.PROFILE_MISSING` when it cannot be read.

## Viewport

### setSafeAreaInsets()

Set global safe area insets for UI overlays.
Safe area insets define UI-safe regions by specifying padding from screen edges.
These insets are automatically applied to all camera operations (zoom, pan, clamping)
to ensure important content remains visible when UI elements overlap the viewport edges.
Set to zero to disable (default state).

```typescript
setSafeAreaInsets(insets: {
    left?: number;
    top?: number;
    right?: number;
    bottom?: number;
  }): void
```

**Parameters:**
- `insets` - The inset values in CSS pixels (device-independent)

### getSafeAreaInsets()

Get the current global safe area insets configuration.

```typescript
getSafeAreaInsets(): {
    left: number;
    top: number;
    right: number;
    bottom: number;
  }
```

**Returns:** The current inset values in CSS pixels (device-independent)

---

For complete type definitions, see the [CE.SDK TypeScript API Reference](https://img.ly/docs/cesdk/engine/api/).