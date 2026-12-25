# BlockAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BlockAPI`

Creates, changes and reads the blocks of a scene. A later linked block has no layout until the text flows into it, such as while a font loads. Until then, a text call that changes the text or its style on that block fails with `BLOCK.TEXT_NOT_LAID_OUT`, for example `replaceText` or `setTextFontSize`. Call it again after an update, when the fonts have loaded. The same calls on the first linked block or on a text block with no links do not fail this way. A style read without a range, such as `getTextFontSizes`, does not fail and returns the style of the whole text.

```swift
final class BlockAPI
```

## Members

### addComponentProperty(_:name:target:property:)

```swift
func addComponentProperty(_ component: DesignBlockID, name: String, target: DesignBlockID, property: String) throws
```

Publishes a property of a block inside a main component under a name that instances can set. `component`

### addImageFileURIToSourceSet(_:property:uri:isolation:)

```swift
func addImageFileURIToSourceSet(_ id: DesignBlockID, property: String, uri: URL, isolation _: isolated (any Actor)? = #isolation) async throws
```

Add a source to the `sourceSet` property of the given block. If there already exists in source set an image with the same width, that existing image will be replaced. If the source set is or gets empty, the crop and content fill mode of the associated block will be set to the default values. Note: This fetches the resource from the given URI to obtain the image dimensions. It is recommended to use setSourceSet if the dimension is known. `id`

### addScreenAnchor(_:x:y:offsetX:offsetY:)

```swift
func addScreenAnchor(_ id: DesignBlockID, x: Float, y: Float, offsetX: Float = 0, offsetY: Float = 0) throws -> ScreenAnchor
```

Track a point of a block on screen, for a control that the app draws over the canvas. `id`

### addToCombination(_:blocks:)

```swift
func addToCombination(_ id: DesignBlockID, blocks: [DesignBlockID]) throws -> [DesignBlockID]
```

Adds blocks and parts to a combination as its topmost parts, in their order on the page. Each block becomes a part as with `combine` with [`editable`](../combineoptions/editable.md), and keeps its place on the canvas. A combination among the blocks becomes a nested part. The combination keeps its look and its size modes, and a frame that fits its outline fits the new one. The blocks are destroyed. A block with children cannot join, because its children would go with it. A part of any combination moves here, also from or to another level of the same one. It keeps its id and its place on the canvas, and its placement keyframes move with it. A combination that loses its last part goes. For the…

### addVideoFileURIToSourceSet(_:property:uri:isolation:)

```swift
func addVideoFileURIToSourceSet(_ id: DesignBlockID, property: String, uri: URL, isolation _: isolated (any Actor)? = #isolation) async throws
```

Add a source to the `sourceSet` property of the given block. If there already exists in source set a video with the same width, that existing video will be replaced. If the source set is or gets empty, the crop and content fill mode of the associated block will be set to the default values. Note: This fetches the resource from the given URI to obtain the video dimensions. It is recommended to use setSourceSet if the dimension is known. `id`

### adjustCropToFillFrame(_:minScaleRatio:)-6s90l

```swift
func adjustCropToFillFrame(_ ids: [DesignBlockID], minScaleRatio: Float) throws
```

Adjust the crop position/scale to at least fill the crop frame. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. On a page with a bleed, the content also covers the bleed, and the ratio includes the bleed. This needs the setting `page/imageFillCoversBleed`, which is on by default. Required scope: “layer/crop” `ids`

### adjustCropToFillFrame(_:minScaleRatio:)-715ht

```swift
func adjustCropToFillFrame(_ id: DesignBlockID, minScaleRatio: Float) throws
```

Adjust the crop position/scale to at least fill the crop frame. On a page with a bleed, the content also covers the bleed, and the ratio includes the bleed. This needs the setting `page/imageFillCoversBleed`, which is on by default. Required scope: “layer/crop” `id`

### adjustCropToFillFrame(_:options:)

```swift
func adjustCropToFillFrame(_ id: DesignBlockID, options: AdjustCropToFillFrameOptions) throws
```

Adjust the crop position/scale to at least fill the crop frame, with options. With `keepScale`, the image only moves, as little as it takes to cover the frame. An image smaller than its frame keeps its size and stays inside the frame, so a gap remains. With `keepScale` in crop mode, an animated crop is adjusted at the playhead. Required scope: “layer/crop” `id`

### alignHorizontally(_:alignment:)

```swift
func alignHorizontally(_ ids: [DesignBlockID], alignment: HorizontalBlockAlignment) throws
```

Align multiple blocks horizontally within their bounding box or a single block to its parent. On a page with page slices, a single block aligns to the page slice that holds it. A block that crosses a fold or does not fit in its page slice aligns to the whole page. A block with `spansPageSlices` set also aligns to the whole page. Required scope: “layer/move” `ids`

### alignVertically(_:alignment:)

```swift
func alignVertically(_ ids: [DesignBlockID], alignment: VerticalBlockAlignment) throws
```

Align multiple blocks vertically within their bounding box or a single block to its parent. On a page with page slices, a single block aligns to the page slice that holds it. A block that crosses a fold or does not fit in its page slice aligns to the whole page. A block with `spansPageSlices` set also aligns to the whole page. Required scope: “layer/move” `ids`

### appendBrushStroke(_:strokeID:)

```swift
func appendBrushStroke(_ id: DesignBlockID, strokeID: DesignBlockID) throws
```

Appends a brush stroke to the strokes of a brush fill. A brush stroke belongs to one fill at a time. Required scope: “fill/change” `id`

### appendChild(to:child:)

```swift
func appendChild(to parent: DesignBlockID, child: DesignBlockID) throws
```

Appends a new or existing child to a block’s children. A move fails when it would put a block with a matte inside its matte source, or on another page than its source. A camera can only be a child of its own scene, and it takes no children. A page slice takes no children, and it can only be a child of a page with a rect shape. A video scene takes no page slice. A page slice that a block load or `duplicate(_:attachToParent:)` returns holds the blocks that it was saved with. The next update moves them onto the page, into the new place of the page slice. A page slice that is larger across the axis than the page slices of its new page resizes them and the page. A smaller one takes their size. S…

### appendEffect(_:effectID:)

```swift
func appendEffect(_ id: DesignBlockID, effectID: DesignBlockID) throws
```

Inserts an effect at the end of the list of effects. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. The same effect can appear multiple times in the list and won’t be removed if appended again. Required scope: “appearance/effect” `id`

### appendMask(_:maskID:)

```swift
func appendMask(_ id: DesignBlockID, maskID: DesignBlockID) throws
```

Inserts a mask at the end of the masks of the given block. A mask can be used by more than one block. Required scope: “layer/clipping” `id`

### appendModifier(_:modifierID:)

```swift
func appendModifier(_ id: DesignBlockID, modifierID: DesignBlockID) throws
```

Appends a modifier to the modifiers of a shape. The same modifier can appear multiple times in the list. Required scope: “shape/change” on every block that uses the shape. `id`

### appendSubshape(_:subshapeID:)

```swift
func appendSubshape(_ id: DesignBlockID, subshapeID: DesignBlockID) throws
```

Appends a subshape to a compound shape. A shape has one owner, so the subshape is detached from its previous block or compound shape. Line shapes cannot be subshapes. The call fails when the shape tree would nest more than 128 shapes. Required scope: “shape/change” `id`

### appendTableColumns(_:columnCount:)

```swift
func appendTableColumns(_ table: DesignBlockID, columnCount: Int32) throws
```

Appends columns after the last column. New cells start empty and inherit their styles from the last column. `table`

### appendTableRows(_:rowCount:)

```swift
func appendTableRows(_ table: DesignBlockID, rowCount: Int32) throws
```

Appends rows after the last row. New cells start empty and inherit their styles from the last row. `table`

### appendTextAnimator(_:animatorID:)

```swift
func appendTextAnimator(_ id: DesignBlockID, animatorID: DesignBlockID) throws
```

Appends a text animator to the text animators of a block. A text animator belongs to one block at a time. Required scope: “appearance/animation” `id`

### awaitDrawn(_:isolation:)

```swift
func awaitDrawn(_ id: DesignBlockID, isolation _: isolated (any Actor)? = #isolation) async throws -> Bool
```

Waits until the canvas has drawn a block with all of its content. `id`

### BlockAPI.BrushInputPart

```swift
enum BrushInputPart
```

A part of [`exportBrushInputs(_:area:parts:size:dilate:feather:isolation:)`](./exportbrushinputs(_:area:parts:size:dilate:feather:isolation:).md).

### BrushInputPart.BlockAPI.BrushInputPart.composite

```swift
case composite
```

The block’s image with its Retouch and Paint strokes.

### BrushInputPart.BlockAPI.BrushInputPart.image

```swift
case image
```

The block’s image.

### BrushInputPart.BlockAPI.BrushInputPart.mask

```swift
case mask
```

The coverage of the area’s target as grey on black.

### BrushInputPart.BlockAPI.BrushInputPart.paint

```swift
case paint
```

The Paint-mode strokes of the area’s target on transparent.

### BlockAPI.Worker

> **Deprecated:** The export worker is an EngineActor. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
typealias Worker = Engine
```

### bringForward(_:)-1662k

```swift
func bringForward(_ ids: [DesignBlockID]) throws
```

Updates the sorting order of this block and all of its superjacent siblings so that each block has a Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The blocks keep their order in the editor. higher sorting order than the next superjacent sibling. If the block is parented to a track, it is first moved up in the hierarchy. Empty tracks and empty groups are passed by. `ids`

### bringForward(_:)-6wap

```swift
func bringForward(_ id: DesignBlockID) throws
```

Updates the sorting order of this block and all of its superjacent siblings so that the given block has a higher sorting order than the next superjacent sibling. If the block is parented to a track, it is first moved up in the hierarchy. Empty tracks and empty groups are passed by. With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it passes. `id`

### bringToFront(_:)-4u119

```swift
func bringToFront(_ ids: [DesignBlockID]) throws
```

Updates the sorting order of this block and all of its manually created siblings so that each block has Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The blocks keep their order in the editor. the highest sorting order. If the block is parented to a track, it is first moved up in the hierarchy. `ids`

### bringToFront(_:)-9nw2q

```swift
func bringToFront(_ id: DesignBlockID) throws
```

Updates the sorting order of this block and all of its manually created siblings so that the given block has the highest sorting order. If the block is parented to a track, it is first moved up in the hierarchy. With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it passes. `id`

### canRevertToOriginalRatio(_:)

```swift
func canRevertToOriginalRatio(_ id: DesignBlockID) throws -> Bool
```

Query whether the block can be reverted to the intrinsic aspect ratio of its image/video content. This backs the “Original” crop preset (`AssetTransformPreset.contentAspectRatio`). `id`

### canToggleBoldFont(_:in:)

```swift
func canToggleBoldFont(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> Bool
```

Returns whether the font weight of the given block can be toggled between bold and normal. `id`

### canToggleItalicFont(_:in:)

```swift
func canToggleItalicFont(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> Bool
```

Returns whether the font style of the given block can be toggled between italic and normal. `id`

### combine(_:booleanOperation:options:)

```swift
func combine(_ ids: [DesignBlockID], booleanOperation: BooleanOperation, options: CombineOptions = .init()) throws -> DesignBlockID
```

Perform a boolean operation on each blocks. All blocks must be combinable. See `isCombinable`. The parent, fill and sort order of the new block is that of the prioritized block. When the prioritized block has no fill, the new block has none. When performing a `Union` or `XOR`, the operation is performed pair-wise starting with the frontmost block. When performing a `Difference` or an `Intersection`, the operation is performed pair-wise starting with the bottommost block. The prioritized block is the block where the operation starts, and for `Merge` the frontmost block. `Merge` performs no boolean operation. The outline of each block stays a contour of its own, bottom first, and the new vect…

### combineAsVariants(_:)

```swift
func combineAsVariants(_ components: [DesignBlockID]) throws -> DesignBlockID
```

Moves main components into a new container as variants of one component. `components`

### convertSVGFillToBlocks(_:isolation:)

```swift
func convertSVGFillToBlocks(_ id: DesignBlockID, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Replaces a block whose image fill shows an SVG with editable blocks of that SVG, as `createFromSVG` makes them. The call loads the file of the fill first, so it also works for a block that the canvas has not drawn yet. The new block keeps the parent and the sort order of the block. It is scaled to fit the frame of the block in the `contain` fill mode, and to cover it in every other fill mode, centered, with the rotation and the flips of the block. It takes the name, the opacity, the blend mode, the visibility, the scopes, the time range and the in, loop and out animations of the block. The crop, the shape, the stroke, the effects, the blur and the drop shadow of the block are not kept. The…

### convertToComponent(_:)-5h17v

```swift
func convertToComponent(_ ids: [DesignBlockID]) throws
```

Makes every block of a list a main component, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### convertToComponent(_:)-7uufm

```swift
func convertToComponent(_ block: DesignBlockID) throws
```

Makes a block a main component, so that instances can follow it. `block`

### convertToShape(_:)

```swift
func convertToShape(_ id: DesignBlockID) throws -> DesignBlockID
```

Replaces a text block, or a graphic with a stroke, with vector path shapes. The letters of a text become their outlines, and a stroke becomes a shape of its own. A hidden fill gives no shape. Each shape keeps the position, the rotation, the flips and the frame of the block. Its frame grows only to cover a stroke beyond the frame. When both the fill and the stroke show, and they differ, the result is a group: the fill shape below the stroke shape. The group takes the opacity, the blend mode and a uniform blur in the `Block` mode, so they apply to both shapes at once. The fill shape takes the drop shadow, because a group has none, and any other blur, which blurs only the fill. So the part of…

### create(_:)-3op61

```swift
func create(_ type: DesignBlockType) throws -> DesignBlockID
```

Create a new block. `type`

### create(_:)-rs0o

> **Deprecated:** 
  Use 'create(_ type: DesignBlockType)' instead.
  

```swift
func create(_ type: String) throws -> DesignBlockID
```

Create a new block, fails if type is unknown. `type`

### createAnimation(_:)

```swift
func createAnimation(_ type: AnimationType) throws -> DesignBlockID
```

Creates a new animation, fails if type is unknown. `type`

### createAudioFromVideo(_:trackIndex:options:)

```swift
func createAudioFromVideo(_ id: DesignBlockID, trackIndex: Int, options: AudioFromVideoOptions = .init()) throws -> DesignBlockID
```

Create a new audio block by extracting a specific audio track from a video fill block. `id`

### createAudiosFromVideo(_:options:)

```swift
func createAudiosFromVideo(_ id: DesignBlockID, options: AudioFromVideoOptions = .init()) throws -> [DesignBlockID]
```

Create multiple audio blocks by extracting all audio tracks from a video fill block. `id`

### createBlur(_:)-3h0uz

```swift
func createBlur(_ type: BlurType) throws -> DesignBlockID
```

Create a new blur. `type`

### createBlur(_:)-95cd1

> **Deprecated:** 
  Use 'createBlur(_ type: BlurType)' instead.
  

```swift
func createBlur(_ type: String) throws -> DesignBlockID
```

Create a new blur, fails if type is unknown. `type`

### createBlur(type:)

> **Deprecated:** Use 'createBlur(_:)' instead. Renamed to `createBlur(_:)`.

```swift
func createBlur(type: String) throws -> DesignBlockID
```

Create a new blur, fails if type is unknown. `type`

### createBrushStroke()

```swift
func createBrushStroke() throws -> DesignBlockID
```

Create a new brush stroke. Set its points with [`setBrushStrokePoints(_:points:)`](./setbrushstrokepoints(_:points:).md) and add it to a brush fill with [`appendBrushStroke(_:strokeID:)`](./appendbrushstroke(_:strokeid:).md) or [`insertBrushStroke(_:strokeID:index:)`](./insertbrushstroke(_:strokeid:index:).md). The created brush stroke’s handle.

### createCaptionsFromURI(_:isolation:)

```swift
func createCaptionsFromURI(_ uri: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> [DesignBlockID]
```

Creates new caption blocks from the given file. `uri`

### createCutoutFromBlocks(ids:vectorizeDistanceThreshold:simplifyDistanceThreshold:useExistingShapeInformation:renderRatio:)

```swift
func createCutoutFromBlocks(ids: [DesignBlockID], vectorizeDistanceThreshold: Float = 2, simplifyDistanceThreshold: Float = 4, useExistingShapeInformation: Bool = true, renderRatio: Float = 1) throws -> DesignBlockID
```

Creates a cutout whose path will be the contour of the given blocks. The cutout path for each element is derived from one two ways: `ids`

### createCutoutFromOperation(containing:cutoutOperation:)

```swift
func createCutoutFromOperation(containing blocks: [DesignBlockID], cutoutOperation: CutoutOperation) throws -> DesignBlockID
```

Perform a boolean operation on the given Cutout blocks. The cutout offset of the new block is 0. The cutout type of the new block is that of the first block. When performing a `.difference` operation, the first block is the block subtracted from. `blocks`

### createCutoutFromPath(_:)

```swift
func createCutoutFromPath(_ path: String) throws -> DesignBlockID
```

Create a Cutout block. `path`

### createEffect(_:)-5h8jo

```swift
func createEffect(_ type: EffectType) throws -> DesignBlockID
```

Create a new effect. `type`

### createEffect(_:)-t3kv

> **Deprecated:** 
  Use 'createEffect(_ type: EffectType)' instead.
  

```swift
func createEffect(_ type: String) throws -> DesignBlockID
```

Create a new effect, fails if type is unknown. `type`

### createEffect(type:)

> **Deprecated:** Use 'createEffect(_:)' instead. Renamed to `createEffect(_:)`.

```swift
func createEffect(type: String) throws -> DesignBlockID
```

Create a new effect, fails if type is unknown. `type`

### createFill(_:)-2c6cb

```swift
func createFill(_ type: FillType) throws -> DesignBlockID
```

Create a new fill. `type`

### createFill(_:)-72izr

> **Deprecated:** 
  Use 'createFill(_ type: FillType)' instead.
  

```swift
func createFill(_ type: String) throws -> DesignBlockID
```

Create a new fill, fails if type is unknown. `type`

### createFromSVG(_:)

```swift
func createFromSVG(_ svg: String) throws -> DesignBlockID
```

Create editable graphic blocks from SVG markup, such as the SVG code that Adobe Illustrator copies. Each shape of the SVG becomes a graphic block with a vector path shape, its fill color or gradient, and its stroke. Each text in one color on a straight line becomes a text block in its font family. More than one block goes into a group. Embedded images, filters, masks, patterns and other text have no block of their own. Each such part becomes a graphic block with an image fill of only that part. `svg`

### createInstance(_:)

```swift
func createInstance(_ component: DesignBlockID) throws -> DesignBlockID
```

Creates an instance of a main component. Attach it with `appendChild`. An instance follows every property that it does not override. It does not follow the parts of a combination, nor the size of an axis that fits them. Its children cannot be added, reordered or destroyed. Hide a child with `setVisible`. `component`

### createMask()

```swift
func createMask() throws -> DesignBlockID
```

Create a new mask. A mask cuts its block down to the area of the mask’s shape. Give the mask a shape with [`setShape(_:shape:)`](./setshape(_:shape:).md); a mask without a shape or `mask/imageFileURI` has no effect. The shape is evaluated in the frame of the block that the mask is attached to. The mask properties are `mask/mode`, `mask/opacity`, `mask/feather`, `mask/expansion` and `mask/inverted`. The created mask’s handle.

### createModifier(_:)

```swift
func createModifier(_ type: ModifierType) throws -> DesignBlockID
```

Create a new shape modifier. A modifier changes the path of a shape, or draws the shape several times. `type`

### createShape(_:)-7vl24

> **Deprecated:** 
  Use 'createShape(_ type: ShapeType)' instead.
  

```swift
func createShape(_ type: String) throws -> DesignBlockID
```

Create a new shape, fails if type is unknown. `type`

### createShape(_:)-9oxx4

```swift
func createShape(_ type: ShapeType) throws -> DesignBlockID
```

Create a new shape. `type`

### createTextAnimator()

```swift
func createTextAnimator() throws -> DesignBlockID
```

Create a new text animator. A text animator changes the glyphs of a text block that its range selector covers: their position, scale, rotation, skew, opacity, colors, stroke width, tracking and blur. Every property of a text animator can have keyframes. The created text animator’s handle.

### createTransition(_:)

```swift
func createTransition(_ type: TransitionType) throws -> DesignBlockID
```

Creates a new transition, fails if type is unknown. Its `transition/overlap` value is initialized from the current `clip/defaultTransitionOverlapEnabled` editor setting, and its `transition/maxDurationRatio` from `clip/defaultTransitionMaxDurationRatio`. `type`

### deleteTableColumns(_:startColumnIndex:columnCount:)

```swift
func deleteTableColumns(_ table: DesignBlockID, startColumnIndex: Int32, columnCount: Int32) throws
```

Deletes consecutive columns starting at the given zero-based index. `table`

### deleteTableRows(_:startRowIndex:rowCount:)

```swift
func deleteTableRows(_ table: DesignBlockID, startRowIndex: Int32, rowCount: Int32) throws
```

Deletes consecutive rows starting at the given zero-based index. `table`

### destroy(_:)-3nltp

```swift
func destroy(_ id: DesignBlockID) throws
```

Destroys a block. A page slice destroys the blocks that it owns on its page, without a check of their scopes, as a page destroys its children. The last page slice of a page keeps them. Destroying a page slice that is not the last one runs an internal update. A child of a component instance, its shape, or a part of its compound shape, cannot be destroyed (`BLOCK.INSTANCE_STRUCTURE_LOCKED`). Destroying the scene removes each custom shader program that no remaining block uses. Required scope: “lifecycle/destroy”, except for an attached page slice. With API scope enforcement enabled, an attached page slice uses its spread’s `spread/pageCount` permission. Its own `lifecycle/destroy` flag does no…

### destroy(_:)-xj8l

```swift
func destroy(_ ids: [DesignBlockID]) throws
```

Destroy every block of a list, all or nothing. Checks every block before the first change, so a block that fails destroys no block. A block that the list repeats is destroyed once. An empty list does nothing. A listed block that an earlier listed block destroys with itself, such as its child, needs no own destroy. Required scope: “lifecycle/destroy” `ids`

### detachInstance(_:)-2dog0

```swift
func detachInstance(_ ids: [DesignBlockID]) throws
```

Turns every instance of a list into plain blocks, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### detachInstance(_:)-8he8l

```swift
func detachInstance(_ instance: DesignBlockID) throws
```

Turns an instance into plain blocks that no longer follow the main component. `instance`

### distributeHorizontally(_:)

```swift
func distributeHorizontally(_ ids: [DesignBlockID]) throws
```

Distribute multiple blocks horizontally within their bounding box so that the space between them is even. Required scope: “layer/move” `ids`

### distributeVertically(_:)

```swift
func distributeVertically(_ ids: [DesignBlockID]) throws
```

Distribute multiple blocks vertically within their bounding box so that the space between them is even. Required scope: “layer/move” `ids`

### duplicate(_:attachToParent:)-5941i

```swift
func duplicate(_ ids: [DesignBlockID], attachToParent: Bool = true) throws -> [DesignBlockID]
```

Duplicate every block of a list, all or nothing. Checks every block before the first copy, so a block that fails copies no block. A block that the list repeats is copied once. An empty list copies nothing. A listed block and its listed child each get a copy. When the list holds a page slice on a page or a linked text block, the call runs one internal update. It runs before the first copy, also while `features/implicitUpdatesEnabled` is off. Required scope: “lifecycle/duplicate” `ids`

### duplicate(_:attachToParent:)-6xk4f

```swift
func duplicate(_ id: DesignBlockID, attachToParent: Bool = true) throws -> DesignBlockID
```

Duplicates a block including its children. Copies the current duration, even if initialization is pending on the original. The duplicate does not resume initialization. A scene cannot be duplicated, and the call throws for it. Required scope: “lifecycle/duplicate”, except for an attached page slice. If the block is parented to a track that is set always-on-bottom, the duplicate is inserted in the same track immediately after the block. Otherwise, the duplicate is moved up in the hierarchy. The duplicate of a page slice takes a copy of the blocks that the page slice owns on its page. The call runs an internal update for a page slice on a page or a linked text block, also while `features/impl…

### enterGroup(_:)

```swift
func enterGroup(_ id: DesignBlockID) throws
```

Changes selection from selected group to a block within that group. Nothing happens if `id` is not a group. Required scope: “editor/select” `id`

### exitGroup(_:)

```swift
func exitGroup(_ id: DesignBlockID) throws
```

Changes selection from a group’s selected block to that group. Nothing happens if the `id` is not part of a group. Required scope: “editor/select” `id`

### export(_:mimeType:options:onPreExport:uriResolver:onProgress:isolation:)-30x4y

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
func export(_ id: DesignBlockID, mimeType: MIMEType, options: ExportOptions = .init(), onPreExport: (@MainActor @Sendable (Engine) async throws -> Void)?, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> Blob
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### export(_:mimeType:options:onPreExport:uriResolver:onProgress:isolation:)-8vkmg

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
func export(_ ids: [DesignBlockID], mimeType: MIMEType, options: ExportOptions = .init(), onPreExport: (@MainActor @Sendable (Engine) async throws -> Void)?, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> AsyncThrowingStream<Blob, any Error>
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### export(_:mimeType:options:onPreExport:uriResolver:onProgress:onData:)

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
@MainActor func export(_ id: DesignBlockID, mimeType: MIMEType = .pdf, options: ExportOptions = .init(), onPreExport: @MainActor @Sendable (Engine) async throws -> Void, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, onData: @escaping @Sendable (Data) throws -> Void) async throws
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### export(_:mimeType:options:onPreExportWorker:uriResolver:onProgress:isolation:)-4uefb

```swift
func export(_ ids: [DesignBlockID], mimeType: MIMEType, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> AsyncThrowingStream<Blob, any Error>
```

Exports multiple design block elements as files of the given mime type. Performs an internal update to resolve the final layout for the blocks. `ids`

### export(_:mimeType:options:onPreExportWorker:uriResolver:onProgress:isolation:)-4wr4d

```swift
func export(_ id: DesignBlockID, mimeType: String, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> Blob
```

Exports a design block element as a file of the given mime type, including the types of registered image encoders ([`unstable_registerImageEncoder(_:encoder:)`](../editorapi/unstable_registerimageencoder(_:encoder:).md)). Performs an internal update to resolve the final layout for the blocks. `id`

### export(_:mimeType:options:onPreExportWorker:uriResolver:onProgress:isolation:)-7rar8

```swift
func export(_ ids: [DesignBlockID], mimeType: String, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> AsyncThrowingStream<Blob, any Error>
```

Exports multiple design block elements as files of the given mime type, including the types of registered image encoders ([`unstable_registerImageEncoder(_:encoder:)`](../editorapi/unstable_registerimageencoder(_:encoder:).md)). Performs an internal update to resolve the final layout for the blocks. `ids`

### export(_:mimeType:options:onPreExportWorker:uriResolver:onProgress:isolation:)-8yn7w

```swift
func export(_ id: DesignBlockID, mimeType: MIMEType, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> Blob
```

Exports a design block element as a file of the given mime type. The export of a page slice gives the part of its page inside the page slice, with the bleed of the page on all four sides. At a fold, that bleed shows the content of the page slice beside it. The export of a hidden page slice shows it and its content. Performs an internal update to resolve the final layout for the blocks. `id`

### export(_:mimeType:options:onPreExportWorker:uriResolver:onProgress:onData:)

```swift
@MainActor func export(_ id: DesignBlockID, mimeType: MIMEType = .pdf, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil, onData: @escaping @Sendable (Data) throws -> Void) async throws
```

Exports a design block as a PDF whose bytes are delivered incrementally in chunks instead of one final blob, so the document is never held in memory as a whole. Use this when the destination is not a plain file, for example when uploading the document while it is being encoded. To write to a file use the `export` overload that takes a URL. Performs an internal update to resolve the final layout for the blocks. `id`

### export(_:to:mimeType:options:onPreExport:uriResolver:onProgress:)

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
@MainActor func export(_ id: DesignBlockID, to url: URL, mimeType: MIMEType = .pdf, options: ExportOptions = .init(), onPreExport: @MainActor @Sendable (Engine) async throws -> Void, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil) async throws
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### export(_:to:mimeType:options:onPreExportWorker:uriResolver:onProgress:)

```swift
@MainActor func export(_ id: DesignBlockID, to url: URL, mimeType: MIMEType = .pdf, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, onProgress: (@MainActor @Sendable (Int, Int) -> Void)? = nil) async throws
```

Exports a design block as a PDF, writing its bytes into a file as they are produced instead of building the whole document in memory first. Prefer this over `export` for large multi-page documents such as photo books and magazines: peak memory is bounded by the working set of a single page rather than by the size of the finished document. Performs an internal update to resolve the final layout for the blocks. `id`

### exportAudio(_:mimeType:options:)-5xr9k

```swift
@MainActor func exportAudio(_ ids: [DesignBlockID], mimeType: MIMEType = .wav, options: AudioExportOptions = .init()) async throws -> AsyncThrowingStream<AudioExport, any Error>
```

Exports multiple design blocks as audio files of the given mime type. Audio files are exported sequentially, with progress events yielded for each audio. `ids`

### exportAudio(_:mimeType:options:)-7znli

```swift
@MainActor func exportAudio(_ id: DesignBlockID, mimeType: MIMEType = .wav, options: AudioExportOptions = .init()) async throws -> AsyncThrowingStream<AudioExport, any Error>
```

Exports a design block as an audio file of the given mime type. `id`

### exportAudioPublisher(_:mimeType:options:)-1um68

```swift
@MainActor func exportAudioPublisher(_ ids: [DesignBlockID], mimeType: MIMEType = .wav, options: AudioExportOptions = .init()) async throws -> AnyPublisher<AudioExport, any Error>
```

Exports multiple design blocks as audio files and returns a Combine publisher. Audio files are exported sequentially, with progress and finished events emitted for each audio. `ids`

### exportAudioPublisher(_:mimeType:options:)-418az

```swift
@MainActor func exportAudioPublisher(_ id: DesignBlockID, mimeType: MIMEType = .wav, options: AudioExportOptions = .init()) async throws -> AnyPublisher<AudioExport, any Error>
```

Exports a design block as an audio file and returns a Combine publisher. `id`

### exportBrushInputs(_:area:parts:size:dilate:feather:isolation:)

```swift
func exportBrushInputs(_ id: DesignBlockID, area: String = "Paint", parts: [BlockAPI.BrushInputPart], size: CGSize? = nil, dilate: Float = 0, feather: Float = 0, isolation _: isolated (any Actor)? = #isolation) async throws -> [BlockAPI.BrushInputPart : Data]
```

Exports what an image pipeline needs from a block, as PNG images in one pixel grid: the fill space of the block’s target of `area`. `paint` holds the Paint-mode strokes, `mask` the coverage as grey on black, `composite` the image with its Retouch and Paint strokes, `image` the image. `id`

### exportCaptions(_:mimeType:)

```swift
func exportCaptions(_ id: DesignBlockID, mimeType: CaptionMIMEType = .srt) throws -> String
```

Writes the captions of a caption track as a SubRip (SRT) or WebVTT file. Each cue starts and ends where its caption plays on the page, so the file fits a video export of the page. A hidden or empty caption, and the part of a caption after the end of the page, are left out. A hidden caption track still exports its cues. WebVTT keeps the word timings of each caption as inline timestamps. One caption track holds the captions of one language: read `caption/languageTag` to name the file. To keep the captions out of the video, call `setIncludedInExport(track, enabled: false)` before the video export. `id`

### exportPreview(_:isolation:)

```swift
func exportPreview(_ id: DesignBlockID, isolation _: isolated (any Actor)? = #isolation) async throws -> Blob
```

Exports a small image of a block to show in your app. A preview does not count as an export. `id`

### exportVideo(_:mimeType:options:onPreExport:uriResolver:isolation:)-12eg0

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
func exportVideo(_ ids: [DesignBlockID], mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExport: (@MainActor @Sendable (Engine) async throws -> Void)?, uriResolver: (@Sendable (String) async throws -> URL)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> AsyncThrowingStream<VideoExport, any Error>
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### exportVideo(_:mimeType:options:onPreExport:uriResolver:isolation:)-9w7zo

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
func exportVideo(_ id: DesignBlockID, mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExport: (@MainActor @Sendable (Engine) async throws -> Void)?, uriResolver: (@Sendable (String) async throws -> URL)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> AsyncThrowingStream<VideoExport, any Error>
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### exportVideo(_:mimeType:options:onPreExportWorker:uriResolver:isolation:)-47tuc

```swift
func exportVideo(_ ids: [DesignBlockID], mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> AsyncThrowingStream<VideoExport, any Error>
```

Exports multiple design blocks as video files of the given mime type. `ids`

### exportVideo(_:mimeType:options:onPreExportWorker:uriResolver:isolation:)-9iu7s

```swift
func exportVideo(_ id: DesignBlockID, mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> AsyncThrowingStream<VideoExport, any Error>
```

Exports a design block as a video file of the given mime type. `id`

### exportVideoPublisher(_:mimeType:options:onPreExport:uriResolver:)-9raux

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
@MainActor func exportVideoPublisher(_ ids: [DesignBlockID], mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExport: (@MainActor @Sendable (Engine) async throws -> Void)?, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> AnyPublisher<VideoExport, any Error>
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### exportVideoPublisher(_:mimeType:options:onPreExport:uriResolver:)-9s526

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
@MainActor func exportVideoPublisher(_ id: DesignBlockID, mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExport: (@MainActor @Sendable (Engine) async throws -> Void)?, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> AnyPublisher<VideoExport, any Error>
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### exportVideoPublisher(_:mimeType:options:onPreExportWorker:uriResolver:)-182xr

```swift
@MainActor func exportVideoPublisher(_ ids: [DesignBlockID], mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> AnyPublisher<VideoExport, any Error>
```

Exports multiple design blocks as video files of the given mime type. `ids`

### exportVideoPublisher(_:mimeType:options:onPreExportWorker:uriResolver:)-6d5ox

```swift
@MainActor func exportVideoPublisher(_ id: DesignBlockID, mimeType: MIMEType = .mp4, options: VideoExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> AnyPublisher<VideoExport, any Error>
```

Exports a design block as a video file of the given mime type. `id`

### exportWithColorMask(_:mimeType:maskColorR:maskColorG:maskColorB:options:onPreExport:uriResolver:)-1yiln

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
@MainActor func exportWithColorMask(_ ids: [DesignBlockID], mimeType: MIMEType, maskColorR: Float, maskColorG: Float, maskColorB: Float, options: ExportOptions = .init(), onPreExport: @MainActor @Sendable (Engine) async throws -> Void, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> AsyncThrowingStream<[Blob], any Error>
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### exportWithColorMask(_:mimeType:maskColorR:maskColorG:maskColorB:options:onPreExport:uriResolver:)-7fbiu

> **Deprecated:** onPreExport renders on the main thread. Use onPreExportWorker, which gets an isolated EngineActor.

```swift
@MainActor func exportWithColorMask(_ id: DesignBlockID, mimeType: MIMEType, maskColorR: Float, maskColorG: Float, maskColorB: Float, options: ExportOptions = .init(), onPreExport: @MainActor @Sendable (Engine) async throws -> Void, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> [Blob]
```

The form of this export whose `onPreExport` gets a worker [`Engine`](../engine.md) on the main actor, so the export renders on the main thread. A call without `onPreExport` takes the form without it, which exports off the main thread.

### exportWithColorMask(_:mimeType:maskColorR:maskColorG:maskColorB:options:onPreExportWorker:uriResolver:)-3fy7x

```swift
@MainActor func exportWithColorMask(_ ids: [DesignBlockID], mimeType: MIMEType, maskColorR: Float, maskColorG: Float, maskColorB: Float, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> AsyncThrowingStream<[Blob], any Error>
```

Exports multiple design block elements as files of the given mime type with color masks. Performs an internal update to resolve the final layout for the blocks. `ids`

### exportWithColorMask(_:mimeType:maskColorR:maskColorG:maskColorB:options:onPreExportWorker:uriResolver:)-6j9la

```swift
@MainActor func exportWithColorMask(_ id: DesignBlockID, mimeType: MIMEType, maskColorR: Float, maskColorG: Float, maskColorB: Float, options: ExportOptions = .init(), onPreExportWorker: (@Sendable (isolated EngineActor) async throws -> Void)? = nil, uriResolver: (@Sendable (String) async throws -> URL)? = nil) async throws -> [Blob]
```

Exports a design block element as a file of the given mime type. The export of a page slice gives the part of its page inside the page slice, with the bleed of the page on all four sides. At a fold, that bleed shows the content of the page slice beside it. The export of a hidden page slice shows it and its content. Performs an internal update to resolve the final layout for the blocks. `id`

### fillParent(_:)-7mjb1

```swift
func fillParent(_ id: DesignBlockID) throws
```

Resize and position a block to entirely fill its parent block. The crop values of the block, except for the flip and crop rotation, are reset if it can be cropped. If the size of the block’s fill is unknown, the content fill mode is changed from `Crop` to `Cover` to prevent invalid crop values. A block that follows a transform parent stops following it. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not allow the scope “layer/resize”. Required scope: “layer/move” `id`

### fillParent(_:)-9w550

```swift
func fillParent(_ ids: [DesignBlockID]) throws
```

Resize and position a block to entirely fill its parent block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The crop values of the block, except for the flip and crop rotation, are reset if it can be cropped. If the size of the block’s fill is unknown, the content fill mode is changed from `Crop` to `Cover` to prevent invalid crop values. A block that follows a transform parent stops following it. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Requir…

### find(byKind:)

```swift
func find(byKind kind: String) throws -> [DesignBlockID]
```

Finds all blocks with the given kind. `kind`

### find(byName:)

```swift
func find(byName name: String) -> [DesignBlockID]
```

Finds all blocks with the given name. `name`

### find(byType:)-1qrls

```swift
func find(byType type: EffectType) throws -> [DesignBlockID]
```

Finds all blocks with the given type. `type`

### find(byType:)-2cvmt

```swift
func find(byType type: DesignBlockType) throws -> [DesignBlockID]
```

Finds all blocks with the given type. For the stack type, the result holds the scene when the scene arranges its pages. Do not destroy that block: it is the scene. The stack type is deprecated: use the scene from `engine.scene.get()` instead. The `stack/axis`, `stack/spacing` and `stack/spacingInScreenspace` properties are deprecated: use `scene/autoLayout`, `scene/pageSpacing` and `scene/pageSpacingInScreenspace` on the scene instead. `type`

### find(byType:)-2wuaf

```swift
func find(byType type: ModifierType) throws -> [DesignBlockID]
```

Finds all modifier blocks with the given type. `type`

### find(byType:)-6e1l2

```swift
func find(byType type: FillType) throws -> [DesignBlockID]
```

Finds all blocks with the given type. `type`

### find(byType:)-6pnq

```swift
func find(byType type: TextAnimatorType) throws -> [DesignBlockID]
```

Finds all text animator blocks. `type`

### find(byType:)-8mdux

```swift
func find(byType type: MaskType) throws -> [DesignBlockID]
```

Finds all mask blocks. `type`

### find(byType:)-9nw9h

> **Deprecated:** 
  Use 'find(byType type: DesignBlock/Fill/Shape/Effect/BlurType)' instead.
  

```swift
func find(byType type: String) throws -> [DesignBlockID]
```

Finds all blocks with the given type. `type`

### find(byType:)-axpj

```swift
func find(byType type: ShapeType) throws -> [DesignBlockID]
```

Finds all blocks with the given type. `type`

### find(byType:)-w20y

```swift
func find(byType type: BlurType) throws -> [DesignBlockID]
```

Finds all blocks with the given type. `type`

### findAll()

```swift
func findAll() -> [DesignBlockID]
```

Return all blocks currently known to the engine. A list of block ids.

### findAllComponentProperties(_:)

```swift
func findAllComponentProperties(_ component: DesignBlockID) throws -> [String]
```

Gets the sorted names of the published properties of a main component. `component`

### findAllCustomShaderPrograms()

```swift
func findAllCustomShaderPrograms() throws -> [String]
```

Return registered program IDs in sorted order. The document-local program IDs.

### findAllInExclusionAreas()

```swift
func findAllInExclusionAreas() -> [DesignBlockID]
```

Returns all blocks that overlap an exclusion area on their page. A list of block ids that overlap an exclusion area, sorted ascending.

### findAllMetadata(_:)

```swift
func findAllMetadata(_ id: DesignBlockID) throws -> [String]
```

Query all metadata keys that exist on this block. `id`

### findAllPlaceholders()

```swift
func findAllPlaceholders() -> [DesignBlockID]
```

Return all placeholder blocks in the current scene. A list of block ids.

### findAllProperties(_:)

```swift
func findAllProperties(_ id: DesignBlockID) throws -> [String]
```

Get all available properties of a block. Each color property, such as `"fill/color/value"`, comes with the float property `"fill/color/value/alpha"`. It reads and writes the alpha of the color, from 0 to 1, and keeps the other components. A CMYK, spot or Gray color reads 1, and a write of another value fails with `BLOCK.COLOR_ALPHA_UNSUPPORTED`. On a text, a write of `"fill/solid/color/alpha"` sets the alpha of every run. `id`

### findAllReferencedVariables(_:)

```swift
func findAllReferencedVariables(_ id: DesignBlockID) throws -> [String]
```

Get the names of the text variables that a block reads. Doesn’t check the block’s children or its variable bindings. A text or caption block reads the name in each `{{ }}` token of its text and of the keyframes of its text: the content of the token without the whitespace around it. A token also reads a text variable whose name differs from its content only in an unneeded emoji variation selector. A page reads the names in its two title templates, which the engine evaluates. A title token or statement can hold an expression, such as `{{ default(name, "none") }}` or `{% if name %}`, and the title reads the names in it. A title token whose content is the name of a text variable reads that vari…

### findAllSelected()

```swift
func findAllSelected() -> [DesignBlockID]
```

Get all currently selected blocks. An array of block ids.

### findAllUnused()

```swift
func findAllUnused() -> [DesignBlockID]
```

Returns all blocks that are not attached to any scene. A list of block ids that are not attached to any scene.

### findAllVariableBindings(_:)

```swift
func findAllVariableBindings(_ id: DesignBlockID) throws -> [String]
```

Get the properties of a block that are bound to a variable. `id`

### findAllVariantProperties(_:)

```swift
func findAllVariantProperties(_ component: DesignBlockID) throws -> [String]
```

Gets the sorted names of the variant properties of a main component. `component`

### findBlocksAtScreenPoint(_:)

```swift
func findBlocksAtScreenPoint(_ point: CGPoint) throws -> [DesignBlockID]
```

Find the blocks under a point on the screen, as a click there would hit them. The screen space is the one of [`getScreenSpaceBoundingBox(containing:)`](./getscreenspaceboundingbox(containing:).md). Hidden and generated blocks are not hit. A transparent pixel or a bounding box hit sorts behind a conclusive hit. Fails if no scene exists. `point`

### findBlocksByColor(_:color:)

```swift
func findBlocksByColor(_ id: DesignBlockID, color: Color) throws -> [DesignBlockID]
```

Find the blocks in the subtree of a block that use a color. The search reads the same properties as [`getUsedColors(_:)`](./getusedcolors(_:).md) and compares colors the same way. `id`

### findBlocksWithProperty(_:property:)

```swift
func findBlocksWithProperty(_ ids: [DesignBlockID], property: String) throws -> [DesignBlockID]
```

Find the blocks of a list that a list call setting a property would take. Keeps each block that has the property and passes every check of that call: its scope, its variable binding and the checks of the setter of the property. A block that the list repeats is kept once. Scopes count only while the `debug/enforceScopesInAPIs` setting is on. For the alpha of a color property, such as `"fill/color/value/alpha"`, it keeps only the blocks whose color is sRGB. A CMYK, spot or Gray color takes only an alpha of 1. `ids`

### flattenCombination(_:)

```swift
func flattenCombination(_ id: DesignBlockID) throws
```

Replaces the compound shape of a combination with one vector path of its outline. The block keeps its id, name, look, frame, rotation, own keyframes and animations. The parts are destroyed. The outline keeps the shape that it has at the current time. So the keyframes of the compound shape, of its parts at every level and of their modifiers go. An axis in the Auto mode keeps its laid-out length in the Absolute mode. A block that is not attached to a scene, such as a copy from `duplicate` that is not attached, flattens too. Its outline is then drawn in the coordinate space of its compound shape. The call throws when the block is not a combination or its outline is empty. Nothing changes then.…

### flipCropHorizontal(_:)-113ft

```swift
func flipCropHorizontal(_ ids: [DesignBlockID]) throws
```

Adjusts the crop in order to flip the content along its own horizontal axis. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### flipCropHorizontal(_:)-7b9j5

```swift
func flipCropHorizontal(_ id: DesignBlockID) throws
```

Adjusts the crop in order to flip the content along its own horizontal axis. `id`

### flipCropVertical(_:)-5l165

```swift
func flipCropVertical(_ id: DesignBlockID) throws
```

Adjusts the crop in order to flip the content along its own vertical axis. `id`

### flipCropVertical(_:)-7n5g8

```swift
func flipCropVertical(_ ids: [DesignBlockID]) throws
```

Adjusts the crop in order to flip the content along its own vertical axis. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### forceLoadAVResource(_:isolation:)

```swift
func forceLoadAVResource(_ id: DesignBlockID, isolation _: isolated (any Actor)? = #isolation) async throws
```

Begins loading the required audio and video resource for the given video fill or audio block. If the resource had been loaded earlier and resulted in an error, it will be reloaded. A `buffer://` source loads like a file. The call finishes once the engine can read the video, audio or Lottie in the buffer, with the images that a Lottie references. It fails when the buffer holds no file that it can read. A missing or empty buffer, or raw audio samples on an audio block, finish at once. `id`

### forceLoadResources(_:isolation:)

```swift
func forceLoadResources(_ ids: [DesignBlockID], isolation _: isolated (any Actor)? = #isolation) async throws
```

Begins loading the resources of each blocks and their children. If the resource had been loaded earlier and resulted in an error, it will be reloaded. This function is useful for preloading resources before they are needed. A page slice also loads the resources of the blocks that it owns on its page. The call runs no update, so a block that no update has placed on the page slice yet is left out. Warning: For elements with a source set, all elements in the source set will be loaded. `ids`

### generateAudioThumbnailSequence(_:samplesPerChunk:timeRange:numberOfSamples:numberOfChannels:)

```swift
func generateAudioThumbnailSequence(_ id: DesignBlockID, samplesPerChunk: Int, timeRange: ClosedRange<Double>, numberOfSamples: Int, numberOfChannels: Int) -> AsyncThrowingStream<AudioThumbnail, any Error>
```

Generate a thumbnail sequence for the given audio block or video fill. A thumbnail in this case is a chunk of samples in the range of 0 to 1. In case stereo data is requested, the samples are interleaved, starting with the left channel. `id`

### generateVideoThumbnailSequence(_:thumbnailHeight:timeRange:numberOfFrames:)

```swift
func generateVideoThumbnailSequence(_ id: DesignBlockID, thumbnailHeight: Int, timeRange: ClosedRange<Double>, numberOfFrames: Int) -> AsyncThrowingStream<VideoThumbnail, any Error>
```

Generate a thumbnail sequence for the given video fill or design block. `id`

### getActiveSubshape(_:)

```swift
func getActiveSubshape(_ id: DesignBlockID) throws -> DesignBlockID?
```

Gets the subshape of a block’s compound shape that the transform handles edit. `id`

### getAnimatedProperties(_:)

```swift
func getAnimatedProperties(_ id: DesignBlockID) throws -> [String]
```

Get the properties of a block that have keyframes. `id`

### getAnimatedValue(_:property:time:)

```swift
func getAnimatedValue(_ id: DesignBlockID, property: String, time: Float) throws -> KeyframeValue
```

Get the value that the keyframes give a block property at a time. A relative track adds the static value. A property without keyframes gives its static value. A `position/x` or `position/y` track overrides that axis of a `position` track. Without its own track, `position/x` gives the x of the `position` track. An angle is in the angle unit of the scene. Animation presets and the turn along a motion path are not included. A `rotation` track also moves a block without an anchor, so that it turns around its frame centre. That move is not included either. `id`

### getAudioInfoFromVideo(_:)

```swift
func getAudioInfoFromVideo(_ id: DesignBlockID) throws -> [AudioTrackInfo]
```

Get information about all audio tracks from a video fill block. `id`

### getAudioTrackCountFromVideo(_:)

```swift
func getAudioTrackCountFromVideo(_ id: DesignBlockID) throws -> Int
```

Get the number of available audio tracks in a video fill block. `id`

### getAVResourceTotalDuration(_:)

```swift
func getAVResourceTotalDuration(_ id: DesignBlockID) throws -> Double
```

Get the duration in seconds of the video or audio resource that is attached to the given block. `id`

### getBackgroundColor(_:)

> **Deprecated:** Use 'getColor(_:property:) -> Color' with the property 'backgroundColor/color' instead.

```swift
func getBackgroundColor(_ id: DesignBlockID) throws -> RGBA
```

Get the background color of the given design block. `id`

### getBindableVariableType(_:property:)

```swift
func getBindableVariableType(_ id: DesignBlockID, property: String) throws -> VariableType?
```

Get the type of the variables that [`setVariableBinding(_:property:key:)`](./setvariablebinding(_:property:key:).md) binds to a property of a block. Color variables bind to color properties and number variables to float properties. Image variables bind only to `"fill/image/imageFileURI"`, `"fill/image/previewFileURI"` and `"fill/video/fileURI"`. Typeface variables bind only to `"text/typeface"` and `"caption/typeface"`. String variables bind to no property. The alpha of a color property, such as `"fill/color/value/alpha"`, is a float property, so it reports number variables. `id`

### getBlendMode(_:)

```swift
func getBlendMode(_ id: DesignBlockID) throws -> BlendMode
```

Get the blend mode of the given design block. `id`

### getBlockPointAtScreenPoint(_:x:y:)

```swift
func getBlockPointAtScreenPoint(_ id: DesignBlockID, x: Float, y: Float) throws -> CGPoint
```

Maps a point on the screen into the local design units of a block, as the editor draws the block. Pass the result to [`getFillImagePoint(_:point:)`](./getfillimagepoint(_:point:).md), for example from a touch event. The screen space is the one of [`findBlocksAtScreenPoint(_:)`](./findblocksatscreenpoint(_:).md). `id`

### getBlur(_:)

```swift
func getBlur(_ id: DesignBlockID) throws -> DesignBlockID?
```

Get the ‘blur’ block of the given design block. For example, a graphic has no blur right after `create(.graphic)`, although `isBlurEnabled(_:)` returns true. `id`

### getBool(_:property:)

```swift
func getBool(_ id: DesignBlockID, property: String) throws -> Bool
```

Get the value of a bool property of the given design block. `id`

### getBrushReplayDuration(_:)

```swift
func getBrushReplayDuration(_ id: DesignBlockID) throws -> Double
```

Get how long a replay of a brush fill takes, in seconds of playback time. The strokes show one after the other, each at its `brush_stroke/startTime` or when the stroke before it ends, if that is later. The pauses between points, and the pause before a stroke with `Recorded` timing, count at most `fill/brush/replay/maxPause`. The result is divided by `fill/brush/replay/speed`. `id`

### getBrushStrokePoints(_:)

```swift
func getBrushStrokePoints(_ id: DesignBlockID) throws -> [BrushPoint]
```

Get the points of a brush stroke, in the content space of its fill. `id`

### getBrushStrokes(_:)

```swift
func getBrushStrokes(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Get the brush strokes of a brush fill, in the order they are drawn. `id`

### getBrushTarget(_:area:effect:create:)

```swift
func getBrushTarget(_ id: DesignBlockID, area: String, effect: String = "", create: Bool = false) throws -> DesignBlockID?
```

Get the brush fill that holds the strokes of a brush area of a block. `"Paint"` and `"Retouch"` strokes belong to the block. A brush fill block paints into its own fill. `"Mask"` strokes are in the brush block that is the block’s matte. On a page they belong to the page and erase its fill, not its children. `"Adjust"` strokes are the mask of one effect of the block. `id`

### getChildren(_:)

```swift
func getChildren(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Get all children of the given block. Children are sorted in their rendering order: Last child is rendered in front of other children. For a scene that arranges its pages, the list leaves out the camera. `id`

### getColor(_:property:)

```swift
func getColor(_ id: DesignBlockID, property: String) throws -> Color
```

Get the value of a color property of the given design block. `id`

### getColumnCount(_:)

```swift
func getColumnCount(_ table: DesignBlockID) throws -> Int
```

Returns the number of column tracks. `table`

### getComponentProperty(_:name:)

```swift
func getComponentProperty(_ instance: DesignBlockID, name: String) throws -> String
```

Gets a published property of an instance as text. `instance`

### getContentFillHorizontalAlignment(_:)

```swift
func getContentFillHorizontalAlignment(_ id: DesignBlockID) throws -> HorizontalContentFillAlignment
```

Query a block’s horizontal content fill alignment. `id`

### getContentFillMode(_:)

```swift
func getContentFillMode(_ id: DesignBlockID) throws -> ContentFillMode
```

Query a block’s content fill mode. `id`

### getContentFillVerticalAlignment(_:)

```swift
func getContentFillVerticalAlignment(_ id: DesignBlockID) throws -> VerticalContentFillAlignment
```

Query a block’s vertical content fill alignment. `id`

### getCornerPin(_:)

```swift
func getCornerPin(_ id: DesignBlockID) throws -> [Float]
```

Get the quad that a block’s frame corners are pinned onto. `id`

### getCropRotation(_:)

```swift
func getCropRotation(_ id: DesignBlockID) throws -> Float
```

Get the crop rotation of the given design block. `id`

### getCropScaleRatio(_:)

```swift
func getCropScaleRatio(_ id: DesignBlockID) throws -> Float
```

Get the crop scale ratio of the given design block. On a page with a bleed, a ratio of 1 means that the content covers the page and its bleed. This needs the setting `page/imageFillCoversBleed`, which is on by default. `id`

### getCropScaleX(_:)

```swift
func getCropScaleX(_ id: DesignBlockID) throws -> Float
```

Get the crop scale on the x axis of the given design block. `id`

### getCropScaleY(_:)

```swift
func getCropScaleY(_ id: DesignBlockID) throws -> Float
```

Get the crop scale on the x axis of the given design block. `id`

### getCropTranslationX(_:)

```swift
func getCropTranslationX(_ id: DesignBlockID) throws -> Float
```

Get the crop translation on the x axis of the given design block. `id`

### getCropTranslationY(_:)

```swift
func getCropTranslationY(_ id: DesignBlockID) throws -> Float
```

Get the crop translation on the y axis of the given design block. `id`

### getCustomShaderInputs(_:)

```swift
func getCustomShaderInputs(_ block: DesignBlockID) throws -> [CustomShaderInputBinding]
```

Return the named inputs of a custom_shader effect or a custom-shader transition. `block`

### getCustomShaderProgram(_:)

```swift
func getCustomShaderProgram(_ id: String) throws -> CustomShaderProgramDefinition
```

Return a copy of a registered program definition. An unknown ID causes an error. `id`

### getCustomShaderProgramId(_:)

```swift
func getCustomShaderProgramId(_ block: DesignBlockID) throws -> String
```

Return the program ID of a custom_shader effect or a custom-shader transition, or an empty string when it has no assignment. `block`

### getDominantColors(_:options:isolation:)

```swift
func getDominantColors(_ id: DesignBlockID, options: DominantColorsOptions = .init(), isolation _: isolated (any Actor)? = #isolation) async throws -> [DominantColor]
```

Extracts the dominant colors from the rendered appearance of a block. `id`

### getDouble(_:property:)

```swift
func getDouble(_ id: DesignBlockID, property: String) throws -> Double
```

Get the value of a double property of the given design block. `id`

### getDropShadowBlurRadiusX(_:)

```swift
func getDropShadowBlurRadiusX(_ id: DesignBlockID) throws -> Float
```

Get the drop shadow’s blur radius on the X axis of the given design block. `id`

### getDropShadowBlurRadiusY(_:)

```swift
func getDropShadowBlurRadiusY(_ id: DesignBlockID) throws -> Float
```

Get the drop shadow’s blur radius on the Y axis of the given design block. `id`

### getDropShadowClip(_:)

```swift
func getDropShadowClip(_ id: DesignBlockID) throws -> Bool
```

Get the drop shadow’s clipping of the given design block. `id`

### getDropShadowColor(_:)

```swift
func getDropShadowColor(_ id: DesignBlockID) throws -> Color
```

Get the drop shadow color of the given design block. `id`

### getDropShadowOffsetX(_:)

```swift
func getDropShadowOffsetX(_ id: DesignBlockID) throws -> Float
```

Get the drop shadow’s X offset of the given design block. `id`

### getDropShadowOffsetY(_:)

```swift
func getDropShadowOffsetY(_ id: DesignBlockID) throws -> Float
```

Get the drop shadow’s Y offset of the given design block. `id`

### getDuration(_:)

```swift
func getDuration(_ id: DesignBlockID) throws -> Double
```

Get the playback duration of the given block in seconds. The duration defines for how long the block is active in the scene during playback. For a scene, the length of its video: the durations of its pages without the pages hidden with [`setVisible(_:visible:)`](./setvisible(_:visible:)-867qb.md), less the overlap of each page transition. `id`

### getEffects(_:)

```swift
func getEffects(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Get a list of all effects attached to this block. `id`

### getEffectSource(effectID:)

```swift
func getEffectSource(effectID: DesignBlockID) throws -> DesignBlockID?
```

Get the block that an ‘effect’ block reads. `effectID`

### getEnum(_:property:)

```swift
func getEnum(_ id: DesignBlockID, property: String) throws -> String
```

Get the value of an enum property of the given design block. `id`

### getEnumValues(ofProperty:)

```swift
func getEnumValues(ofProperty enumProperty: String) throws -> [String]
```

Get all the possible values of an enum given an enum property. `enumProperty`

### getFill(_:)

```swift
func getFill(_ id: DesignBlockID) throws -> DesignBlockID?
```

Returns the block containing the fill properties of the given block. For example, a graphic has no fill right after `create(.graphic)`, although `isFillEnabled(_:)` returns true. On a later linked block, the call reads the fill of the first linked block. `id`

### getFillImagePoint(_:point:)

```swift
func getFillImagePoint(_ id: DesignBlockID, point: CGPoint) throws -> CGPoint
```

Maps a point of a block to its position on the image of the block’s image fill, through the crop. (0, 0) is the top left corner of the image and (1, 1) the bottom right corner. Multiply by the pixel size of the image to get the pixel, for example to send a tapped point to a segmentation service. `id`

### getFillOverprint(_:)

```swift
func getFillOverprint(_ id: DesignBlockID) throws -> Bool
```

Query whether the fill of the given design block is marked as overprint. `id`

### getFillSolidColor(_:)

```swift
func getFillSolidColor(_ id: DesignBlockID) throws -> RGBA
```

Get the fill color of the given design block. On a later linked block, the call reads the fill of the first linked block. `id`

### getFlipHorizontal(_:)

```swift
func getFlipHorizontal(_ id: DesignBlockID) throws -> Bool
```

Query a block’s horizontal flip state. `id`

### getFlipVertical(_:)

```swift
func getFlipVertical(_ id: DesignBlockID) throws -> Bool
```

Query a block’s vertical flip state. `id`

### getFloat(_:property:)

```swift
func getFloat(_ id: DesignBlockID, property: String) throws -> Float
```

Get the value of a float property of the given design block. The alpha of a color property, such as `"fill/color/value/alpha"`, reads the alpha of that color, or 1 for a CMYK, spot or Gray color. `id`

### getFontRequests(_:in:)

```swift
func getFontRequests(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [FontRequest]
```

Returns unique stored requests intersecting the text range. Legacy URI fonts have no request. `id`

### getFrameHeight(_:)

```swift
func getFrameHeight(_ id: DesignBlockID) throws -> Float
```

Get a block’s layout height. The layout height is only available after an internal update loop, which may not happen immediately. `id`

### getFrameWidth(_:)

```swift
func getFrameWidth(_ id: DesignBlockID) throws -> Float
```

Get a block’s layout width. The layout width is only available after an internal update loop, which may not happen immediately. `id`

### getFrameX(_:)

```swift
func getFrameX(_ id: DesignBlockID) throws -> Float
```

Get a block’s layout position on the x-axis. The layout position is only available after an internal update loop, which may not happen immediately. `id`

### getFrameY(_:)

```swift
func getFrameY(_ id: DesignBlockID) throws -> Float
```

Get a block’s layout position on the y-axis. The layout position is only available after an internal update loop, which may not happen immediately. `id`

### getGlobalBoundingBoxHeight(_:)

```swift
func getGlobalBoundingBoxHeight(_ id: DesignBlockID) throws -> Float
```

Get the height of the block’s axis-aligned bounding box in the scene’s global coordinate space. The scene’s global coordinate space has its origin at the top left. `id`

### getGlobalBoundingBoxWidth(_:)

```swift
func getGlobalBoundingBoxWidth(_ id: DesignBlockID) throws -> Float
```

Get the width of the block’s axis-aligned bounding box in the scene’s global coordinate space. The scene’s global coordinate space has its origin at the top left. `id`

### getGlobalBoundingBoxX(_:)

```swift
func getGlobalBoundingBoxX(_ id: DesignBlockID) throws -> Float
```

Get the x position of the block’s axis-aligned bounding box in the scene’s global coordinate space. The scene’s global coordinate space has its origin at the top left. `id`

### getGlobalBoundingBoxY(_:)

```swift
func getGlobalBoundingBoxY(_ id: DesignBlockID) throws -> Float
```

Get the y position of the block’s axis-aligned bounding box in the scene’s global coordinate space. The scene’s global coordinate space has its origin at the top left. `id`

### getGradientColorStops(_:property:)

```swift
func getGradientColorStops(_ id: DesignBlockID, property: String) throws -> [GradientColorStop]
```

Get the gradient color stops property of the given design block. `id`

### getHeight(_:)

```swift
func getHeight(_ id: DesignBlockID) throws -> Float
```

Query a block’s height. `id`

### getHeightMode(_:)

```swift
func getHeightMode(_ id: DesignBlockID) throws -> SizeMode
```

Query a block’s mode for its height. `id`

### getImageFillColorProfile(_:)

```swift
func getImageFillColorProfile(_ id: DesignBlockID) throws -> ImageColorProfile?
```

Reads the ICC profile of the fill’s image. `id`

### getInAnimation(_:)

```swift
func getInAnimation(_ id: DesignBlockID) throws -> DesignBlockID?
```

Get the “in” animation of the given block. `id`

### getInt(_:property:)

```swift
func getInt(_ id: DesignBlockID, property: String) throws -> Int
```

Get the value of an int property of the given design block. `id`

### getKeyframeMode(_:property:)

```swift
func getKeyframeMode(_ id: DesignBlockID, property: String) throws -> TrackMode
```

Get the mode of the keyframes of a block property. `id`

### getKeyframes(_:property:)

```swift
func getKeyframes(_ id: DesignBlockID, property: String) throws -> [Keyframe]
```

Get the keyframes of a block property, sorted by time. The times are on the clock of the block, as [`getKeyframeTimeBase(_:)`](./getkeyframetimebase(_:).md) returns it. [`getTimeOfKeyframe(_:keyframeTime:)`](./gettimeofkeyframe(_:keyframetime:).md) converts one to a playback time of the block. `id`

### getKeyframeTimeAt(_:time:)

```swift
func getKeyframeTimeAt(_ id: DesignBlockID, time: Float) throws -> Float
```

Get the keyframe time that a block shows at a time of its playback. On [`TimeBase.block`](../timebase/block.md) this is the time itself. On [`TimeBase.media`](../timebase/media.md) it is the time of the video that the block shows then, so it follows the trim, the speed and the looping of the video. `id`

### getKeyframeTimeBase(_:)

```swift
func getKeyframeTimeBase(_ id: DesignBlockID) throws -> TimeBase
```

Get the clock that the keyframes of a block run over. `id`

### getKind(_:)

```swift
func getKind(_ id: DesignBlockID) throws -> String
```

Get the kind of the given block, fails if the block is invalid. `id`

### getLinkedTextBlocks(_:)

```swift
func getLinkedTextBlocks(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Gets the linked text blocks of a block, in reading order. `id`

### getLoopAnimation(_:)

```swift
func getLoopAnimation(_ id: DesignBlockID) throws -> DesignBlockID?
```

Get the “loop” animation of the given block. `id`

### getMainComponent(_:)

```swift
func getMainComponent(_ instance: DesignBlockID) throws -> DesignBlockID
```

Gets the main component of an instance. `instance`

### getMasks(_:)

```swift
func getMasks(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Get the masks of a block, in the order in which they combine. `id`

### getMatte(_:)

```swift
func getMatte(_ id: DesignBlockID) throws -> BlockMatte?
```

Get the matte of a block. `id`

### getMetadata(_:key:)

```swift
func getMetadata(_ id: DesignBlockID, key: String) throws -> String
```

Get a metadata value of a block identified by a key. If the key does not exist, yet, this method will fail. `id`

### getModifiers(_:)

```swift
func getModifiers(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Get the modifiers of a shape, in the order they apply to its path. `id`

### getName(_:)

```swift
func getName(_ id: DesignBlockID) throws -> String
```

Get a block’s name. `id`

### getOpacity(_:)

```swift
func getOpacity(_ id: DesignBlockID) throws -> Float
```

Get the opacity of the given design block. `id`

### getOutAnimation(_:)

```swift
func getOutAnimation(_ id: DesignBlockID) throws -> DesignBlockID?
```

Get the “out” animation of the given block. `id`

### getOwningPageSlice(_:)

```swift
func getOwningPageSlice(_ id: DesignBlockID) throws -> DesignBlockID?
```

Returns the page slice that owns a block on its page. A page slice has no children, so the block is a child of the page, or of a group on the page. The page slice under the center of the block owns it. On a fold, the earlier page slice owns it. A block outside the page belongs to the nearest page slice. A block in a group belongs where its group does. `id`

### getPageSlices(_:)

```swift
func getPageSlices(_ page: DesignBlockID) throws -> [DesignBlockID]
```

Returns the page slices of a page, in reading order. The list holds hidden page slices too. It is the order of the page slices among the children of the page. `page`

### getParent(_:)

```swift
func getParent(_ id: DesignBlockID) throws -> DesignBlockID?
```

Query a block’s parent. `id`

### getPlaybackSpeed(_:)

```swift
func getPlaybackSpeed(_ id: DesignBlockID) throws -> Float
```

Get the playback speed multiplier for the given block. `id`

### getPlaybackTime(_:)

```swift
func getPlaybackTime(_ id: DesignBlockID) throws -> Double
```

Get the playback time of the given block. During an export, this returns the time of the playhead and not the time of the exported frame. `id`

### getPlayedDuration(_:)

```swift
func getPlayedDuration(_ id: DesignBlockID) throws -> Double
```

Get how long the given block plays on its page. `id`

### getPlayedTimeOffset(_:)

```swift
func getPlayedTimeOffset(_ id: DesignBlockID) throws -> Double
```

Get the time on the page at which the given block starts to play. `id`

### getPositionX(_:)

```swift
func getPositionX(_ id: DesignBlockID) throws -> Float
```

Query a block’s x position. The position is the block’s local origin: the top-left corner of its untransformed frame, in the coordinate space of its parent. Rotation turns the block, and a flip mirrors it, around the center of its frame. So for a rotated or flipped block, the position is not the visual left edge. Use `getGlobalBoundingBoxX(_:)` for the axis-aligned visual bounds. `id`

### getPositionXMode(_:)

```swift
func getPositionXMode(_ id: DesignBlockID) throws -> PositionMode
```

Query a block’s mode for its x position. On a page slice the mode is undefined, because the page sets its position. `id`

### getPositionY(_:)

```swift
func getPositionY(_ id: DesignBlockID) throws -> Float
```

Query a block’s y position. The position is the block’s local origin: the top-left corner of its untransformed frame, in the coordinate space of its parent. Rotation turns the block, and a flip mirrors it, around the center of its frame. So for a rotated or flipped block, the position is not the visual top edge. Use `getGlobalBoundingBoxY(_:)` for the axis-aligned visual bounds. `id`

### getPositionYMode(_:)

```swift
func getPositionYMode(_ id: DesignBlockID) throws -> PositionMode
```

Query a block’s mode for its y position. On a page slice the mode is undefined, because the page sets its position. `id`

### getRotation(_:)

```swift
func getRotation(_ id: DesignBlockID) throws -> Float
```

Query a block’s rotation in the scene’s angle unit (radians by default, see `SceneAPI.setAngleUnit`). `id`

### getRowCount(_:)

```swift
func getRowCount(_ table: DesignBlockID) throws -> Int
```

Returns the number of row tracks. `table`

### getScreenSpaceBoundingBox(containing:)

```swift
func getScreenSpaceBoundingBox(containing blocks: [DesignBlockID]) throws -> CGRect
```

Get the position and size of the axis-aligned bounding box for the given blocks in screen space. `blocks`

### getShape(_:)

```swift
func getShape(_ id: DesignBlockID) throws -> DesignBlockID?
```

Returns the block containing the shape properties of the given block. For example, a graphic has no shape right after `create(.graphic)`. `id`

### getSourceSet(_:property:)

```swift
func getSourceSet(_ id: DesignBlockID, property: String) throws -> [Source]
```

Returns the source set of the given block. `id`

### getState(_:)

```swift
func getState(_ id: DesignBlockID) throws -> BlockState
```

Get the current state of a block. `id`

### getString(_:property:)

```swift
func getString(_ id: DesignBlockID, property: String) throws -> String
```

Get the value of a string property of the given design block. `id`

### getStrokeColor(_:)

```swift
func getStrokeColor(_ id: DesignBlockID) throws -> Color
```

Get the stroke color of the given design block. `id`

### getStrokeCornerGeometry(_:)

```swift
func getStrokeCornerGeometry(_ id: DesignBlockID) throws -> StrokeCornerGeometry
```

Get the stroke corner geometry of the given design block. `id`

### getStrokeDashArray(_:)

```swift
func getStrokeDashArray(_ id: DesignBlockID) throws -> [Float]
```

Get the custom dash pattern of the given design block’s stroke. `id`

### getStrokeDashEndCap(_:)

```swift
func getStrokeDashEndCap(_ id: DesignBlockID) throws -> StrokeCap
```

Get the cap geometry at the trailing edge of each dash piece. `id`

### getStrokeDashOffset(_:)

```swift
func getStrokeDashOffset(_ id: DesignBlockID) throws -> Float
```

Get the dash offset of the given design block’s stroke. `id`

### getStrokeDashStartCap(_:)

```swift
func getStrokeDashStartCap(_ id: DesignBlockID) throws -> StrokeCap
```

Get the cap geometry at the leading edge of each dash piece. `id`

### getStrokeEndCap(_:)

```swift
func getStrokeEndCap(_ id: DesignBlockID) throws -> StrokeCap
```

Get the cap geometry at the end of an open stroked path. `id`

### getStrokeFill(_:)

```swift
func getStrokeFill(_ id: DesignBlockID) throws -> DesignBlockID?
```

Returns the fill block that paints the stroke of the given block. `id`

### getStrokeOverprint(_:)

```swift
func getStrokeOverprint(_ id: DesignBlockID) throws -> Bool
```

Query whether the stroke of the given design block is marked as overprint. `id`

### getStrokePosition(_:)

```swift
func getStrokePosition(_ id: DesignBlockID) throws -> StrokePosition
```

Get the stroke position of the given design block. `id`

### getStrokeStartCap(_:)

```swift
func getStrokeStartCap(_ id: DesignBlockID) throws -> StrokeCap
```

Get the cap geometry at the start of an open stroked path. `id`

### getStrokeStyle(_:)

```swift
func getStrokeStyle(_ id: DesignBlockID) throws -> StrokeStyle
```

Get the stroke style of the given design block. `id`

### getStrokeWidth(_:)

```swift
func getStrokeWidth(_ id: DesignBlockID) throws -> Float
```

Get the stroke width of the given design block. `id`

### getSubshapes(_:)

```swift
func getSubshapes(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Get the subshapes of a compound shape, in the order in which they combine. `id`

### getTableCell(_:rowIndex:columnIndex:)

```swift
func getTableCell(_ table: DesignBlockID, rowIndex: Int32, columnIndex: Int32) throws -> DesignBlockID
```

Returns the cell’s content block. A covered coordinate resolves to the merged cell’s anchor. `table`

### getTableCellColumnSpan(_:rowIndex:columnIndex:)

```swift
func getTableCellColumnSpan(_ table: DesignBlockID, rowIndex: Int32, columnIndex: Int32) throws -> Int
```

Returns the column span of the cell, including from a covered coordinate. `table`

### getTableCellRowSpan(_:rowIndex:columnIndex:)

```swift
func getTableCellRowSpan(_ table: DesignBlockID, rowIndex: Int32, columnIndex: Int32) throws -> Int
```

Returns the row span of the cell, including from a covered coordinate. `table`

### getTextAllowedTypefaces(_:)

```swift
func getTextAllowedTypefaces(_ id: DesignBlockID) throws -> [String]
```

Returns the typefaces that a font change may give the text block. Font pickers offer only these. `id`

### getTextAnimators(_:)

```swift
func getTextAnimators(_ id: DesignBlockID) throws -> [DesignBlockID]
```

Get the text animators of a block, in the order they apply. `id`

### getTextArtwork(_:)

```swift
func getTextArtwork(_ id: DesignBlockID) throws -> TextArtwork?
```

Gets the graphics and text baselines set on a text block, or `nil` if no artwork is set. `id`

### getTextAsHTML(_:in:)

```swift
func getTextAsHTML(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> String
```

Returns a range of a text block as HTML with its formatting, for the clipboard. The HTML states the color, background color, weight, italic, decorations, script style, case, font size and typeface of each run as inline CSS. It states the list style, list level and alignment of each paragraph. Other apps read it on paste, and `replaceTextWithHTML` reads every property back. The typeface applies only when a typeface of the scene holds its font file. The font size and the line height are CSS values, so other apps show them as the block does. `id`

### getTextBackgroundColorEnabled(_:in:)

```swift
func getTextBackgroundColorEnabled(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Bool]
```

Returns the ordered unique list of background states of the text in the selected range. Text without a background reports `false`. `id`

### getTextBackgroundColors(_:in:)

```swift
func getTextBackgroundColors(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Color]
```

Returns the ordered unique list of background colors of the text in the selected range. A background that is off reports its color too, so `getTextBackgroundColorEnabled(_:in:)` tells whether it is drawn. Text without a background is reported as a fully transparent color. `id`

### getTextBaselineShifts(_:in:)

```swift
func getTextBaselineShifts(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Float]
```

Returns the unique baseline shift values across the grapheme range, in design units. `id`

### getTextCases(_:in:)

```swift
func getTextCases(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [TextCase]
```

Returns the ordered list of text cases of the text in the selected range. `id`

### getTextCharacterInkBoxes(_:in:)

```swift
func getTextCharacterInkBoxes(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [CharacterInkBox]
```

Returns the tight ink-paint bounding box of each grapheme in the given range. Required scope: “text/character” `id`

### getTextColors(_:in:)

```swift
func getTextColors(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Color]
```

Returns the ordered unique list of colors of the text in the selected range. `id`

### getTextCursorRange()

```swift
func getTextCursorRange() throws -> Range<String.Index>?
```

Returns the indices of the selected grapheme range of the text block that is currently being edited. If both the start and end index of the returned range have the same value, then the text cursor is positioned at that index. On a linked text block, the call can run an internal update first when the layout has pending changes. The selected grapheme range or `nil` if no text block is currently being edited.

### getTextDecorations(_:in:)

```swift
func getTextDecorations(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [TextDecorationConfig]
```

Returns the ordered list of unique text decoration configurations in the selected range. `id`

### getTextEffectiveHorizontalAlignment(_:)

```swift
func getTextEffectiveHorizontalAlignment(_ id: DesignBlockID) throws -> HorizontalTextAlignment
```

Returns the effective horizontal alignment of a text block. If the alignment is set to Auto, this returns the resolved alignment (Left or Right) based on the text direction of the first logical run. This never returns ‘Auto’. `id`

### getTextFontSizes(_:in:)

```swift
func getTextFontSizes(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Float]
```

Returns the ordered unique list of font sizes of the text in the selected range. `id`

### getTextFontStyles(_:in:)

```swift
func getTextFontStyles(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [FontStyle]
```

Returns the ordered unique list of font styles of the text in the selected range. `id`

### getTextFontWeights(_:in:)

```swift
func getTextFontWeights(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [FontWeight]
```

Returns the ordered unique list of font weights of the text in the selected range. `id`

### getTextHorizontalAlignment(_:paragraphIndex:)

```swift
func getTextHorizontalAlignment(_ id: DesignBlockID, paragraphIndex: Int = -1) throws -> HorizontalTextAlignment?
```

Returns the paragraph-level horizontal alignment override for a specific paragraph, or the block-level alignment for negative paragraph indices. `id`

### getTextHorizontalScales(_:in:)

```swift
func getTextHorizontalScales(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Float]
```

Returns the unique horizontal scale factors across the grapheme range, in text order. `id`

### getTextKernings(_:in:)

```swift
func getTextKernings(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Float]
```

Returns the unique kerning values across the grapheme range. `id`

### getTextLineBoundingBoxRect(_:index:)

```swift
func getTextLineBoundingBoxRect(_ id: DesignBlockID, index: Int) throws -> CGRect
```

Returns the bounds of the visible area of the given line of the text block. The values are in the scene’s global coordinate space (which has its origin at the top left). `id`

### getTextLineHeight(_:paragraphIndex:)

```swift
func getTextLineHeight(_ id: DesignBlockID, paragraphIndex: Int) throws -> Float
```

Returns the line height multiplier for a specific paragraph of a text block. `id`

### getTextListLevel(_:paragraphIndex:)

```swift
func getTextListLevel(_ id: DesignBlockID, paragraphIndex: Int) throws -> Int
```

Returns the list nesting level for a specific paragraph of a text block. `id`

### getTextListStyle(_:paragraphIndex:)

```swift
func getTextListStyle(_ id: DesignBlockID, paragraphIndex: Int) throws -> ListStyle
```

Returns the list style for a specific paragraph of a text block. `id`

### getTextOnPath(_:)

```swift
func getTextOnPath(_ id: DesignBlockID) throws -> String?
```

Returns the SVG path currently used as the text block’s baseline, or `nil` if normal layout is active. `id`

### getTextOnPathFlipped(_:)

```swift
func getTextOnPathFlipped(_ id: DesignBlockID) throws -> Bool
```

Returns whether text is placed on the opposite side of the baseline path. `id`

### getTextOnPathOffset(_:)

```swift
func getTextOnPathOffset(_ id: DesignBlockID) throws -> Float
```

Returns the start offset along the baseline path as a proportion of the path length. `id`

### getTextOpenTypeFeatures(_:in:)

```swift
func getTextOpenTypeFeatures(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [[OpenTypeFeature]]
```

Returns the unique OpenType feature lists across the grapheme range. Each list holds one entry per tag, sorted by tag. A range without features returns one empty list. `id`

### getTextOversetLength(_:)

```swift
func getTextOversetLength(_ id: DesignBlockID) throws -> Int
```

Gets the length of the text that does not fit into a text block or its linked blocks. `id`

### getTextParagraphIndices(_:in:)

```swift
func getTextParagraphIndices(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Int]
```

Returns the 0-based paragraph indices that overlap the given string subrange. `id`

### getTextRenderDiagnostics(_:)

```swift
func getTextRenderDiagnostics(_ id: DesignBlockID) throws -> TextRenderDiagnostics
```

Returns current font provenance, missing glyph ranges, and optional planar layout. `id`

### getTextRuns(_:in:unit:)

```swift
func getTextRuns(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil, unit: FontUnit = .pt) throws -> [TextRunInfo]
```

Returns all text runs within the given range of text. `id`

### getTextScriptStyles(_:in:)

```swift
func getTextScriptStyles(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [ScriptStyle]
```

Returns the ordered list of unique script styles of the text in the selected range. `id`

### getTextStrokeColors(_:in:)

```swift
func getTextStrokeColors(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Color]
```

Returns the ordered unique list of stroke colors of the text in the selected range. Text that sets no stroke color of its own reports the block value (“stroke/color”). `id`

### getTextStrokeEnabled(_:in:)

```swift
func getTextStrokeEnabled(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Bool]
```

Returns the ordered unique list of stroke states of the text in the selected range. Text that sets no stroke state of its own reports the block value (“stroke/enabled”). `id`

### getTextStrokeWidths(_:in:)

```swift
func getTextStrokeWidths(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Float]
```

Returns the ordered unique list of stroke widths of the text in the selected range. Text that sets no stroke width of its own reports the block value (“stroke/width”). `id`

### getTextTimings(_:)

```swift
func getTextTimings(_ id: DesignBlockID) throws -> [TextTiming]
```

Gets the timed ranges of a text, as they apply to its current text. `id`

### getTextVariationAxes(_:in:)

```swift
func getTextVariationAxes(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [[VariationAxisValue]]
```

Returns the unique variation axis value lists across the grapheme range. Each list holds one entry per tag, sorted by tag. A range without axis values returns one empty list. `id`

### getTextVisibleLineContent(_:lineIndex:)

```swift
func getTextVisibleLineContent(_ id: DesignBlockID, lineIndex: Int) throws -> String
```

Returns the text content of the given visible line of the text block. `id`

### getTextVisibleLineCount(_:)

```swift
func getTextVisibleLineCount(_ id: DesignBlockID) throws -> Int
```

Returns the number of visible lines in the given text block. `id`

### getTimeOffset(_:)

```swift
func getTimeOffset(_ id: DesignBlockID) throws -> Double
```

Get the time offset of the given block relative to its parent. `id`

### getTimeOfKeyframe(_:keyframeTime:)

```swift
func getTimeOfKeyframe(_ id: DesignBlockID, keyframeTime: Float) throws -> Float
```

Get the first time of its playback at which a block shows a keyframe time, the inverse of [`getKeyframeTimeAt(_:time:)`](./getkeyframetimeat(_:time:).md). A looping video shows the keyframe time again later. `id`

### getTransformParent(_:)

```swift
func getTransformParent(_ id: DesignBlockID) throws -> DesignBlockID?
```

Returns the block whose transform the given block follows. `id`

### getTransition(_:)

```swift
func getTransition(_ id: DesignBlockID) throws -> DesignBlockID
```

Gets the outgoing transition assigned to a clip or a page. `id`

### getTrimLength(_:)

```swift
func getTrimLength(_ id: DesignBlockID) throws -> Double
```

Get the trim length of the given block or fill. `id`

### getTrimOffset(_:)

```swift
func getTrimOffset(_ id: DesignBlockID) throws -> Double
```

Get the trim offset of this block. `id`

### getType(_:)

```swift
func getType(_ id: DesignBlockID) throws -> String
```

Get the type of the given block, fails if the block is invalid. `id`

### getType(ofProperty:)

```swift
func getType(ofProperty property: String) throws -> PropertyType
```

Get the type of a property given its name. `property`

### getTypeface(_:)

```swift
func getTypeface(_ id: DesignBlockID) throws -> Typeface
```

Returns the typeface property of the text block. Does not return the typefaces of the text runs. `id`

### getTypefaces(_:in:)

```swift
func getTypefaces(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws -> [Typeface]
```

Returns the typefaces of the text block. `id`

### getURL(_:property:)

```swift
func getURL(_ id: DesignBlockID, property: String) throws -> URL
```

Get the value of a URL property of the given design block. `id`

### getUsedColors(_:)

```swift
func getUsedColors(_ id: DesignBlockID) throws -> [Color]
```

Get the distinct colors that a block and all its descendants use. The colors come from the text runs and their background colors, the solid fill, each gradient fill color stop, the stroke or each color of its stroke fill, the stroke color of each text run, the drop shadow and the background color. These are the colors that the Document Colors asset source lists, except that it leaves out the text run background colors. A disabled fill, stroke, drop shadow or background color contributes no color, and a disabled fill also hides the text runs. The fill of a text block whose runs all have their own color paints nothing, so it contributes no color. A later linked block draws the fill of the fir…

### getUUID(_:)

```swift
func getUUID(_ id: DesignBlockID) throws -> String
```

Get a block’s unique identifier. `id`

### getVariableBinding(_:property:)

```swift
func getVariableBinding(_ id: DesignBlockID, property: String) throws -> String?
```

Get the variable that a block property is bound to. The alpha of a color property, such as `"fill/color/value/alpha"`, returns its number variable. Without one, it returns the color variable that sets the whole color. `id`

### getVariantProperty(_:name:)

```swift
func getVariantProperty(_ component: DesignBlockID, name: String) throws -> String
```

Gets the value of a variant property of a main component. `component`

### getVec2(_:property:)

```swift
func getVec2(_ id: DesignBlockID, property: String) throws -> SIMD2<Float>
```

Get the value of a vec2 property of the given design block. `id`

### getVideoHeight(_:)

```swift
func getVideoHeight(_ id: DesignBlockID) throws -> Int
```

Get the video height in pixels of the video resource that is attached to the given block. `id`

### getVideoWidth(_:)

```swift
func getVideoWidth(_ id: DesignBlockID) throws -> Int
```

Get the video width in pixels of the video resource that is attached to the given block. `id`

### getVolume(_:)

```swift
func getVolume(_ id: DesignBlockID) throws -> Float
```

Get the audio volume of the given block. `id`

### getWidth(_:)

```swift
func getWidth(_ id: DesignBlockID) throws -> Float
```

Query a block’s width. `id`

### getWidthMode(_:)

```swift
func getWidthMode(_ id: DesignBlockID) throws -> SizeMode
```

Query a block’s mode for its width. `id`

### group(_:)

```swift
func group(_ ids: [DesignBlockID]) throws -> DesignBlockID
```

Group blocks together. `ids`

### hasCornerPin(_:)

```swift
func hasCornerPin(_ id: DesignBlockID) throws -> Bool
```

Whether a block’s corner pin moves any corner away from its frame. `id`

### hasMetadata(_:key:)

```swift
func hasMetadata(_ id: DesignBlockID, key: String) throws -> Bool
```

Check if the block has metadata associated with the key. `id`

### hasSameValue(_:property:)

```swift
func hasSameValue(_ ids: [DesignBlockID], property: String) throws -> Bool
```

Check whether every block of a list holds the same value of a property. A text block whose runs hold more than one font size (`text/fontSize`), text color (`fill/solid/color`), or stroke state, color or width (`stroke/enabled`, `stroke/color`, `stroke/width`) counts as different, also as the only block of the list. A text compares the stroke that its letters draw. An empty list holds the same value. `ids`

### hasTransformAnchor(_:)

```swift
func hasTransformAnchor(_ id: DesignBlockID) throws -> Bool
```

Returns whether a block has its own anchor. Setting `transform/anchor/x` or `transform/anchor/y`, even to 0, or giving one of them keyframes, gives a block an anchor. A `rotation` keyframe track turns a block with an anchor around the anchor, and a block without one around its frame center, as [`setRotation(_:radians:)`](./setrotation(_:radians:)-5zc4i.md) does. `id`

### BrushInputPart.init(rawValue:)

```swift
init?(rawValue: String)
```

### insertBrushStroke(_:strokeID:index:)

```swift
func insertBrushStroke(_ id: DesignBlockID, strokeID: DesignBlockID, index: Int) throws
```

Inserts a brush stroke at the given index into the strokes of a brush fill. Later strokes draw on top of earlier ones. A brush stroke belongs to one fill at a time. A stroke that already belongs to this fill moves to the index and keeps its identity. When the fill’s resolution differs from 1024 x 1024, the points of a stroke set before the insert keep their position in px. Required scope: “fill/change” `id`

### insertChild(into:child:at:)

```swift
func insertChild(into parent: DesignBlockID, child: DesignBlockID, at index: Int) throws
```

Insert a new or existing child at a certain position in the parent’s children. A move fails when it would put a block with a matte inside its matte source, or on another page than its source. A camera can only be a child of its own scene, and it takes no children. A page slice takes no children, and it can only be a child of a page with a rect shape. A video scene takes no page slice. A page slice that a block load or `duplicate(_:attachToParent:)` returns holds the blocks that it was saved with. The next update moves them onto the page, into the new place of the page slice. A page slice that is larger across the axis than the page slices of its new page resizes them and the page. A smaller…

### insertEffect(_:effectID:index:)

```swift
func insertEffect(_ id: DesignBlockID, effectID: DesignBlockID, index: Int) throws
```

Inserts an effect at the given index into the list of effects of the given block. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. The same effect can appear multiple times in the list and won’t be removed if appended again. Required scope: “appearance/effect” `id`

### insertMask(_:maskID:index:)

```swift
func insertMask(_ id: DesignBlockID, maskID: DesignBlockID, index: Int) throws
```

Inserts a mask at the given index into the masks of the given block. A mask can be used by more than one block. Required scope: “layer/clipping” `id`

### insertModifier(_:modifierID:index:)

```swift
func insertModifier(_ id: DesignBlockID, modifierID: DesignBlockID, index: Int) throws
```

Inserts a modifier at the given index into the modifiers of a shape. The same modifier can appear multiple times in the list. Required scope: “shape/change” on every block that uses the shape. `id`

### insertSubshape(_:subshapeID:index:)

```swift
func insertSubshape(_ id: DesignBlockID, subshapeID: DesignBlockID, index: Int) throws
```

Inserts a subshape at the given index of a compound shape. A compound shape in a component instance keeps its subshapes: edit the component instead. The subshape at index 0 is the base, and each later subshape combines with the result so far by `shape/compound/mode`. The placement properties of the subshape (`shape/position/x`, `shape/width`, `shape/rotation`, …) place it in the compound’s coordinate space. A shape has one owner, so the subshape is detached from its previous block or compound shape. Line shapes cannot be subshapes. The call fails when the shape tree would nest more than 128 shapes. Required scope: “shape/change” `id`

### insertTableColumns(_:atColumnIndex:columnCount:)

```swift
func insertTableColumns(_ table: DesignBlockID, atColumnIndex: Int32, columnCount: Int32) throws
```

Inserts columns before the given zero-based boundary. The last boundary appends. New cells start empty and inherit styles from the previous column, or the next column when inserted at the start. `table`

### insertTableRows(_:atRowIndex:rowCount:)

```swift
func insertTableRows(_ table: DesignBlockID, atRowIndex: Int32, rowCount: Int32) throws
```

Inserts rows before the given zero-based boundary. The last boundary appends. New cells start empty and inherit styles from the previous row, or the next row when inserted at the start. `table`

### insertTextAnimator(_:animatorID:index:)

```swift
func insertTextAnimator(_ id: DesignBlockID, animatorID: DesignBlockID, index: Int) throws
```

Inserts a text animator at the given index into the text animators of a block. A text animator belongs to one block at a time. Required scope: “appearance/animation” `id`

### insertTextAtCursor(_:)

```swift
func insertTextAtCursor(_ text: String) throws
```

Insert text at the cursor of the edited text block, as typing does, and replace the selection. The edits form one undo step with the typing of the same edit session, when the Text edit mode ends. Unlike a typed space, the text starts no numbered list. `text`

### isAlignable(_:)

```swift
func isAlignable(_ ids: [DesignBlockID]) throws -> Bool
```

Confirms that a given set of blocks can be aligned. A page slice cannot be aligned, so the result is false when `ids` holds one. `ids`

### isAllowedByScope(_:key:)

```swift
func isAllowedByScope(_ id: DesignBlockID, key: String) throws -> Bool
```

Check if a scope is allowed for a given block. `id`

### isAlwaysOnBottom(_:)

```swift
func isAlwaysOnBottom(_ id: DesignBlockID) throws -> Bool
```

If a block is set to be always-on-bottom. `id`

### isAlwaysOnTop(_:)

```swift
func isAlwaysOnTop(_ id: DesignBlockID) throws -> Bool
```

If a block is set to be always-on-top. `id`

### isBackgroundColorEnabled(_:)

```swift
func isBackgroundColorEnabled(_ id: DesignBlockID) throws -> Bool
```

Query if the background of the given design block is enabled. `id`

### isBlurEnabled(_:)

```swift
func isBlurEnabled(_ id: DesignBlockID) throws -> Bool
```

Query if blur is enabled for the given block. The flag does not depend on an attached blur block. It defaults to true, so a fresh graphic reports its blur as enabled while `getBlur(_:)` returns `nil`. `id`

### isClipped(_:)

```swift
func isClipped(_ id: DesignBlockID) throws -> Bool
```

Query a block’s clipped state. If `true`, the block should clip `id`

### isCombinable(_:)

```swift
func isCombinable(_ ids: [DesignBlockID]) throws -> Bool
```

Checks whether blocks could be combined. Only graphics blocks, text blocks and exclusion areas can be combined. An exclusion area combines only with another exclusion area. All blocks must have the “lifecycle/duplicate” scope enabled. A block with children cannot be combined, because its children would go with it. `ids`

### isCombination(_:)

```swift
func isCombination(_ id: DesignBlockID) throws -> Bool
```

Checks whether a block is a combination: a design block whose shape is a compound shape. The result of `combine` with [`editable`](../combineoptions/editable.md) is one, and so is every other block with a compound shape. Pass the design block, not its compound shape. `id`

### isComponent(_:)

```swift
func isComponent(_ block: DesignBlockID) throws -> Bool
```

Checks whether a block is a main component. `block`

### isConvertibleToShape(_:)

```swift
func isConvertibleToShape(_ id: DesignBlockID) throws -> Bool
```

Checks whether a block can be converted to a shape with `convertToShape`. A text block can, unless it shows a background, and so can a graphic with a shape and a visible stroke. The block must have the “lifecycle/duplicate” and “lifecycle/destroy” scopes enabled. A combination cannot be converted; flatten it first with `flattenCombination`. `id`

### isCropAspectRatioLocked(_:)

```swift
func isCropAspectRatioLocked(_ id: DesignBlockID) throws -> Bool
```

Check if the crop aspect ratio is locked for the given block. When locked, crop handles will maintain the current aspect ratio during resize. `id`

### isDistributable(_:)

```swift
func isDistributable(_ ids: [DesignBlockID]) throws -> Bool
```

Confirms that a given set of blocks can be distributed. A page slice cannot be distributed, so the result is false when `ids` holds one. `ids`

### isDropShadowEnabled(_:)

```swift
func isDropShadowEnabled(_ id: DesignBlockID) throws -> Bool
```

Query if the drop shadow of the given design block is enabled. `id`

### isEffectEnabled(effectID:)

```swift
func isEffectEnabled(effectID: DesignBlockID) throws -> Bool
```

Queries whether an ‘effect’ block is enabled and therefore applies its effect. `effectID`

### isFillEnabled(_:)

```swift
func isFillEnabled(_ id: DesignBlockID) throws -> Bool
```

Query if the fill of the given design block is enabled. The flag does not depend on an attached fill block. It defaults to true, so a fresh graphic reports its fill as enabled while `getFill(_:)` returns `nil`. On a later linked block, the call reads the fill of the first linked block. `id`

### isForceMuted(_:)

```swift
func isForceMuted(_ id: DesignBlockID) throws -> Bool
```

Query whether the block is muted due to engine constraints. `id`

### isGroupable(_:)

```swift
func isGroupable(_ ids: [DesignBlockID]) throws -> Bool
```

Confirms that a given set of blocks can be grouped together. A caption or a caption track cannot be grouped, because a caption plays from the caption track of its page. A camera cannot be grouped, because a scene finds its camera among its own children. `ids`

### isHovered(_:)

```swift
func isHovered(_ id: DesignBlockID) throws -> Bool
```

Get the hover state of a block. `id`

### isIncludedInExport(_:)

```swift
func isIncludedInExport(_ id: DesignBlockID) throws -> Bool
```

Check if the given block is included on the exported result. `id`

### isInstance(_:)

```swift
func isInstance(_ block: DesignBlockID) throws -> Bool
```

Checks whether a block is the top block of an instance. `block`

### isLineOrigin(_:)

```swift
func isLineOrigin(_ id: DesignBlockID) throws -> Bool
```

Checks whether a graphic block originated as a line shape. Stays `true` after the user enters vector-edit mode and resets only when `setShape` replaces the shape with a non-line shape. `id`

### isLooping(_:)

```swift
func isLooping(_ id: DesignBlockID) throws -> Bool
```

Query whether the block is looping. `id`

### isMuted(_:)

```swift
func isMuted(_ id: DesignBlockID) throws -> Bool
```

Query whether the block is muted. `id`

### isPageDurationSource(_:)

```swift
func isPageDurationSource(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block is a duration source block. `id`

### isPlaceholderBehaviorEnabled(_:)

```swift
func isPlaceholderBehaviorEnabled(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has placeholder behavior enabled. `id`

### isPlaceholderControlsButtonEnabled(_:)

```swift
func isPlaceholderControlsButtonEnabled(_ id: DesignBlockID) throws -> Bool
```

Query whether the placeholder button for a block is shown. `id`

### isPlaceholderControlsOverlayEnabled(_:)

```swift
func isPlaceholderControlsOverlayEnabled(_ id: DesignBlockID) throws -> Bool
```

Query whether the placeholder overlay pattern for a block is shown. `id`

### isPlaceholderEnabled(_:)

```swift
func isPlaceholderEnabled(_ id: DesignBlockID) throws -> Bool
```

Query whether the placeholder function for a block is enabled. `id`

### isPlaying(_:)

```swift
func isPlaying(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block is currently during active playback. `id`

### isPropertyAnimatable(_:property:)

```swift
func isPropertyAnimatable(_ id: DesignBlockID, property: String) throws -> Bool
```

Check whether a property of a block can have keyframes. `id`

### isPropertyReadable(property:)

```swift
func isPropertyReadable(property: String) throws -> Bool
```

Check if a property with a given name is readable. `property`

### isPropertyWritable(property:)

```swift
func isPropertyWritable(property: String) throws -> Bool
```

Check if a property with a given name is writable. `property`

### isScopeEnabled(_:key:)

```swift
func isScopeEnabled(_ id: DesignBlockID, key: String) throws -> Bool
```

Query whether a scope is enabled for a given block. `id`

### isSelected(_:)

```swift
func isSelected(_ id: DesignBlockID) throws -> Bool
```

Get the selected state of a block. `id`

### isSoloPlaybackEnabled(_:)

```swift
func isSoloPlaybackEnabled(_ id: DesignBlockID) throws -> Bool
```

Return whether the given block or fill is currently set to play its contents while the rest of the scene remains paused. `id`

### isStrokeEnabled(_:)

```swift
func isStrokeEnabled(_ id: DesignBlockID) throws -> Bool
```

Query if the stroke of the given design block is enabled. `id`

### isTransformLocked(_:)

```swift
func isTransformLocked(_ id: DesignBlockID) throws -> Bool
```

Query a block’s transform locked state. If `true`, the block’s transform can’t be changed. The lock covers the static transform: keyframe tracks on the position, rotation, size, scale, anchor or skew still animate a locked block. `id`

### isValid(_:)

```swift
func isValid(_ id: DesignBlockID?) -> Bool
```

Check if a block is valid. A block becomes invalid once it has been destroyed. `id`

### isVisible(_:)

```swift
func isVisible(_ id: DesignBlockID) throws -> Bool
```

Query a block’s visibility. `id`

### isVisibleAtCurrentPlaybackTime(_:)

```swift
func isVisibleAtCurrentPlaybackTime(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block is visible on the canvas at the current playback time. `id`

### joinTables(_:otherTable:)

```swift
func joinTables(_ table: DesignBlockID, otherTable: DesignBlockID) throws
```

Appends the rows of another table, then invalidates its block ID. `table`

### joinVideos(partURLs:audioURL:mimeType:progress:)

```swift
@MainActor func joinVideos(partURLs: [URL], audioURL: URL? = nil, mimeType: MIMEType = .mp4, progress: (@Sendable (Int, Int) -> Void)? = nil) async throws -> Blob
```

Joins the MP4 files of adjacent time ranges of one video export into one MP4 file, without a new encode. Export the ranges with `exportVideo(_:mimeType:options:onPreExport:uriResolver:isolation:)`, for example in parallel engines, and the audio of the whole range once with [`exportAudio(_:mimeType:options:)`](./exportaudio(_:mimetype:options:)-7znli.md) as [`MIMEType.mp4Audio`](../mimetype/mp4audio.md). A part that a crash or a cancel stopped is exported again, and the finished parts are kept. A cancelled task cancels the join. `partURLs`

### linkTextBlocks(previous:block:)

```swift
func linkTextBlocks(previous: DesignBlockID, block: DesignBlockID) throws
```

Links an empty text block after another text block. The linked blocks show one text. `previous`

### listBrushTargets(_:)

```swift
func listBrushTargets(_ id: DesignBlockID) throws -> [BrushTarget]
```

List the brush targets that a block has: `"Paint"`, `"Mask"`, the `"Adjust"` targets in effect order and `"Retouch"`. `id`

### load(from:isolation:)-1mwrm

```swift
func load(from string: String, isolation _: isolated (any Actor)? = #isolation) async throws -> [DesignBlockID]
```

Loads existing blocks from the given string. The blocks are not attached by default and won’t be visible until attached to a page or the scene. The UUID of the loaded blocks is replaced with a new one. A damaged string, such as one with a missing key or a value of the wrong type, throws and adds no block. A block with a brush Mask target saves its matte source with it. The load returns only the given blocks, and appending or inserting a block attaches its source to the block’s page. `string`

### load(from:isolation:)-9g2s

```swift
func load(from url: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> [DesignBlockID]
```

Loads existing blocks from a URL. The URL should point to a blocks file within an unzipped archive directory previously saved with `block.saveToArchive`. The blocks are not attached by default and won’t be visible until attached to a page or the scene. The UUID of the loaded blocks is replaced with a new one. `url`

### loadArchive(from:isolation:)

```swift
func loadArchive(from url: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> [DesignBlockID]
```

Loads existing blocks from an archive. The URL should be that of a file previously saved with `block.saveToArchive`. The blocks are not attached by default and won’t be visible until attached to a page or the scene. The UUID of the loaded blocks is replaced with a new one. `url`

### mergeCaptionWithPrevious(_:keepCurrent:)

```swift
func mergeCaptionWithPrevious(_ id: DesignBlockID, keepCurrent: Bool = false) throws -> CaptionMerge
```

Merges a caption with the caption before it in its parent. The merged text is the previous text, one space when both texts are not empty, and the text of the caption. The merged caption starts where the previous one starts and lasts until the later of the two ends. Each word keeps its time on the timeline. The other caption is destroyed. The call adds one undo step. Styles set on a range of the text, such as a color, stay on their words. `id`

### mergeTableCells(_:startRowIndex:startColumnIndex:endRowIndexExclusive:endColumnIndexExclusive:)

```swift
func mergeTableCells(_ table: DesignBlockID, startRowIndex: Int32, startColumnIndex: Int32, endRowIndexExclusive: Int32, endColumnIndexExclusive: Int32) throws
```

Merges a rectangle of complete cells. Start indices are zero-based and end indices are exclusive. `table`

### movePageSliceIntoPage(_:page:index:options:)

```swift
func movePageSliceIntoPage(_ pageOrPageSlice: DesignBlockID, page: DesignBlockID, index: Int, options: MovePageSliceOptions = .init()) throws -> DesignBlockID
```

Moves a page without page slices, or a page slice of another page, into a page with page slices. The content of the moved page or page slice moves along and keeps its ids. A moved page slice keeps its id. A page becomes a new page slice, and its id becomes invalid. The page slice keeps its size along the axis of `page` and takes the shared size across it. A move that changes the size of the moved block fails while that block has a locked transform. It also fails while that block does not allow the scope “layer/resize”. The moved content is placed above the content of `page`, in its own order. When the move takes the last page slice of its page, that page stays as an empty page without page…

### movePageSliceOutOfPage(_:index:options:)

```swift
func movePageSliceOutOfPage(_ pageSlice: DesignBlockID, index: Int, options: MovePageSliceOptions = .init()) throws -> DesignBlockID
```

Moves a page slice and its content to a new page without page slices. The new page joins the parent of the source page. The id of the page slice becomes invalid. The content keeps its ids. The page slices after it close the gap. An enabled fill of the page slice stays. Otherwise the new page takes the fill of the source page when `convertSourceToPage` acts, and a white fill when it does not. The new page keeps the shape, the effects, the blur and the drop shadow of the page slice. A page applies its shape and a blur in the `Block` mode to its content too. So such a blur blurs the content of the new page, and a new page that clips its content cuts it at its shape. When the move takes the las…

### moveTableColumns(_:startColumnIndex:columnCount:destinationColumnIndex:)

```swift
func moveTableColumns(_ table: DesignBlockID, startColumnIndex: Int32, columnCount: Int32, destinationColumnIndex: Int32) throws
```

Moves consecutive columns. The zero-based destination is measured after removing the moved columns. `table`

### moveTableRows(_:startRowIndex:rowCount:destinationRowIndex:)

```swift
func moveTableRows(_ table: DesignBlockID, startRowIndex: Int32, rowCount: Int32, destinationRowIndex: Int32) throws
```

Moves consecutive rows. The zero-based destination is measured after removing the moved rows. `table`

### onClickConfirmed

```swift
var onClickConfirmed: AsyncStream<BlockClick> { get }
```

Subscribe to the end of each click or tap sequence on a block, so a double tap does not arrive as two single taps. Each event carries the block and the final click count: 1 for a confirmed single click or tap, 2 for a double click or tap, and so on. It counts as [`onClickedWithCount`](onclickedwithcount.md) does, but from 1 again when a click lands on another block. The event comes once no further click can continue the sequence: up to 500 ms after the last release, or at once when the next press is too far away or becomes a drag.

### onClickConfirmedPublisher

```swift
var onClickConfirmedPublisher: AnyPublisher<BlockClick, Never> { get }
```

Subscribe to the end of each click or tap sequence on a block, so a double tap does not arrive as two single taps. Each event carries the block and the final click count: 1 for a confirmed single click or tap, 2 for a double click or tap, and so on. It counts as [`onClickedWithCount`](onclickedwithcount.md) does, but from 1 again when a click lands on another block. The event comes once no further click can continue the sequence: up to 500 ms after the last release, or at once when the next press is too far away or becomes a drag.

### onClicked

```swift
var onClicked: AsyncStream<DesignBlockID> { get }
```

Subscribe to block click events.

### onClickedPublisher

```swift
var onClickedPublisher: AnyPublisher<DesignBlockID, Never> { get }
```

Subscribe to block click events.

### onClickedWithCount

```swift
var onClickedWithCount: AsyncStream<BlockClick> { get }
```

Subscribe to block click events with the number of cohesive clicks or taps. Each event carries the clicked block and the click count: 1 for a single click or tap, 2 for the second click of a double click, and so on. Clicks count together when each follows the previous one within 500 ms and 30 px, or 60 px for taps.

### onClickedWithCountPublisher

```swift
var onClickedWithCountPublisher: AnyPublisher<BlockClick, Never> { get }
```

Subscribe to block click events with the number of cohesive clicks or taps. Each event carries the clicked block and the click count: 1 for a single click or tap, 2 for the second click of a double click, and so on. Clicks count together when each follows the previous one within 500 ms and 30 px, or 60 px for taps.

### onScreenAnchorsChanged

```swift
var onScreenAnchorsChanged: AsyncStream<[ScreenAnchorUpdate]> { get }
```

Subscribe to the screen positions of the screen anchors. The stream gets one element at the end of each update in which an anchor moved or changed its state. The element has one update for each of these anchors. A new subscriber gets all anchors at the end of the next update that has an anchor. An anchor whose block was destroyed comes once with the state [`ScreenAnchorState.removed`](../screenanchorstate/removed.md), and then the engine ends it. Without a subscriber, the engine keeps it until the next subscriber gets it. A subscriber added after that does not get it, so an anchor that is missing from its first element has ended. With two subscribers, a subscriber that changes the scene can…

### onScreenAnchorsChangedPublisher

```swift
var onScreenAnchorsChangedPublisher: AnyPublisher<[ScreenAnchorUpdate], Never> { get }
```

Subscribe to the screen positions of the screen anchors, as [`onScreenAnchorsChanged`](onscreenanchorschanged.md) describes. A Combine subscriber gets the updates in the engine update that computed them. So views that it moves show in the same frame as the canvas.

### onSelectionChanged

```swift
var onSelectionChanged: AsyncStream<Void> { get }
```

Subscribe to changes in the current set of selected blocks. A pick, a change or the end of the active subshape of the selected block counts as a change. See `getActiveSubshape(_:)`. A change of the selected ruler guide counts too. See [`getSelected()`](../guideapi/getselected().md).

### onSelectionChangedPublisher

```swift
var onSelectionChangedPublisher: AnyPublisher<Void, Never> { get }
```

Subscribe to changes in the current set of selected blocks. A change of the selected ruler guide counts too. See [`getSelected()`](../guideapi/getselected().md).

### onStateChanged(_:)

```swift
func onStateChanged(_ ids: [DesignBlockID]) -> AsyncStream<[DesignBlockID]>
```

Subscribe to changes to the state of a block. `ids`

### onStateChangedPublisher(_:)

```swift
func onStateChangedPublisher(_ ids: [DesignBlockID]) -> AnyPublisher<[DesignBlockID], Never>
```

Subscribe to changes to the state of a block. `ids`

### pickColor(_:x:y:isolation:)

```swift
func pickColor(_ id: DesignBlockID, x: Float, y: Float, isolation _: isolated (any Actor)? = #isolation) async throws -> Color
```

Picks the color that a block shows at a point: its fill with its brush strokes, effects and opacity. The block renders on its own, at one pixel per unit of its frame, so blocks above or below it do not count. `id`

### placeBrushResult(_:uri:)

```swift
@discardableResult func placeBrushResult(_ id: DesignBlockID, uri: URL) throws -> DesignBlockID
```

Places the result of an image pipeline above a block, without changing the block. The new graphic has the position, size, rotation, crop and fill mode of the block and an image fill of the URI. On a page, it lies on the page at its top left corner, under the page’s children. The placement is one undo step of its own. `id`

### referencesAnyVariables(_:)

```swift
func referencesAnyVariables(_ id: DesignBlockID) throws -> Bool
```

Checks whether the given block references any text variables. Doesn’t check the block’s children or its variable bindings. `id`

### registerCustomShaderProgram(_:definition:)

```swift
func registerCustomShaderProgram(_ id: String, definition: CustomShaderProgramDefinition) throws
```

Register a GLSL ES program at runtime. An existing ID causes an error. Definitions contain ordered buffers and a final Image pass, with four channels per pass. Registration validates the source and GPU programs before publishing the definition. A CPU context runs it on the raster pipeline, which has no integer shift or integer modulo. A program that the context cannot run returns a capability error. Loops stop after 65536 iterations per pixel and pass, counted across all loops. The program belongs to the scene. Creating a scene in place of the current one removes the programs, and loading a scene replaces them with its own. Destroying the scene removes each program that no remaining block u…

### releaseCombination(_:parts:)

```swift
func releaseCombination(_ id: DesignBlockID, parts: [DesignBlockID]? = nil) throws -> [DesignBlockID]
```

Takes parts out of a combination and makes each a block again, where the part is on the canvas. Each part becomes the shape of a new block with the look of the combination. The new block takes the display names of the part: its name and its `fallback-name` metadata. That block is a graphic, or an exclusion area for a combination of exclusion areas. The frame of the block takes the size that the part is drawn at. A part that moves with keyframes takes its place at the current time, and its shape loses the keyframes of that place. The part of a text stays the vector path of its letters, and the part of a line the vector path of its centre line. An open part, such as a line, draws with a centr…

### removeBrushStroke(_:index:)

```swift
func removeBrushStroke(_ id: DesignBlockID, index: Int) throws
```

Removes the brush stroke at the given index from a brush fill and destroys it. Required scope: “fill/change” `id`

### removeBrushTarget(_:area:effect:)

```swift
func removeBrushTarget(_ id: DesignBlockID, area: String, effect: String = "") throws
```

Remove the brush target of an area from a block, with its strokes. `"Mask"` removes the matte and destroys its brush block, or on a page its strokes. `"Adjust"` removes the mask of the effect and keeps the effect. `id`

### removeCustomShaderProgram(_:)

```swift
func removeCustomShaderProgram(_ id: String) throws
```

Remove a program. Unknown IDs and programs referenced by any effect or transition cause an error. Detached and disabled effects and detached transitions also retain their program references. `id`

### removeEffect(_:index:)

```swift
func removeEffect(_ id: DesignBlockID, index: Int) throws
```

Removes the effect at the given index. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. Required scope: “appearance/effect” `id`

### removeKeyframes(_:property:)-5k7ex

```swift
func removeKeyframes(_ ids: [DesignBlockID], property: String) throws
```

Remove the keyframe track of a property from every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### removeKeyframes(_:property:)-5xfbe

```swift
func removeKeyframes(_ id: DesignBlockID, property: String) throws
```

Remove the keyframes of a block property, so the static value applies again. Removing from an animatable property without keyframes does nothing. Throws `.blockKeyframesPropertyNotAnimatable` when the property has no keyframes and [`isPropertyAnimatable(_:property:)`](./ispropertyanimatable(_:property:).md) returns false. `id`

### removeMask(_:index:)

```swift
func removeMask(_ id: DesignBlockID, index: Int) throws
```

Removes the mask at the given index. The mask block is not destroyed. Required scope: “layer/clipping” `id`

### removeMetadata(_:key:)-458pu

```swift
func removeMetadata(_ id: DesignBlockID, key: String) throws
```

Remove metadata associated with the key from the given block. `id`

### removeMetadata(_:key:)-9hs0w

```swift
func removeMetadata(_ ids: [DesignBlockID], key: String) throws
```

Remove metadata associated with the key from each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### removeModifier(_:index:)

```swift
func removeModifier(_ id: DesignBlockID, index: Int) throws
```

Removes the modifier at the given index from the modifiers of a shape. The modifier is not destroyed. Required scope: “shape/change” on every block that uses the shape. `id`

### removePageDurationSource(_:)-47wjx

```swift
func removePageDurationSource(_ ids: [DesignBlockID]) throws
```

Remove the block as duration source block for the page. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. If a scene or page is given as block, it is deactivated for all blocks in the scene or page. `ids`

### removePageDurationSource(_:)-6y9ye

```swift
func removePageDurationSource(_ id: DesignBlockID) throws
```

Remove the block as duration source block for the page. If a scene or page is given as block, it is deactivated for all blocks in the scene or page. `id`

### removeScreenAnchor(_:)

```swift
func removeScreenAnchor(_ anchor: ScreenAnchor) throws
```

Stop tracking a screen anchor. The engine sends no update for it after the call. A task that reads [`onScreenAnchorsChanged`](onscreenanchorschanged.md) can still get a batch that the engine sent before the call, so ignore the updates of an anchor that you removed. `anchor`

### removeSubshape(_:index:)

```swift
func removeSubshape(_ id: DesignBlockID, index: Int) throws
```

Removes the subshape at the given index of a compound shape. The subshape is not destroyed. A compound shape in a component instance keeps its subshapes: edit the component instead. Required scope: “shape/change” `id`

### removeText(_:)

```swift
func removeText(_ ids: [DesignBlockID]) throws
```

Removes the whole text of every text block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/edit” `ids`

### removeText(_:from:)

```swift
func removeText(_ id: DesignBlockID, from subrange: Range<String.Index>? = nil) throws
```

Removes selected range of text of the given text block. Required scope: “text/edit” `id`

### removeTextAnimator(_:index:)

```swift
func removeTextAnimator(_ id: DesignBlockID, index: Int) throws
```

Removes the text animator at the given index from a block. The text animator is not destroyed. Required scope: “appearance/animation” `id`

### removeTransition(_:)-4vdht

```swift
func removeTransition(_ id: DesignBlockID) throws
```

Removes the outgoing transition of a clip or a page. `id`

### removeTransition(_:)-8vhx5

```swift
func removeTransition(_ ids: [DesignBlockID]) throws
```

Removes the outgoing transition of a clip or a page. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### removeVariableBinding(_:property:)-5ff0g

```swift
func removeVariableBinding(_ ids: [DesignBlockID], property: String) throws
```

Remove the variable binding of a block property. The property keeps its current value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Does nothing if the property is not bound. `ids`

### removeVariableBinding(_:property:)-6h415

```swift
func removeVariableBinding(_ id: DesignBlockID, property: String) throws
```

Remove the variable binding of a block property. The property keeps its current value. Does nothing if the property is not bound. Removing the binding of the alpha of a bound color property, such as `"fill/color/value/alpha"`, keeps the color bound. The current alpha becomes the own alpha of the block, also when the color variable set it. Removing the binding of the color keeps a binding of its alpha. `id`

### replaceColor(_:from:to:)

```swift
func replaceColor(_ id: DesignBlockID, from: Color, to: Color) throws
```

Replace a color everywhere [`getUsedColors(_:)`](./getusedcolors(_:).md) finds it in a block and all its descendants. A property whose scope the block does not allow keeps its color, and the call throws no error. The scopes are “fill/change” for the fill, the text runs and the background color, “text/character” for the text run background colors, “stroke/change” for the stroke, its stroke fill and the text run strokes, and “appearance/shadow”. A property that a variable binds also keeps its color. `id`

### replaceCustomShaderProgram(_:definition:)

```swift
func replaceCustomShaderProgram(_ id: String, definition: CustomShaderProgramDefinition) throws
```

Replace a registered program at runtime. An unknown ID causes an error. A failed replacement preserves the existing definition and every live instance. Successful replacement invalidates the feedback state of its instances. `id`

### replaceSubshape(_:newSubshapeID:)

```swift
func replaceSubshape(_ id: DesignBlockID, newSubshapeID: DesignBlockID) throws
```

Replaces a subshape of a compound shape, at any depth of nested compound shapes. `id`

### replaceText(_:text:)

```swift
func replaceText(_ ids: [DesignBlockID], text: String) throws
```

Replaces the whole text of every text block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/edit” `ids`

### replaceText(_:text:in:)

```swift
func replaceText(_ id: DesignBlockID, text: String, in subrange: Range<String.Index>? = nil) throws
```

Replaces the given text in the selected range of the text block. Required scope: “text/edit” `id`

### replaceTextWithHTML(_:html:)

```swift
func replaceTextWithHTML(_ ids: [DesignBlockID], html: String) throws
```

Replaces the whole text of every text block of a list with the text and the formatting of HTML, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A block that is being edited takes the HTML at its selection, as the call for one block does. Required scope: “text/edit” `ids`

### replaceTextWithHTML(_:html:in:)

```swift
func replaceTextWithHTML(_ id: DesignBlockID, html: String, in subrange: Range<String.Index>? = nil) throws
```

Replaces a range of a text block with the text and the formatting of HTML, such as the HTML of a paste. HTML from `getTextAsHTML` sets every property it carries. Its typeface applies only when a typeface of the scene holds its font file. Otherwise the text keeps the typeface at the cursor, with the weight and style of the source. HTML of another app, such as Google Docs, Word, a web page or an Apple app, sets weight, italic and decorations. It also sets the script style, case, colors, font size, letter spacing, line height, lists and alignment. A CSS px is one pixel of a scene whose font size unit is the pixel. The text takes the first font family of the HTML that a typeface of the asset so…

### resetCornerPin(_:)

```swift
func resetCornerPin(_ id: DesignBlockID) throws
```

Put a block’s corner pin back onto the corners of its frame. `id`

### resetCrop(_:)-1fczz

```swift
func resetCrop(_ id: DesignBlockID) throws
```

Resets the manually set crop of the given design block. The block’s content fill mode is set to `.cover`. If the block has a fill, the crop values are updated so that it covers the block. Required scope: “layer/crop” `id`

### resetCrop(_:)-87qe6

```swift
func resetCrop(_ ids: [DesignBlockID]) throws
```

Resets the manually set crop of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The block’s content fill mode is set to `.cover`. If the block has a fill, the crop values are updated so that it covers the block. Required scope: “layer/crop” `ids`

### resetInstance(_:)-7nf21

```swift
func resetInstance(_ instance: DesignBlockID) throws
```

Removes all overrides of an instance. `instance`

### resetInstance(_:)-8o3qh

```swift
func resetInstance(_ ids: [DesignBlockID]) throws
```

Removes all overrides of every instance of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### resizeContentAware(_:width:height:)

```swift
func resizeContentAware(_ ids: [DesignBlockID], width: Float, height: Float) throws
```

Resize all blocks to the given size. The content of the blocks is automatically adjusted to fit the new dimensions. A page with page slices scales every page slice by one factor. Full-page blocks still fill the spread. Other content uses one scale factor. It stays relative to the center of its page slice. A page slice returns an error. Use `resizePageSlicesContentAware` for it. A spread with a zero width or height returns an error. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not allow the scope “layer/resize”. Required scope: “layer/resize” `ids`

### resizePageSlicesContentAware(_:width:height:)

```swift
func resizePageSlicesContentAware(_ ids: [DesignBlockID], width: Float? = nil, height: Float? = nil) throws
```

Resize the given page slices, or each page slice of the given pages, to a size, and scale their content with them. The content of each page slice scales with its own page slice, as for a fixed size page preset. A page without page slices takes the size, as for `resizeContentAware`. A width or height of `nil` keeps the value of each page slice. So the page slices of a row keep different widths, and those of a column different heights. With both `nil`, nothing changes. Pages without page slices share one content scale when both sides are set, as for `resizeContentAware`. With a `nil` side, each of them scales its content by its own factor, also when their new sizes are equal. A hidden page sl…

### resizeTableColumns(_:startColumnIndex:columnCount:columnWidth:)

```swift
func resizeTableColumns(_ table: DesignBlockID, startColumnIndex: Int32, columnCount: Int32, columnWidth: Float) throws
```

Sets the exact width in design units. `table`

### resizeTableRows(_:startRowIndex:rowCount:minRowHeight:)

```swift
func resizeTableRows(_ table: DesignBlockID, startRowIndex: Int32, rowCount: Int32, minRowHeight: Float) throws
```

Sets the minimum height in design units. Rows can still grow to fit their content. `table`

### saveToArchive(blocks:isolation:)

```swift
func saveToArchive(blocks: [DesignBlockID], isolation _: isolated (any Actor)? = #isolation) async throws -> Blob
```

Saves the given blocks and all of their referenced assets into an archive. The archive contains all assets that were accessible when this function was called. Blocks in the archived scene reference assets relative from to the location of the scene file. These references are resolved when loading such a scene via `scene.load(from url:)`. `blocks`

### saveToString(blocks:allowedResourceSchemes:onDisallowedResourceScheme:isolation:)

```swift
func saveToString(blocks: [DesignBlockID], allowedResourceSchemes: [String] = ["bundle", "file", "http", "https"], onDisallowedResourceScheme: (@MainActor @Sendable (URL, String) async -> URL)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> String
```

Saves the given blocks into a string. If given the root of a block hierarchy, e.g. a page with multiple children, the entire hierarchy is saved. The resources of that whole hierarchy are checked against `allowedResourceSchemes` and passed to `onDisallowedResourceScheme`. `blocks`

### scale(_:to:anchorX:anchorY:)-351ra

```swift
func scale(_ id: DesignBlockID, to scale: Float, anchorX: Float = 0, anchorY: Float = 0) throws
```

Scales the block and all of its children proportionally around the specified relative anchor point. This updates the position, size and style properties (e.g. stroke width) of the block and its children. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, every child of it and each transform parent. That update also lays out every other pending change. Scaling a page slice changes its size, and the page places its page slices again. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not all…

### scale(_:to:anchorX:anchorY:)-6h5jv

```swift
func scale(_ ids: [DesignBlockID], to scale: Float, anchorX: Float = 0, anchorY: Float = 0) throws
```

Scales the block and all of its children proportionally around the specified Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A listed block whose ancestor is listed too is skipped, so it scales once, with its ancestor. relative anchor point. This updates the position, size and style properties (e.g. stroke width) of the block and its children. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, every chi…

### select(_:)

```swift
func select(_ id: DesignBlockID) throws
```

Selects the given block and deselects all other blocks. `id`

### selectBlocksInScreenRect(_:addToSelection:)

```swift
@discardableResult func selectBlocksInScreenRect(_ rect: CGRect, addToSelection: Bool = false) throws -> [DesignBlockID]
```

Select the blocks in a rectangle on the screen, as a marquee drag over it would. Scopes, pages, groups and the selectable flags apply as for a marquee. The screen space is the one of [`findBlocksAtScreenPoint(_:)`](./findblocksatscreenpoint(_:).md). `rect`

### selectTextLineAtScreenPoint(_:)

```swift
func selectTextLineAtScreenPoint(_ point: CGPoint) throws
```

Select the visual line at a point on the screen, as a triple click there does in the Text edit mode. The screen space is the one of [`findBlocksAtScreenPoint(_:)`](./findblocksatscreenpoint(_:).md). A line break at the end of the line stays out of the selection. `point`

### selectTextWordAtScreenPoint(_:)

```swift
func selectTextWordAtScreenPoint(_ point: CGPoint) throws
```

Select the word at a point on the screen, as a double click there does in the Text edit mode. The screen space is the one of [`findBlocksAtScreenPoint(_:)`](./findblocksatscreenpoint(_:).md). `point`

### sendBackward(_:)-4gtrg

```swift
func sendBackward(_ ids: [DesignBlockID]) throws
```

Updates the sorting order of this block and all of its manually created and subjacent siblings so that the Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The blocks keep their order in the editor. given block will have a lower sorting order than the next subjacent sibling. If the block is parented to a track, it is first moved up in the hierarchy. Empty tracks and empty groups are passed by. `ids`

### sendBackward(_:)-688gx

```swift
func sendBackward(_ id: DesignBlockID) throws
```

Updates the sorting order of this block and all of its manually created and subjacent siblings so that the given block will have a lower sorting order than the next subjacent sibling. If the block is parented to a track, it is first moved up in the hierarchy. Empty tracks and empty groups are passed by. With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it passes. `id`

### sendToBack(_:)-4n3o9

```swift
func sendToBack(_ ids: [DesignBlockID]) throws
```

Updates the sorting order of this block and all of its manually created siblings so that each block has Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The blocks keep their order in the editor. the lowest sorting order. If the block is parented to a track, it is first moved up in the hierarchy. `ids`

### sendToBack(_:)-5zncr

```swift
func sendToBack(_ id: DesignBlockID) throws
```

Updates the sorting order of this block and all of its manually created siblings so that the given block has the lowest sorting order. If the block is parented to a track, it is first moved up in the hierarchy. With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it passes. `id`

### separateAudio(_:options:)

```swift
func separateAudio(_ id: DesignBlockID, options: SeparateAudioOptions = .init()) throws -> [DesignBlockID]
```

Move the audio of a video clip into new audio blocks and mute the clip. `id`

### setActiveSubshape(_:subshapeID:)

```swift
func setActiveSubshape(_ id: DesignBlockID, subshapeID: DesignBlockID?) throws
```

Edits one subshape of a block’s compound shape with the transform handles, in place of the block. `id`

### setAlwaysOnBottom(_:enabled:)-42rtp

```swift
func setAlwaysOnBottom(_ ids: [DesignBlockID], enabled: Bool) throws
```

Set a block to be always-on-bottom. If true, this blocks’s global sorting order is automatically adjusted to Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. be lower than all other siblings without this property. If more than one block is set to be always-on-bottom, the child order decides which is on the bottom. `ids`

### setAlwaysOnBottom(_:enabled:)-7tf43

```swift
func setAlwaysOnBottom(_ id: DesignBlockID, enabled: Bool) throws
```

Set a block to be always-on-bottom. If true, this blocks’s global sorting order is automatically adjusted to be lower than all other siblings without this property. If more than one block is set to be always-on-bottom, the child order decides which is on the bottom. `id`

### setAlwaysOnTop(_:enabled:)-520d6

```swift
func setAlwaysOnTop(_ ids: [DesignBlockID], enabled: Bool) throws
```

Set a block to be always-on-top. If true, this blocks’s global sorting order is automatically adjusted to Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. be higher than all other siblings without this property. If more than one block is set to be always-on-top, the child order decides which is on top. `ids`

### setAlwaysOnTop(_:enabled:)-f3wn

```swift
func setAlwaysOnTop(_ id: DesignBlockID, enabled: Bool) throws
```

Set a block to be always-on-top. If true, this blocks’s global sorting order is automatically adjusted to be higher than all other siblings without this property. If more than one block is set to be always-on-top, the child order decides which is on top. `id`

### setAudioFadeIn(_:duration:easing:)-4u6tx

```swift
func setAudioFadeIn(_ ids: [DesignBlockID], duration: Double, easing: AnimationEasing = .linear) throws
```

Set an audio fade-in for each block. The audio ramps up from silence to the block’s volume Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. over the given duration at the start of the block. `ids`

### setAudioFadeIn(_:duration:easing:)-l2y6

```swift
func setAudioFadeIn(_ id: DesignBlockID, duration: Double, easing: AnimationEasing = .linear) throws
```

Set an audio fade-in for the given block. The audio ramps up from silence to the block’s volume over the given duration at the start of the block. `id`

### setAudioFadeOut(_:duration:easing:)-1q41s

```swift
func setAudioFadeOut(_ id: DesignBlockID, duration: Double, easing: AnimationEasing = .linear) throws
```

Set an audio fade-out for the given block. The audio ramps down from the block’s volume to silence over the given duration at the end of the block. `id`

### setAudioFadeOut(_:duration:easing:)-6drhq

```swift
func setAudioFadeOut(_ ids: [DesignBlockID], duration: Double, easing: AnimationEasing = .linear) throws
```

Set an audio fade-out for each block. The audio ramps down from the block’s volume to silence Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. over the given duration at the end of the block. `ids`

### setBackgroundColor(_:r:g:b:a:)

> **Deprecated:** Use 'setColor(_:property:color:)' with the property 'backgroundColor/color' instead.

```swift
func setBackgroundColor(_ id: DesignBlockID, r: Float, g: Float, b: Float, a: Float = 1) throws
```

Set the background color of the given design block. Required scope: “fill/change” `id`

### setBackgroundColorEnabled(_:enabled:)-1i3km

```swift
func setBackgroundColorEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the background of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “fill/change” `ids`

### setBackgroundColorEnabled(_:enabled:)-56b46

```swift
func setBackgroundColorEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the background of the given design block. Required scope: “fill/change” `id`

### setBlendMode(_:mode:)-1d7bl

```swift
func setBlendMode(_ ids: [DesignBlockID], mode: BlendMode) throws
```

Set the blend mode of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/blendMode” `ids`

### setBlendMode(_:mode:)-6txx3

```swift
func setBlendMode(_ id: DesignBlockID, mode: BlendMode) throws
```

Set the blend mode of the given design block. Required scope: “layer/blendMode” `id`

### setBlur(_:blurID:)

```swift
func setBlur(_ id: DesignBlockID, blurID: DesignBlockID) throws
```

Connects `block`‘s blur to the given `blur` block. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. A linear or mirrored blur that still has its default control points gets new ones at the block’s mid height, when the fill image is cropped and its size is known: a linear blur on the block edges, a mirrored blur on the page edges, kept inside the fill image. Required scope: “appearance/blur” `id`

### setBlurEnabled(_:enabled:)-1ubk0

```swift
func setBlurEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the blur of the given design block. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. `id`

### setBlurEnabled(_:enabled:)-39pjg

```swift
func setBlurEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the blur of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setBool(_:property:value:)-30ar6

```swift
func setBool(_ ids: [DesignBlockID], property: String, value: Bool) throws
```

Set a bool property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setBool(_:property:value:)-9wszn

```swift
func setBool(_ id: DesignBlockID, property: String, value: Bool) throws
```

Set a bool property of the given design block to the given value. On a linked text block, `text/automaticFontSizeEnabled` true fails with `BLOCK.LINKED_TEXT_AUTOMATIC_FONT_SIZE`. On a linked text block that has a next linked block, `text/clipLinesOutsideOfFrame` false fails with `BLOCK.LINKED_TEXT_BLOCK_NOT_LAST`. `id`

### setBrushStrokePoints(_:points:)

```swift
func setBrushStrokePoints(_ id: DesignBlockID, points: [BrushPoint]) throws
```

Sets the points of a brush stroke, in the content space of its fill. A position keeps 1/4096 of the fill’s resolution, and a pressure keeps 1/255. A stroke without a fill stores its points against a resolution of 1024 x 1024. `id`

### setCaptionStart(_:timeOffset:)

```swift
func setCaptionStart(_ id: DesignBlockID, timeOffset: Double) throws
```

Moves the start of a caption and keeps its end, as a trim of the start does. Each word keeps its time on the timeline, so a later start gives the words earlier times. A word before the new start keeps a negative time. The call adds one undo step. Unlike `setTimeOffset`, which moves the whole caption with its end and its words, this call keeps the end. `id`

### setClipped(_:clipped:)-4kkza

```swift
func setClipped(_ id: DesignBlockID, clipped: Bool) throws
```

Update a block’s clipped state. Only pages and page slices clip. Clipping any other block type throws an error, and unclipping it succeeds. A clipped page slice cuts the blocks that it owns at its folds and at the page edges with their bleed. A click beside the page still selects them. Required scope: “layer/clipping” `id`

### setClipped(_:clipped:)-4r8up

```swift
func setClipped(_ ids: [DesignBlockID], clipped: Bool) throws
```

Update a block’s clipped state. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A clipped page slice cuts the blocks that it owns at its folds and at the page edges with their bleed. A click beside the page still selects them. Required scope: “layer/clipping” `ids`

### setColor(_:property:color:)-1rp9z

```swift
func setColor(_ id: DesignBlockID, property: String, color: Color) throws
```

Set a color property of the given design block to the given value. `id`

### setColor(_:property:color:)-h07b

```swift
func setColor(_ ids: [DesignBlockID], property: String, color: Color) throws
```

Set a color property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setComponentProperty(_:name:value:)

```swift
func setComponentProperty(_ instance: DesignBlockID, name: String, value: String) throws
```

Sets a published property on an instance as text. This is an override. `instance`

### setContentFillHorizontalAlignment(_:alignment:)-4045b

```swift
func setContentFillHorizontalAlignment(_ id: DesignBlockID, alignment: HorizontalContentFillAlignment) throws
```

Set the horizontal alignment of the content fill inside the block. `id`

### setContentFillHorizontalAlignment(_:alignment:)-7nc90

```swift
func setContentFillHorizontalAlignment(_ ids: [DesignBlockID], alignment: HorizontalContentFillAlignment) throws
```

Set the horizontal alignment of the content fill inside the block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setContentFillMode(_:mode:)-8f5o9

```swift
func setContentFillMode(_ ids: [DesignBlockID], mode: ContentFillMode) throws
```

Set a block’s content fill mode. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/crop” `ids`

### setContentFillMode(_:mode:)-8zqp6

```swift
func setContentFillMode(_ id: DesignBlockID, mode: ContentFillMode) throws
```

Set a block’s content fill mode. Required scope: “layer/crop” `id`

### setContentFillVerticalAlignment(_:alignment:)-7qzah

```swift
func setContentFillVerticalAlignment(_ id: DesignBlockID, alignment: VerticalContentFillAlignment) throws
```

Set the vertical alignment of the content fill inside the block. `id`

### setContentFillVerticalAlignment(_:alignment:)-9jy4y

```swift
func setContentFillVerticalAlignment(_ ids: [DesignBlockID], alignment: VerticalContentFillAlignment) throws
```

Set the vertical alignment of the content fill inside the block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setCornerPin(_:quad:)

```swift
func setCornerPin(_ id: DesignBlockID, quad: [Float]) throws
```

Pin the four corners of a block’s frame onto a quad, so the block draws in perspective. The block keeps its position, size and rotation. The quad is stored in the `transform/cornerPin` properties as fractions of the frame, so a later resize keeps its shape. `id`

### setCropAspectRatioLocked(_:locked:)-3x37n

```swift
func setCropAspectRatioLocked(_ ids: [DesignBlockID], locked: Bool) throws
```

Set whether the crop aspect ratio should be locked for each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. When enabled, the block will have a FixedAspectRatioTag and crop handles will maintain aspect ratio. When disabled, the FixedAspectRatioTag will be removed and free resizing is allowed. Required scope: “layer/crop” `ids`

### setCropAspectRatioLocked(_:locked:)-5eagg

```swift
func setCropAspectRatioLocked(_ id: DesignBlockID, locked: Bool) throws
```

Set whether the crop aspect ratio should be locked for the given block. When enabled, the block will have a FixedAspectRatioTag and crop handles will maintain aspect ratio. When disabled, the FixedAspectRatioTag will be removed and free resizing is allowed. Required scope: “layer/crop” `id`

### setCropRotation(_:rotation:)-9arat

```swift
func setCropRotation(_ id: DesignBlockID, rotation: Float) throws
```

Set the crop rotation of the given design block. Required scope: “layer/crop” `id`

### setCropRotation(_:rotation:)-gqlk

```swift
func setCropRotation(_ ids: [DesignBlockID], rotation: Float) throws
```

Set the crop rotation of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/crop” `ids`

### setCropScaleRatio(_:scaleRatio:)-2pncx

```swift
func setCropScaleRatio(_ ids: [DesignBlockID], scaleRatio: Float) throws
```

Set the crop scale ratio of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. This will uniformly scale the content up or down. The center of the scale operation is the center of the crop frame. On a page with a bleed, the ratio and the center of the scale include the bleed. This needs the setting `page/imageFillCoversBleed`, which is on by default. Required scope: “layer/crop” `ids`

### setCropScaleRatio(_:scaleRatio:)-9cdqi

```swift
func setCropScaleRatio(_ id: DesignBlockID, scaleRatio: Float) throws
```

Set the crop scale ratio of the given design block. This will uniformly scale the content up or down. The center of the scale operation is the center of the crop frame. On a page with a bleed, the ratio and the center of the scale include the bleed. This needs the setting `page/imageFillCoversBleed`, which is on by default. Required scope: “layer/crop” `id`

### setCropScaleX(_:scaleX:)-30c9y

```swift
func setCropScaleX(_ id: DesignBlockID, scaleX: Float) throws
```

Set the crop scale in x direction of the given design block. Required scope: “layer/crop” `id`

### setCropScaleX(_:scaleX:)-6iiqe

```swift
func setCropScaleX(_ ids: [DesignBlockID], scaleX: Float) throws
```

Set the crop scale in x direction of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/crop” `ids`

### setCropScaleY(_:scaleY:)-3hfni

```swift
func setCropScaleY(_ ids: [DesignBlockID], scaleY: Float) throws
```

Set the crop scale in y direction of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/crop” `ids`

### setCropScaleY(_:scaleY:)-7pa6q

```swift
func setCropScaleY(_ id: DesignBlockID, scaleY: Float) throws
```

Set the crop scale in y direction of the given design block. Required scope: “layer/crop” `id`

### setCropTranslationX(_:translationX:)-17ht8

```swift
func setCropTranslationX(_ id: DesignBlockID, translationX: Float) throws
```

Set the crop translation in x direction of the given design block. Required scope: “layer/crop”

### setCropTranslationX(_:translationX:)-8eq0l

```swift
func setCropTranslationX(_ ids: [DesignBlockID], translationX: Float) throws
```

Set the crop translation in x direction of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/crop”

### setCropTranslationY(_:translationY:)-3q74s

```swift
func setCropTranslationY(_ ids: [DesignBlockID], translationY: Float) throws
```

Set the crop translation in y direction of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/crop” `ids`

### setCropTranslationY(_:translationY:)-sey3

```swift
func setCropTranslationY(_ id: DesignBlockID, translationY: Float) throws
```

Set the crop translation in y direction of the given design block. Required scope: “layer/crop” `id`

### setCustomShaderInputs(_:inputs:)-7kbjx

```swift
func setCustomShaderInputs(_ ids: [DesignBlockID], inputs: [CustomShaderInputBinding]) throws
```

Replaces the named inputs of every custom_shader effect or custom-shader transition of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setCustomShaderInputs(_:inputs:)-9op0l

```swift
func setCustomShaderInputs(_ block: DesignBlockID, inputs: [CustomShaderInputBinding]) throws
```

Replace the named inputs of a custom_shader effect or a custom-shader transition. For an effect, each source must identify an existing image fill, video fill, brush fill or audio block. A transition takes image fills only. Duplicate input names cause an error. A failed update preserves all previous bindings; a successful change resets the feedback state of an effect. An effect takes at most one audio block. The shader reads its sound in `iAudioLevel`, `iAudioSpectrum[32]` and `iAudioWaveform[64]`, before its volume, mute and fades. Without an audio block, these uniforms read the page as it plays. A texture channel that names the audio block causes an error when a pass reads it. `block`

### setCustomShaderProgram(_:id:)-2rnco

```swift
func setCustomShaderProgram(_ block: DesignBlockID, id: String) throws
```

Assign a registered program to a custom_shader effect or a custom-shader transition. An empty ID clears the assignment. A successful change resets the instance’s feedback state. `block`

### setCustomShaderProgram(_:id:)-5sxrl

```swift
func setCustomShaderProgram(_ ids: [DesignBlockID], id: String) throws
```

Assigns a registered program to every custom_shader effect or custom-shader transition of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setDouble(_:property:value:)-23k1r

```swift
func setDouble(_ id: DesignBlockID, property: String, value: Double) throws
```

Set a double property of the given design block to the given value. `id`

### setDouble(_:property:value:)-2re7z

```swift
func setDouble(_ ids: [DesignBlockID], property: String, value: Double) throws
```

Set a double property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setDropShadowBlurRadiusX(_:blurRadiusX:)-64081

```swift
func setDropShadowBlurRadiusX(_ id: DesignBlockID, blurRadiusX: Float) throws
```

Set the drop shadow’s blur radius on the X axis of the given design block. Required scope: “appearance/shadow” `id`

### setDropShadowBlurRadiusX(_:blurRadiusX:)-9cg92

```swift
func setDropShadowBlurRadiusX(_ ids: [DesignBlockID], blurRadiusX: Float) throws
```

Set the drop shadow’s blur radius on the X axis of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “appearance/shadow” `ids`

### setDropShadowBlurRadiusY(_:blurRadiusY:)-7oce2

```swift
func setDropShadowBlurRadiusY(_ ids: [DesignBlockID], blurRadiusY: Float) throws
```

Set the drop shadow’s blur radius on the Y axis of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “appearance/shadow” `ids`

### setDropShadowBlurRadiusY(_:blurRadiusY:)-ldj2

```swift
func setDropShadowBlurRadiusY(_ id: DesignBlockID, blurRadiusY: Float) throws
```

Set the drop shadow’s blur radius on the Y axis of the given design block. Required scope: “appearance/shadow” `id`

### setDropShadowClip(_:clip:)-28xru

```swift
func setDropShadowClip(_ ids: [DesignBlockID], clip: Bool) throws
```

Set the drop shadow’s clipping of the given design block. (Only applies to shapes.) Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “appearance/shadow” `ids`

### setDropShadowClip(_:clip:)-962mo

```swift
func setDropShadowClip(_ id: DesignBlockID, clip: Bool) throws
```

Set the drop shadow’s clipping of the given design block. (Only applies to shapes.) Required scope: “appearance/shadow” `id`

### setDropShadowColor(_:color:)-15cuh

```swift
func setDropShadowColor(_ id: DesignBlockID, color: Color) throws
```

Set the drop shadow color of the given design block. Required scope: “appearance/shadow” `id`

### setDropShadowColor(_:color:)-4xlo0

```swift
func setDropShadowColor(_ ids: [DesignBlockID], color: Color) throws
```

Set the drop shadow color of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “appearance/shadow” `ids`

### setDropShadowEnabled(_:enabled:)-3gjsk

```swift
func setDropShadowEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the drop shadow of the given design block. Required scope: “appearance/shadow” `id`

### setDropShadowEnabled(_:enabled:)-73wo1

```swift
func setDropShadowEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the drop shadow of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “appearance/shadow” `ids`

### setDropShadowOffsetX(_:offsetX:)-94bo6

```swift
func setDropShadowOffsetX(_ id: DesignBlockID, offsetX: Float) throws
```

Set the drop shadow’s X offset of the given design block. Required scope: “appearance/shadow” `id`

### setDropShadowOffsetX(_:offsetX:)-9olno

```swift
func setDropShadowOffsetX(_ ids: [DesignBlockID], offsetX: Float) throws
```

Set the drop shadow’s X offset of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “appearance/shadow” `ids`

### setDropShadowOffsetY(_:offsetY:)-5qcym

```swift
func setDropShadowOffsetY(_ id: DesignBlockID, offsetY: Float) throws
```

Set the drop shadow’s Y offset of the given design block. Required scope: “appearance/shadow” `id`

### setDropShadowOffsetY(_:offsetY:)-6mu81

```swift
func setDropShadowOffsetY(_ ids: [DesignBlockID], offsetY: Float) throws
```

Set the drop shadow’s Y offset of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “appearance/shadow” `ids`

### setDuration(_:duration:)-1h7y7

```swift
func setDuration(_ ids: [DesignBlockID], duration: Double) throws
```

Set the playback duration of each block in seconds. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The duration defines for how long the block is active in the scene during playback. If a duration is set on the page block, it becomes the duration source block. `ids`

### setDuration(_:duration:)-8rini

```swift
func setDuration(_ id: DesignBlockID, duration: Double) throws
```

Set the playback duration of the given block in seconds. The duration defines for how long the block is active in the scene during playback. If a duration is set on the page block, it becomes the duration source block. `id`

### setEffectEnabled(effectID:enabled:)

```swift
func setEffectEnabled(effectID: DesignBlockID, enabled: Bool) throws
```

Sets the enabled state of an ‘effect’ block. `effectID`

### setEffectEnabled(effectIDs:enabled:)

```swift
func setEffectEnabled(effectIDs: [DesignBlockID], enabled: Bool) throws
```

Sets the enabled state of every ‘effect’ block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `effectIDs`

### setEffectSource(effectID:source:)

```swift
func setEffectSource(effectID: DesignBlockID, source: DesignBlockID?) throws
```

Set the block that an ‘effect’ block reads, such as the map of a displacement map effect. The source still draws on its own. It is read without its position and rotation, and also when it is hidden. Required scope: “appearance/effect” on every block the effect is attached to. `effectID`

### setEnum(_:property:value:)-78dd7

```swift
func setEnum(_ ids: [DesignBlockID], property: String, value: String) throws
```

Set an enum property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Setting `scene/mode` to `Video` fails with `BLOCK.PAGE_SLICE_IN_VIDEO_SCENE` when the scene holds a page slice. `ids`

### setEnum(_:property:value:)-9wyhz

```swift
func setEnum(_ id: DesignBlockID, property: String, value: String) throws
```

Set an enum property of the given design block to the given value. Setting `scene/mode` to `Video` fails with `BLOCK.PAGE_SLICE_IN_VIDEO_SCENE` when the scene holds a page slice. On a linked text block, a `text/warpStyle` other than `None` fails with `BLOCK.LINKED_TEXT_TEXT_WARP`. A `text/writingMode` on a linked text block sets the writing mode of every linked block. With API scope enforcement enabled, changing `page/pageSliceAxis` requires `layer/resize` on the spread and on each of its page slices. `id`

### setFill(_:fill:)

```swift
func setFill(_ id: DesignBlockID, fill: DesignBlockID) throws
```

Sets the block containing the fill properties of the given block. On a later linked block, the call changes the fill of the first linked block. It needs `fill/change` on both blocks, and `fill/changeType` on the first block. `id`

### setFillEnabled(_:enabled:)-334a3

```swift
func setFillEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the fill of the given design block. On a later linked block, the call changes the fill of the first linked block. It needs the scope on both blocks. Required scope: “fill/change” `id`

### setFillEnabled(_:enabled:)-4oixt

```swift
func setFillEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the fill of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “fill/change” `ids`

### setFillOverprint(_:overprint:)-4rbzm

```swift
func setFillOverprint(_ ids: [DesignBlockID], overprint: Bool) throws
```

Mark the fill of the given design block as overprint for PDF export. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setFillOverprint(_:overprint:)-98igm

```swift
func setFillOverprint(_ id: DesignBlockID, overprint: Bool) throws
```

Mark the fill of the given design block as overprint for PDF export. `id`

### setFillSolidColor(_:r:g:b:a:)-3wug0

```swift
func setFillSolidColor(_ ids: [DesignBlockID], r: Float, g: Float, b: Float, a: Float = 1) throws
```

Set the fill color of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “fill/change” `ids`

### setFillSolidColor(_:r:g:b:a:)-ufn9

```swift
func setFillSolidColor(_ id: DesignBlockID, r: Float, g: Float, b: Float, a: Float = 1) throws
```

Set the fill color of the given design block. On a later linked block, the call changes the fill of the first linked block. It needs the scope on both blocks. Required scope: “fill/change” `id`

### setFlipHorizontal(_:flip:)-6knzj

```swift
func setFlipHorizontal(_ ids: [DesignBlockID], flip: Bool) throws
```

Update a block’s horizontal flip. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A listed block whose ancestor is listed too is skipped, so it flips once, with its ancestor. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. The block is mirrored around the center of its frame, so its rendered bounds…

### setFlipHorizontal(_:flip:)-7it3g

```swift
func setFlipHorizontal(_ id: DesignBlockID, flip: Bool) throws
```

Update a block’s horizontal flip. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. A flip to the current value changes nothing and runs no update. The block is mirrored around the center of its frame, so its rendered bounds do not move. For a block without rotation, anchor or skew, turning the flip on moves `getPositionX(_:)` and `getFrameX(_:)` to the visual right edge (x + width). Turning it off moves them back. `getGlobalBoundingBoxX(_:)` stays the same. Required scope…

### setFlipVertical(_:flip:)-2wiwv

```swift
func setFlipVertical(_ id: DesignBlockID, flip: Bool) throws
```

Update a block’s vertical flip. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. A flip to the current value changes nothing and runs no update. The block is mirrored around the center of its frame, so its rendered bounds do not move. For a block without rotation, anchor or skew, turning the flip on moves `getPositionY(_:)` and `getFrameY(_:)` to the visual bottom edge (y + height). Turning it off moves them back. `getGlobalBoundingBoxY(_:)` stays the same. Required scope…

### setFlipVertical(_:flip:)-6g8vp

```swift
func setFlipVertical(_ ids: [DesignBlockID], flip: Bool) throws
```

Update a block’s vertical flip. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A listed block whose ancestor is listed too is skipped, so it flips once, with its ancestor. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. The block is mirrored around the center of its frame, so its rendered bounds d…

### setFloat(_:property:value:)-4qfsq

```swift
func setFloat(_ id: DesignBlockID, property: String, value: Float) throws
```

Set a float property of the given design block to the given value. The alpha of a color property, such as `"fill/color/value/alpha"`, sets only the alpha of that color, from 0 to 1. A CMYK, spot or Gray color has no alpha, so any other value than 1 throws `BLOCK.COLOR_ALPHA_UNSUPPORTED`. `id`

### setFloat(_:property:value:)-5nysx

```swift
func setFloat(_ ids: [DesignBlockID], property: String, value: Float) throws
```

Set a float property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setFont(_:fontFileURL:typeface:)-602rz

```swift
func setFont(_ id: DesignBlockID, fontFileURL: URL, typeface: Typeface) throws
```

Sets the given font and typeface for the text block. Existing formatting is reset. Required scope: “text/character” `id`

### setFont(_:fontFileURL:typeface:)-9ceti

```swift
func setFont(_ ids: [DesignBlockID], fontFileURL: URL, typeface: Typeface) throws
```

Sets the given font and typeface for the text block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Existing formatting is reset. Required scope: “text/character” `ids`

### setFontRequest(_:request:)

```swift
func setFontRequest(_ ids: [DesignBlockID], request: FontRequest) throws
```

Stores a runtime font request for each block and starts resolution. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The request is preserved through load/save even when unavailable. Existing URI font APIs retain their behavior. Resolution is asynchronous. Await `forceLoadResources` before measuring or exporting. Substitution can change layout; metric-compatible substitution is not provided. Required scope: “text/character”. `ids`

### setFontRequest(_:request:in:)

```swift
func setFontRequest(_ id: DesignBlockID, request: FontRequest, in subrange: Range<String.Index>? = nil) throws
```

Stores a runtime font request for this block or text range and starts resolution. The request is preserved through load/save even when unavailable. Existing URI font APIs retain their behavior. Resolution is asynchronous. Await `forceLoadResources` before measuring or exporting. Substitution can change layout; metric-compatible substitution is not provided. Required scope: “text/character”. `id`

### setGradientColorStops(_:property:colors:)-528i2

```swift
func setGradientColorStops(_ ids: [DesignBlockID], property: String, colors: [GradientColorStop]) throws
```

Set a gradient color stops property of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setGradientColorStops(_:property:colors:)-9gzvg

```swift
func setGradientColorStops(_ id: DesignBlockID, property: String, colors: [GradientColorStop]) throws
```

Set a gradient color stops property of the given design block. `id`

### setHeight(_:value:maintainCrop:)-4hsgm

```swift
func setHeight(_ id: DesignBlockID, value: Float, maintainCrop: Bool = false) throws
```

Update a block’s height and optionally maintain the crop. A height in the mode `.auto` of a block with a compound shape stretches the shape. The mode stays `.auto`. A new height of a page with page slices goes to every page slice on a horizontal axis. On a vertical axis, it goes to the last page slice. A page slice that this shrinks stops at 25 pixels at the DPI of the scene. So the page can end up higher than asked. A height of 0 or less on a page slice fails with `BLOCK.PAGE_SLICE_SIZE_INVALID`. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not allow the scope “layer/resize”. If the crop is mainta…

### setHeight(_:value:maintainCrop:)-67hgo

```swift
func setHeight(_ ids: [DesignBlockID], value: Float, maintainCrop: Bool = false) throws
```

Update a block’s height and optionally maintain the crop. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A height in the mode `.auto` of a block with a compound shape stretches the shape. The mode stays `.auto`. A new height of a page with page slices goes to every page slice on a horizontal axis. On a vertical axis, it goes to the last page slice. A page slice that this shrinks stops at 25 pixels at the DPI of the scene. So the page can end up higher than asked. A height of 0 or less on a page slice fails with `BLOC…

### setHeightMode(_:mode:)-615j1

```swift
func setHeightMode(_ id: DesignBlockID, mode: SizeMode) throws
```

Set a block’s mode for its height. A switch between Absolute and Percent keeps the stored height and reads it in the new mode. Set the height after the mode, without `maintainCrop`: otherwise the crop is adjusted from the size that the old number has in the new mode. A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with `BLOCK.PAGE_SLICE_SIZE_MODE_INVALID`. A block whose shape is a compound shape keeps its laid-out height when its height leaves the Auto mode. Note that this triggers an internal update. The Auto mode on a linked text block that has a next linked block fails with `BLOCK.LINKED_TEXT_BLOCK_NOT_LAST`. Required scope: “layer/resize”…

### setHeightMode(_:mode:)-7avpf

```swift
func setHeightMode(_ ids: [DesignBlockID], mode: SizeMode) throws
```

Set a block’s mode for its height. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A switch between Absolute and Percent keeps the stored height and reads it in the new mode. Set the height after the mode, without `maintainCrop`: otherwise the crop is adjusted from the size that the old number has in the new mode. A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with `BLOCK.PAGE_SLICE_SIZE_MODE_INVALID`. A block whose shape is a compound shape keeps its laid-out height w…

### setHovered(_:hovered:)

```swift
func setHovered(_ id: DesignBlockID, hovered: Bool) throws
```

Show or remove the hover highlight on a block, as a pointer over it would. Setting it to `true` removes the hover from every other block. Fails for invalid blocks and for blocks that cannot be selected. `id`

### setInAnimation(_:animation:)

```swift
func setInAnimation(_ id: DesignBlockID, animation: DesignBlockID) throws
```

Set the “in” animation of the given block. `id`

### setIncludedInExport(_:enabled:)-2o9lj

```swift
func setIncludedInExport(_ id: DesignBlockID, enabled: Bool) throws
```

Set whether you want the given design block to be included in exported result. A PDF export gives no page for a page that is not included, and with `exportPdfPageSlices` none for such a page slice. Every export leaves out the content that such a page slice owns, except a block that spans the page slices. A PDF export fails when no page is left. `id`

### setIncludedInExport(_:enabled:)-3vlmo

```swift
func setIncludedInExport(_ ids: [DesignBlockID], enabled: Bool) throws
```

Set whether you want the given design block to be included in exported result. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setInstanceVariant(_:name:value:)-14vft

```swift
func setInstanceVariant(_ ids: [DesignBlockID], name: String, value: String) throws
```

Switches every instance of a list to the variant with this property value, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setInstanceVariant(_:name:value:)-lrb

```swift
func setInstanceVariant(_ instance: DesignBlockID, name: String, value: String) throws
```

Switches an instance to the variant with this property value. Overrides stay, and layers match by name. `instance`

### setInt(_:property:value:)-5s6q2

```swift
func setInt(_ id: DesignBlockID, property: String, value: Int) throws
```

Set an int property of the given design block to the given value.

### setInt(_:property:value:)-72vmr

```swift
func setInt(_ ids: [DesignBlockID], property: String, value: Int) throws
```

Set an int property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing.

### setKeyframes(_:property:keyframes:mode:)-44nvz

```swift
func setKeyframes(_ ids: [DesignBlockID], property: String, keyframes: [Keyframe], mode: TrackMode = .absolute) throws
```

Set the keyframes of a property of every block of a list, all or nothing. Every block gets the same keyframes. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setKeyframes(_:property:keyframes:mode:)-75hnc

```swift
func setKeyframes(_ id: DesignBlockID, property: String, keyframes: [Keyframe], mode: TrackMode = .absolute) throws
```

Replace the keyframes of a block property. Keyframe times are normalized over the clock of the block, 0 at its start and 1 at its end. The clock is the duration of the block, or its video after [`setKeyframeTimeBase(_:timeBase:)`](./setkeyframetimebase(_:timebase:)-3l0dl.md). A time before 0 or after 1 lies outside the block. A split leaves such keyframes on each half, so the segment across the cut keeps its curve. The engine sorts the keyframes by time. Setting the static value of the property does not change its keyframes. The keyframes belong to the block that owns the property. Replacing a fill, shape or effect does not move them to the new block. Scaling the block or changing the desig…

### setKeyframeTimeBase(_:timeBase:)-3l0dl

```swift
func setKeyframeTimeBase(_ id: DesignBlockID, timeBase: TimeBase) throws
```

Set the clock that the keyframes of a block run over. On [`TimeBase.block`](../timebase/block.md), keyframe times are normalized over the block’s playback duration. On [`TimeBase.media`](../timebase/media.md), they are normalized over the total duration of the video that the block shows, so each keyframe stays on its video frame when the video is trimmed, split, sped up or loops. The clock covers every keyframe track of the block. Its fill, shape and effects keep their own clock. Removing the last track of the block sets its clock back to [`TimeBase.block`](../timebase/block.md). A switch moves the keyframe times, so each keyframe stays at its moment in the first pass of the clip through it…

### setKeyframeTimeBase(_:timeBase:)-7tw9r

```swift
func setKeyframeTimeBase(_ ids: [DesignBlockID], timeBase: TimeBase) throws
```

Set the clock that the keyframes of every block of a list run over, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setKind(_:kind:)-1fep6

```swift
func setKind(_ ids: [DesignBlockID], kind: String) throws
```

Set the kind of each block, fails if the block is invalid. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setKind(_:kind:)-65nfp

```swift
func setKind(_ id: DesignBlockID, kind: String) throws
```

Set the kind of the given block, fails if the block is invalid. On a block that is linked to other text blocks, the kind `pageTitle` fails with `BLOCK.LINKED_TEXT_PAGE_TITLE`. `id`

### setLoopAnimation(_:animation:)

```swift
func setLoopAnimation(_ id: DesignBlockID, animation: DesignBlockID) throws
```

Set the “loop” animation of the given block. `id`

### setLooping(_:looping:)-33vh9

```swift
func setLooping(_ id: DesignBlockID, looping: Bool) throws
```

Set whether the block should start from the beginning again or stop. `id`

### setLooping(_:looping:)-4tb9i

```swift
func setLooping(_ ids: [DesignBlockID], looping: Bool) throws
```

Set whether the block should start from the beginning again or stop. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setMatte(_:source:mode:keepSourceVisible:)

```swift
func setMatte(_ id: DesignBlockID, source: DesignBlockID?, mode: MatteMode = .alpha, keepSourceVisible: Bool = false) throws
```

Mask a block with the rendered alpha or luminance of another block, like a track matte. A block used as a matte source is not drawn or hit on its own, unless `keepSourceVisible` is `true`. A source that one matte keeps visible and another does not is not drawn on its own. If the source draws nothing, for example because it is hidden or outside its time range, an alpha or luma matte hides the block and an inverted matte shows it whole. SVG export does not apply mattes, so a matted block exports whole. Required scope: “layer/clipping” on the block, and “layer/visibility” on the source when the source stops drawing on its own. `id`

### setMetadata(_:key:value:)-56hez

```swift
func setMetadata(_ id: DesignBlockID, key: String, value: String) throws
```

Set a metadata value of a block identified by a key. If the key does not exist, yet, it will be added. `id`

### setMetadata(_:key:value:)-94p6g

```swift
func setMetadata(_ ids: [DesignBlockID], key: String, value: String) throws
```

Set a metadata value of a block identified by a key. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. If the key does not exist, yet, it will be added. `ids`

### setMuted(_:muted:)-2ozfw

```swift
func setMuted(_ id: DesignBlockID, muted: Bool) throws
```

Set whether the audio of the block is muted. `id`

### setMuted(_:muted:)-7m8ew

```swift
func setMuted(_ ids: [DesignBlockID], muted: Bool) throws
```

Set whether the audio of the block is muted. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setName(_:name:)-2bzh8

```swift
func setName(_ ids: [DesignBlockID], name: String) throws
```

Update a block’s name. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setName(_:name:)-gt69

```swift
func setName(_ id: DesignBlockID, name: String) throws
```

Update a block’s name. `id`

### setNativePixelBuffer(_:buffer:)

```swift
func setNativePixelBuffer(_ id: DesignBlockID, buffer: CVPixelBuffer) throws
```

Update the pixels of the given pixel stream fill block. `id`

### setOpacity(_:value:)-789cd

```swift
func setOpacity(_ id: DesignBlockID, value: Float) throws
```

Set the opacity of the given design block. Required scope: “layer/opacity” `id`

### setOpacity(_:value:)-9o7tp

```swift
func setOpacity(_ ids: [DesignBlockID], value: Float) throws
```

Set the opacity of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/opacity” `ids`

### setOutAnimation(_:animation:)

```swift
func setOutAnimation(_ id: DesignBlockID, animation: DesignBlockID) throws
```

Set the “out” animation of the given block. `id`

### setPageDurationSource(_:id:)

```swift
func setPageDurationSource(_ page: DesignBlockID, id: DesignBlockID) throws
```

Set a block as duration source so that the overall page duration is automatically determined by this. If no defining block is set, the page duration is calculated over all children. Only one block per page can be marked as duration source. Will automatically unmark the previously marked. Note: This is only supported for blocks that have a duration. `page`

### setPlaceholderBehaviorEnabled(_:enabled:)-51pca

```swift
func setPlaceholderBehaviorEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the placeholder behavior for a block. `id`

### setPlaceholderBehaviorEnabled(_:enabled:)-8oddh

```swift
func setPlaceholderBehaviorEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the placeholder behavior for a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setPlaceholderControlsButtonEnabled(_:enabled:)-bxrh

```swift
func setPlaceholderControlsButtonEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the visibility of the placeholder button for a block. `id`

### setPlaceholderControlsButtonEnabled(_:enabled:)-gk9a

```swift
func setPlaceholderControlsButtonEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the visibility of the placeholder button for a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setPlaceholderControlsOverlayEnabled(_:enabled:)-5vbd3

```swift
func setPlaceholderControlsOverlayEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the visibility of the placeholder overlay pattern for a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setPlaceholderControlsOverlayEnabled(_:enabled:)-9ejcx

```swift
func setPlaceholderControlsOverlayEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the visibility of the placeholder overlay pattern for a block. `id`

### setPlaceholderEnabled(_:enabled:)-1sbul

```swift
func setPlaceholderEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the placeholder function for a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setPlaceholderEnabled(_:enabled:)-6n7py

```swift
func setPlaceholderEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the placeholder function for a block. `id`

### setPlaybackSpeed(_:speed:)-1o5y9

```swift
func setPlaybackSpeed(_ ids: [DesignBlockID], speed: Float) throws
```

Set the playback speed multiplier for each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setPlaybackSpeed(_:speed:)-6wecf

```swift
func setPlaybackSpeed(_ id: DesignBlockID, speed: Float) throws
```

Set the playback speed multiplier for the given block. `id`

### setPlaybackTime(_:time:)-3j0ve

```swift
func setPlaybackTime(_ id: DesignBlockID, time: Double) throws
```

Set the playback time of the given block. `id`

### setPlaybackTime(_:time:)-91ih6

```swift
func setPlaybackTime(_ ids: [DesignBlockID], time: Double) throws
```

Set the playback time of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setPlaying(_:enabled:)

```swift
func setPlaying(_ id: DesignBlockID, enabled: Bool) throws
```

Set whether the block should be during active playback. `id`

### setPositionX(_:value:)-562vd

```swift
func setPositionX(_ id: DesignBlockID, value: Float) throws
```

Update a block’s x position. The position refers to the block’s local space, relative to its parent with the origin at the top left. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `id`

### setPositionX(_:value:)-9tp5f

```swift
func setPositionX(_ ids: [DesignBlockID], value: Float) throws
```

Update a block’s x position. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The position refers to the block’s local space, relative to its parent with the origin at the top left. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `ids`

### setPositionXMode(_:mode:)-18izt

```swift
func setPositionXMode(_ id: DesignBlockID, mode: PositionMode) throws
```

Set a block’s mode for its x position. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `id`

### setPositionXMode(_:mode:)-3buet

```swift
func setPositionXMode(_ ids: [DesignBlockID], mode: PositionMode) throws
```

Set a block’s mode for its x position. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `ids`

### setPositionY(_:value:)-1ljk0

```swift
func setPositionY(_ id: DesignBlockID, value: Float) throws
```

Update a block’s y position. The position refers to the block’s local space, relative to its parent with the origin at the top left. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `id`

### setPositionY(_:value:)-2lqg4

```swift
func setPositionY(_ ids: [DesignBlockID], value: Float) throws
```

Update a block’s y position. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The position refers to the block’s local space, relative to its parent with the origin at the top left. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `ids`

### setPositionYMode(_:mode:)-2hzm3

```swift
func setPositionYMode(_ id: DesignBlockID, mode: PositionMode) throws
```

Set a block’s mode for its y position. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `id`

### setPositionYMode(_:mode:)-515bp

```swift
func setPositionYMode(_ ids: [DesignBlockID], mode: PositionMode) throws
```

Set a block’s mode for its y position. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one. Required scope: “layer/move” `ids`

### setRotation(_:radians:)-3r97r

```swift
func setRotation(_ ids: [DesignBlockID], radians: Float) throws
```

Update a block’s rotation. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. Required scope: “layer/rotate” `ids`

### setRotation(_:radians:)-5zc4i

```swift
func setRotation(_ id: DesignBlockID, radians: Float) throws
```

Update a block’s rotation. With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. Required scope: “layer/rotate” `id`

### setScopeEnabled(_:key:enabled:)-3k287

```swift
func setScopeEnabled(_ id: DesignBlockID, key: String, enabled: Bool) throws
```

Enable or disable a scope for a given block. `id`

### setScopeEnabled(_:key:enabled:)-9y2ii

```swift
func setScopeEnabled(_ ids: [DesignBlockID], key: String, enabled: Bool) throws
```

Enable or disable a scope for every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setSelected(_:selected:)-40g49

```swift
func setSelected(_ id: DesignBlockID, selected: Bool) throws
```

Update the selection state of a block. `id`

### setSelected(_:selected:)-6cwgo

```swift
func setSelected(_ ids: [DesignBlockID], selected: Bool) throws
```

Update the selection state of a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setShape(_:shape:)

```swift
func setShape(_ id: DesignBlockID, shape: DesignBlockID) throws
```

Sets the block containing the shape properties of the given block. Note that the previous shape block is not destroyed automatically. A page with page slices takes only a rect shape. A page slice takes no line shape. The shape of a block in a component instance, and each part of it, cannot become the shape of another block (`BLOCK.INSTANCE_STRUCTURE_LOCKED`). Edit the component instead. A new shape can replace the compound shape of a block whose width or height mode is Auto. That axis then keeps its laid-out length in the Absolute mode. Note that this triggers an internal update. Required scope: “shape/change” `id`

### setSoloPlaybackEnabled(_:enabled:)

```swift
func setSoloPlaybackEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Set whether the given block or fill should play its contents while the rest of the scene remains paused. `id`

### setSourceSet(_:property:sourceSet:)-23p0q

```swift
func setSourceSet(_ ids: [DesignBlockID], property: String, sourceSet: [Source]) throws
```

Set the source set of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The crop and content fill mode of the associated block will be set to the default values. `ids`

### setSourceSet(_:property:sourceSet:)-2ak5b

```swift
func setSourceSet(_ id: DesignBlockID, property: String, sourceSet: [Source]) throws
```

Set the source set of the given block. The crop and content fill mode of the associated block will be set to the default values. `id`

### setState(_:state:)-3awr4

```swift
func setState(_ ids: [DesignBlockID], state: BlockState) throws
```

Sets the state of every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setState(_:state:)-4kibb

```swift
func setState(_ id: DesignBlockID, state: BlockState) throws
```

Set the state of a block. `id`

### setString(_:property:value:)-4c2tc

```swift
func setString(_ id: DesignBlockID, property: String, value: String) throws
```

Set a string property of the given design block to the given value. `id`

### setString(_:property:value:)-z1wc

```swift
func setString(_ ids: [DesignBlockID], property: String, value: String) throws
```

Set a string property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setStrokeColor(_:color:)-1tjf1

```swift
func setStrokeColor(_ id: DesignBlockID, color: Color) throws
```

Set the stroke color of the given design block. Required scope: “stroke/change” `id`

### setStrokeColor(_:color:)-80w8u

```swift
func setStrokeColor(_ ids: [DesignBlockID], color: Color) throws
```

Set the stroke color of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setStrokeCornerGeometry(_:cornerGeometry:)-37xph

```swift
func setStrokeCornerGeometry(_ ids: [DesignBlockID], cornerGeometry: StrokeCornerGeometry) throws
```

Set the stroke corner geometry of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setStrokeCornerGeometry(_:cornerGeometry:)-5w6ro

```swift
func setStrokeCornerGeometry(_ id: DesignBlockID, cornerGeometry: StrokeCornerGeometry) throws
```

Set the stroke corner geometry of the given design block. Required scope: “stroke/change” `id`

### setStrokeDashArray(_:dashArray:)-2yl02

```swift
func setStrokeDashArray(_ ids: [DesignBlockID], dashArray: [Float]) throws
```

Set a custom dash pattern for the given design block’s stroke. Semantics match Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. SVG’s `stroke-dasharray`: alternating on/off lengths in design-unit space. When the pattern is non-empty it overrides the preset implied by `StrokeStyle`. Pass an empty array to fall back to the preset. Required scope: “stroke/change” `ids`

### setStrokeDashArray(_:dashArray:)-5fuy0

```swift
func setStrokeDashArray(_ id: DesignBlockID, dashArray: [Float]) throws
```

Set a custom dash pattern for the given design block’s stroke. Semantics match SVG’s `stroke-dasharray`: alternating on/off lengths in design-unit space. When the pattern is non-empty it overrides the preset implied by `StrokeStyle`. Pass an empty array to fall back to the preset. Required scope: “stroke/change” `id`

### setStrokeDashEndCap(_:cap:)-5yqih

```swift
func setStrokeDashEndCap(_ ids: [DesignBlockID], cap: StrokeCap) throws
```

Set the cap geometry at the trailing edge of each dash piece (excluding the line’s Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. actual end). Only takes effect when a dash pattern is active. Distinct from `setStrokeEndCap(_:cap:)`, which only applies to the end of the open path itself. Required scope: “stroke/change” `ids`

### setStrokeDashEndCap(_:cap:)-7d0i1

```swift
func setStrokeDashEndCap(_ id: DesignBlockID, cap: StrokeCap) throws
```

Set the cap geometry at the trailing edge of each dash piece (excluding the line’s actual end). Only takes effect when a dash pattern is active. Distinct from `setStrokeEndCap(_:cap:)`, which only applies to the end of the open path itself. Required scope: “stroke/change” `id`

### setStrokeDashOffset(_:dashOffset:)-3ohxk

```swift
func setStrokeDashOffset(_ id: DesignBlockID, dashOffset: Float) throws
```

Set the dash offset of the given design block’s stroke. Semantics match SVG’s `stroke-dashoffset`. Ignored when the custom dash pattern is empty. Required scope: “stroke/change” `id`

### setStrokeDashOffset(_:dashOffset:)-ctak

```swift
func setStrokeDashOffset(_ ids: [DesignBlockID], dashOffset: Float) throws
```

Set the dash offset of the given design block’s stroke. Semantics match SVG’s Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `stroke-dashoffset`. Ignored when the custom dash pattern is empty. Required scope: “stroke/change” `ids`

### setStrokeDashStartCap(_:cap:)-6dkn0

```swift
func setStrokeDashStartCap(_ id: DesignBlockID, cap: StrokeCap) throws
```

Set the cap geometry at the leading edge of each dash piece (excluding the line’s actual start). Only takes effect when a dash pattern is active. Distinct from `setStrokeStartCap(_:cap:)`, which only applies to the start of the open path itself. Required scope: “stroke/change” `id`

### setStrokeDashStartCap(_:cap:)-nnxo

```swift
func setStrokeDashStartCap(_ ids: [DesignBlockID], cap: StrokeCap) throws
```

Set the cap geometry at the leading edge of each dash piece (excluding the line’s Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. actual start). Only takes effect when a dash pattern is active. Distinct from `setStrokeStartCap(_:cap:)`, which only applies to the start of the open path itself. Required scope: “stroke/change” `ids`

### setStrokeEnabled(_:enabled:)-7uzc

```swift
func setStrokeEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable the stroke of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setStrokeEnabled(_:enabled:)-9v0tj

```swift
func setStrokeEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable the stroke of the given design block. Required scope: “stroke/change” `id`

### setStrokeEndCap(_:cap:)-142v5

```swift
func setStrokeEndCap(_ ids: [DesignBlockID], cap: StrokeCap) throws
```

Set the cap geometry at the end of an open stroked path. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setStrokeEndCap(_:cap:)-2s6s4

```swift
func setStrokeEndCap(_ id: DesignBlockID, cap: StrokeCap) throws
```

Set the cap geometry at the end of an open stroked path. Required scope: “stroke/change” `id`

### setStrokeFill(_:fill:)

```swift
func setStrokeFill(_ id: DesignBlockID, fill: DesignBlockID?) throws
```

Paints the stroke of the given block with a fill block, for example a gradient, instead of the stroke color. Color, gradient, stripe and image fills are supported; video and pixel stream fills are rejected. An image covers the frame of the block and the part of the stroke outside it. The crop, the effects and the blur of the block apply only to its fill. `id`

### setStrokeOverprint(_:overprint:)-474fq

```swift
func setStrokeOverprint(_ ids: [DesignBlockID], overprint: Bool) throws
```

Mark the stroke of the given design block as overprint for PDF export. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setStrokeOverprint(_:overprint:)-8o8xq

```swift
func setStrokeOverprint(_ id: DesignBlockID, overprint: Bool) throws
```

Mark the stroke of the given design block as overprint for PDF export. `id`

### setStrokePosition(_:position:)-1midd

```swift
func setStrokePosition(_ id: DesignBlockID, position: StrokePosition) throws
```

Set the stroke position of the given design block. Required scope: “stroke/change” `id`

### setStrokePosition(_:position:)-5lk7j

```swift
func setStrokePosition(_ ids: [DesignBlockID], position: StrokePosition) throws
```

Set the stroke position of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setStrokeStartCap(_:cap:)-2eq7s

```swift
func setStrokeStartCap(_ ids: [DesignBlockID], cap: StrokeCap) throws
```

Set the cap geometry at the start of an open stroked path. Pair with Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. remains as a both-ends shortcut. Required scope: “stroke/change” `ids`

### setStrokeStartCap(_:cap:)-2zg3l

```swift
func setStrokeStartCap(_ id: DesignBlockID, cap: StrokeCap) throws
```

Set the cap geometry at the start of an open stroked path. Pair with remains as a both-ends shortcut. Required scope: “stroke/change” `id`

### setStrokeStyle(_:style:)-3ql00

```swift
func setStrokeStyle(_ ids: [DesignBlockID], style: StrokeStyle) throws
```

Set the stroke style of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setStrokeStyle(_:style:)-4yxvw

```swift
func setStrokeStyle(_ id: DesignBlockID, style: StrokeStyle) throws
```

Set the stroke style of the given design block. Required scope: “stroke/change” `id`

### setStrokeWidth(_:width:)-7jzi2

```swift
func setStrokeWidth(_ ids: [DesignBlockID], width: Float) throws
```

Set the stroke width of the given design block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. When the dash pattern is a preset’s pattern at the old width, it is scaled to the new width. Any other dash pattern keeps its lengths. Required scope: “stroke/change” `ids`

### setStrokeWidth(_:width:)-7tlgb

```swift
func setStrokeWidth(_ id: DesignBlockID, width: Float) throws
```

Set the stroke width of the given design block. When the dash pattern is a preset’s pattern at the old width, it is scaled to the new width. Any other dash pattern keeps its lengths. Required scope: “stroke/change” `id`

### setTextAllowedTypefaces(_:typefaceNames:)

```swift
func setTextAllowedTypefaces(_ id: DesignBlockID, typefaceNames: [String]) throws
```

Sets the typefaces that a font change may give the text block. `setFont`, `setTypeface` and a bound typeface variable then throw for any other typeface. The current font stays as it is. `id`

### setTextArtwork(_:artwork:)

```swift
func setTextArtwork(_ id: DesignBlockID, artwork: TextArtwork?) throws
```

Sets or clears artwork that renders and animates with a text block. `id`

### setTextBackgroundColor(_:color:)

```swift
func setTextBackgroundColor(_ ids: [DesignBlockID], color: Color) throws
```

Changes the background color of the text to the given color, and turns the background on. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The background is drawn as a rectangle behind each affected text run, or as a band along the curve for text on a path. A fully transparent color keeps the background on. To remove the background, call `setTextBackgroundColorEnabled(_:enabled:)` with `false`. The run background is independent of the block-level background color (“backgroundColor/color”); it is drawn on top of the blo…

### setTextBackgroundColor(_:color:in:)

```swift
func setTextBackgroundColor(_ id: DesignBlockID, color: Color, in subrange: Range<String.Index>? = nil) throws
```

Changes the background color of the text in the selected range to the given color, and turns the background of the range on. The background is drawn as a rectangle behind each affected text run, or as a band along the curve for text on a path. A fully transparent color keeps the background on. To remove the background, call `setTextBackgroundColorEnabled(_:enabled:in:)` with `false`. Unlike `setTextStrokeColor(_:color:in:)`, this also turns the background on. The run background is independent of the block-level background color (“backgroundColor/color”); it is drawn on top of the block-level background. Required scope: “fill/change” `id`

### setTextBackgroundColorEnabled(_:enabled:)

```swift
func setTextBackgroundColorEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Turns the background of the whole text of each block on or off. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “fill/change” `ids`

### setTextBackgroundColorEnabled(_:enabled:in:)

```swift
func setTextBackgroundColorEnabled(_ id: DesignBlockID, enabled: Bool, in subrange: Range<String.Index>? = nil) throws
```

Turns the background of the text in the selected range on or off. Turning it off keeps its color, and turning it on again restores that color. Text that has no background gets the default color, sRGB (1, 0.921, 0.231, 1), when it turns on. Turning off a fully transparent black removes the background, so turning it on again gives the default color. Required scope: “fill/change” `id`

### setTextBaselineShift(_:baselineShift:)

```swift
func setTextBaselineShift(_ ids: [DesignBlockID], baselineShift: Float) throws
```

Sets the baseline shift for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Moves the glyphs of the range up from the baseline, or down for a negative value. The line height does not change. Required scope: “text/character” `ids`

### setTextBaselineShift(_:baselineShift:in:)

```swift
func setTextBaselineShift(_ id: DesignBlockID, baselineShift: Float, in subrange: Range<String.Index>? = nil) throws
```

Sets the baseline shift for a grapheme range. Moves the glyphs of the range up from the baseline, or down for a negative value. The line height does not change. Required scope: “text/character” `id`

### setTextCase(_:textCase:)

```swift
func setTextCase(_ ids: [DesignBlockID], textCase: TextCase) throws
```

Sets the given text case for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextCase(_:textCase:in:)

```swift
func setTextCase(_ id: DesignBlockID, textCase: TextCase, in subrange: Range<String.Index>? = nil) throws
```

Sets the given text case for the selected range of text. Required scope: “text/character” `id`

### setTextColor(_:color:)

```swift
func setTextColor(_ ids: [DesignBlockID], color: Color) throws
```

Changes the color of the text to the given color. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “fill/change” `ids`

### setTextColor(_:color:in:)

```swift
func setTextColor(_ id: DesignBlockID, color: Color, in subrange: Range<String.Index>? = nil) throws
```

Changes the color of the text in the selected range to the given color. A range that covers the whole text replaces a gradient, image or video fill of the block with a solid fill of the color. Required scope: “fill/change” `id`

### setTextCursorAtScreenPoint(_:)

```swift
func setTextCursorAtScreenPoint(_ point: CGPoint) throws
```

Place the text cursor at a point on the screen, as a press there does in the Text edit mode. The screen space is the one of [`findBlocksAtScreenPoint(_:)`](./findblocksatscreenpoint(_:).md). `point`

### setTextCursorRange(_:)

```swift
func setTextCursorRange(_ range: Range<String.Index>) throws
```

Sets the text cursor range (selection) within the text block that is currently being edited. `range`

### setTextDecoration(_:config:)

```swift
func setTextDecoration(_ ids: [DesignBlockID], config: TextDecorationConfig) throws
```

Sets the text decoration for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextDecoration(_:config:in:)

```swift
func setTextDecoration(_ id: DesignBlockID, config: TextDecorationConfig, in subrange: Range<String.Index>? = nil) throws
```

Sets the text decoration for the selected range of text. Required scope: “text/character” `id`

### setTextFontSize(_:fontSize:)

```swift
func setTextFontSize(_ ids: [DesignBlockID], fontSize: Float) throws
```

Sets the given text font size for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. If the font size is applied to the entire text block, its font size property will be updated. Required scope: “text/character” `ids`

### setTextFontSize(_:fontSize:in:)

```swift
func setTextFontSize(_ id: DesignBlockID, fontSize: Float, in subrange: Range<String.Index>? = nil) throws
```

Sets the given text font size for the selected range of text. If the font size is applied to the entire text block, its font size property will be updated. Required scope: “text/character” `id`

### setTextFontStyle(_:fontStyle:)

```swift
func setTextFontStyle(_ ids: [DesignBlockID], fontStyle: FontStyle) throws
```

Sets the given text style for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextFontStyle(_:fontStyle:in:)

```swift
func setTextFontStyle(_ id: DesignBlockID, fontStyle: FontStyle, in subrange: Range<String.Index>? = nil) throws
```

Sets the given text style for the selected range of text. Required scope: “text/character” `id`

### setTextFontWeight(_:fontWeight:)

```swift
func setTextFontWeight(_ ids: [DesignBlockID], fontWeight: FontWeight) throws
```

Sets the given text weight for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextFontWeight(_:fontWeight:in:)

```swift
func setTextFontWeight(_ id: DesignBlockID, fontWeight: FontWeight, in subrange: Range<String.Index>? = nil) throws
```

Sets the given text weight for the selected range of text. Required scope: “text/character” `id`

### setTextFontWeightAndStyle(_:fontWeight:fontStyle:)

```swift
func setTextFontWeightAndStyle(_ ids: [DesignBlockID], fontWeight: FontWeight, fontStyle: FontStyle) throws
```

Sets the given weight and style for the whole text of each block in one step. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Each run gets the font of its typeface with exactly this weight and style. Separate calls to `setTextFontWeight` and `setTextFontStyle` pass through a face in between, so they fail when the typeface lacks that face. Required scope: “text/character” `ids`

### setTextFontWeightAndStyle(_:fontWeight:fontStyle:in:)

```swift
func setTextFontWeightAndStyle(_ id: DesignBlockID, fontWeight: FontWeight, fontStyle: FontStyle, in subrange: Range<String.Index>? = nil) throws
```

Sets the given weight and style for the selected range of text in one step. Each run gets the font of its typeface with exactly this weight and style. Separate calls to `setTextFontWeight` and `setTextFontStyle` pass through a face in between, so they fail when the typeface lacks that face. Required scope: “text/character” `id`

### setTextHorizontalAlignment(_:alignment:)

```swift
func setTextHorizontalAlignment(_ ids: [DesignBlockID], alignment: HorizontalTextAlignment?) throws
```

Sets the horizontal alignment of every text block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextHorizontalAlignment(_:alignment:paragraphIndex:)

```swift
func setTextHorizontalAlignment(_ id: DesignBlockID, alignment: HorizontalTextAlignment?, paragraphIndex: Int = -1) throws
```

Sets the paragraph-level horizontal alignment override for one or all paragraphs of a text block. Required scope: “text/character” `id`

### setTextHorizontalScale(_:scale:)

```swift
func setTextHorizontalScale(_ ids: [DesignBlockID], scale: Float) throws
```

Sets the horizontal scale of the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextHorizontalScale(_:scale:in:)

```swift
func setTextHorizontalScale(_ id: DesignBlockID, scale: Float, in subrange: Range<String.Index>? = nil) throws
```

Sets the horizontal scale of the glyphs in a grapheme range. Stretches or compresses the glyphs, their letter spacing and their kerning horizontally. The font size and the line height do not change. Text typed into the range takes the same scale. Required scope: “text/character” `id`

### setTextKerning(_:kerning:)

```swift
func setTextKerning(_ ids: [DesignBlockID], kerning: Float) throws
```

Sets kerning for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Applies an additional offset in em units on top of the font’s built-in kern. `1.0` equals the run’s font size, so the offset scales proportionally with text size. Use `0.0` to remove any extra offset and restore font-native kerning. Required scope: “text/character” `ids`

### setTextKerning(_:kerning:in:)

```swift
func setTextKerning(_ id: DesignBlockID, kerning: Float, in subrange: Range<String.Index>? = nil) throws
```

Sets kerning for a grapheme range. Applies an additional offset in em units on top of the font’s built-in kern. `1.0` equals the run’s font size, so the offset scales proportionally with text size. Use `0.0` to remove any extra offset and restore font-native kerning. Required scope: “text/character” `id`

### setTextLineHeight(_:lineHeight:)

```swift
func setTextLineHeight(_ ids: [DesignBlockID], lineHeight: Float?) throws
```

Sets the line height scale for all paragraphs of each text block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextLineHeight(_:lineHeight:paragraphIndex:)

```swift
func setTextLineHeight(_ id: DesignBlockID, lineHeight: Float?, paragraphIndex: Int = -1) throws
```

Sets the line height scale for a specific paragraph or all paragraphs of a text block. Required scope: “text/character” `id`

### setTextListLevel(_:listLevel:)

```swift
func setTextListLevel(_ ids: [DesignBlockID], listLevel: Int) throws
```

Sets the list nesting level for all paragraphs of each text block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextListLevel(_:listLevel:paragraphIndex:)

```swift
func setTextListLevel(_ id: DesignBlockID, listLevel: Int, paragraphIndex: Int = -1) throws
```

Sets the list nesting level for a specific paragraph or all paragraphs of a text block. Required scope: “text/character” `id`

### setTextListStyle(_:listStyle:listLevel:)

```swift
func setTextListStyle(_ ids: [DesignBlockID], listStyle: ListStyle, listLevel: Int? = nil) throws
```

Sets the list style for all paragraphs of each text block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTextListStyle(_:listStyle:paragraphIndex:listLevel:)

```swift
func setTextListStyle(_ id: DesignBlockID, listStyle: ListStyle, paragraphIndex: Int = -1, listLevel: Int? = nil) throws
```

Sets the list style for a specific paragraph or all paragraphs of a text block. Required scope: “text/character” `id`

### setTextOnPath(_:svgPath:)-2kj1k

```swift
func setTextOnPath(_ ids: [DesignBlockID], svgPath: String?) throws
```

Sets or clears the SVG path that defines a text block’s baseline. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setTextOnPath(_:svgPath:)-3gqtu

```swift
func setTextOnPath(_ id: DesignBlockID, svgPath: String?) throws
```

Sets or clears the SVG path that defines a text block’s baseline. A path on a linked text block fails with `BLOCK.LINKED_TEXT_TEXT_ON_PATH`. `id`

### setTextOnPathFlipped(_:flipped:)-639ia

```swift
func setTextOnPathFlipped(_ ids: [DesignBlockID], flipped: Bool) throws
```

Sets whether text is placed on the opposite side of the baseline path. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setTextOnPathFlipped(_:flipped:)-7xji1

```swift
func setTextOnPathFlipped(_ id: DesignBlockID, flipped: Bool) throws
```

Sets whether text is placed on the opposite side of the baseline path. `id`

### setTextOnPathOffset(_:offset:)-16ymp

```swift
func setTextOnPathOffset(_ id: DesignBlockID, offset: Float) throws
```

Sets the start offset along the baseline path as a proportion of the path length. `id`

### setTextOnPathOffset(_:offset:)-4rec0

```swift
func setTextOnPathOffset(_ ids: [DesignBlockID], offset: Float) throws
```

Sets the start offset along the baseline path as a proportion of the path length. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setTextOpenTypeFeatures(_:features:)

```swift
func setTextOpenTypeFeatures(_ ids: [DesignBlockID], features: [OpenTypeFeature]) throws
```

Sets the OpenType features of the whole text of each block, such as `tnum` for digits of equal width. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The list replaces the features that the range had, and an empty list removes them. When a tag repeats, the last entry wins. The features apply after the ligature and kerning settings of the block, so an entry for `liga` or `kern` overrides them in the range. A tag that the font does not have changes nothing. [`getFontInfo(fontFileURI:isolation:)`](../editorapi/getfontinf…

### setTextOpenTypeFeatures(_:features:in:)

```swift
func setTextOpenTypeFeatures(_ id: DesignBlockID, features: [OpenTypeFeature], in subrange: Range<String.Index>? = nil) throws
```

Sets the OpenType features of a grapheme range, such as `tnum` for digits of equal width. The list replaces the features that the range had, and an empty list removes them. When a tag repeats, the last entry wins. The features apply after the ligature and kerning settings of the block, so an entry for `liga` or `kern` overrides them in the range. A tag that the font does not have changes nothing. [`getFontInfo(fontFileURI:isolation:)`](../editorapi/getfontinfo(fontfileuri:isolation:).md) lists the features of a font. Required scope: “text/character” `id`

### setTextScriptStyle(_:scriptStyle:)

```swift
func setTextScriptStyle(_ ids: [DesignBlockID], scriptStyle: ScriptStyle) throws
```

Sets the given script style for the whole text of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Superscript and subscript text is scaled down and shifted off the regular baseline. The block properties “text/superscriptFontScale”, “text/superscriptVerticalShift”, “text/subscriptFontScale” and “text/subscriptVerticalShift” adjust the scale and shift. Required scope: “text/character” `ids`

### setTextScriptStyle(_:scriptStyle:in:)

```swift
func setTextScriptStyle(_ id: DesignBlockID, scriptStyle: ScriptStyle, in subrange: Range<String.Index>? = nil) throws
```

Sets the given script style for the selected range of text. Superscript and subscript text is scaled down and shifted off the regular baseline. The block properties “text/superscriptFontScale”, “text/superscriptVerticalShift”, “text/subscriptFontScale” and “text/subscriptVerticalShift” adjust the scale and shift. Required scope: “text/character” `id`

### setTextStrokeColor(_:color:)

```swift
func setTextStrokeColor(_ ids: [DesignBlockID], color: Color) throws
```

Changes the stroke color of the whole text of each block to the given solid color. Applies to every block of a list, all or nothing. Sets the block stroke color (“stroke/color”), clears it on every letter and removes the stroke fill, as a range that covers the whole text does for one block, also while a block is edited. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setTextStrokeColor(_:color:in:)

```swift
func setTextStrokeColor(_ id: DesignBlockID, color: Color, in subrange: Range<String.Index>? = nil) throws
```

Changes the stroke color of the text in the selected range to the given color. A range stroke color is a solid color. It overrides the block stroke color (“stroke/color”) and the stroke fill. On a text block, a range over the whole text sets the block stroke color (“stroke/color”) instead, and clears it on every letter. On a caption, a call without a range does so for every caption of its track that allows “stroke/change”. A range on a caption changes only its letters. Required scope: “stroke/change” `id`

### setTextStrokeEnabled(_:enabled:)

```swift
func setTextStrokeEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Turns the stroke of the whole text of each block on or off. Applies to every block of a list, all or nothing. Sets the block stroke (“stroke/enabled”) and clears it on every letter, as a range that covers the whole text does for one block, also while a block is edited. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setTextStrokeEnabled(_:enabled:in:)

```swift
func setTextStrokeEnabled(_ id: DesignBlockID, enabled: Bool, in subrange: Range<String.Index>? = nil) throws
```

Turns the stroke of the text in the selected range on or off. A range stroke overrides the block stroke (“stroke/enabled”): a range with its stroke on draws it even when the block stroke is off. On a text block, a range over the whole text sets the block stroke (“stroke/enabled”) instead, and clears it on every letter. On a caption, a call without a range does so for every caption of its track that allows “stroke/change”. A range on a caption changes only its letters. Required scope: “stroke/change” `id`

### setTextStrokeWidth(_:width:)

```swift
func setTextStrokeWidth(_ ids: [DesignBlockID], width: Float) throws
```

Changes the stroke width of the whole text of each block to the given width. Applies to every block of a list, all or nothing. Sets the block stroke width (“stroke/width”) and clears it on every letter, as a range that covers the whole text does for one block, also while a block is edited. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “stroke/change” `ids`

### setTextStrokeWidth(_:width:in:)

```swift
func setTextStrokeWidth(_ id: DesignBlockID, width: Float, in subrange: Range<String.Index>? = nil) throws
```

Changes the stroke width of the text in the selected range to the given width. A range stroke width overrides the block stroke width (“stroke/width”). On a text block, a range over the whole text sets the block stroke width (“stroke/width”) instead, and clears it on every letter. On a caption, a call without a range does so for every caption of its track that allows “stroke/change”. A range on a caption changes only its letters. Required scope: “stroke/change” `id`

### setTextTimings(_:timings:)

```swift
func setTextTimings(_ id: DesignBlockID, timings: [TextTiming]) throws
```

Sets when the ranges of a text are spoken, such as one range per word of a caption. A text animator whose `text_animator/selectorTiming` is `Past`, `Current` or `Future` selects the ranges by these times. `id`

### setTextVariationAxes(_:axes:)

```swift
func setTextVariationAxes(_ ids: [DesignBlockID], axes: [VariationAxisValue]) throws
```

Sets the variation axis values of the whole text of each block, such as `wdth` for the width of a variable font. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The list replaces the axis values that the range had, and an empty list removes them. When a tag repeats, the last entry wins. An axis without a value keeps the value that the font file and the font weight and style select. A `wght` entry overrides the font weight with any value, such as 450, and `setTextFontWeight` does not remove it. An `ital` or `slnt` entr…

### setTextVariationAxes(_:axes:in:)

```swift
func setTextVariationAxes(_ id: DesignBlockID, axes: [VariationAxisValue], in subrange: Range<String.Index>? = nil) throws
```

Sets the variation axis values of a grapheme range, such as `wdth` for the width of a variable font. The list replaces the axis values that the range had, and an empty list removes them. When a tag repeats, the last entry wins. An axis without a value keeps the value that the font file and the font weight and style select. A `wght` entry overrides the font weight with any value, such as 450, and `setTextFontWeight` does not remove it. An `ital` or `slnt` entry overrides the font style in the same way, and `setTextFontStyle` does not remove it either. The font clamps a value to the range of its axis, and an axis that the font does not have changes nothing. Values keep three decimals. [`getFo…

### setTimeOffset(_:offset:)-4scqe

```swift
func setTimeOffset(_ ids: [DesignBlockID], offset: Double) throws
```

Set the time offset of each block relative to its parent. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The time offset controls when the block is first active in the timeline. `ids`

### setTimeOffset(_:offset:)-rk1f

```swift
func setTimeOffset(_ id: DesignBlockID, offset: Double) throws
```

Set the time offset of the given block relative to its parent. The time offset controls when the block is first active in the timeline. `id`

### setTransformLocked(_:locked:)-1q0w2

```swift
func setTransformLocked(_ id: DesignBlockID, locked: Bool) throws
```

Update a block’s transform locked state. `id`

### setTransformLocked(_:locked:)-7w430

```swift
func setTransformLocked(_ ids: [DesignBlockID], locked: Bool) throws
```

Update a block’s transform locked state. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setTransformParent(_:parent:)-6px8b

```swift
func setTransformParent(_ ids: [DesignBlockID], parent: DesignBlockID?) throws
```

Makes a block follow the transform of another block, or stops it from following one. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The block’s position, rotation and scale are then read in the local space of the transform parent, so the block moves with it. The block does not keep its place on screen when the link changes. Only the transform is inherited: opacity, visibility and the stacking order still come from the block’s own parent. A hidden block can be a transform parent. When the transform parent is destroyed…

### setTransformParent(_:parent:)-atuv

```swift
func setTransformParent(_ id: DesignBlockID, parent: DesignBlockID?) throws
```

Makes a block follow the transform of another block, or stops it from following one. The block’s position, rotation and scale are then read in the local space of the transform parent, so the block moves with it. The block does not keep its place on screen when the link changes. Only the transform is inherited: opacity, visibility and the stacking order still come from the block’s own parent. A hidden block can be a transform parent. When the transform parent is destroyed, the block stops following it. A block whose transform is locked can neither get nor lose a link. Required scope: “layer/move” `id`

### setTransition(_:transition:)

```swift
func setTransition(_ id: DesignBlockID, transition: DesignBlockID) throws
```

Assigns the outgoing transition of a clip or a page. `id`

### setTrimLength(_:length:)-38ao

```swift
func setTrimLength(_ id: DesignBlockID, length: Double) throws
```

Set the trim length of the given block or fill. The trim length is the duration of the audio or video clip that should be used for playback. `id`

### setTrimLength(_:length:)-8dmz9

```swift
func setTrimLength(_ ids: [DesignBlockID], length: Double) throws
```

Set the trim length of each block or fill. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. The trim length is the duration of the audio or video clip that should be used for playback. `ids`

### setTrimOffset(_:offset:)-3damg

```swift
func setTrimOffset(_ ids: [DesignBlockID], offset: Double) throws
```

Set the trim offset of each block or fill. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Sets the time in seconds within the fill at which playback of the audio or video clip should begin. `ids`

### setTrimOffset(_:offset:)-8843t

```swift
func setTrimOffset(_ id: DesignBlockID, offset: Double) throws
```

Set the trim offset of the given block or fill. Sets the time in seconds within the fill at which playback of the audio or video clip should begin. `id`

### setTypeface(_:typeface:)

```swift
func setTypeface(_ ids: [DesignBlockID], typeface: Typeface) throws
```

Sets the typeface of the whole text of every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “text/character” `ids`

### setTypeface(_:typeface:in:)

```swift
func setTypeface(_ id: DesignBlockID, typeface: Typeface, in subrange: Range<String.Index>? = nil) throws
```

Sets the given font and typeface for the text block. The current formatting, e.g., bold or italic, is retained as far as possible. Some formatting might change if the new typeface does not support it, e.g. thin might change to light, bold to normal, and/or italic to non-italic. If the typeface is applied to the entire text block, its typeface property will be updated. If a run does not support the new typeface, it will fall back to the default typeface from the typeface property. Required scope: “text/character” `id`

### setURL(_:property:value:)

```swift
func setURL(_ id: DesignBlockID, property: String, value: URL) throws
```

Set a URL property of the given design block to the given value. `id`

### setVariableBinding(_:property:key:)

```swift
func setVariableBinding(_ id: DesignBlockID, property: String, key: String) throws
```

Bind a block property to a color, number, image or typeface variable, and apply the variable’s current value. Color variables bind to color properties and number variables to float properties. Image variables bind only to `"fill/image/imageFileURI"`, `"fill/image/previewFileURI"` and `"fill/video/fileURI"`. Typeface variables bind only to `"text/typeface"` and `"caption/typeface"`. A direct write to a bound property fails with `BLOCK.PROPERTY_BOUND` until the binding is removed. A bound typeface also locks `setTypeface` and `setFont`. On a text block, a variable bound to `"fill/solid/color"` or the font size sets every run of the text, and `setTextColor` or `setTextFontSize` fails for any r…

### setVariantProperty(_:name:value:)-85lv

```swift
func setVariantProperty(_ component: DesignBlockID, name: String, value: String) throws
```

Sets the value of a variant property on a main component. `component`

### setVariantProperty(_:name:value:)-ydq0

```swift
func setVariantProperty(_ ids: [DesignBlockID], name: String, value: String) throws
```

Sets the value of a variant property on every main component of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setVec2(_:property:value:)-21eod

```swift
func setVec2(_ ids: [DesignBlockID], property: String, value: SIMD2<Float>) throws
```

Set a vec2 property of the given design block to the given value. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `position` sets `position/x` and `position/y`, and `shape/position` sets `shape/position/x` and `shape/position/y`, with the checks of those properties. Either both components change or neither does. `ids`

### setVec2(_:property:value:)-8bjzc

```swift
func setVec2(_ id: DesignBlockID, property: String, value: SIMD2<Float>) throws
```

Set a vec2 property of the given design block to the given value. `position` sets `position/x` and `position/y`, and `shape/position` sets `shape/position/x` and `shape/position/y`, with the checks of those properties. Either both components change or neither does. `id`

### setVisible(_:visible:)-867qb

```swift
func setVisible(_ id: DesignBlockID, visible: Bool) throws
```

Update a block’s visibility. Required scope: “layer/visibility” `id`

### setVisible(_:visible:)-94iq8

```swift
func setVisible(_ ids: [DesignBlockID], visible: Bool) throws
```

Update a block’s visibility. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Required scope: “layer/visibility” `ids`

### setVolume(_:volume:)-1gru7

```swift
func setVolume(_ id: DesignBlockID, volume: Float) throws
```

Set the audio volume of the given block. `id`

### setVolume(_:volume:)-1h57w

```swift
func setVolume(_ ids: [DesignBlockID], volume: Float) throws
```

Set the audio volume of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setWidth(_:value:maintainCrop:)-3lprd

```swift
func setWidth(_ id: DesignBlockID, value: Float, maintainCrop: Bool = false) throws
```

Update a block’s width and optionally maintain the crop. A width in the mode `.auto` of a block with a compound shape stretches the shape. The mode stays `.auto`. A new width of a page with page slices goes to its last page slice on a horizontal axis. On a vertical axis, it goes to every page slice. A page slice that this shrinks stops at 25 pixels at the DPI of the scene. So the page can end up wider than asked. A width of 0 or less on a page slice fails with `BLOCK.PAGE_SLICE_SIZE_INVALID`. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not allow the scope “layer/resize”. If the crop is maintained,…

### setWidth(_:value:maintainCrop:)-7b3s1

```swift
func setWidth(_ ids: [DesignBlockID], value: Float, maintainCrop: Bool = false) throws
```

Update a block’s width and optionally maintain the crop. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A width in the mode `.auto` of a block with a compound shape stretches the shape. The mode stays `.auto`. A new width of a page with page slices goes to its last page slice on a horizontal axis. On a vertical axis, it goes to every page slice. A page slice that this shrinks stops at 25 pixels at the DPI of the scene. So the page can end up wider than asked. A width of 0 or less on a page slice fails with `BLOCK.PAG…

### setWidthMode(_:mode:)-8m7j0

```swift
func setWidthMode(_ id: DesignBlockID, mode: SizeMode) throws
```

Set a block’s mode for its width. A switch between Absolute and Percent keeps the stored width and reads it in the new mode. Set the width after the mode, without `maintainCrop`: otherwise the crop is adjusted from the size that the old number has in the new mode. A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with `BLOCK.PAGE_SLICE_SIZE_MODE_INVALID`. A block whose shape is a compound shape keeps its laid-out width when its width leaves the Auto mode. Note that this triggers an internal update. The Auto mode on a linked text block that has a next linked block fails with `BLOCK.LINKED_TEXT_BLOCK_NOT_LAST`. Required scope: “layer/resize” `id`

### setWidthMode(_:mode:)-9mjna

```swift
func setWidthMode(_ ids: [DesignBlockID], mode: SizeMode) throws
```

Set a block’s mode for its width. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. A switch between Absolute and Percent keeps the stored width and reads it in the new mode. Set the width after the mode, without `maintainCrop`: otherwise the crop is adjusted from the size that the old number has in the new mode. A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with `BLOCK.PAGE_SLICE_SIZE_MODE_INVALID`. A block whose shape is a compound shape keeps its laid-out width when…

### split(_:atTime:options:)

```swift
func split(_ id: DesignBlockID, atTime: Double, options: SplitOptions = .init()) throws -> DesignBlockID
```

Split a block at the specified time. The original block will be trimmed to end at the split time, and the returned duplicate will start at the split time and continue to the original end time. The second half of a group holds every child and continues where the first half ends. It plays the children from the time of the cut. The split sets its `playback/contentStart` and changes no child. On a group with `group/composition` set, the time of the cut is on the group’s clock. A block with a negative time offset starts at 0 after the split, where it plays. `id`

### splitCaption(_:textIndex:minimumDuration:)

```swift
func splitCaption(_ id: DesignBlockID, textIndex: Int, minimumDuration: Double = 0.1) throws -> DesignBlockID
```

Splits the text of a caption at a text index into two captions. The caption keeps the text before the index. A duplicate after it in its parent gets the text from the index on, and the rest of the time. Each word keeps its time on the timeline. The call adds one undo step. Unlike `split`, which cuts the time and gives both halves the whole text, this call cuts the text. Styles set on a range of the text, such as a color, stay on their words. `id`

### splitCaptionAtTime(_:atTime:minimumDuration:)

```swift
func splitCaptionAtTime(_ id: DesignBlockID, atTime: Double, minimumDuration: Double = 0.1) throws -> DesignBlockID
```

Splits a caption at a time into two captions, and cuts its text before a word. The caption ends at `atTime`. A duplicate after it in its parent starts there and gets the text from the cut on. Each word keeps its time on the timeline. The call adds one undo step. Unlike `split`, which gives both halves the whole text, this call also cuts the text. Styles set on a range of the text, such as a color, stay on their words. `id`

### splitTable(_:atRowIndex:)

```swift
func splitTable(_ table: DesignBlockID, atRowIndex: Int32) throws -> DesignBlockID
```

Splits before a zero-based row index and returns the new lower table. `table`

### splitTableCell(_:rowIndex:columnIndex:axis:partCount:)

```swift
func splitTableCell(_ table: DesignBlockID, rowIndex: Int32, columnIndex: Int32, axis: String, partCount: Int32) throws
```

Splits the cell at a zero-based coordinate into parts along the `row` or `column` axis. `table`

### supportsAnimation(_:)

```swift
func supportsAnimation(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block supports animation. `id`

### supportsBackgroundColor(_:)

```swift
func supportsBackgroundColor(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has background color properties. `id`

### supportsBlendMode(_:)

```swift
func supportsBlendMode(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has a blend mode. `id`

### supportsBlur(_:)

```swift
func supportsBlur(_ id: DesignBlockID) throws -> Bool
```

Checks whether the block supports blur. `id`

### supportsBlurType(_:type:)

```swift
func supportsBlurType(_ id: DesignBlockID, type: BlurType) throws -> Bool
```

Checks whether the block accepts a blur of the given type. Every block that supports blur accepts every blur type. A group, a text and a caption blur their whole rendering. `id`

### supportsBrushStrokes(_:)

```swift
func supportsBrushStrokes(_ id: DesignBlockID) throws -> Bool
```

Queries whether the block supports brush strokes. Brush fills do. `id`

### supportsBrushTarget(_:area:)

```swift
func supportsBrushTarget(_ id: DesignBlockID, area: String) throws -> Bool
```

Check whether a block supports a brush area. A graphic or a page with an image fill supports every area. A page with a color or gradient fill supports `"Paint"` and `"Mask"`. A graphic with a brush fill supports `"Paint"` and `"Mask"`, and one with a video fill `"Paint"`, `"Mask"` and `"Adjust"`. `id`

### supportsContentFillMode(_:)

```swift
func supportsContentFillMode(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has a content fill mode. `id`

### supportsCrop(_:)

```swift
func supportsCrop(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has crop properties. `id`

### supportsDropShadow(_:)

```swift
func supportsDropShadow(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has a drop shadow property. `id`

### supportsDuration(_:)

```swift
func supportsDuration(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block has a duration property. `id`

### supportsEffects(_:)

```swift
func supportsEffects(_ id: DesignBlockID) throws -> Bool
```

Queries whether the block supports effects. `id`

### supportsFill(_:)

```swift
func supportsFill(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has fill color properties. `id`

### supportsMasks(_:)

```swift
func supportsMasks(_ id: DesignBlockID) throws -> Bool
```

Queries whether the block supports masks. Graphic, text and group blocks do. `id`

### supportsModifiers(_:)

```swift
func supportsModifiers(_ id: DesignBlockID) throws -> Bool
```

Queries whether the block supports modifiers. Every shape block does. `id`

### supportsOpacity(_:)

```swift
func supportsOpacity(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has an opacity. `id`

### supportsPageDurationSource(_:id:)

```swift
func supportsPageDurationSource(_ page: DesignBlockID, id: DesignBlockID) throws -> Bool
```

Returns whether the block can be marked as the element that defines the duration of the given page. `page`

### supportsPlaceholderBehavior(_:)

```swift
func supportsPlaceholderBehavior(_ id: DesignBlockID) throws -> Bool
```

Query if the given block supports placeholder behavior. `id`

### supportsPlaceholderControls(_:)

```swift
func supportsPlaceholderControls(_ id: DesignBlockID) throws -> Bool
```

Checks whether the block supports placeholder controls. `id`

### supportsPlaybackControl(_:)

```swift
func supportsPlaybackControl(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block supports a playback control. `id`

### supportsPlaybackTime(_:)

```swift
func supportsPlaybackTime(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block has a playback time property. `id`

### supportsShape(_:)

```swift
func supportsShape(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has a shape property. `id`

### supportsStroke(_:)

```swift
func supportsStroke(_ id: DesignBlockID) throws -> Bool
```

Query if the given block has a stroke property. `id`

### supportsTextAnimators(_:)

```swift
func supportsTextAnimators(_ id: DesignBlockID) throws -> Bool
```

Queries whether the block supports text animators. Text and caption blocks do. `id`

### supportsTimeOffset(_:)

```swift
func supportsTimeOffset(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block has a time offset property. `id`

### supportsTransition(_:)

```swift
func supportsTransition(_ id: DesignBlockID) throws -> Bool
```

Checks whether a clip can own an outgoing clip-to-clip transition, or a page an outgoing page transition. `id`

### supportsTrim(_:)

```swift
func supportsTrim(_ id: DesignBlockID) throws -> Bool
```

Returns whether the block has trim properties. `id`

### toggleBoldFont(_:)

```swift
func toggleBoldFont(_ ids: [DesignBlockID]) throws
```

Toggles the font weight of each block between bold and normal. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Every block gets the inverse of the state of the first block. Required scope: “text/character” `ids`

### toggleBoldFont(_:in:)

```swift
func toggleBoldFont(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws
```

Toggles the font weight of the given block between bold and normal. Required scope: “text/character” `id`

### toggleItalicFont(_:)

```swift
func toggleItalicFont(_ ids: [DesignBlockID]) throws
```

Toggles the font style of each block between italic and normal. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Every block gets the inverse of the state of the first block. Required scope: “text/character” `ids`

### toggleItalicFont(_:in:)

```swift
func toggleItalicFont(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws
```

Toggles the font style of the given block between italic and normal. Required scope: “text/character” `id`

### toggleTextDecorationOverline(_:)

```swift
func toggleTextDecorationOverline(_ ids: [DesignBlockID]) throws
```

Toggles the text decoration overline of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Every block gets the inverse of the state of the first block. Required scope: “text/character” `ids`

### toggleTextDecorationOverline(_:in:)

```swift
func toggleTextDecorationOverline(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws
```

Toggles the text decoration overline of the given block. Required scope: “text/character” `id`

### toggleTextDecorationStrikethrough(_:)

```swift
func toggleTextDecorationStrikethrough(_ ids: [DesignBlockID]) throws
```

Toggles the text decoration strikethrough of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Every block gets the inverse of the state of the first block. Required scope: “text/character” `ids`

### toggleTextDecorationStrikethrough(_:in:)

```swift
func toggleTextDecorationStrikethrough(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws
```

Toggles the text decoration strikethrough of the given block. Required scope: “text/character” `id`

### toggleTextDecorationUnderline(_:)

```swift
func toggleTextDecorationUnderline(_ ids: [DesignBlockID]) throws
```

Toggles the text decoration underline of each block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Every block gets the inverse of the state of the first block. Required scope: “text/character” `ids`

### toggleTextDecorationUnderline(_:in:)

```swift
func toggleTextDecorationUnderline(_ id: DesignBlockID, in subrange: Range<String.Index>? = nil) throws
```

Toggles the text decoration underline of the given block. Required scope: “text/character” `id`

### ungroup(_:)

```swift
func ungroup(_ id: DesignBlockID) throws
```

Ungroups a group. `id`

### unlinkTextBlockAfter(_:)

```swift
func unlinkTextBlockAfter(_ id: DesignBlockID) throws
```

Removes the link after a text block. `id`

### unmergeTableCell(_:rowIndex:columnIndex:)

```swift
func unmergeTableCell(_ table: DesignBlockID, rowIndex: Int32, columnIndex: Int32) throws
```

Restores the constituent cells of a merged cell. A covered coordinate resolves to the same merged cell. `table`

### unstable_findLockingVariableBinding(_:edit:)

```swift
func unstable_findLockingVariableBinding(_ id: DesignBlockID, edit: BlockEdit) throws -> VariableBinding?
```

Find the variable binding that makes the engine refuse an edit of a block. A setter that makes the edit fails with `BLOCK.PROPERTY_BOUND` for the same property and variable. The result is the first locking binding: other bindings can lock the edit too. Scopes and the transform lock are not checked. “Below” means a block at any depth below the block. `id`

### unstable_isAVResourceLoaded(_:)

```swift
func unstable_isAVResourceLoaded(_ id: DesignBlockID) throws -> Bool
```

Returns whether the audio and video resource for the given video fill or audio block is loaded. A `buffer://` source counts as loaded once the engine has read its file, with the images that a Lottie references. A missing or empty buffer, or raw audio samples on an audio block, count as loaded. `id`
