# BlockApi

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

Creates, changes and reads the blocks of a scene. A later linked block has no layout until the text flows into it, such as while a font loads. Until then, a text call that changes the text or its style on that block fails with BLOCK.TEXT_NOT_LAID_OUT, for example replaceText or setTextFontSize. Call it again after an update, when the fonts have loaded. The same calls on the first linked block or on a text block with no links do not fail this way. A style read without a range, such as getTextFontSizes, does not fail and returns the style of the whole text.

```kotlin
interface BlockApi
```


## Members

### addComponentProperty

```kotlin
abstract fun addComponentProperty(component: DesignBlock, name: String, target: DesignBlock, property: String)
```

Publishes a property of a block inside a main component under a name that instances can set.

### addImageFileURIToSourceSet

```kotlin
abstract suspend fun addImageFileURIToSourceSet(block: DesignBlock, property: String, uri: String)
```
> **Deprecated:** Use addImageFileUriToSourceSet instead. Replace with `this.addImageFileUriToSourceSet(block, property, uri)`.

Add a source to the sourceSet property of the given block. If there already exists in source set an image with the same width, that existing image will be replaced. If the source set is or gets empty, the crop and content fill mode of the associated block will be set to the default values. Note: This fetches the resource from the given URI to obtain the image dimensions. It is recommended to use setSourceSet if the dimension is known. Cancelling the coroutine stops the download, and the source set stays unchanged.

### addImageFileUriToSourceSet

```kotlin
abstract suspend fun addImageFileUriToSourceSet(block: DesignBlock, property: String, uri: String)
```

Add a source to the sourceSet property of the given block. If there already exists in source set an image with the same width, that existing image will be replaced. If the source set is or gets empty, the crop and content fill mode of the associated block will be set to the default values. Note: This fetches the resource from the given URI to obtain the image dimensions. It is recommended to use setSourceSet if the dimension is known.

### addScreenAnchor

```kotlin
abstract fun addScreenAnchor(block: DesignBlock, x: Float, y: Float, offsetX: Float = 0.0f, offsetY: Float = 0.0f): ScreenAnchor
```

Track a point of a block on screen, for a control that the app draws over the canvas. After each update, onScreenAnchorsChanged emits the positions of the anchors that moved or changed their state, in the frame that the engine drew. The first position of a new anchor comes with the next update. The engine does not save anchors with the scene, and undo does not change them. An anchor stays on its block when a loaded scene has that block. Otherwise it comes once with the state ScreenAnchorUpdate.State.REMOVED. The anchors follow the depth and the page camera of the block, also when a track animates them. They follow its keyframes and other animations as the engine draws them, only in a scene…

### addToCombination

```kotlin
abstract fun addToCombination(block: DesignBlock, blocks: List<DesignBlock>): List<DesignBlock>
```

Adds blocks and parts to a combination as its topmost parts, in their order on the page. Each block becomes a part as with combine with CombineOptions.editable, and keeps its place on the canvas. A combination among the blocks becomes a nested part. The combination keeps its look and its size modes, and a frame that fits its outline fits the new one. The blocks are destroyed. A block with children cannot join, because its children would go with it. A part of any combination moves here, also from or to another level of the same one. It keeps its id and its place on the canvas, and its placement keyframes move with it. A combination that loses its last part goes. For the fill rule of a combin…

### addVideoFileUriToSourceSet

```kotlin
abstract suspend fun addVideoFileUriToSourceSet(block: DesignBlock, property: String, uri: String)
```

Add a source to the sourceSet property of the given block. If there already exists in source set a video with the same width, that existing video will be replaced. If the source set is or gets empty, the crop and content fill mode of the associated block will be set to the default values. Note: This fetches the resource from the given URI to obtain the video dimensions. It is recommended to use setSourceSet if the dimension is known. Cancelling the coroutine stops the download, and the source set stays unchanged.

### adjustCropToFillFrame

```kotlin
abstract fun adjustCropToFillFrame(block: DesignBlock, minScaleRatio: Float)
```

```kotlin
abstract fun adjustCropToFillFrame(block: DesignBlock, options: AdjustCropToFillFrameOptions)
```

```kotlin
abstract fun adjustCropToFillFrame(blocks: List<DesignBlock>, minScaleRatio: Float)
```

Adjust the crop position/scale to at least fill the crop frame. On a page with a bleed, the content also covers the bleed, and the ratio includes the bleed. This needs the setting page/imageFillCoversBleed, which is on by default. Required scope: "layer/crop"

### alignHorizontally

```kotlin
abstract fun alignHorizontally(blocks: List<DesignBlock>, alignment: HorizontalBlockAlignment)
```

Align multiple blocks horizontally within their bounding box or a single block to its parent. On a page with page slices, a single block aligns to the page slice that holds it. A block that crosses a fold or does not fit in its page slice aligns to the whole page. A block with spansPageSlices set also aligns to the whole page. Required scope: "layer/move"

### alignVertically

```kotlin
abstract fun alignVertically(blocks: List<DesignBlock>, alignment: VerticalBlockAlignment)
```

Align multiple blocks vertically within their bounding box or a single block to its parent. On a page with page slices, a single block aligns to the page slice that holds it. A block that crosses a fold or does not fit in its page slice aligns to the whole page. A block with spansPageSlices set also aligns to the whole page. Required scope: "layer/move"

### appendBrushStroke

```kotlin
abstract fun appendBrushStroke(block: DesignBlock, strokeBlock: DesignBlock)
```

Appends a brush stroke to the strokes of a brush fill. A brush stroke belongs to one fill at a time. Required scope: "fill/change"

### appendChild

```kotlin
abstract fun appendChild(parent: DesignBlock, child: DesignBlock)
```

Appends a new or existing child to a block's children. A move fails when it would put a block with a matte inside its matte source, or on another page than its source. A camera can only be a child of its own scene, and it takes no children. A page slice takes no children, and it can only be a child of a page with a rect shape. A video scene takes no page slice. A page slice that a block load or duplicate returns holds the blocks that it was saved with. The next update moves them onto the page, into the new place of the page slice. A page slice that is larger across the axis than the page slices of its new page resizes them and the page. A smaller one takes their size. So the call fails whil…

### appendEffect

```kotlin
abstract fun appendEffect(block: DesignBlock, effectBlock: DesignBlock)
```

Inserts an effect at the end of the list of effects. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. The same effect can appear multiple times in the list and won't be removed if appended again. Required scope: "appearance/effect"

### appendMask

```kotlin
abstract fun appendMask(block: DesignBlock, maskBlock: DesignBlock)
```

Inserts a mask at the end of the masks of the block. A mask can be used by more than one block. Required scope: "layer/clipping"

### appendModifier

```kotlin
abstract fun appendModifier(block: DesignBlock, modifierBlock: DesignBlock)
```

Appends a modifier to the modifiers of a shape. The same modifier can appear multiple times in the list. Required scope: "shape/change" on every block that uses the shape.

### appendSubshape

```kotlin
abstract fun appendSubshape(block: DesignBlock, subshapeBlock: DesignBlock)
```

Appends a subshape to a compound shape. A shape has one owner, so the subshape is detached from its previous block or compound shape. Line shapes cannot be subshapes. The call fails when the shape tree would nest more than 128 shapes. Required scope: "shape/change"

### appendTableColumns

```kotlin
abstract fun appendTableColumns(table: DesignBlock, columnCount: Int)
```

Appends columns after the last column. New cells start empty and inherit their styles from the last column.

### appendTableRows

```kotlin
abstract fun appendTableRows(table: DesignBlock, rowCount: Int)
```

Appends rows after the last row. New cells start empty and inherit their styles from the last row.

### appendTextAnimator

```kotlin
abstract fun appendTextAnimator(block: DesignBlock, animatorBlock: DesignBlock)
```

Appends a text animator to the text animators of a block. A text animator belongs to one block at a time. Required scope: "appearance/animation"

### awaitDrawn

```kotlin
abstract suspend fun awaitDrawn(block: DesignBlock): Boolean
```

Waits until the canvas has drawn a block with all of its content. The wait ends with the first frame after this call that the engine draws to its surface, while that frame draws block and no block of its hierarchy that it draws is pending, such as an image, a font or a video frame that still loads. The call asks for a frame, so a scene that is already drawn and idle answers after the next drawn frame. An update without a drawn frame, an export or a thumbnail does not end the wait. Note: An engine that draws no frames, such as one without a bound surface, never answers. Cancel the coroutine then, for example with withTimeout. An open wait keeps the engine updating. Note: A block that the vie…

### bringForward

```kotlin
abstract fun bringForward(block: DesignBlock)
```

```kotlin
abstract fun bringForward(blocks: List<DesignBlock>)
```

Updates the sorting order of this block and all of its superjacent siblings so that the given block has a higher sorting order than the next superjacent sibling. If the block is parented to a track, it is first moved up in the hierarchy. Empty tracks and empty groups are passed by. With API scope enforcement enabled, reordering a page requires layer/move on that page and on every page that it passes.

### bringToFront

```kotlin
abstract fun bringToFront(block: DesignBlock)
```

```kotlin
abstract fun bringToFront(blocks: List<DesignBlock>)
```

Updates the sorting order of this block and all of its manually created siblings so that the given block has the highest sorting order. If the block is parented to a track, it is first moved up in the hierarchy. With API scope enforcement enabled, reordering a page requires layer/move on that page and on every page that it passes.

### canRevertToOriginalRatio

```kotlin
abstract fun canRevertToOriginalRatio(block: DesignBlock): Boolean
```

Query if the given block can be reverted to the intrinsic aspect ratio of its image/video content. Backs the "Original" crop preset (AssetTransformPreset.ContentAspectRatio).

### canToggleBoldFont

```kotlin
abstract fun canToggleBoldFont(block: DesignBlock, from: Int = -1, to: Int = -1): Boolean
```

Returns whether the font weight of the given block can be toggled between bold and normal.

### canToggleItalicFont

```kotlin
abstract fun canToggleItalicFont(block: DesignBlock, from: Int = -1, to: Int = -1): Boolean
```

Returns whether the font style of the given block can be toggled between italic and normal.

### combineAsVariants

```kotlin
abstract fun combineAsVariants(components: List<DesignBlock>): DesignBlock
```

Moves main components into a new container as variants of one component.

### combine

```kotlin
abstract fun combine(blocks: List<DesignBlock>, op: BooleanOperation, options: CombineOptions = CombineOptions()): DesignBlock
```

Perform a boolean operation on the given blocks. All blocks must be combinable. See isCombinable. The parent, fill and sort order of the new block is that of the prioritized block. When the prioritized block has no fill, the new block has none. When performing a Union or XOR, the operation is performed pair-wise starting with the frontmost block. When performing a Difference or an Intersection, the operation is performed pair-wise starting with the bottommost block. The prioritized block is the block where the operation starts, and for Merge the frontmost block. Merge performs no boolean operation. The outline of each block stays a contour of its own, bottom first, and the new vector path h…

### convertSVGFillToBlocks

```kotlin
abstract suspend fun convertSVGFillToBlocks(block: DesignBlock): DesignBlock
```

Replaces a block whose image fill shows an SVG with editable blocks of that SVG, as createFromSVG makes them. The call loads the file of the fill first, so it also works for a block that the canvas has not drawn yet. The new block keeps the parent and the sort order of the block. It is scaled to fit the frame of the block in the Contain fill mode, and to cover it in every other fill mode, centered, with the rotation and the flips of the block. It takes the name, the opacity, the blend mode, the visibility, the scopes, the time range and the in, loop and out animations of the block. The crop, the shape, the stroke, the effects, the blur and the drop shadow of the block are not kept. The bloc…

### convertToComponent

```kotlin
abstract fun convertToComponent(block: DesignBlock)
```

```kotlin
abstract fun convertToComponent(blocks: List<DesignBlock>)
```

Makes a block a main component, so that instances can follow it.

### convertToShape

```kotlin
abstract fun convertToShape(block: DesignBlock): DesignBlock
```

Replaces a text block, or a graphic with a stroke, with vector path shapes. The letters of a text become their outlines, and a stroke becomes a shape of its own. A hidden fill gives no shape. Each shape keeps the position, the rotation, the flips and the frame of the block. Its frame grows only to cover a stroke beyond the frame. When both the fill and the stroke show, and they differ, the result is a group: the fill shape below the stroke shape. The group takes the opacity, the blend mode and a uniform blur in the Block mode, so they apply to both shapes at once. The fill shape takes the drop shadow, because a group has none, and any other blur, which blurs only the fill. So the part of th…

### createAnimation

```kotlin
abstract fun createAnimation(type: AnimationType): DesignBlock
```

Creates a new animation, fails if type is unknown.

### createAudioFromVideo

```kotlin
abstract fun createAudioFromVideo(videoFill: DesignBlock, trackIndex: Int, options: AudioFromVideoOptions = AudioFromVideoOptions()): DesignBlock
```

Create a new audio block by extracting a specific audio track from a video fill block.

### createAudiosFromVideo

```kotlin
abstract fun createAudiosFromVideo(videoFill: DesignBlock, options: AudioFromVideoOptions = AudioFromVideoOptions()): List<DesignBlock>
```

Create multiple audio blocks by extracting all audio tracks from a video fill block.

### createBlur

```kotlin
abstract fun createBlur(type: BlurType): DesignBlock
```

```kotlin
abstract fun createBlur(type: String): DesignBlock
```
> **Deprecated:** Use type safe overload instead. Replace with `this.createBlur(BlurType.)`.

Create a new blur, fails if type is unknown or not a valid blur type.

### createBrushStroke

```kotlin
abstract fun createBrushStroke(): DesignBlock
```

Create a new brush stroke. Set its points with setBrushStrokePoints and add it to a brush fill with appendBrushStroke or insertBrushStroke.

### createCaptionsFromURI

```kotlin
abstract suspend fun createCaptionsFromURI(uri: String): List<DesignBlock>
```

Creates new caption blocks from the given file. Cancelling the coroutine stops the download, and no caption block is created.

### createCutoutFromBlocks

```kotlin
abstract fun createCutoutFromBlocks(blocks: List<DesignBlock>, vectorizeDistanceThreshold: Float = 2.0f, simplifyDistanceThreshold: Float = 4.0f, useExistingShapeInformation: Boolean = true, renderRatio: Float = 1.0f): DesignBlock
```

Create a cutout block whose path will be the contour of the given blocks. The cutout path for each block is derived from one of the two ways: - Blocks that have already have a vector path (shapes, SVG-based text or stickers). - Blocks that don't have a vector path are vectorized and then, optionally, simplified to eliminate jaggedness (images).

### createCutoutFromOperation

```kotlin
abstract fun createCutoutFromOperation(blocks: List<DesignBlock>, op: CutoutOperation): DesignBlock
```

Perform a boolean operation on the given Cutout blocks. The cutout offset of the new block is 0. The cutout type of the new block is that of the first block. When performing a CutoutOperation.DIFFERENCE operation, the first block is the block subtracted from.

### createCutoutFromPath

```kotlin
abstract fun createCutoutFromPath(path: String): DesignBlock
```

Create a Cutout block.

### createEffect

```kotlin
abstract fun createEffect(type: EffectType): DesignBlock
```

```kotlin
abstract fun createEffect(type: String): DesignBlock
```
> **Deprecated:** Use type safe overload instead. Replace with `this.createEffect(EffectType.)`.

Create a new effect block, fails if type is unknown or not a valid effect block type.

### createFill

```kotlin
abstract fun createFill(fillType: FillType): DesignBlock
```

```kotlin
abstract fun createFill(fillType: String): DesignBlock
```
> **Deprecated:** Use type safe overload instead. Replace with `this.createFill(FillType.)`.

Create a new fill, fails if type is unknown.

### createFromSVG

```kotlin
abstract fun createFromSVG(svg: String): DesignBlock
```

Create editable graphic blocks from SVG markup, such as the SVG code that Adobe Illustrator copies. Each shape of the SVG becomes a graphic block with a vector path shape, its fill color or gradient, and its stroke. Each text in one color on a straight line becomes a text block in its font family. More than one block goes into a group. Embedded images, filters, masks, patterns and other text have no block of their own. Each such part becomes a graphic block with an image fill of only that part. A text whose font has not loaded yet is placed with the metrics of the default font, so it can move slightly when its font arrives. The blocks are not attached to a parent. An SVG user unit is a pixe…

### createInstance

```kotlin
abstract fun createInstance(component: DesignBlock): DesignBlock
```

Creates an instance of a main component. Attach it with appendChild. An instance follows every property that it does not override. It does not follow the parts of a combination, nor the size of an axis that fits them. Its children cannot be added, reordered or destroyed. Hide a child with setVisible.

### createMask

```kotlin
abstract fun createMask(): DesignBlock
```

Create a new mask block. A mask cuts its block down to the area of the mask's shape. Give the mask a shape with setShape; a mask without a shape or mask/imageFileURI has no effect. The shape is evaluated in the frame of the block that the mask is attached to. The mask properties are mask/mode, mask/opacity, mask/feather, mask/expansion and mask/inverted.

### createModifier

```kotlin
abstract fun createModifier(type: ModifierType): DesignBlock
```

Create a new shape modifier block, fails if type is unknown or not a valid modifier block type. A modifier changes the path of a shape, or draws the shape several times.

### createShape

```kotlin
abstract fun createShape(type: ShapeType): DesignBlock
```

```kotlin
abstract fun createShape(type: String): DesignBlock
```
> **Deprecated:** Use type safe overload instead. Replace with `this.createShape(ShapeType.)`.

Create a new shape, fails if type is unknown.

### createTextAnimator

```kotlin
abstract fun createTextAnimator(): DesignBlock
```

Create a new text animator block. A text animator changes the glyphs of a text block that its range selector covers: their position, scale, rotation, skew, opacity, colors, stroke width, tracking and blur. Every property of a text animator can have keyframes.

### createTransition

```kotlin
abstract fun createTransition(type: TransitionType): DesignBlock
```

Creates a new transition, fails if type is unknown. Its transition/overlap value is initialized from the current clip/defaultTransitionOverlapEnabled editor setting, and its transition/maxDurationRatio from clip/defaultTransitionMaxDurationRatio. The created block is standalone until assigned to a clip or a page with setTransition. Once assigned, it is owned by that block and destroyed together with it. The engine also destroys it when the two clips stop being timeline-adjacent on the track, such as after a manual gap. A page keeps its transition.

### create

```kotlin
abstract fun create(blockType: DesignBlockType): DesignBlock
```

```kotlin
abstract fun create(blockType: String): DesignBlock
```
> **Deprecated:** Use type safe overload instead. Replace with `this.create(DesignBlockType.)`.

Create a new block. New text and graphic blocks use clip/defaultDurationValue (5 seconds by default). Duration is provisional until an engine update after placement and media loading initializes it once using clip/initialDurationMode. Waiting for forceLoadAVResource alone does not guarantee that update has run. An explicit setDuration call takes precedence. Finish parent and time-offset placement before that update. Custom asset callbacks that defer placement across updates must set the final duration explicitly.

### deleteTableColumns

```kotlin
abstract fun deleteTableColumns(table: DesignBlock, startColumnIndex: Int, columnCount: Int)
```

Deletes consecutive columns starting at the given zero-based index.

### deleteTableRows

```kotlin
abstract fun deleteTableRows(table: DesignBlock, startRowIndex: Int, rowCount: Int)
```

Deletes consecutive rows starting at the given zero-based index.

### destroy

```kotlin
abstract fun destroy(block: DesignBlock)
```

```kotlin
abstract fun destroy(blocks: List<DesignBlock>)
```

Destroys a block. A page slice destroys the blocks that it owns on its page, without a check of their scopes, as a page destroys its children. This holds for the last page slice too: its page becomes an empty page without page slices, at the same size. To keep the content, move the page slice out with movePageSliceOutOfPage first. Destroying a page slice runs an internal update. A child of a component instance, its shape, or a part of its compound shape, cannot be destroyed (BLOCK.INSTANCE_STRUCTURE_LOCKED). Destroying the scene removes each custom shader program that no remaining block uses. Required scope: "lifecycle/destroy", except for an attached page slice. With API scope enforcement…

### detachInstance

```kotlin
abstract fun detachInstance(instance: DesignBlock)
```

```kotlin
abstract fun detachInstance(blocks: List<DesignBlock>)
```

Turns an instance into plain blocks that no longer follow the main component.

### distributeHorizontally

```kotlin
abstract fun distributeHorizontally(blocks: List<DesignBlock>)
```

Distribute multiple blocks vertically within their bounding box so that the space between them is even. Required scope: "layer/move"

### distributeVertically

```kotlin
abstract fun distributeVertically(blocks: List<DesignBlock>)
```

Distribute multiple blocks vertically within their bounding box so that the space between them is even. Required scope: "layer/move"

### duplicate

```kotlin
abstract fun duplicate(block: DesignBlock, attachToParent: Boolean = true): DesignBlock
```

```kotlin
abstract fun duplicate(blocks: List<DesignBlock>, attachToParent: Boolean = true): List<DesignBlock>
```

Duplicates a block including its children. Copies the current duration, even if initialization is pending on the original. The duplicate does not resume initialization. A scene cannot be duplicated, and the call throws for it. Required scope: "lifecycle/duplicate", except for an attached page slice. If the block is parented to a track that is set always-on-bottom, the duplicate is inserted in the same track immediately after the block. Otherwise, the duplicate is moved up in the hierarchy. The duplicate of a page slice takes a copy of the blocks that the page slice owns on its page. The call runs an internal update for a page slice on a page or a linked text block, also while features/impli…

### enterGroup

```kotlin
abstract fun enterGroup(block: DesignBlock)
```

Changes selection from selected group to a block within that group. Nothing happens if block is not a group. Required scope: "editor/select"

### exitGroup

```kotlin
abstract fun exitGroup(block: DesignBlock)
```

Changes selection from a group's selected block to that group. Nothing happens if block is not a group. Required scope: "editor/select"

### exportAudio

```kotlin
abstract suspend fun exportAudio(block: DesignBlock, mimeType: MimeType = MimeType.AUDIO_WAV, options: ExportAudioOptions? = null, progressCallback: ((ExportAudioProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): ByteBuffer
```

```kotlin
abstract suspend fun exportAudio(blocks: List<DesignBlock>, mimeType: MimeType = MimeType.AUDIO_WAV, options: ExportAudioOptions? = null, progressCallback: ((ExportAudioProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): List<ByteBuffer>
```

Exports the audio of a design block as an audio file of the given mime type. A page mixes the audio of all its blocks, a track mixes its children, and an audio block or a block with a video fill exports its own audio. A scene exports its first page. Note: The export happens in a background thread and the Engine instance in the onPreExport lambda is a separate instance. Use it only until the suspending function resumes. Use this lambda to configure the background engine for export. Without a uriResolver, it holds only the buffers that the exported scene uses, so create any other buffer on it here. A later export of a scene without video or audio can reuse that engine with the resources it lo…

### exportBrushInputs

```kotlin
abstract suspend fun exportBrushInputs(block: DesignBlock, area: String = "Paint", parts: List<BrushInputPart>, width: Float = 0.0f, height: Float = 0.0f, dilate: Float = 0.0f, feather: Float = 0.0f): Map<BrushInputPart, ByteBuffer>
```

Exports what an image pipeline needs from a block, as PNG images in one pixel grid: the fill space of the block's target of area. BrushInputPart.PAINT holds the Paint-mode strokes, BrushInputPart.MASK the coverage as grey on black, BrushInputPart.COMPOSITE the image with its Retouch and Paint strokes, BrushInputPart.IMAGE the image. The call waits for the block's resources as an export does, and for the tip images and base mask of the target of area. It stops waiting after the setting exportPendingTimeoutSeconds, 60 s by default. A tip image that fails to load draws the round tip. A base mask that fails to load ends the call with the error of the target.

### exportCaptions

```kotlin
abstract fun exportCaptions(block: DesignBlock, mimeType: CaptionMimeType = CaptionMimeType.SRT): String
```

Writes the captions of a caption track as a SubRip (SRT) or WebVTT file. Each cue starts and ends where its caption plays on the page, so the file fits a video export of the page. A hidden or empty caption, and the part of a caption after the end of the page, are left out. A hidden caption track still exports its cues. WebVTT keeps the word timings of each caption as inline timestamps. One caption track holds the captions of one language: read caption/languageTag to name the file. To keep the captions out of the video, call setIncludedInExport with false on the track before the video export.

### exportPreview

```kotlin
abstract suspend fun exportPreview(block: DesignBlock): ByteBuffer
```

Exports a small image of a block to show in your app. A preview does not count as an export. The image is always WebP at quality 0.8 and keeps the block's aspect ratio. A block larger than 262,144 pixels (512 × 512) in area is scaled down to fit. For a video, the preview is one still frame. Use export for a file that you deliver. Performs an internal update to resolve the final layout for the blocks. Will not complete as long as assets are in a pending state; asset loading progresses during engine updates.

### exportVideo

```kotlin
abstract suspend fun exportVideo(block: DesignBlock, timeOffset: Double, duration: Double, mimeType: MimeType, progressCallback: (ExportVideoProgress) -> Unit, options: ExportVideoOptions? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): ByteBuffer
```

```kotlin
abstract suspend fun exportVideo(blocks: List<DesignBlock>, timeOffset: Double, duration: Double, mimeType: MimeType, progressCallback: (ExportVideoProgress) -> Unit, options: ExportVideoOptions? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): List<ByteBuffer>
```

```kotlin
abstract suspend fun exportVideo(block: DesignBlock, mimeType: MimeType = MimeType.MP4, options: ExportVideoOptions? = null, progressCallback: ((ExportVideoProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): ByteBuffer
```

```kotlin
abstract suspend fun exportVideo(blocks: List<DesignBlock>, mimeType: MimeType = MimeType.MP4, options: ExportVideoOptions? = null, progressCallback: ((ExportVideoProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): List<ByteBuffer>
```

Exports a design block as a video file of the given mime type. Note: MP4 exports embed a PNG cover at the page cover time when playback/coverTimeEnabled is true, else at the page playback position. coverTimeOffset overrides both. An MP4 export of a scene uses its first frame as the cover. Note: The export will run across multiple iterations of the update loop. In each iteration a frame is scheduled for encoding. Note: The export happens in a background thread and the Engine instance in the onPreExport lambda is a separate instance. Use it only until the suspending function resumes. Use this lambda to configure the background engine for export. Without a uriResolver, it holds only the buffer…

### exportWithColorMask

```kotlin
abstract suspend fun exportWithColorMask(block: DesignBlock, mimeType: MimeType, maskColor: RGBAColor, options: ExportOptions? = null, onPreExport: suspend Engine.() -> Unit = NoPreExport, uriResolver: (suspend (Uri) -> Uri)? = null): Pair<ByteBuffer, ByteBuffer>
```

```kotlin
abstract suspend fun exportWithColorMask(blocks: List<DesignBlock>, mimeType: MimeType, maskColor: RGBAColor, options: ExportOptions? = null, onPreExport: suspend Engine.() -> Unit = NoPreExport, uriResolver: (suspend (Uri) -> Uri)? = null): List<Pair<ByteBuffer, ByteBuffer>>
```

Exports a design block element as a file of the given mime type. The export of a page slice gives the part of its page inside the page slice, with the bleed of the page on all four sides. At a fold, that bleed shows the content of the page slice beside it. The export of a hidden page slice shows it and its content. Performs an internal update to resolve the final layout for the blocks. Note: The export happens in a background thread and the Engine instance in the onPreExport lambda is a separate instance. Use it only until the suspending function resumes. Use this lambda to configure the background engine for export. Without a uriResolver, it holds only the buffers that the exported scene u…

### export

```kotlin
abstract suspend fun export(block: DesignBlock, mimeType: MimeType, options: ExportOptions? = null, progressCallback: ((ExportPdfProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = NoPreExport, uriResolver: (suspend (Uri) -> Uri)? = null): ByteBuffer
```

```kotlin
abstract suspend fun export(block: DesignBlock, output: OutputStream, mimeType: MimeType = MimeType.PDF, options: ExportOptions? = null, progressCallback: ((ExportPdfProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null)
```

```kotlin
abstract fun export(block: DesignBlock, options: ExportOptions? = null, progressCallback: ((ExportPdfProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): Flow<ByteBuffer>
```

```kotlin
abstract suspend fun export(block: DesignBlock, mimeType: String, options: ExportOptions? = null, onPreExport: suspend Engine.() -> Unit = {}, uriResolver: (suspend (Uri) -> Uri)? = null): ByteBuffer
```

```kotlin
abstract suspend fun export(blocks: List<DesignBlock>, mimeType: MimeType, options: ExportOptions? = null, progressCallback: ((ExportPdfProgress) -> Unit)? = null, onPreExport: suspend Engine.() -> Unit = NoPreExport, uriResolver: (suspend (Uri) -> Uri)? = null): List<ByteBuffer>
```

Exports a design block element as a file of the given mime type. The export of a page slice gives the part of its page inside the page slice, with the bleed of the page on all four sides. At a fold, that bleed shows the content of the page slice beside it. The export of a hidden page slice shows it and its content. Performs an internal update to resolve the final layout for the blocks. Note: The export happens in a background thread and the Engine instance in the onPreExport lambda is a separate instance. Use it only until the suspending function resumes. Use this lambda to configure the background engine for export. Without a uriResolver, it holds only the buffers that the exported scene u…

### fillParent

```kotlin
abstract fun fillParent(block: DesignBlock)
```

```kotlin
abstract fun fillParent(blocks: List<DesignBlock>)
```

Resize and position a block to entirely fill its parent block. The crop values of the block, except for the flip and crop rotation, are reset if it can be cropped. If the size of the block's fill is unknown, the content fill mode is changed from Crop to Cover to prevent invalid crop values. A block that follows a transform parent stops following it. A page slice takes its position from its page, so the call fails with BLOCK.POSITION_PARENT_CONTROLLED on one. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not allow the scope "layer/resize". Required scope: "layer/move" - "layer/resize"

### findAllComponentProperties

```kotlin
abstract fun findAllComponentProperties(component: DesignBlock): List<String>
```

Gets the sorted names of the published properties of a main component.

### findAllCustomShaderPrograms

```kotlin
abstract fun findAllCustomShaderPrograms(): List<String>
```

Return registered program IDs in sorted order.

### findAllInExclusionAreas

```kotlin
abstract fun findAllInExclusionAreas(): List<DesignBlock>
```

Returns all blocks that overlap an exclusion area on their page. The engine never moves a block to satisfy an exclusion area. A scene loaded from a file, or laid out through the API, can legitimately overlap one, and silently repositioning it would lose the author's layout. Use this to warn or to highlight instead.

### findAllMetadata

```kotlin
abstract fun findAllMetadata(block: DesignBlock): List<String>
```

Query all metadata keys that exist on this block.

### findAllPlaceholders

```kotlin
abstract fun findAllPlaceholders(): List<DesignBlock>
```

Return all placeholder blocks in the current scene.

### findAllProperties

```kotlin
abstract fun findAllProperties(block: DesignBlock): List<String>
```

Get all available properties of a block. Each color property, such as "fill/color/value", comes with the float property "fill/color/value/alpha". It reads and writes the alpha of the color, from 0 to 1, and keeps the other components. A CMYK, spot or Gray color reads 1, and a write of another value fails with BLOCK.COLOR_ALPHA_UNSUPPORTED. On a text, a write of "fill/solid/color/alpha" sets the alpha of every run.

### findAllReferencedVariables

```kotlin
abstract fun findAllReferencedVariables(block: DesignBlock): List<String>
```

Get the names of the text variables that a block reads. Doesn't check the block's children or its variable bindings. A text or caption block reads the name in each {{ }} token of its text and of the keyframes of its text: the content of the token without the whitespace around it. A token also reads a text variable whose name differs from its content only in an unneeded emoji variation selector. A page reads the names in its two title templates, which the engine evaluates. A title token or statement can hold an expression, such as {{ default(name, "none") }} or {% if name %}, and the title reads the names in it. A title token whose content is the name of a text variable reads that variable.…

### findAllSelected

```kotlin
abstract fun findAllSelected(): List<DesignBlock>
```

Get all currently selected blocks.

### findAllUnused

```kotlin
abstract fun findAllUnused(): List<DesignBlock>
```

Return all blocks that are not attached to any scene. A block is considered unused when it has no path to a scene (no scene reference and no ancestor that belongs to a scene) and is not itself a scene. Generated blocks and render blocks (fills, effects, shapes, blurs) are excluded, matching the behaviour of findAll.

### findAllVariableBindings

```kotlin
abstract fun findAllVariableBindings(block: DesignBlock): List<String>
```

Get the properties of a block that are bound to a variable.

### findAllVariantProperties

```kotlin
abstract fun findAllVariantProperties(component: DesignBlock): List<String>
```

Gets the sorted names of the variant properties of a main component.

### findAll

```kotlin
abstract fun findAll(): List<DesignBlock>
```

Return all blocks currently known to the engine.

### findBlocksAtScreenPoint

```kotlin
abstract fun findBlocksAtScreenPoint(x: Float, y: Float): List<DesignBlock>
```

Find the blocks under a point on the screen, as a click there would hit them. The screen space is the one of getScreenSpaceBoundingBoxRect. Hidden and generated blocks are not hit. A transparent pixel or a bounding box hit sorts behind a conclusive hit. Fails if no scene exists.

### findBlocksByColor

```kotlin
abstract fun findBlocksByColor(block: DesignBlock, color: Color): List<DesignBlock>
```

Find the blocks in the subtree of a block that use a color. The search reads the same properties as getUsedColors and compares colors the same way.

### findBlocksWithProperty

```kotlin
abstract fun findBlocksWithProperty(blocks: List<DesignBlock>, property: String): List<DesignBlock>
```

Find the blocks of a list that a list call setting a property would take. Keeps each block that has the property and passes every check of that call: its scope, its variable binding and the checks of the setter of the property. A block that the list repeats is kept once. Scopes count only while the debug/enforceScopesInAPIs setting is on. For the alpha of a color property, such as "fill/color/value/alpha", it keeps only the blocks whose color is sRGB. A CMYK, spot or Gray color takes only an alpha of 1.

### findByKind

```kotlin
abstract fun findByKind(blockKind: String): List<DesignBlock>
```

Finds all blocks with the given kind.

### findByName

```kotlin
abstract fun findByName(name: String): List<DesignBlock>
```

Finds all blocks with the given name.

### findByType

```kotlin
abstract fun findByType(type: DesignBlockType): List<DesignBlock>
```

```kotlin
abstract fun findByType(type: ShapeType): List<DesignBlock>
```

```kotlin
abstract fun findByType(type: EffectType): List<DesignBlock>
```

```kotlin
abstract fun findByType(type: BlurType): List<DesignBlock>
```

```kotlin
abstract fun findByType(type: TextAnimatorType): List<DesignBlock>
```

```kotlin
abstract fun findByType(type: MaskType): List<DesignBlock>
```

```kotlin
abstract fun findByType(type: ModifierType): List<DesignBlock>
```

```kotlin
abstract fun findByType(type: String): List<DesignBlock>
```
> **Deprecated:** Use type safe overloads instead. Replace with `this.findByType()`.

Finds all design blocks with the given type.

### findLockingVariableBinding

```kotlin
abstract fun findLockingVariableBinding(block: DesignBlock, edit: BlockEdit): VariableBinding?
```

Find the variable binding that makes the engine refuse an edit of a block. A setter that makes the edit fails with BLOCK.PROPERTY_BOUND for the same property and variable. The result is the first locking binding: other bindings can lock the edit too. Scopes and the transform lock are not checked. "Below" means a block at any depth below the block. - BlockEdit.MOVE: "position/x" or "position/y" of the block is bound, or of a block below a group. setPositionX and setPositionY refuse the bound axis, and both axes of a group. - BlockEdit.MOVE_X: "position/x" of the block is bound, or what locks BlockEdit.MOVE of a group. setPositionX refuses. BlockEdit.MOVE_Y does the same for "position/y" and…

### flattenCombination

```kotlin
abstract fun flattenCombination(block: DesignBlock)
```

Replaces the compound shape of a combination with one vector path of its outline. The block keeps its id, name, look, frame, rotation, own keyframes and animations. The parts are destroyed. The outline keeps the shape that it has at the current time. So the keyframes of the compound shape, of its parts at every level and of their modifiers go. An axis in the Auto mode keeps its laid-out length in the Absolute mode. A block that is not attached to a scene, such as a copy from duplicate that is not attached, flattens too. Its outline is then drawn in the coordinate space of its compound shape. The call fails when the block is not a combination or its outline is empty. Nothing changes then. A…

### flipCropHorizontal

```kotlin
abstract fun flipCropHorizontal(block: DesignBlock)
```

```kotlin
abstract fun flipCropHorizontal(blocks: List<DesignBlock>)
```

Adjusts the crop in order to flip the content along its own horizontal axis.

### flipCropVertical

```kotlin
abstract fun flipCropVertical(block: DesignBlock)
```

```kotlin
abstract fun flipCropVertical(blocks: List<DesignBlock>)
```

Adjusts the crop in order to flip the content along its own vertical axis.

### forceLoadAVResource

```kotlin
abstract suspend fun forceLoadAVResource(block: DesignBlock)
```

Begins loading the required audio and video resource for the given video fill or audio block. If the resource had been loaded earlier and resulted in an error, it will be reloaded. A buffer:// source loads like a file. The call finishes once the engine can read the video, audio or Lottie in the buffer, with the images that a Lottie references. It fails when the buffer holds no file that it can read. A missing or empty buffer, or raw audio samples on an audio block, finish at once. Cancelling the coroutine ends the wait. It stops the download, unless a block or another call needs the file. The engine reads every video fill at each update, so the download of a video fill goes on.

### forceLoadResources

```kotlin
abstract suspend fun forceLoadResources(blocks: List<DesignBlock>)
```

Begins loading the resources of the given blocks and their children. If the resource had been loaded earlier and resulted in an error, it will be reloaded. Note: This function is useful for preloading resources before they are needed. A page slice also loads the resources of the blocks that it owns on its page. The call runs no update, so a block that no update has placed on the page slice yet is left out. Warning: For elements with a source set, all elements in the source set will be loaded. Cancelling the coroutine ends the wait, and stops each load that no block uses and no other call waits for.

### generateAudioThumbnailSequence

```kotlin
abstract fun generateAudioThumbnailSequence(block: DesignBlock, samplesPerChunk: Int, timeBegin: Double, timeEnd: Double, numberOfSamples: Int, numberOfChannels: Int): Flow<AudioThumbnailResult>
```

Generate a thumbnail sequence for the given audio block or video fill. A thumbnail in this case is a chunk of samples in the range of 0 to 1. In case stereo data is requested, the samples are interleaved, starting with the left channel. Note: Only one request per block runs at a time. A second request for the same block waits for the first to finish instead of failing. Note: numberOfSamples counts samples per channel, so each emission carries samplesPerChunk * numberOfChannels floats and the last one may be shorter. Note: A chunk arrives at the end of an engine update. Cancelling the collecting coroutine also drops the chunks that wait for delivery. Note: Collect on the main thread; collect…

### generateVideoThumbnailSequence

```kotlin
abstract fun generateVideoThumbnailSequence(block: DesignBlock, thumbnailHeight: Int, timeBegin: Double, timeEnd: Double, numberOfFrames: Int): Flow<VideoThumbnailResult>
```

Generate a thumbnail sequence for the given video fill or design block. Note: Only one request per design block runs at a time. A second request for the same block waits for the first to finish instead of failing. Note: Thumbnails decode no video while a video export runs or the app is paused. Requests for video fills decode at most two video files at a time, and other files wait in the order of their requests. Requests for one file share its decoder and its decoded frames. Block thumbnails decode first. Frames can arrive in any order. Note: Cancelling the collecting coroutine stops the frames that have not arrived yet. Note: A frame arrives at the end of an engine update, after the update…

### getAVResourceTotalDuration

```kotlin
abstract fun getAVResourceTotalDuration(block: DesignBlock): Double
```

Get the duration in seconds of the video or audio resource that is attached to the given block.

### getActiveSubshape

```kotlin
abstract fun getActiveSubshape(block: DesignBlock): DesignBlock?
```

Gets the subshape of a block's compound shape that the transform handles edit.

### getAnimatedProperties

```kotlin
abstract fun getAnimatedProperties(block: DesignBlock): List<String>
```

Get the properties of a block that have keyframes.

### getAnimatedValue

```kotlin
abstract fun getAnimatedValue(block: DesignBlock, property: String, time: Float): KeyframeValue
```

Get the value that the keyframes give a block property at a time. A relative track adds the static value. A property without keyframes gives its static value. A position/x or position/y track overrides that axis of a position track. Without its own track, position/x gives the x of the position track. An angle is in the angle unit of the scene. Animation presets and the turn along a motion path are not included. A rotation track also moves a block without an anchor, so that it turns around its frame centre. That move is not included either. Throws BLOCK.KEYFRAMES_TIME_OUT_OF_RANGE for a time outside 0, 1, or BLOCK.KEYFRAMES_PROPERTY_NOT_ANIMATABLE when the property has no keyframes and isPro…

### getAudioInfoFromVideo

```kotlin
abstract fun getAudioInfoFromVideo(videoFill: DesignBlock): List<AudioTrackInfo>
```

Get information about all audio tracks from a video fill block.

### getAudioTrackCountFromVideo

```kotlin
abstract fun getAudioTrackCountFromVideo(videoFill: DesignBlock): Int
```

Get the number of available audio tracks in a video fill block.

### getBackgroundColor

```kotlin
abstract fun getBackgroundColor(block: DesignBlock): RGBAColor
```
> **Deprecated:** Use getColor with the property 'backgroundColor/color' instead. It returns Color, an RGBAColor only for sRGB. Replace with `import ly.img.engine.RGBAColor; this.getColor(block, "backgroundColor/color") as RGBAColor`.

Get the background color of the given design block.

### getBindableVariableType

```kotlin
abstract fun getBindableVariableType(block: DesignBlock, property: String): VariableType?
```

Get the type of the variables that setVariableBinding binds to a property of a block. Color variables bind to color properties and number variables to float properties. Image variables bind only to "fill/image/imageFileURI", "fill/image/previewFileURI" and "fill/video/fileURI". Typeface variables bind only to "text/typeface" and "caption/typeface". String variables bind to no property. The alpha of a color property, such as "fill/color/value/alpha", is a float property, so it reports number variables.

### getBlendMode

```kotlin
abstract fun getBlendMode(block: DesignBlock): BlendMode
```

Get the blend mode of the given design block.

### getBlockPointAtScreenPoint

```kotlin
abstract fun getBlockPointAtScreenPoint(block: DesignBlock, x: Float, y: Float): PointF
```

Maps a point on the screen into the local design units of a block, as the editor draws the block. Pass the result to getFillImagePoint, for example from a touch event. The screen space is the one of findBlocksAtScreenPoint. Note that this call runs an internal update that lays out pending changes, because the result depends on the laid-out frame.

### getBlur

```kotlin
abstract fun getBlur(block: DesignBlock): DesignBlock?
```

Get the blur block of the given design block. For example, a graphic has no blur right after create(DesignBlockType.Graphic), although isBlurEnabled returns true.

### getBoolean

```kotlin
abstract fun getBoolean(block: DesignBlock, property: String): Boolean
```

Get the value of a boolean property of the given design block.

### getBrushReplayDuration

```kotlin
abstract fun getBrushReplayDuration(block: DesignBlock): Double
```

Get how long a replay of a brush fill takes, in seconds of playback time. The strokes show one after the other, each at its brush_stroke/startTime or when the stroke before it ends, if that is later. The pauses between points, and the pause before a stroke with Recorded timing, count at most fill/brush/replay/maxPause. The result is divided by fill/brush/replay/speed.

### getBrushStrokePoints

```kotlin
abstract fun getBrushStrokePoints(block: DesignBlock): List<BrushPoint>
```

Get the points of a brush stroke, in the content space of its fill.

### getBrushStrokes

```kotlin
abstract fun getBrushStrokes(block: DesignBlock): List<DesignBlock>
```

Get the brush strokes of a brush fill, in the order they are drawn.

### getBrushTarget

```kotlin
abstract fun getBrushTarget(block: DesignBlock, area: String, effect: String = "", create: Boolean = false): DesignBlock?
```

Get the brush fill that holds the strokes of a brush area of a block. "Paint" and "Retouch" strokes belong to the block. A brush fill block paints into its own fill. "Mask" strokes are in the brush block that is the block's matte. On a page they belong to the page and erase its fill, not its children. "Adjust" strokes are the mask of one effect of the block.

### getChildren

```kotlin
abstract fun getChildren(block: DesignBlock): List<DesignBlock>
```

Get all children of the given block. Children are sorted in their rendering order: Last child is rendered in front of other children. For a scene that arranges its pages, the list leaves out the camera.

### getColor

```kotlin
abstract fun getColor(block: DesignBlock, property: String): Color
```

Get the value of a color property of the given design block.

### getColumnCount

```kotlin
abstract fun getColumnCount(table: DesignBlock): Int
```

Returns the number of column tracks.

### getComponentProperty

```kotlin
abstract fun getComponentProperty(instance: DesignBlock, name: String): String
```

Gets a published property of an instance as text.

### getContentFillHorizontalAlignment

```kotlin
abstract fun getContentFillHorizontalAlignment(block: DesignBlock): HorizontalContentFillAlignment
```

Query a block's horizontal content fill alignment.

### getContentFillMode

```kotlin
abstract fun getContentFillMode(block: DesignBlock): ContentFillMode
```

Query a block's content fill mode.

### getContentFillVerticalAlignment

```kotlin
abstract fun getContentFillVerticalAlignment(block: DesignBlock): VerticalContentFillAlignment
```

Query a block's vertical content fill alignment.

### getCornerPin

```kotlin
abstract fun getCornerPin(block: DesignBlock): List<Float>
```

Returns the quad that a block's frame corners are pinned onto. Note that this call performs an internal update to resolve the block's layout, as setFlipHorizontal does.

### getCropRotation

```kotlin
abstract fun getCropRotation(block: DesignBlock): Float
```

Get the crop rotation of the given design block.

### getCropScaleRatio

```kotlin
abstract fun getCropScaleRatio(block: DesignBlock): Float
```

Get the crop scale ratio of the given design block. On a page with a bleed, a ratio of 1 means that the content covers the page and its bleed. This needs the setting page/imageFillCoversBleed, which is on by default.

### getCropScaleX

```kotlin
abstract fun getCropScaleX(block: DesignBlock): Float
```

Get the crop scale in x direction of the given design block.

### getCropScaleY

```kotlin
abstract fun getCropScaleY(block: DesignBlock): Float
```

Get the crop scale in y direction of the given design block.

### getCropTranslationX

```kotlin
abstract fun getCropTranslationX(block: DesignBlock): Float
```

Get the crop translation in x direction of the given design block.

### getCropTranslationY

```kotlin
abstract fun getCropTranslationY(block: DesignBlock): Float
```

Get the crop translation in y direction of the given design block.

### getCustomShaderInputs

```kotlin
abstract fun getCustomShaderInputs(effect: DesignBlock): List<CustomShaderInputBinding>
```

Return the named inputs of a custom_shader effect or a custom-shader transition.

### getCustomShaderProgramId

```kotlin
abstract fun getCustomShaderProgramId(effect: DesignBlock): String
```

Return the program ID of a custom_shader effect or a custom-shader transition, or an empty string when it has no assignment.

### getCustomShaderProgram

```kotlin
abstract fun getCustomShaderProgram(id: String): CustomShaderProgramDefinition
```

Return a copy of a registered program definition. An unknown ID causes an error.

### getDominantColors

```kotlin
abstract suspend fun getDominantColors(block: DesignBlock, options: DominantColorsOptions = DominantColorsOptions()): List<DominantColor>
```

Extracts the dominant colors from the rendered appearance of a block. Performs an internal update to resolve the final layout for the block. Will not complete as long as assets are in a pending state; asset loading progresses during engine updates. Crops, color adjustments, and effects applied to the block are reflected in the returned palette. Fully or mostly transparent pixels are excluded from the analysis.

### getDouble

```kotlin
abstract fun getDouble(block: DesignBlock, property: String): Double
```

Get the value of a double property of the given design block.

### getDropShadowBlurRadiusX

```kotlin
abstract fun getDropShadowBlurRadiusX(block: DesignBlock): Float
```

Get the drop shadow's blur radius on the x axis of the given design block.

### getDropShadowBlurRadiusY

```kotlin
abstract fun getDropShadowBlurRadiusY(block: DesignBlock): Float
```

Get the drop shadow's blur radius on the y axis of the given design block.

### getDropShadowClip

```kotlin
abstract fun getDropShadowClip(block: DesignBlock): Boolean
```

Get the drop shadow's clipping of the given design block.

### getDropShadowColor

```kotlin
abstract fun getDropShadowColor(block: DesignBlock): Color
```

Get the drop shadow color of the given design block.

### getDropShadowOffsetX

```kotlin
abstract fun getDropShadowOffsetX(block: DesignBlock): Float
```

Get the drop shadow's x offset of the given design block.

### getDropShadowOffsetY

```kotlin
abstract fun getDropShadowOffsetY(block: DesignBlock): Float
```

Get the drop shadow's y offset of the given design block.

### getDuration

```kotlin
abstract fun getDuration(block: DesignBlock): Double
```

Get the playback duration of the given block in seconds. The duration defines for how long the block is active in the scene during playback. For a scene, the length of its video: the durations of its pages without the pages hidden with setVisible, less the overlap of each page transition. Note: The duration is ignored when the scene is not in Video mode.

### getEffectSource

```kotlin
abstract fun getEffectSource(effectBlock: DesignBlock): DesignBlock?
```

Get the block that an effect block reads.

### getEffects

```kotlin
abstract fun getEffects(block: DesignBlock): List<DesignBlock>
```

Get a list of all effects attached to this block.

### getEnumValues

```kotlin
abstract fun getEnumValues(enumProperty: String): List<String>
```

Get all the possible values of an enum given an enum property.

### getEnum

```kotlin
abstract fun getEnum(block: DesignBlock, property: String): String
```

Get the value of an enum property of the given design block.

### getFillImagePoint

```kotlin
abstract fun getFillImagePoint(block: DesignBlock, point: PointF): PointF
```

Maps a point of a block to its position on the image of the block's image fill, through the crop. (0, 0) is the top left corner of the image and (1, 1) the bottom right corner. Multiply by the pixel size of the image to get the pixel, for example to send a tapped point to a segmentation service. Note that this call runs an internal update that lays out pending changes, because the result depends on the laid-out frame.

### getFillOverprint

```kotlin
abstract fun getFillOverprint(block: DesignBlock): Boolean
```

Query whether the fill of the given design block is marked as overprint.

### getFillSolidColor

```kotlin
abstract fun getFillSolidColor(block: DesignBlock): RGBAColor
```

Get the fill color of the given design block. On a later linked block, the call reads the fill of the first linked block.

### getFill

```kotlin
abstract fun getFill(block: DesignBlock): DesignBlock?
```

Returns the block containing the fill properties of the given block. For example, a graphic has no fill right after create(DesignBlockType.Graphic), although isFillEnabled returns true. On a later linked block, the call reads the fill of the first linked block.

### getFloat

```kotlin
abstract fun getFloat(block: DesignBlock, property: String): Float
```

Get the value of a float property of the given design block. The alpha of a color property, such as "fill/color/value/alpha", reads the alpha of that color, or 1 for a CMYK, spot or Gray color.

### getFontRequests

```kotlin
abstract fun getFontRequests(block: DesignBlock, from: Int = -1, to: Int = -1): List<FontRequest>
```

Returns unique stored requests intersecting the text range. Legacy URI fonts have no request.

### getFrameHeight

```kotlin
abstract fun getFrameHeight(block: DesignBlock): Float
```

Get a block's layout height. The layout height is only available after an internal update loop, which may not happen immediately.

### getFrameWidth

```kotlin
abstract fun getFrameWidth(block: DesignBlock): Float
```

Get a block's layout width. The layout width is only available after an internal update loop, which may not happen immediately.

### getFrameX

```kotlin
abstract fun getFrameX(block: DesignBlock): Float
```

Get a block's layout position on the x-axis. The layout position is only available after an internal update loop, which may not happen immediately.

### getFrameY

```kotlin
abstract fun getFrameY(block: DesignBlock): Float
```

Get a block's layout position on the y-axis. The layout position is only available after an internal update loop, which may not happen immediately.

### getGlobalBoundingBoxHeight

```kotlin
abstract fun getGlobalBoundingBoxHeight(block: DesignBlock): Float
```

Get the height of the block's axis-aligned bounding box in the scene's global coordinate space. The scene's global coordinate space has its origin at the top left. A block with a transform parent is placed where its transform parents are at the current playback time. Its own transform stays static, like that of every other block. For such a block the call evaluates the animations of its transform parents at that time.

### getGlobalBoundingBoxWidth

```kotlin
abstract fun getGlobalBoundingBoxWidth(block: DesignBlock): Float
```

Get the width of the block's axis-aligned bounding box in the scene's global coordinate space. The scene's global coordinate space has its origin at the top left. A block with a transform parent is placed where its transform parents are at the current playback time. Its own transform stays static, like that of every other block. For such a block the call evaluates the animations of its transform parents at that time.

### getGlobalBoundingBoxX

```kotlin
abstract fun getGlobalBoundingBoxX(block: DesignBlock): Float
```

Get the x position of the block's axis-aligned bounding box in the scene's global coordinate space. The scene's global coordinate space has its origin at the top left. A block with a transform parent is placed where its transform parents are at the current playback time. Its own transform stays static, like that of every other block. For such a block the call evaluates the animations of its transform parents at that time.

### getGlobalBoundingBoxY

```kotlin
abstract fun getGlobalBoundingBoxY(block: DesignBlock): Float
```

Get the y position of the block's axis-aligned bounding box in the scene's global coordinate space. The scene's global coordinate space has its origin at the top left. A block with a transform parent is placed where its transform parents are at the current playback time. Its own transform stays static, like that of every other block. For such a block the call evaluates the animations of its transform parents at that time.

### getGradientColorStops

```kotlin
abstract fun getGradientColorStops(block: DesignBlock, property: String): List<GradientColorStop>
```

Get the gradient color stops property of the given design block.

### getHeightMode

```kotlin
abstract fun getHeightMode(block: DesignBlock): SizeMode
```

Query a block's mode for its height.

### getHeight

```kotlin
abstract fun getHeight(block: DesignBlock): Float
```

Query a block's height.

### getImageFillColorProfile

```kotlin
abstract fun getImageFillColorProfile(fill: DesignBlock): ImageColorProfile?
```

Reads the ICC profile of the fill's image. The profile of an imported image definition comes first. A definition without a profile returns null, because it replaces the profile that the file embeds. Otherwise the profile is the one that the original JPEG, PNG or WebP file embeds. A fill with a source set reads its largest source. Pass its data to SceneApi.setDocumentColorProfileFromData with ProfileRole.OUTPUT to export in this profile. The image must be loaded. This method starts no download, so call forceLoadResources first. A PNG, JPEG or WebP export reads the Output/RGB slot, and a Gray PNG or JPEG export the Output/Gray slot. A CMYK JPEG export reads the Output/CMYK slot. An export fai…

### getInAnimation

```kotlin
abstract fun getInAnimation(block: DesignBlock): DesignBlock?
```

Get the "in" animation of the given block.

### getInt

```kotlin
abstract fun getInt(block: DesignBlock, property: String): Int
```

Get the value of an int property of the given design block.

### getKeyframeMode

```kotlin
abstract fun getKeyframeMode(block: DesignBlock, property: String): TrackMode
```

Get the mode of the keyframe track of a block property. Throws BLOCK.KEYFRAMES_NO_TRACK when the property has no keyframes, or BLOCK.KEYFRAMES_PROPERTY_NOT_ANIMATABLE when isPropertyAnimatable also returns false.

### getKeyframeTimeAt

```kotlin
abstract fun getKeyframeTimeAt(block: DesignBlock, time: Float): Float
```

Get the keyframe time that a block shows at a time of its playback. On TimeBase.BLOCK this is the time itself. On TimeBase.MEDIA it is the time of the video that the block shows then, so it follows the trim, the speed and the looping of the video. Throws BLOCK.KEYFRAMES_TIME_OUT_OF_RANGE for a time outside 0, 1. On TimeBase.MEDIA it throws BLOCK.KEYFRAMES_TIME_BASE_NEEDS_VIDEO for a block that shows no video, and EDITOR.VIDEO_NOT_LOADED before its video loads.

### getKeyframeTimeBase

```kotlin
abstract fun getKeyframeTimeBase(block: DesignBlock): TimeBase
```

Get the clock that the keyframes of a block run over.

### getKeyframes

```kotlin
abstract fun getKeyframes(block: DesignBlock, property: String): List<Keyframe>
```

Get the keyframes of a block property, sorted by time. The times are on the clock of the block, as getKeyframeTimeBase returns it. getTimeOfKeyframe converts one to a playback time of the block. Throws BLOCK.KEYFRAMES_PROPERTY_NOT_ANIMATABLE when the property has no keyframes and isPropertyAnimatable returns false.

### getKind

```kotlin
abstract fun getKind(block: DesignBlock): String
```

Get the kind of the given block, fails if the block is invalid.

### getLinkedTextBlocks

```kotlin
abstract fun getLinkedTextBlocks(block: DesignBlock): List<DesignBlock>
```

Gets the linked text blocks of a block, in reading order. Entry 0 holds the text and its style. The call throws BLOCK.NOT_VALID and BLOCK.NOT_A_TEXT_BLOCK.

### getLoopAnimation

```kotlin
abstract fun getLoopAnimation(block: DesignBlock): DesignBlock?
```

Get the "loop" animation of the given block.

### getMainComponent

```kotlin
abstract fun getMainComponent(instance: DesignBlock): DesignBlock
```

Gets the main component of an instance.

### getMasks

```kotlin
abstract fun getMasks(block: DesignBlock): List<DesignBlock>
```

Get the masks of a block, in the order in which they combine.

### getMatte

```kotlin
abstract fun getMatte(block: DesignBlock): BlockMatte?
```

Get the matte of a block.

### getMetadata

```kotlin
abstract fun getMetadata(block: DesignBlock, key: String): String
```

Get a metadata value of a block identified by a key. If the key does not exist, yet, this method will fail.

### getModifiers

```kotlin
abstract fun getModifiers(block: DesignBlock): List<DesignBlock>
```

Get the modifiers of a shape, in the order they apply to its path.

### getName

```kotlin
abstract fun getName(block: DesignBlock): String
```

Get a block's name.

### getOpacity

```kotlin
@FloatRange(from = 0.0, to = 1.0)
abstract fun getOpacity(block: DesignBlock): Float
```

Get the opacity of the given design block.

### getOutAnimation

```kotlin
abstract fun getOutAnimation(block: DesignBlock): DesignBlock?
```

Gets the "out" animation of the given block.

### getOwningPageSlice

```kotlin
abstract fun getOwningPageSlice(block: DesignBlock): DesignBlock?
```

Returns the page slice that owns a block on its page. A page slice has no children, so the block is a child of the page, or of a group on the page. The page slice under the center of the block owns it. On a fold, the earlier page slice owns it. A block outside the page belongs to the nearest page slice. A block in a group belongs where its group does. Note that the call runs an internal update when the block has no frame. It does the same when the page has page slices that no update laid out yet.

### getPageSlices

```kotlin
abstract fun getPageSlices(page: DesignBlock): List<DesignBlock>
```

Returns the page slices of a page, in reading order. The list holds hidden page slices too. It is the order of the page slices among the children of the page.

### getParent

```kotlin
abstract fun getParent(block: DesignBlock): DesignBlock?
```

Query a block's parent.

### getPlaybackSpeed

```kotlin
abstract fun getPlaybackSpeed(block: DesignBlock): Float
```

Gets the playback speed multiplier of a block that supports playback control.

### getPlaybackTime

```kotlin
abstract fun getPlaybackTime(block: DesignBlock): Double
```

Get the playback time of the given block. During an export, this returns the time of the playhead and not the time of the exported frame.

### getPlayedDuration

```kotlin
abstract fun getPlayedDuration(block: DesignBlock): Double
```

Get how long the given block plays on its page. The duration of the block, cut to the time in which each track and group around it plays, as playback does. It is 0 for a block that its groups cut off entirely. Runs an internal update that lays out pending changes.

### getPlayedTimeOffset

```kotlin
abstract fun getPlayedTimeOffset(block: DesignBlock): Double
```

Get the time on the page at which the given block starts to play. A time offset is relative to the parent. This adds the offsets of the tracks and groups around the block, and takes away the content start of each group. It counts a negative offset as 0, as playback does. A block that its groups cut off entirely plays nothing. Its time then lies at the start or the end of the time its groups play. Runs an internal update that lays out pending changes.

### getPositionXMode

```kotlin
abstract fun getPositionXMode(block: DesignBlock): PositionMode
```

Query a block's mode for its x position. x * On a page slice the mode is PositionMode.AUTO, because the page sets its position. x * @param block the block to query.

### getPositionX

```kotlin
abstract fun getPositionX(block: DesignBlock): Float
```

Query a block's x position. The position is the block's local origin: the top-left corner of its untransformed frame, in the coordinate space of its parent. Rotation turns the block, and a flip mirrors it, around the center of its frame. So for a rotated or flipped block, the position is not the visual left edge. Use getGlobalBoundingBoxX for the axis-aligned visual bounds.

### getPositionYMode

```kotlin
abstract fun getPositionYMode(block: DesignBlock): PositionMode
```

Query a block's mode for its y position. y * On a page slice the mode is PositionMode.AUTO, because the page sets its position. y * @param block the block to query.

### getPositionY

```kotlin
abstract fun getPositionY(block: DesignBlock): Float
```

Query a block's y position. The position is the block's local origin: the top-left corner of its untransformed frame, in the coordinate space of its parent. Rotation turns the block, and a flip mirrors it, around the center of its frame. So for a rotated or flipped block, the position is not the visual top edge. Use getGlobalBoundingBoxY for the axis-aligned visual bounds.

### getPropertyType

```kotlin
abstract fun getPropertyType(property: String): PropertyType
```

Get the type of a property given its name.

### getRotation

```kotlin
abstract fun getRotation(block: DesignBlock): Float
```

Query a block's rotation in the scene's angle unit (radians by default, see SceneApi.setAngleUnit).

### getRowCount

```kotlin
abstract fun getRowCount(table: DesignBlock): Int
```

Returns the number of row tracks.

### getScreenSpaceBoundingBoxRect

```kotlin
abstract fun getScreenSpaceBoundingBoxRect(blocks: List<DesignBlock>): RectF
```

Get the position and size of the axis-aligned bounding box for the given blocks in screen space. A subshape of a block in the scene, at any depth of nested compound shapes, counts with the box in which the block draws it.

### getShape

```kotlin
abstract fun getShape(block: DesignBlock): DesignBlock?
```

Returns the block containing the shape properties of the given block. For example, a graphic has no shape right after create(DesignBlockType.Graphic).

### getSourceSet

```kotlin
abstract fun getSourceSet(block: DesignBlock, property: String): List<Source>
```

Returns the source set of a source set property of the given block.

### getSpotColorForCutoutType

```kotlin
abstract fun getSpotColorForCutoutType(type: CutoutType): String
```

Get the name of the spot color assigned to a cutout type.

### getState

```kotlin
abstract fun getState(block: DesignBlock): BlockState
```

Get the current state of a block. Note If this block is in error state or this block has a Shape block, Fill block or Effect block(s), that is in error state, the returned state will be BlockState.Error. Else, if this block is in pending state or this block has a Shape block, Fill block or Effect block(s), that is in pending state, the returned state will be BlockState.Pending. Else, the returned state will be BlockState.Ready. A BlockState.Error carries the catalog error of the failed load in BlockState.Error.engineError when the engine knows it, such as a .lottie archive that cannot be read or a video that cannot be decoded. Note: A block whose CMYK or spot color needs the document CMYK p…

### getString

```kotlin
abstract fun getString(block: DesignBlock, property: String): String
```

Get the value of a string property of the given design block. Note that for "text/text", a later linked block returns the text that it shows. Then the call can run an internal update. While the text is edited, the last linked block also returns the text that does not fit.

### getStrokeColor

```kotlin
abstract fun getStrokeColor(block: DesignBlock): Color
```

Get the stroke color of the given design block.

### getStrokeCornerGeometry

```kotlin
abstract fun getStrokeCornerGeometry(block: DesignBlock): StrokeCornerGeometry
```

Get the stroke corner geometry of the given design block.

### getStrokeDashArray

```kotlin
abstract fun getStrokeDashArray(block: DesignBlock): List<Float>
```

Get the custom dash pattern of the given design block's stroke.

### getStrokeDashEndCap

```kotlin
abstract fun getStrokeDashEndCap(block: DesignBlock): StrokeCap
```

Query the cap geometry at the trailing edge of each dash piece.

### getStrokeDashOffset

```kotlin
abstract fun getStrokeDashOffset(block: DesignBlock): Float
```

Get the dash offset of the given design block's stroke.

### getStrokeDashStartCap

```kotlin
abstract fun getStrokeDashStartCap(block: DesignBlock): StrokeCap
```

Query the cap geometry at the leading edge of each dash piece.

### getStrokeEndCap

```kotlin
abstract fun getStrokeEndCap(block: DesignBlock): StrokeCap
```

Query the cap geometry at the end of an open stroked path.

### getStrokeFill

```kotlin
abstract fun getStrokeFill(block: DesignBlock): DesignBlock?
```

Returns the fill block that paints the stroke of the given block.

### getStrokeOverprint

```kotlin
abstract fun getStrokeOverprint(block: DesignBlock): Boolean
```

Query whether the stroke of the given design block is marked as overprint.

### getStrokePosition

```kotlin
abstract fun getStrokePosition(block: DesignBlock): StrokePosition
```

Get the stroke position of the given design block.

### getStrokeStartCap

```kotlin
abstract fun getStrokeStartCap(block: DesignBlock): StrokeCap
```

Query the cap geometry at the start of an open stroked path.

### getStrokeStyle

```kotlin
abstract fun getStrokeStyle(block: DesignBlock): StrokeStyle
```

Get the stroke style of the given design block.

### getStrokeWidth

```kotlin
abstract fun getStrokeWidth(block: DesignBlock): Float
```

Get the stroke width of the given design block.

### getSubshapes

```kotlin
abstract fun getSubshapes(block: DesignBlock): List<DesignBlock>
```

Get the subshapes of a compound shape, in the order in which they combine.

### getTableCellColumnSpan

```kotlin
abstract fun getTableCellColumnSpan(table: DesignBlock, rowIndex: Int, columnIndex: Int): Int
```

Returns the column span of the cell, including from a covered coordinate.

### getTableCellRowSpan

```kotlin
abstract fun getTableCellRowSpan(table: DesignBlock, rowIndex: Int, columnIndex: Int): Int
```

Returns the row span of the cell, including from a covered coordinate.

### getTableCell

```kotlin
abstract fun getTableCell(table: DesignBlock, rowIndex: Int, columnIndex: Int): DesignBlock
```

Returns the cell’s content block. A covered coordinate resolves to the merged cell’s anchor.

### getTextAllowedTypefaces

```kotlin
abstract fun getTextAllowedTypefaces(block: DesignBlock): List<String>
```

Returns the typefaces that a font change may give the text block. Font pickers offer only these.

### getTextAnimators

```kotlin
abstract fun getTextAnimators(block: DesignBlock): List<DesignBlock>
```

Get the text animators of a block, in the order they apply.

### getTextArtwork

```kotlin
abstract fun getTextArtwork(block: DesignBlock): TextArtwork?
```

Gets the graphics and text baselines set on a text block, or null if no artwork is set. This API is experimental.

### getTextAsHTML

```kotlin
abstract fun getTextAsHTML(block: DesignBlock, from: Int = -1, to: Int = -1): String
```

Returns a range of a text block as HTML with its formatting, for the clipboard. The HTML states the color, background color, weight, italic, decorations, script style, case, font size and typeface of each run as inline CSS. It states the list style, list level and alignment of each paragraph. Other apps read it on paste, and replaceTextWithHTML reads every property back. The typeface applies only when a typeface of the scene holds its font file. The font size and the line height are CSS values, so other apps show them as the block does.

### getTextBackgroundColorEnabled

```kotlin
abstract fun getTextBackgroundColorEnabled(block: DesignBlock, from: Int = -1, to: Int = -1): List<Boolean>
```

Returns the ordered unique list of background states of the text in the selected range. Text without a background reports false.

### getTextBackgroundColors

```kotlin
abstract fun getTextBackgroundColors(block: DesignBlock, from: Int = -1, to: Int = -1): List<Color>
```

Returns the ordered unique list of background colors of the text in the selected range. A background that is off reports its color too, so getTextBackgroundColorEnabled tells whether it is drawn. Text without a background is reported as a fully transparent color.

### getTextBaselineShifts

```kotlin
abstract fun getTextBaselineShifts(block: DesignBlock, from: Int = -1, to: Int = -1): List<Float>
```

Returns the unique baseline shift values across the grapheme range, in design units.

### getTextCases

```kotlin
abstract fun getTextCases(block: DesignBlock, from: Int = -1, to: Int = -1): List<TextCase>
```

Returns the ordered list of text cases of the text in the selected range.

### getTextCharacterInkBoxes

```kotlin
abstract fun getTextCharacterInkBoxes(block: DesignBlock, from: Int = -1, to: Int = -1): List<CharacterInkBox>
```

Returns the tight ink-paint bounding box of each grapheme in the given range. Required scope: "text/character" Each entry corresponds to one grapheme cluster in [from, to). Non-printable graphemes (newlines, zero-width joiners, etc.) yield a zero-rect with the correct baselineY. All coordinates are in global scene space (Y-down).

### getTextColors

```kotlin
abstract fun getTextColors(block: DesignBlock, from: Int = -1, to: Int = -1): List<Color>
```

Returns the ordered unique list of colors of the text in the selected range.

### getTextCursorRange

```kotlin
abstract fun getTextCursorRange(): IntRange?
```

Returns the indices of the selected range of the text block that is currently being edited. If both the start and end index of the returned range have the same value, then the text cursor is positioned at that index. On a linked text block, the call can run an internal update first when the layout has pending changes.

### getTextDecorations

```kotlin
abstract fun getTextDecorations(block: DesignBlock, from: Int = -1, to: Int = -1): List<TextDecorationConfig>
```

Returns the ordered list of unique text decoration configurations in the selected range.

### getTextEffectiveHorizontalAlignment

```kotlin
abstract fun getTextEffectiveHorizontalAlignment(block: DesignBlock): HorizontalAlignment
```

Gets the effective horizontal alignment of a text block. If the alignment is set to Auto, this returns the resolved alignment (Left or Right) based on the text direction of the first logical run. This never returns 'Auto'.

### getTextFontSizes

```kotlin
abstract fun getTextFontSizes(block: DesignBlock, from: Int = -1, to: Int = -1): List<Float>
```

Returns the ordered unique list of font sizes of the text in the selected range.

### getTextFontStyles

```kotlin
abstract fun getTextFontStyles(block: DesignBlock, from: Int = -1, to: Int = -1): List<FontStyle>
```

Returns the ordered unique list of font styles of the text in the selected range.

### getTextFontWeights

```kotlin
abstract fun getTextFontWeights(block: DesignBlock, from: Int = -1, to: Int = -1): List<FontWeight>
```

Returns the ordered unique list of font weights of the text in the selected range.

### getTextHorizontalAlignment

```kotlin
abstract fun getTextHorizontalAlignment(block: DesignBlock, paragraphIndex: Int = -1): HorizontalAlignment?
```

Returns the paragraph-level horizontal alignment override for a specific paragraph, or the block-level alignment for negative paragraph indices.

### getTextHorizontalScales

```kotlin
abstract fun getTextHorizontalScales(block: DesignBlock, from: Int = -1, to: Int = -1): List<Float>
```

Returns the unique horizontal scale factors across the grapheme range, in text order.

### getTextKernings

```kotlin
abstract fun getTextKernings(block: DesignBlock, from: Int = -1, to: Int = -1): List<Float>
```

Returns the unique kerning values across the grapheme range.

### getTextLineBoundingBoxRect

```kotlin
abstract fun getTextLineBoundingBoxRect(block: DesignBlock, index: Int): RectF
```

Returns the bounds of the visible area of the given line of the text block. The values are in the scene's global coordinate space (which has its origin at the top left).

### getTextLineHeight

```kotlin
abstract fun getTextLineHeight(block: DesignBlock, paragraphIndex: Int): Float
```

Returns the line height multiplier for a specific paragraph of a text block. Returns the per-paragraph override if one is set, otherwise returns the block-level lineHeight.

### getTextListLevel

```kotlin
abstract fun getTextListLevel(block: DesignBlock, paragraphIndex: Int): Int
```

Returns the list nesting level for a specific paragraph of a text block.

### getTextListStyle

```kotlin
abstract fun getTextListStyle(block: DesignBlock, paragraphIndex: Int): ListStyle
```

Returns the list style for a specific paragraph of a text block.

### getTextOnPathFlipped

```kotlin
abstract fun getTextOnPathFlipped(block: DesignBlock): Boolean
```

Returns whether text is placed on the opposite side of the baseline path.

### getTextOnPathOffset

```kotlin
abstract fun getTextOnPathOffset(block: DesignBlock): Float
```

Returns the start offset along the baseline path as a proportion of the path length.

### getTextOnPath

```kotlin
abstract fun getTextOnPath(block: DesignBlock): String?
```

Returns the SVG path currently used as the text block's baseline, or null if normal layout is active.

### getTextOpenTypeFeatures

```kotlin
abstract fun getTextOpenTypeFeatures(block: DesignBlock, from: Int = -1, to: Int = -1): List<List<OpenTypeFeature>>
```

Returns the unique OpenType feature lists across the grapheme range. Each list holds one entry per tag, sorted by tag. A range without features returns one empty list.

### getTextOversetLength

```kotlin
abstract fun getTextOversetLength(block: DesignBlock): Int
```

Gets the length of the text that does not fit into a text block or its linked blocks. The length counts graphemes, the characters as a reader counts them: an emoji counts 1, also an emoji with a skin tone or a ZWJ sequence. For a linked block, this is the text after the last linked block, and every linked block returns the same number. After the first layout of the block, the length is 0 while a font of the text loads. It is also 0 for a block that does not clip its lines (text/clipLinesOutsideOfFrame false), because the block draws every line. Of linked blocks, only the last linked block can turn clipping off. The call can run an internal update when the layout has pending changes.

### getTextParagraphIndices

```kotlin
abstract fun getTextParagraphIndices(block: DesignBlock, from: Int = -1, to: Int = -1): List<Int>
```

Returns the 0-based paragraph indices that overlap the given range.

### getTextRenderDiagnostics

```kotlin
abstract fun getTextRenderDiagnostics(block: DesignBlock): TextRenderDiagnostics
```

Returns current font provenance, missing glyph ranges, and optional planar layout. Processes pending layout synchronously, including when implicit updates are disabled, without waiting for font resources. Indices are half-open UTF-16 offsets into the returned rendered text after case transformations and template substitutions. Layout excludes strokes, effects, animations, and block transforms. Pending and curved text can have no planar layout.

### getTextRuns

```kotlin
abstract fun getTextRuns(block: DesignBlock, from: Int = -1, to: Int = -1, unit: FontUnit = FontUnit.POINT): List<TextRunInfo>
```

Returns all text runs within the given range of text. Each run represents a contiguous span of text with uniform formatting. Runs are ordered and together cover the full requested range.

### getTextScriptStyles

```kotlin
abstract fun getTextScriptStyles(block: DesignBlock, from: Int = -1, to: Int = -1): List<ScriptStyle>
```

Returns the ordered list of unique script styles of the text in the selected range.

### getTextStrokeColors

```kotlin
abstract fun getTextStrokeColors(block: DesignBlock, from: Int = -1, to: Int = -1): List<Color>
```

Returns the ordered unique list of stroke colors of the text in the selected range. Text that sets no stroke color of its own reports the block value ("stroke/color").

### getTextStrokeEnabled

```kotlin
abstract fun getTextStrokeEnabled(block: DesignBlock, from: Int = -1, to: Int = -1): List<Boolean>
```

Returns the ordered unique list of stroke states of the text in the selected range. Text that sets no stroke state of its own reports the block value ("stroke/enabled").

### getTextStrokeWidths

```kotlin
abstract fun getTextStrokeWidths(block: DesignBlock, from: Int = -1, to: Int = -1): List<Float>
```

Returns the ordered unique list of stroke widths of the text in the selected range. Text that sets no stroke width of its own reports the block value ("stroke/width").

### getTextTimings

```kotlin
abstract fun getTextTimings(block: DesignBlock): List<TextTiming>
```

Gets the timed ranges of a text, as they apply to its current text.

### getTextVariationAxes

```kotlin
abstract fun getTextVariationAxes(block: DesignBlock, from: Int = -1, to: Int = -1): List<List<VariationAxisValue>>
```

Returns the unique variation axis value lists across the grapheme range. Each list holds one entry per tag, sorted by tag. A range without axis values returns one empty list.

### getTextVisibleLineContent

```kotlin
abstract fun getTextVisibleLineContent(block: DesignBlock, lineIndex: Int): String
```

Returns the text content of the given visible line of the text block.

### getTextVisibleLineCount

```kotlin
abstract fun getTextVisibleLineCount(block: DesignBlock): Int
```

Returns the number of visible lines in the given text block.

### getTimeOfKeyframe

```kotlin
abstract fun getTimeOfKeyframe(block: DesignBlock, keyframeTime: Float): Float
```

Get the first time of its playback at which a block shows a keyframe time, the inverse of getKeyframeTimeAt. A looping video shows the keyframe time again later. Throws BLOCK.KEYFRAMES_TIME_NOT_SHOWN for a keyframe time that the block never shows: before its start, after its end, or trimmed away. Throws BLOCK.KEYFRAMES_TIME_OUT_OF_RANGE for a time that is not finite. On TimeBase.MEDIA the errors of getKeyframeTimeAt apply too.

### getTimeOffset

```kotlin
abstract fun getTimeOffset(block: DesignBlock): Double
```

Get the time offset of the given block relative to its parent.

### getTransformParent

```kotlin
abstract fun getTransformParent(block: DesignBlock): DesignBlock?
```

Returns the block whose transform the given block follows.

### getTransition

```kotlin
abstract fun getTransition(block: DesignBlock): DesignBlock
```

Gets the outgoing transition assigned to a clip or a page.

### getTrimLength

```kotlin
abstract fun getTrimLength(block: DesignBlock): Double
```

Get the trim length of the given block or fill.

### getTrimOffset

```kotlin
abstract fun getTrimOffset(block: DesignBlock): Double
```

Get the trim offset of this block. Note: This requires the video or audio clip to be loaded.

### getType

```kotlin
abstract fun getType(block: DesignBlock): String
```

Get the type of the given block, fails if the block is invalid.

### getTypeface

```kotlin
abstract fun getTypeface(block: DesignBlock): Typeface
```

Returns the typeface property of the text block. Does not return the typefaces of the text runs.

### getTypefaces

```kotlin
abstract fun getTypefaces(block: DesignBlock, from: Int = -1, to: Int = -1): List<Typeface>
```

Returns the typefaces of the text block.

### getUUID

```kotlin
abstract fun getUUID(block: DesignBlock): String
```

Get a block's unique identifier.

### getUri

```kotlin
abstract fun getUri(block: DesignBlock, property: String): Uri
```

Get the value of a uri property of the given design block.

### getUsedColors

```kotlin
abstract fun getUsedColors(block: DesignBlock): List<Color>
```

Get the distinct colors that a block and all its descendants use. The colors come from the text runs and their background colors, the solid fill, each gradient fill color stop, the stroke or each color of its stroke fill, the stroke color of each text run, the drop shadow and the background color. These are the colors that the Document Colors asset source lists, except that it leaves out the text run background colors. A disabled fill, stroke, drop shadow or background color contributes no color, and a disabled fill also hides the text runs. The fill of a text block whose runs all have their own color paints nothing, so it contributes no color. A later linked block draws the fill of the fir…

### getVariableBinding

```kotlin
abstract fun getVariableBinding(block: DesignBlock, property: String): String?
```

Get the variable that a block property is bound to. The alpha of a color property, such as "fill/color/value/alpha", returns its number variable. Without one, it returns the color variable that sets the whole color.

### getVariantProperty

```kotlin
abstract fun getVariantProperty(component: DesignBlock, name: String): String
```

Gets the value of a variant property of a main component.

### getVec2

```kotlin
abstract fun getVec2(block: DesignBlock, property: String): Vector2
```

Get the value of a vec2 property of the given design block.

### getVideoHeight

```kotlin
abstract fun getVideoHeight(videoFill: DesignBlock): Int
```

Get the video height in pixels of the video resource that is attached to the given block.

### getVideoWidth

```kotlin
abstract fun getVideoWidth(videoFill: DesignBlock): Int
```

Get the video width in pixels of the video resource that is attached to the given block.

### getVolume

```kotlin
@FloatRange(from = 0.0, to = 1.0)
abstract fun getVolume(block: DesignBlock): Float
```

Get the audio volume of the given block.

### getWidthMode

```kotlin
abstract fun getWidthMode(block: DesignBlock): SizeMode
```

Query a block's mode for its width.

### getWidth

```kotlin
abstract fun getWidth(block: DesignBlock): Float
```

Query a block's width.

### group

```kotlin
abstract fun group(blocks: List<DesignBlock>): DesignBlock
```

Group blocks together. The group becomes the blocks' new parent and takes the first block's parent as its own. Grouping does not change the children's positions: they stay relative to the group's parent, not to the group. In nested groups, they stay relative to the first ancestor that is not a group. The engine computes the group's position and size from the children's combined bounds. Moving the group moves all of its children by the same offset. The blocks keep their times on the timeline. The group spans from the earliest start to the latest end of the blocks, and their time offsets become relative to the group. A block in a group with a playback/contentStart first drops the part before…

### hasCornerPin

```kotlin
abstract fun hasCornerPin(block: DesignBlock): Boolean
```

Returns whether a block's corner pin moves any corner away from its frame.

### hasMetadata

```kotlin
abstract fun hasMetadata(block: DesignBlock, key: String): Boolean
```

Check if the block has metadata associated with the key.

### hasSameValue

```kotlin
abstract fun hasSameValue(blocks: List<DesignBlock>, property: String): Boolean
```

Check whether every block of a list holds the same value of a property. A text block whose runs hold more than one font size (text/fontSize) or text color (fill/solid/color) counts as different, also as the only block of the list. So does a text whose runs hold more than one stroke state, color or width (stroke/enabled, stroke/color, stroke/width). A text compares the stroke that its letters draw. An empty list holds the same value.

### hasTransformAnchor

```kotlin
abstract fun hasTransformAnchor(block: DesignBlock): Boolean
```

Returns whether a block has its own anchor. Setting transform/anchor/x or transform/anchor/y, even to 0, or giving one of them keyframes, gives a block an anchor. A rotation keyframe track turns a block with an anchor around the anchor, and a block without one around its frame center, as setRotation does.

### insertBrushStroke

```kotlin
abstract fun insertBrushStroke(block: DesignBlock, strokeBlock: DesignBlock, index: Int)
```

Inserts a brush stroke at the given index into the strokes of a brush fill. Later strokes draw on top of earlier ones. A brush stroke belongs to one fill at a time. A stroke that already belongs to this fill moves to the index and keeps its identity. When the fill's resolution differs from 1024 x 1024, the points of a stroke set before the insert keep their position in px. Required scope: "fill/change"

### insertChild

```kotlin
abstract fun insertChild(parent: DesignBlock, child: DesignBlock, index: Int)
```

Insert a new or existing child at a certain position in the parent's children. A move fails when it would put a block with a matte inside its matte source, or on another page than its source. A camera can only be a child of its own scene, and it takes no children. A page slice takes no children, and it can only be a child of a page with a rect shape. A video scene takes no page slice. A page slice that a block load or duplicate returns holds the blocks that it was saved with. The next update moves them onto the page, into the new place of the page slice. A page slice that is larger across the axis than the page slices of its new page resizes them and the page. A smaller one takes their size…

### insertEffect

```kotlin
abstract fun insertEffect(block: DesignBlock, effectBlock: DesignBlock, index: Int)
```

Inserts an effect at the given index into the list of effects of the given block. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. The same effect can appear multiple times in the list and won't be removed if appended again. Required scope: "appearance/effect"

### insertMask

```kotlin
abstract fun insertMask(block: DesignBlock, maskBlock: DesignBlock, index: Int)
```

Inserts a mask at the given index into the masks of the block. A mask can be used by more than one block. Required scope: "layer/clipping"

### insertModifier

```kotlin
abstract fun insertModifier(block: DesignBlock, modifierBlock: DesignBlock, index: Int)
```

Inserts a modifier at the given index into the modifiers of a shape. The same modifier can appear multiple times in the list. Required scope: "shape/change" on every block that uses the shape.

### insertSubshape

```kotlin
abstract fun insertSubshape(block: DesignBlock, subshapeBlock: DesignBlock, index: Int)
```

Inserts a subshape at the given index of a compound shape. A compound shape in a component instance keeps its subshapes: edit the component instead. The subshape at index 0 is the base, and each later subshape combines with the result so far by shape/compound/mode. The placement properties of the subshape (shape/position/x, shape/width, shape/rotation, ...) place it in the compound's coordinate space. A shape has one owner, so the subshape is detached from its previous block or compound shape. Line shapes cannot be subshapes. The call fails when the shape tree would nest more than 128 shapes. Required scope: "shape/change"

### insertTableColumns

```kotlin
abstract fun insertTableColumns(table: DesignBlock, atColumnIndex: Int, columnCount: Int)
```

Inserts columns before the given zero-based boundary. The last boundary appends. New cells start empty and inherit styles from the previous column, or the next column when inserted at the start.

### insertTableRows

```kotlin
abstract fun insertTableRows(table: DesignBlock, atRowIndex: Int, rowCount: Int)
```

Inserts rows before the given zero-based boundary. The last boundary appends. New cells start empty and inherit styles from the previous row, or the next row when inserted at the start.

### insertTextAnimator

```kotlin
abstract fun insertTextAnimator(block: DesignBlock, animatorBlock: DesignBlock, index: Int)
```

Inserts a text animator at the given index into the text animators of a block. A text animator belongs to one block at a time. Required scope: "appearance/animation"

### insertTextAtCursor

```kotlin
abstract fun insertTextAtCursor(text: String)
```

Insert text at the cursor of the edited text block, as typing does, and replace the selection. The edits form one undo step with the typing of the same edit session, when the Text edit mode ends. Unlike a typed space, the text starts no numbered list.

### isAVResourceLoaded

```kotlin
abstract fun isAVResourceLoaded(block: DesignBlock): Boolean
```

Returns whether the audio and video resource for the given video fill or audio block is loaded. Note that the function is unstable and mared with UnstableEngineApi. A buffer:// source counts as loaded once the engine has read its file, with the images that a Lottie references. A missing or empty buffer, or raw audio samples on an audio block, count as loaded.

### isAlignable

```kotlin
abstract fun isAlignable(blocks: List<DesignBlock>): Boolean
```

Confirms that a given set of blocks can be aligned. A page slice cannot be aligned, so the result is false when blocks holds one.

### isAllowedByScope

```kotlin
abstract fun isAllowedByScope(block: DesignBlock, key: String): Boolean
```

Check if a scope is allowed for a given block. On a linked text block, "stroke/change", "appearance/shadow", "fill/change", "layer/opacity" and "layer/blendMode" are allowed only when all its linked text blocks allow them. "fill/change" also guards the text color, so a linked block that denies it locks the text color of every linked block. The same holds for "appearance/effect", "appearance/adjustments", "appearance/filter" and "appearance/blur", because all linked text blocks share the effects and the blur. For attached page slices, lifecycle queries use the containing spread's spread/pageCount permission. The query reports effective permissions even when API scope enforcement is disabled.…

### isAlwaysOnBottom

```kotlin
abstract fun isAlwaysOnBottom(block: DesignBlock): Boolean
```

Query a block's always-on-bottom property.

### isAlwaysOnTop

```kotlin
abstract fun isAlwaysOnTop(block: DesignBlock): Boolean
```

Query a block's always-on-top property.

### isBackgroundColorEnabled

```kotlin
abstract fun isBackgroundColorEnabled(block: DesignBlock): Boolean
```

Query if the background of the given design block is enabled.

### isBlurEnabled

```kotlin
abstract fun isBlurEnabled(block: DesignBlock): Boolean
```

Query if blur is enabled for the given block. The flag does not depend on an attached blur block. It defaults to true, so a fresh graphic reports its blur as enabled while getBlur returns null.

### isClipped

```kotlin
abstract fun isClipped(block: DesignBlock): Boolean
```

Query a block's clipped state. If true, the block should clip

### isCombinable

```kotlin
abstract fun isCombinable(blocks: List<DesignBlock>): Boolean
```

Checks whether blocks could be combined. Only graphics blocks, text blocks and exclusion areas can be combined. An exclusion area combines only with another exclusion area. All blocks must have the "lifecycle/duplicate" scope enabled. A block with children cannot be combined, because its children would go with it.

### isCombination

```kotlin
abstract fun isCombination(block: DesignBlock): Boolean
```

Checks whether a block is a combination: a design block whose shape is a compound shape. The result of combine with CombineOptions.editable is one, and so is every other block with a compound shape. Pass the design block, not its compound shape.

### isComponent

```kotlin
abstract fun isComponent(block: DesignBlock): Boolean
```

Checks whether a block is a main component.

### isConvertibleToShape

```kotlin
abstract fun isConvertibleToShape(block: DesignBlock): Boolean
```

Checks whether a block can be converted to a shape with convertToShape. A text block can, unless it shows a background, and so can a graphic with a shape and a visible stroke. The block must have the "lifecycle/duplicate" and "lifecycle/destroy" scopes enabled. A combination cannot be converted; flatten it first with flattenCombination.

### isCropAspectRatioLocked

```kotlin
abstract fun isCropAspectRatioLocked(block: DesignBlock): Boolean
```

Check if the crop aspect ratio is locked for the given block. When locked, crop handles will maintain the current aspect ratio during resize.

### isDistributable

```kotlin
abstract fun isDistributable(blocks: List<DesignBlock>): Boolean
```

Confirms that a given set of blocks can be distributed. A page slice cannot be distributed, so the result is false when blocks holds one.

### isDropShadowEnabled

```kotlin
abstract fun isDropShadowEnabled(block: DesignBlock): Boolean
```

Query if the drop shadow of the given design block is enabled.

### isEffectEnabled

```kotlin
abstract fun isEffectEnabled(effectBlock: DesignBlock): Boolean
```

Queries whether an effect block is enabled and therefore applies its effect.

### isFillEnabled

```kotlin
abstract fun isFillEnabled(block: DesignBlock): Boolean
```

Query if the fill of the given design block is enabled. The flag does not depend on an attached fill block. It defaults to true, so a fresh graphic reports its fill as enabled while getFill returns null. On a later linked block, the call reads the fill of the first linked block.

### isFlipHorizontal

```kotlin
abstract fun isFlipHorizontal(block: DesignBlock): Boolean
```

Query a block's horizontal flip state.

### isFlipVertical

```kotlin
abstract fun isFlipVertical(block: DesignBlock): Boolean
```

Query a block's vertical flip state.

### isForceMuted

```kotlin
abstract fun isForceMuted(block: DesignBlock): Boolean
```

Query whether the block is muted due to engine constraints.

### isGroupable

```kotlin
abstract fun isGroupable(blocks: List<DesignBlock>): Boolean
```

Confirms that a given set of blocks can be grouped together. A caption or a caption track cannot be grouped, because a caption plays from the caption track of its page. A camera cannot be grouped, because a scene finds its camera among its own children.

### isHovered

```kotlin
abstract fun isHovered(block: DesignBlock): Boolean
```

Get the hover state of a block. Fails for invalid blocks.

### isIncludedInExport

```kotlin
abstract fun isIncludedInExport(block: DesignBlock): Boolean
```

Query if the given block is included on the exported result.

### isInstance

```kotlin
abstract fun isInstance(block: DesignBlock): Boolean
```

Checks whether a block is the top block of an instance.

### isLineOrigin

```kotlin
abstract fun isLineOrigin(block: DesignBlock): Boolean
```

Checks whether a graphic block originated as a line shape. Returns true for line graphics in their original line state, and continues to return true after the user enters vector-edit mode (the underlying shape becomes a generic vector path, but the graphic itself is still the same line-derived block). The flag only resets to false when the shape is replaced by a non-line shape via setShape.

### isLooping

```kotlin
abstract fun isLooping(block: DesignBlock): Boolean
```

Query whether the block is looping.

### isMuted

```kotlin
abstract fun isMuted(block: DesignBlock): Boolean
```

Query whether the block is muted.

### isPageDurationSource

```kotlin
abstract fun isPageDurationSource(block: DesignBlock): Boolean
```

Returns whether the block is a duration source block.

### isPlaceholderBehaviorEnabled

```kotlin
abstract fun isPlaceholderBehaviorEnabled(block: DesignBlock): Boolean
```

Query whether the placeholder behavior for a block is enabled.

### isPlaceholderControlsButtonEnabled

```kotlin
abstract fun isPlaceholderControlsButtonEnabled(block: DesignBlock): Boolean
```

Query whether the placeholder button for a block is shown.

### isPlaceholderControlsOverlayEnabled

```kotlin
abstract fun isPlaceholderControlsOverlayEnabled(block: DesignBlock): Boolean
```

Query whether the placeholder overlay pattern for a block is shown.

### isPlaceholderEnabled

```kotlin
abstract fun isPlaceholderEnabled(block: DesignBlock): Boolean
```

Query whether the placeholder function for a block is enabled.

### isPlaying

```kotlin
abstract fun isPlaying(block: DesignBlock): Boolean
```

Returns whether the block is currently during active playback.

### isPropertyAnimatable

```kotlin
abstract fun isPropertyAnimatable(block: DesignBlock, property: String): Boolean
```

Check whether a property of a block can have keyframes.

### isPropertyReadable

```kotlin
abstract fun isPropertyReadable(property: String): Boolean
```

Check if a property with a given name is readable.

### isPropertyWritable

```kotlin
abstract fun isPropertyWritable(property: String): Boolean
```

Check if a property with a given name is writeable.

### isPropertyWriteable

```kotlin
abstract fun isPropertyWriteable(property: String): Boolean
```
> **Deprecated:** Use isPropertyWritable instead. Replace with `this.isPropertyWritable(property)`.

Check if a property with a given name is writeable.

### isScopeEnabled

```kotlin
abstract fun isScopeEnabled(block: DesignBlock, key: String): Boolean
```

Query whether a scope is enabled for a given block.

### isSelected

```kotlin
abstract fun isSelected(block: DesignBlock): Boolean
```

Get the selected state of a block.

### isSoloPlaybackEnabled

```kotlin
abstract fun isSoloPlaybackEnabled(block: DesignBlock): Boolean
```

Return whether the given block or fill is currently set to play its contents while the rest of the scene remains paused.

### isStrokeEnabled

```kotlin
abstract fun isStrokeEnabled(block: DesignBlock): Boolean
```

Query if the stroke of the given design block is enabled.

### isTransformLocked

```kotlin
abstract fun isTransformLocked(block: DesignBlock): Boolean
```

Query a block's transform locked state. If true, the block's transform can't be changed. The lock covers the static transform: keyframe tracks on the position, rotation, size, scale, anchor or skew still animate a locked block.

### isValid

```kotlin
abstract fun isValid(block: DesignBlock?): Boolean
```

Check if a block is valid. A block becomes invalid once it has been destroyed. Note that a block belongs to the engine that created it. Another engine can hand out the same number for a different block, so this check does not detect a block from another engine.

### isVisibleAtCurrentPlaybackTime

```kotlin
abstract fun isVisibleAtCurrentPlaybackTime(block: DesignBlock): Boolean
```

Returns whether the block should be visible on the canvas at the current playback time.

### isVisible

```kotlin
abstract fun isVisible(block: DesignBlock): Boolean
```

Query a block's visibility. Reports the visibility you set, not the current view. A page that single page mode takes out of view stays visible; use getCurrentPages to read the view.

### joinTables

```kotlin
abstract fun joinTables(table: DesignBlock, otherTable: DesignBlock)
```

Appends the rows of another table, then invalidates its block ID.

### joinVideos

```kotlin
abstract suspend fun joinVideos(partUris: List<Uri>, audioUri: Uri? = null, mimeType: MimeType = MimeType.MP4, progressCallback: ((JoinVideosProgress) -> Unit)? = null): ByteBuffer
```

Joins the MP4 files of adjacent time ranges of one video export into one MP4 file, without a new encode. Export the ranges with exportVideo, for example in parallel engines, and the audio of the whole range once with exportAudio as MimeType.AUDIO_MP4. A part that a crash or a cancel stopped is exported again, and the finished parts are kept. Cancelling the coroutine stops the join.

### linkTextBlocks

```kotlin
abstract fun linkTextBlocks(previous: DesignBlock, block: DesignBlock)
```

Links an empty text block after another text block. The linked blocks show one text. The first linked block holds the text and its style. Text that does not fit into a block continues in the next linked block, also on another page. block must be empty. It is a text block with no links, or the empty first block of other linked blocks. In the second case, all of its linked blocks join, in their order. When previous already has a next block, block goes between previous and that block. The text flows into the changed blocks during the next update. The call adds no undo step.

### listBrushTargets

```kotlin
abstract fun listBrushTargets(block: DesignBlock): List<BrushTarget>
```

List the brush targets that a block has: "Paint", "Mask", the "Adjust" targets in effect order and "Retouch".

### loadFromArchive

```kotlin
abstract suspend fun loadFromArchive(archiveUri: Uri): List<DesignBlock>
```

Loads existing blocks from an archive. The archiveUri should be that of a file previously saved with saveToArchive. The blocks are not attached by default and won't be visible until attached to a page or the scene. The UUID of the loaded blocks is replaced with a new one. Cancelling the coroutine stops the download, and no block is created.

### loadFromString

```kotlin
abstract suspend fun loadFromString(block: String): List<DesignBlock>
```

Loads existing blocks from the given string. The blocks are not attached by default and won't be visible until attached to a page or the scene. The UUID of the loaded blocks is replaced with a new one. A damaged string, such as one with a missing key or a value of the wrong type, throws and adds no block. A block with a brush Mask target saves its matte source with it. The load returns only the given blocks, and appending or inserting a block attaches its source to the block's page.

### loadFromURL

```kotlin
abstract suspend fun loadFromURL(url: Uri): List<DesignBlock>
```

Loads existing blocks from a URL. The URL should point to a blocks file within an unzipped archive directory previously saved with saveToArchive. The blocks are not attached by default and won't be visible until attached to a page or the scene. The UUID of the loaded blocks is replaced with a new one.

### mergeCaptionWithPrevious

```kotlin
abstract fun mergeCaptionWithPrevious(block: DesignBlock, keepCurrent: Boolean = false): CaptionMerge
```

Merges a caption with the caption before it in its parent. The merged text is the previous text, one space when both texts are not empty, and the text of the caption. The merged caption starts where the previous one starts and lasts until the later of the two ends. Each word keeps its time on the timeline. The other caption is destroyed. The call adds one undo step. Styles set on a range of the text, such as a color, stay on their words.

### mergeTableCells

```kotlin
abstract fun mergeTableCells(table: DesignBlock, startRowIndex: Int, startColumnIndex: Int, endRowIndexExclusive: Int, endColumnIndexExclusive: Int)
```

Merges a rectangle of complete cells. Start indices are zero-based and end indices are exclusive.

### movePageSliceIntoPage

```kotlin
abstract fun movePageSliceIntoPage(pageOrPageSlice: DesignBlock, page: DesignBlock, index: Int, options: MovePageSliceOptions = MovePageSliceOptions()): DesignBlock
```

Moves a page without page slices, or a page slice of another page, into a page with page slices. The content of the moved page or page slice moves along and keeps its ids. A moved page slice keeps its id. A page becomes a new page slice, and its id becomes invalid. The page slice keeps its size along the axis of page and takes the shared size across it. A move that changes the size of the moved block fails while that block has a locked transform. It also fails while that block does not allow the scope "layer/resize". The moved content is placed above the content of page, in its own order. When the move takes the last page slice of its page, that page stays as an empty page without page slic…

### movePageSliceOutOfPage

```kotlin
abstract fun movePageSliceOutOfPage(pageSlice: DesignBlock, index: Int, options: MovePageSliceOptions = MovePageSliceOptions()): DesignBlock
```

Moves a page slice and its content to a new page without page slices. The new page joins the parent of the source page. The id of the page slice becomes invalid. The content keeps its ids. The page slices after it close the gap. An enabled fill of the page slice stays. Otherwise the new page takes the fill of the source page when MovePageSliceOptions.convertSourceToPage acts, and a white fill when it does not. The new page keeps the shape, the effects, the blur and the drop shadow of the page slice. A page applies its shape and a blur in the Block mode to its content too. So such a blur blurs the content of the new page, and a new page that clips its content cuts it at its shape. When the m…

### moveTableColumns

```kotlin
abstract fun moveTableColumns(table: DesignBlock, startColumnIndex: Int, columnCount: Int, destinationColumnIndex: Int)
```

Moves consecutive columns. The zero-based destination is measured after removing the moved columns.

### moveTableRows

```kotlin
abstract fun moveTableRows(table: DesignBlock, startRowIndex: Int, rowCount: Int, destinationRowIndex: Int)
```

Moves consecutive rows. The zero-based destination is measured after removing the moved rows.

### onClickConfirmed

```kotlin
abstract fun onClickConfirmed(): Flow<BlockClick>
```

Subscribe to the end of each click or tap sequence on a block, so a double tap does not arrive as two single taps. Note: BlockClick is emitted once for each sequence, at the end of the engine update in which no further click can continue it: up to 500 ms after the last release, or at once when the next press is too far away or becomes a drag. Its BlockClick.clickCount is 1 for a confirmed single tap, 2 for a double tap, and so on, as in onClickedWithCount, but from 1 again when a tap lands on another block. It replaces a combination of GestureDetector.onSingleTapConfirmed with onClicked.

### onClickedWithCount

```kotlin
abstract fun onClickedWithCount(): Flow<BlockClick>
```

Subscribe to block click events with the number of cohesive clicks or taps. Note: BlockClick is emitted at the end of the engine update if a block has been clicked. Its BlockClick.clickCount is 1 for a single click or tap, 2 for the second click of a double click, and so on. Clicks count together when each follows the previous one within 500 ms and 30 px, or 60 px for taps. Each click of a double click arrives, the first one with a count of 1. For one event per click sequence, use onClickConfirmed.

### onClicked

```kotlin
abstract fun onClicked(): Flow<DesignBlock>
```

Subscribe to block click events. Note: DesignBlock is emitted at the end of the engine update if it has been clicked.

### onScreenAnchorsChanged

```kotlin
abstract fun onScreenAnchorsChanged(): Flow<List<ScreenAnchorUpdate>>
```

Subscribe to the screen positions of the screen anchors. The flow emits at the end of each update in which an anchor moved or changed its state. It has one update for each of these anchors. A new collector gets all anchors at the end of the next update that has an anchor. An anchor whose block was destroyed comes once with the state ScreenAnchorUpdate.State.REMOVED, and then the engine ends it. Without a collector, the engine keeps it until the next collector gets it. A collector added after that does not get it, so an anchor that is missing from its first list has ended. With two subscribers, a subscriber that changes the scene can give the other one the newer updates first and the older o…

### onSelectionChanged

```kotlin
abstract fun onSelectionChanged(): Flow<Unit>
```

Subscribe to changes in the current set of selected blocks. A pick, a change or the end of the active subshape of the selected block counts as a change. See getActiveSubshape. A change of the selected ruler guide counts too. See GuideApi.getSelected.

### onStateChanged

```kotlin
abstract fun onStateChanged(blocks: List<DesignBlock>): Flow<List<DesignBlock>>
```

Subscribe to changes to the state of a block. Like getState, the state of a block is determined by the state of itself and its Shape, Fill and Effect block(s).

### pickColor

```kotlin
abstract suspend fun pickColor(block: DesignBlock, x: Float, y: Float): Color
```

Picks the color that a block shows at a point: its fill with its brush strokes, effects and opacity. The block renders on its own, at one pixel per unit of its frame, so blocks above or below it do not count. The call renders the block as an export does, which can take as long as an export of the block.

### placeBrushResult

```kotlin
abstract fun placeBrushResult(block: DesignBlock, uri: String): DesignBlock
```

Places the result of an image pipeline above a block, without changing the block. The new graphic has the position, size, rotation, crop and fill mode of the block and an image fill of the URI. On a page, it lies on the page at its top left corner, under the page's children. The placement is one undo step of its own. Required scope: "lifecycle/duplicate".

### referencesAnyVariables

```kotlin
abstract fun referencesAnyVariables(block: DesignBlock): Boolean
```

Checks whether the given block references any text variables. Doesn't check the block's children or its variable bindings. Note that it reads only the static text of a text or caption block. findAllReferencedVariables lists every name that the text, the text keyframes and the page titles of a block read. Note that a later linked block reads the text that it shows. Then the call can run an internal update. With no layout yet, it shows no text, so the call returns false.

### registerCustomShaderProgram

```kotlin
abstract fun registerCustomShaderProgram(id: String, definition: CustomShaderProgramDefinition)
```

Register a GLSL ES program at runtime. An existing ID causes an error. Definitions contain ordered buffers and a final Image pass, with four channels per pass. Registration validates the source and GPU programs before publishing the definition. A CPU context runs it on the raster pipeline, which has no integer shift or integer modulo. A program that the context cannot run returns a capability error. Loops stop after 65536 iterations per pixel and pass, counted across all loops. The program belongs to the scene. Creating a scene in place of the current one removes the programs, and loading a scene replaces them with its own. Destroying the scene removes each program that no remaining block u…

### releaseCombination

```kotlin
abstract fun releaseCombination(block: DesignBlock, parts: List<DesignBlock>? = null): List<DesignBlock>
```

Takes parts out of a combination and makes each a block again, where the part is on the canvas. Each part becomes the shape of a new block with the look of the combination. The new block takes the display names of the part: its name and its fallback-name metadata. That block is a graphic, or an exclusion area for a combination of exclusion areas. The frame of the block takes the size that the part is drawn at. A part that moves with keyframes takes its place at the current time, and its shape loses the keyframes of that place. The part of a text stays the vector path of its letters, and the part of a line the vector path of its centre line. An open part, such as a line, draws with a centre…

### removeBrushStroke

```kotlin
abstract fun removeBrushStroke(block: DesignBlock, index: Int)
```

Removes the brush stroke at the given index from a brush fill and destroys it. Required scope: "fill/change"

### removeBrushTarget

```kotlin
abstract fun removeBrushTarget(block: DesignBlock, area: String, effect: String = "")
```

Remove the brush target of an area from a block, with its strokes. "Mask" removes the matte and destroys its brush block, or on a page its strokes. "Adjust" removes the mask of the effect and keeps the effect.

### removeCustomShaderProgram

```kotlin
abstract fun removeCustomShaderProgram(id: String)
```

Remove a program. Unknown IDs and programs referenced by any effect or transition cause an error. Detached and disabled effects and detached transitions also retain their program references.

### removeEffect

```kotlin
abstract fun removeEffect(block: DesignBlock, index: Int)
```

Removes the effect at the given index. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. Required scope: "appearance/effect"

### removeKeyframes

```kotlin
abstract fun removeKeyframes(block: DesignBlock, property: String)
```

```kotlin
abstract fun removeKeyframes(blocks: List<DesignBlock>, property: String)
```

Remove the keyframe track of a block property, so the static value applies again. Does nothing for an animatable property without keyframes. Throws BLOCK.KEYFRAMES_PROPERTY_NOT_ANIMATABLE when the property has no keyframes and isPropertyAnimatable returns false. Required scope: the scopes that setKeyframes needs for the removed track.

### removeMask

```kotlin
abstract fun removeMask(block: DesignBlock, index: Int)
```

Removes the mask at the given index. The mask block is not destroyed. Required scope: "layer/clipping"

### removeMetadata

```kotlin
abstract fun removeMetadata(block: DesignBlock, key: String)
```

```kotlin
abstract fun removeMetadata(blocks: List<DesignBlock>, key: String)
```

Remove metadata associated with the key from the given block.

### removeModifier

```kotlin
abstract fun removeModifier(block: DesignBlock, index: Int)
```

Removes the modifier at the given index from the modifiers of a shape. The modifier is not destroyed. Required scope: "shape/change" on every block that uses the shape.

### removePageDurationSource

```kotlin
abstract fun removePageDurationSource(block: DesignBlock)
```

```kotlin
abstract fun removePageDurationSource(blocks: List<DesignBlock>)
```

Remove the block as duration source block for the page. If a scene or page given set as block, it is deactivated for all blocks in the scene or page.

### removeScreenAnchor

```kotlin
abstract fun removeScreenAnchor(anchor: ScreenAnchor)
```

Stop tracking a screen anchor. The engine sends no update for it after the call. A collector of onScreenAnchorsChanged can still get a batch that the engine sent before the call, so ignore the updates of an anchor that you removed. Fails when the anchor does not exist. The engine also ends an anchor itself after it sent ScreenAnchorUpdate.State.REMOVED.

### removeSubshape

```kotlin
abstract fun removeSubshape(block: DesignBlock, index: Int)
```

Removes the subshape at the given index of a compound shape. The subshape is not destroyed. A compound shape in a component instance keeps its subshapes: edit the component instead. Required scope: "shape/change"

### removeTextAnimator

```kotlin
abstract fun removeTextAnimator(block: DesignBlock, index: Int)
```

Removes the text animator at the given index from a block. The text animator is not destroyed. Required scope: "appearance/animation"

### removeText

```kotlin
abstract fun removeText(block: DesignBlock, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun removeText(blocks: List<DesignBlock>)
```

Removes selected range of text of the given text block. Required scope: "text/edit" Note that a later linked block counts the range in the text that it shows. Then the call can run an internal update. It fails with BLOCK.TEXT_NOT_LAID_OUT while that block has no layout. Note that on a later linked block, an empty range at the start of the block removes nothing. Any other empty range removes the character before it.

### removeTransition

```kotlin
abstract fun removeTransition(block: DesignBlock)
```

```kotlin
abstract fun removeTransition(blocks: List<DesignBlock>)
```

Removes the outgoing transition of a clip or a page. The removed transition block is detached but not destroyed automatically. Removing from a block without an assigned transition is a no-op.

### removeVariableBinding

```kotlin
abstract fun removeVariableBinding(block: DesignBlock, property: String)
```

```kotlin
abstract fun removeVariableBinding(blocks: List<DesignBlock>, property: String)
```

Remove the variable binding of a block property. The property keeps its current value. Does nothing if the property is not bound. Removing the binding of the alpha of a bound color property, such as "fill/color/value/alpha", keeps the color bound. The current alpha becomes the own alpha of the block, also when the color variable set it. Removing the binding of the color keeps a binding of its alpha.

### replaceColor

```kotlin
abstract fun replaceColor(block: DesignBlock, from: Color, to: Color)
```

Replace a color everywhere getUsedColors finds it in a block and all its descendants. A property whose scope the block does not allow keeps its color, and the call throws no error. The scopes are "fill/change" for the fill, the text runs and the background color, "text/character" for the text run background colors, "stroke/change" for the stroke, its stroke fill and the text run strokes, and "appearance/shadow". A property that a variable binds also keeps its color. Note that all writes form one undo step. A color that no block uses changes nothing and adds no undo step.

### replaceCustomShaderProgram

```kotlin
abstract fun replaceCustomShaderProgram(id: String, definition: CustomShaderProgramDefinition)
```

Replace a registered program at runtime. An unknown ID causes an error. A failed replacement preserves the existing definition and every live instance. Successful replacement invalidates the feedback state of its instances. Note that a definition that an assigned effect or transition cannot run causes an error, see setCustomShaderProgram.

### replaceSubshape

```kotlin
abstract fun replaceSubshape(subshapeBlock: DesignBlock, newSubshapeBlock: DesignBlock)
```

Replaces a subshape of a compound shape, at any depth of nested compound shapes. The new subshape takes the index, the box and the placement with its keyframes. It also takes the display names of the old subshape, its name and its fallback-name metadata, and the active state. The properties of the old outline, such as its corner radius, and its modifiers do not move. The old subshape is not destroyed. A shape has one owner, so the new subshape is detached from its previous block or compound shape. For the fill rule of a compound shape with a single part, see releaseCombination. Line shapes are not supported. The call fails when the shape tree would nest more than 128 shapes. A combination i…

### replaceTextWithHTML

```kotlin
abstract fun replaceTextWithHTML(block: DesignBlock, html: String, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun replaceTextWithHTML(blocks: List<DesignBlock>, html: String)
```

Replaces a range of a text block with the text and the formatting of HTML, such as the HTML of a paste. HTML from getTextAsHTML sets every property it carries. Its typeface applies only when a typeface of the scene holds its font file. Otherwise the text keeps the typeface at the cursor, with the weight and style of the source. HTML of another app, such as Google Docs, Word, a web page or an Apple app, sets weight, italic and decorations. It also sets the script style, case, colors, font size, letter spacing, line height, lists and alignment. A CSS px is one pixel of a scene whose font size unit is the pixel. The text takes the first font family of the HTML that a typeface of the asset sour…

### replaceText

```kotlin
abstract fun replaceText(block: DesignBlock, text: String, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun replaceText(blocks: List<DesignBlock>, text: String)
```

Inserts the given text into the selected range of the text block. Required scope: "text/edit" Note that a later linked block counts the range in the text that it shows. Then the call can run an internal update. It fails with BLOCK.TEXT_NOT_LAID_OUT while that block has no layout.

### resetCornerPin

```kotlin
abstract fun resetCornerPin(block: DesignBlock)
```

Puts a block's corner pin back onto the corners of its frame. Required scope: "layer/resize"

### resetCrop

```kotlin
abstract fun resetCrop(block: DesignBlock)
```

```kotlin
abstract fun resetCrop(blocks: List<DesignBlock>)
```

Resets the manually set crop of the given design block. The block's content fill mode is set to ContentFillMode.COVER. If the block has a fill, the crop values are updated so that it covers the block. Required scope: "layer/crop"

### resetInstance

```kotlin
abstract fun resetInstance(instance: DesignBlock)
```

```kotlin
abstract fun resetInstance(blocks: List<DesignBlock>)
```

Removes all overrides of an instance.

### resizeContentAware

```kotlin
abstract fun resizeContentAware(blocks: List<DesignBlock>, width: Float, height: Float)
```

Resize all blocks to the given size. The content of the blocks is automatically adjusted to fit the new dimensions. Performs an internal update to lay out pending changes, also with the setting features/implicitUpdatesEnabled off. A block with no layout on a page that single page mode hides returns an error.

### resizePageSlicesContentAware

```kotlin
abstract fun resizePageSlicesContentAware(blocks: List<DesignBlock>, width: Float? = null, height: Float? = null)
```

Resize the given page slices, or each page slice of the given pages, to a size, and scale their content with them. The content of each page slice scales with its own page slice, as for a fixed size page preset. A page without page slices takes the size, as for resizeContentAware. Performs an internal update to lay out pending changes, also with the setting features/implicitUpdatesEnabled off. A block with no layout on a page that single page mode hides returns an error.

### resizeTableColumns

```kotlin
abstract fun resizeTableColumns(table: DesignBlock, startColumnIndex: Int, columnCount: Int, columnWidth: Float)
```

Sets the exact width in design units.

### resizeTableRows

```kotlin
abstract fun resizeTableRows(table: DesignBlock, startRowIndex: Int, rowCount: Int, minRowHeight: Float)
```

Sets the minimum height in design units. Rows can still grow to fit their content.

### saveToArchive

```kotlin
abstract suspend fun saveToArchive(blocks: List<DesignBlock>): ByteBuffer
```

Saves the given blocks to an archive. Note: All given block handles must be valid, otherwise this call returns an error. Performs an internal update to lay out pending changes before the save.

### saveToString

```kotlin
abstract suspend fun saveToString(blocks: List<DesignBlock>, allowedResourceSchemes: List<String> = listOf("bundle", "file", "http", "https")): String
```

```kotlin
abstract suspend fun saveToString(blocks: List<DesignBlock>, allowedResourceSchemes: List<String> = listOf("bundle", "file", "http", "https"), onDisallowedResourceScheme: suspend (uri: Uri, dataHash: String) -> Uri): String
```

Saves the given blocks to a proprietary string. If given the root of a block hierarchy, e.g. a page with multiple children, the entire hierarchy is saved. If a resource uri of any block in that hierarchy has a scheme that is not in allowedResourceSchemes, an exception will be thrown. Note: All given block handles must be valid, otherwise an exception will be thrown. Performs an internal update to lay out pending changes before the save.

### scale

```kotlin
abstract fun scale(block: DesignBlock, scale: Float, @FloatRange(from = 0.0, to = 1.0)anchorX: Float, @FloatRange(from = 0.0, to = 1.0)anchorY: Float)
```

```kotlin
abstract fun scale(blocks: List<DesignBlock>, scale: Float, @FloatRange(from = 0.0, to = 1.0)anchorX: Float, @FloatRange(from = 0.0, to = 1.0)anchorY: Float)
```

Scales the block and all of its children proportionally around the specified relative anchor point. This updates the position, size and style properties (e.g. stroke width) of the block and its children. With the setting features/implicitUpdatesEnabled off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, every child of it and each transform parent. That update also lays out every other pending change. Required scope: "layer/resize" Scaling a page slice changes its size, and the page places its page slices again. A scale of 0 or less on a page slice fails with BLOCK.PAGE_SLICE_SIZE_INVALID. A page with page slices and its page s…

### selectBlocksInScreenRect

```kotlin
abstract fun selectBlocksInScreenRect(x: Float, y: Float, width: Float, height: Float, addToSelection: Boolean = false): List<DesignBlock>
```

Select the blocks in a rectangle on the screen, as a marquee drag over it would. Scopes, pages, groups and the selectable flags apply as for a marquee. The screen space is the one of findBlocksAtScreenPoint.

### selectTextLineAtScreenPoint

```kotlin
abstract fun selectTextLineAtScreenPoint(x: Float, y: Float)
```

Select the visual line at a point on the screen, as a triple click there does in the Text edit mode. The screen space is the one of findBlocksAtScreenPoint. A line break at the end of the line stays out of the selection.

### selectTextWordAtScreenPoint

```kotlin
abstract fun selectTextWordAtScreenPoint(x: Float, y: Float)
```

Select the word at a point on the screen, as a double click there does in the Text edit mode. The screen space is the one of findBlocksAtScreenPoint.

### select

```kotlin
abstract fun select(block: DesignBlock)
```

Selects the given block and deselects all other blocks.

### sendBackward

```kotlin
abstract fun sendBackward(block: DesignBlock)
```

```kotlin
abstract fun sendBackward(blocks: List<DesignBlock>)
```

Updates the sorting order of this block and all of its manually created and subjacent siblings so that the given block will have a lower sorting order than the next subjacent sibling. If the block is parented to a track, it is first moved up in the hierarchy. Empty tracks and empty groups are passed by. With API scope enforcement enabled, reordering a page requires layer/move on that page and on every page that it passes.

### sendToBack

```kotlin
abstract fun sendToBack(block: DesignBlock)
```

```kotlin
abstract fun sendToBack(blocks: List<DesignBlock>)
```

Updates the sorting order of this block and all of its manually created siblings so that the given block has the lowest sorting order. If the block is parented to a track, it is first moved up in the hierarchy. With API scope enforcement enabled, reordering a page requires layer/move on that page and on every page that it passes.

### separateAudio

```kotlin
abstract fun separateAudio(block: DesignBlock, options: SeparateAudioOptions = SeparateAudioOptions()): List<DesignBlock>
```

Move the audio of a video clip into new audio blocks and mute the clip. Each audio block plays the part of its track that the clip plays, at the same time on the page. It copies the trim, playback speed, reversed playback, looping, volume and audio fades of the video. A group that hides the start or the end of the clip hides it in the audio too. The audio blocks go into options.parent at options.index. The call adds no undo step.

### setActiveSubshape

```kotlin
abstract fun setActiveSubshape(block: DesignBlock, subshapeBlock: DesignBlock?)
```

Edits one subshape of a block's compound shape with the transform handles, in place of the block. The call selects the block and deselects every other block. The selection frame and the handles then move, resize and rotate the subshape, and the block stays in place. The engine does not save the active subshape. A change of it makes no undo step. When none stays active, an undo restores the one of its step with the selection. A deselection of the block ends it, and so does an edit mode other than Transform and Vector, such as Crop. The call checks no scope, as select does. The gestures and the calls that change a subshape need "shape/change".

### setAlwaysOnBottom

```kotlin
abstract fun setAlwaysOnBottom(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setAlwaysOnBottom(blocks: List<DesignBlock>, enabled: Boolean)
```

Update the block's always-on-bottom property. If true, this blocks's global sorting order is automatically adjusted to be lower than all other siblings without this property. If more than one block is set to be always-on-bottom, the child order decides which is on the bottom. A page slice fails with BLOCK.TYPE_CANNOT_BE_ARRANGED, because its place in the page is its reading order.

### setAlwaysOnTop

```kotlin
abstract fun setAlwaysOnTop(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setAlwaysOnTop(blocks: List<DesignBlock>, enabled: Boolean)
```

Update the block's always-on-top property. If true, this blocks's global sorting order is automatically adjusted to be higher than all other siblings without this property. If more than one block is set to be always-on-top, the child order decides which is on top. A page slice fails with BLOCK.TYPE_CANNOT_BE_ARRANGED, because its place in the page is its reading order.

### setAudioFadeIn

```kotlin
abstract fun setAudioFadeIn(block: DesignBlock, duration: Double, easing: AnimationEasingType = AnimationEasingType.LINEAR)
```

```kotlin
abstract fun setAudioFadeIn(blocks: List<DesignBlock>, duration: Double, easing: AnimationEasingType = AnimationEasingType.LINEAR)
```

Set an audio fade-in for the given block. The audio ramps up from silence to the block's volume over the given duration at the start of the block.

### setAudioFadeOut

```kotlin
abstract fun setAudioFadeOut(block: DesignBlock, duration: Double, easing: AnimationEasingType = AnimationEasingType.LINEAR)
```

```kotlin
abstract fun setAudioFadeOut(blocks: List<DesignBlock>, duration: Double, easing: AnimationEasingType = AnimationEasingType.LINEAR)
```

Set an audio fade-out for the given block. The audio ramps down from the block's volume to silence over the given duration at the end of the block.

### setBackgroundColorEnabled

```kotlin
abstract fun setBackgroundColorEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setBackgroundColorEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the background of the given design block. Required scope: "fill/change"

### setBackgroundColor

```kotlin
abstract fun setBackgroundColor(block: DesignBlock, color: RGBAColor)
```
> **Deprecated:** Use setColor with the property 'backgroundColor/color' instead. Replace with `this.setColor(block, "backgroundColor/color", color)`.

Set the background color of the given design block. Required scope: "fill/change"

### setBlendMode

```kotlin
abstract fun setBlendMode(block: DesignBlock, blendMode: BlendMode)
```

```kotlin
abstract fun setBlendMode(blocks: List<DesignBlock>, blendMode: BlendMode)
```

Set the blend mode of the given design block. Required scope: "layer/blendMode"

### setBlurEnabled

```kotlin
abstract fun setBlurEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setBlurEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the blur of the given design block. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block.

### setBlur

```kotlin
abstract fun setBlur(block: DesignBlock, blurBlock: DesignBlock)
```

Connects block's blur to the given blurBlock. Linked text blocks share the effects and the blur. So a change on one linked text block reaches every linked block. A linear or mirrored blur that still has its default control points gets new ones at the block's mid height, when the fill image is cropped and its size is known: a linear blur on the block edges, a mirrored blur on the page edges, kept inside the fill image. Required scope: "appearance/blur"

### setBoolean

```kotlin
abstract fun setBoolean(block: DesignBlock, property: String, value: Boolean)
```

```kotlin
abstract fun setBoolean(blocks: List<DesignBlock>, property: String, value: Boolean)
```

Set a boolean property of the given design block to the given value. On a linked text block, text/automaticFontSizeEnabled true fails with BLOCK.LINKED_TEXT_AUTOMATIC_FONT_SIZE. On a linked text block that has a next linked block, text/clipLinesOutsideOfFrame false fails with BLOCK.LINKED_TEXT_BLOCK_NOT_LAST.

### setBrushStrokePoints

```kotlin
abstract fun setBrushStrokePoints(block: DesignBlock, points: List<BrushPoint>)
```

Sets the points of a brush stroke, in the content space of its fill. A position keeps 1/4096 of the fill's resolution, and a pressure keeps 1/255. A stroke without a fill stores its points against a resolution of 1024 x 1024.

### setCaptionStart

```kotlin
abstract fun setCaptionStart(block: DesignBlock, timeOffset: Double)
```

Moves the start of a caption and keeps its end, as a trim of the start does. Each word keeps its time on the timeline, so a later start gives the words earlier times. A word before the new start keeps a negative time. The call adds one undo step. Unlike setTimeOffset, which moves the whole caption with its end and its words, this call keeps the end.

### setClipped

```kotlin
abstract fun setClipped(block: DesignBlock, clipped: Boolean)
```

```kotlin
abstract fun setClipped(blocks: List<DesignBlock>, clipped: Boolean)
```

Update a block's clipped state. Only pages and page slices clip. Clipping any other block type throws an error, and unclipping it succeeds. A clipped page slice cuts the blocks that it owns at its folds and at the page edges with their bleed. A click beside the page still selects them. Required scope: "layer/clipping"

### setColor

```kotlin
abstract fun setColor(block: DesignBlock, property: String, value: Color)
```

```kotlin
abstract fun setColor(blocks: List<DesignBlock>, property: String, value: Color)
```

Set a color property of the given design block to the given value.

### setComponentProperty

```kotlin
abstract fun setComponentProperty(instance: DesignBlock, name: String, value: String)
```

Sets a published property on an instance as text. This is an override.

### setContentFillHorizontalAlignment

```kotlin
abstract fun setContentFillHorizontalAlignment(block: DesignBlock, alignment: HorizontalContentFillAlignment)
```

```kotlin
abstract fun setContentFillHorizontalAlignment(blocks: List<DesignBlock>, alignment: HorizontalContentFillAlignment)
```

Set the horizontal alignment of the content fill inside the block. Only affects ContentFillMode.CONTAIN and ContentFillMode.COVER; has no visible effect in ContentFillMode.CROP, where the user positions the content explicitly. Required scope: "layer/crop"

### setContentFillMode

```kotlin
abstract fun setContentFillMode(block: DesignBlock, mode: ContentFillMode)
```

```kotlin
abstract fun setContentFillMode(blocks: List<DesignBlock>, mode: ContentFillMode)
```

Set a block's content fill mode. Required scope: "layer/crop"

### setContentFillVerticalAlignment

```kotlin
abstract fun setContentFillVerticalAlignment(block: DesignBlock, alignment: VerticalContentFillAlignment)
```

```kotlin
abstract fun setContentFillVerticalAlignment(blocks: List<DesignBlock>, alignment: VerticalContentFillAlignment)
```

Set the vertical alignment of the content fill inside the block. Only affects ContentFillMode.CONTAIN and ContentFillMode.COVER; has no visible effect in ContentFillMode.CROP, where the user positions the content explicitly. Required scope: "layer/crop"

### setCornerPin

```kotlin
abstract fun setCornerPin(block: DesignBlock, quad: List<Float>)
```

Pins the four corners of a block's frame onto a quad, so the block draws in perspective. The block keeps its position, size and rotation. The quad is stored in the transform/cornerPin properties as fractions of the frame, so a later resize keeps its shape. Note that this call performs an internal update to resolve the block's layout, as setFlipHorizontal does. Required scope: "layer/resize"

### setCropAspectRatioLocked

```kotlin
abstract fun setCropAspectRatioLocked(block: DesignBlock, locked: Boolean)
```

```kotlin
abstract fun setCropAspectRatioLocked(blocks: List<DesignBlock>, locked: Boolean)
```

Set whether the crop aspect ratio should be locked for the given block. When enabled, the block will have a FixedAspectRatioTag and crop handles will maintain aspect ratio. When disabled, the FixedAspectRatioTag will be removed and free resizing is allowed. Required scope: "layer/crop"

### setCropRotation

```kotlin
abstract fun setCropRotation(block: DesignBlock, rotation: Float)
```

```kotlin
abstract fun setCropRotation(blocks: List<DesignBlock>, rotation: Float)
```

Set the crop rotation of the given design block. Required scope: "layer/crop"

### setCropScaleRatio

```kotlin
abstract fun setCropScaleRatio(block: DesignBlock, scaleRatio: Float)
```

```kotlin
abstract fun setCropScaleRatio(blocks: List<DesignBlock>, scaleRatio: Float)
```

Set the crop scale ratio of the given design block. This will uniformly scale the content up or down. The center of the scale operation is the center of the crop frame. On a page with a bleed, the ratio and the center of the scale include the bleed. This needs the setting page/imageFillCoversBleed, which is on by default. Required scope: "layer/crop"

### setCropScaleX

```kotlin
abstract fun setCropScaleX(block: DesignBlock, scaleX: Float)
```

```kotlin
abstract fun setCropScaleX(blocks: List<DesignBlock>, scaleX: Float)
```

Set the crop scale in x direction of the given design block. Required scope: "layer/crop"

### setCropScaleY

```kotlin
abstract fun setCropScaleY(block: DesignBlock, scaleY: Float)
```

```kotlin
abstract fun setCropScaleY(blocks: List<DesignBlock>, scaleY: Float)
```

Set the crop scale in y direction of the given design block. Required scope: "layer/crop"

### setCropTranslationX

```kotlin
abstract fun setCropTranslationX(block: DesignBlock, translationX: Float)
```

```kotlin
abstract fun setCropTranslationX(blocks: List<DesignBlock>, translationX: Float)
```

Set the crop translation in x direction of the given design block. Required scope: "layer/crop"

### setCropTranslationY

```kotlin
abstract fun setCropTranslationY(block: DesignBlock, translationY: Float)
```

```kotlin
abstract fun setCropTranslationY(blocks: List<DesignBlock>, translationY: Float)
```

Set the crop translation in y direction of the given design block. Required scope: "layer/crop"

### setCustomShaderInputs

```kotlin
abstract fun setCustomShaderInputs(effect: DesignBlock, inputs: List<CustomShaderInputBinding>)
```

```kotlin
abstract fun setCustomShaderInputs(blocks: List<DesignBlock>, inputs: List<CustomShaderInputBinding>)
```

Replace the named inputs of a custom_shader effect or a custom-shader transition. For an effect, each source must identify an existing image fill, video fill, brush fill or audio block. A transition takes image fills only. Duplicate input names cause an error. A failed update preserves all previous bindings; a successful change resets the feedback state of an effect. An effect takes at most one audio block. The shader reads its sound in iAudioLevel, iAudioSpectrum[32] and iAudioWaveform[64], before its volume, mute and fades. Without an audio block, these uniforms read the page as it plays. A texture channel that names the audio block causes an error when a pass reads it.

### setCustomShaderProgram

```kotlin
abstract fun setCustomShaderProgram(effect: DesignBlock, id: String)
```

```kotlin
abstract fun setCustomShaderProgram(blocks: List<DesignBlock>, id: String)
```

Assign a registered program to a custom_shader effect or a custom-shader transition. An empty ID clears the assignment. A successful change resets the instance's feedback state. Note that a transition runs each frame without state. Its passes read the CustomShaderChannelSource.TRANSITION_OUTGOING and CustomShaderChannelSource.TRANSITION_INCOMING clips, named image inputs, earlier passes of the same frame and the eased progress in iProgress. A program that reads CustomShaderChannelSource.EFFECT_INPUT, CustomShaderChannelSource.BACKDROP or CustomShaderChannelSource.PREVIOUS_PASS causes an error for a transition. A program that reads a transition clip causes an error for an effect. The audio u…

### setDouble

```kotlin
abstract fun setDouble(block: DesignBlock, property: String, value: Double)
```

```kotlin
abstract fun setDouble(blocks: List<DesignBlock>, property: String, value: Double)
```

Set a double property of the given design block to the given value.

### setDropShadowBlurRadiusX

```kotlin
abstract fun setDropShadowBlurRadiusX(block: DesignBlock, blurRadiusX: Float)
```

```kotlin
abstract fun setDropShadowBlurRadiusX(blocks: List<DesignBlock>, blurRadiusX: Float)
```

Set the drop shadow's blur radius on the x axis of the given design block. Required scope: "appearance/shadow"

### setDropShadowBlurRadiusY

```kotlin
abstract fun setDropShadowBlurRadiusY(block: DesignBlock, blurRadiusY: Float)
```

```kotlin
abstract fun setDropShadowBlurRadiusY(blocks: List<DesignBlock>, blurRadiusY: Float)
```

Set the drop shadow's blur radius on the y axis of the given design block. Required scope: "appearance/shadow"

### setDropShadowClip

```kotlin
abstract fun setDropShadowClip(block: DesignBlock, clip: Boolean)
```

```kotlin
abstract fun setDropShadowClip(blocks: List<DesignBlock>, clip: Boolean)
```

Set the drop shadow's clipping of the given design block. (Only applies to shapes.) Required scope: "appearance/shadow"

### setDropShadowColor

```kotlin
abstract fun setDropShadowColor(block: DesignBlock, color: Color)
```

```kotlin
abstract fun setDropShadowColor(blocks: List<DesignBlock>, color: Color)
```

Set the drop shadow color of the given design block. Required scope: "appearance/shadow"

### setDropShadowEnabled

```kotlin
abstract fun setDropShadowEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setDropShadowEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the drop shadow of the given design block. Required scope: "appearance/shadow"

### setDropShadowOffsetX

```kotlin
abstract fun setDropShadowOffsetX(block: DesignBlock, offsetX: Float)
```

```kotlin
abstract fun setDropShadowOffsetX(blocks: List<DesignBlock>, offsetX: Float)
```

Set the drop shadow's x offset of the given design block. Required scope: "appearance/shadow"

### setDropShadowOffsetY

```kotlin
abstract fun setDropShadowOffsetY(block: DesignBlock, offsetY: Float)
```

```kotlin
abstract fun setDropShadowOffsetY(blocks: List<DesignBlock>, offsetY: Float)
```

Set the drop shadow's y offset of the given design block. Required scope: "appearance/shadow"

### setDuration

```kotlin
abstract fun setDuration(block: DesignBlock, duration: Double)
```

```kotlin
abstract fun setDuration(blocks: List<DesignBlock>, duration: Double)
```

Set the playback duration of the given block in seconds. The duration defines for how long the block is active in the scene during playback. If a duration is set on the page block, it becomes the duration source block. Note: The duration is ignored when the scene is not in "Video" mode. Note: This also adjusts the trim for non looping blocks. Note: A clip on a track without automatic offsets keeps its transitions. The next clip of each transition moves, with the clips that transitions join after it, until the overlap equals the transition duration again. The overlap is at most transition/maxDurationRatio of either clip, half by default. With transition/overlap disabled, or with a group clip…

### setEffectEnabled

```kotlin
abstract fun setEffectEnabled(effectBlock: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setEffectEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Sets the enabled state of an effect block.

### setEffectSource

```kotlin
abstract fun setEffectSource(effectBlock: DesignBlock, source: DesignBlock?)
```

Set the block that an effect block reads, such as the map of a displacement map effect. The source still draws on its own. It is read without its position and rotation, and also when it is hidden. Required scope: "appearance/effect" on every block the effect is attached to.

### setEnum

```kotlin
abstract fun setEnum(block: DesignBlock, property: String, value: String)
```

```kotlin
abstract fun setEnum(blocks: List<DesignBlock>, property: String, value: String)
```

Set an enum property of the given design block to the given value. Setting scene/mode to Video fails with BLOCK.PAGE_SLICE_IN_VIDEO_SCENE when the scene holds a page slice. On a linked text block, a text/warpStyle other than None fails with BLOCK.LINKED_TEXT_TEXT_WARP. A text/writingMode on a linked text block sets the writing mode of every linked block. With API scope enforcement enabled, changing page/pageSliceAxis requires layer/resize on the spread and on each of its page slices.

### setFillEnabled

```kotlin
abstract fun setFillEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setFillEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the fill of the given design block. On a later linked block, the call changes the fill of the first linked block. It needs the scope on both blocks. Required scope: "fill/change"

### setFillOverprint

```kotlin
abstract fun setFillOverprint(block: DesignBlock, overprint: Boolean)
```

```kotlin
abstract fun setFillOverprint(blocks: List<DesignBlock>, overprint: Boolean)
```

Mark the fill of the given design block as overprint for PDF export. The PDF writer honors the flag for a spot color fill and for an opaque image fill. The image must draw without opacity, blend mode, effects, blur or a drop shadow. Any other fill ignores it. On-screen rendering ignores the flag.

### setFillSolidColor

```kotlin
abstract fun setFillSolidColor(block: DesignBlock, color: RGBAColor)
```

```kotlin
abstract fun setFillSolidColor(blocks: List<DesignBlock>, color: RGBAColor)
```

Set the fill color of the given design block. On a later linked block, the call changes the fill of the first linked block. It needs the scope on both blocks. Required scope: "fill/change"

### setFill

```kotlin
abstract fun setFill(block: DesignBlock, fill: DesignBlock)
```

Sets the block containing the fill properties of the given block. On a page slice, the call also enables the fill, because a new page slice has its fill disabled. Note: The previous fill block is not destroyed automatically. On a later linked block, the call changes the fill of the first linked block. It needs fill/change on both blocks, and fill/changeType on the first block. Required scopes: "fill/change", "fill/changeType"

### setFlipHorizontal

```kotlin
abstract fun setFlipHorizontal(block: DesignBlock, flip: Boolean)
```

```kotlin
abstract fun setFlipHorizontal(blocks: List<DesignBlock>, flip: Boolean)
```

Update a block's horizontal flip. With the setting features/implicitUpdatesEnabled off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. A flip to the current value changes nothing and runs no update. The block is mirrored around the center of its frame, so its rendered bounds do not move. For a block without rotation, anchor or skew, turning the flip on moves getPositionX and getFrameX to the visual right edge (x + width). Turning it off moves them back. getGlobalBoundingBoxX stays the same. Required scope: "layer/flip"

### setFlipVertical

```kotlin
abstract fun setFlipVertical(block: DesignBlock, flip: Boolean)
```

```kotlin
abstract fun setFlipVertical(blocks: List<DesignBlock>, flip: Boolean)
```

Update a block's vertical flip. With the setting features/implicitUpdatesEnabled off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. A flip to the current value changes nothing and runs no update. The block is mirrored around the center of its frame, so its rendered bounds do not move. For a block without rotation, anchor or skew, turning the flip on moves getPositionY and getFrameY to the visual bottom edge (y + height). Turning it off moves them back. getGlobalBoundingBoxY stays the same. Required scope: "layer/flip"

### setFloat

```kotlin
abstract fun setFloat(block: DesignBlock, property: String, value: Float)
```

```kotlin
abstract fun setFloat(blocks: List<DesignBlock>, property: String, value: Float)
```

Set a float property of the given design block to the given value. The alpha of a color property, such as "fill/color/value/alpha", sets only the alpha of that color, from 0 to 1. A CMYK, spot or Gray color has no alpha, so any other value than 1 throws BLOCK.COLOR_ALPHA_UNSUPPORTED.

### setFontRequest

```kotlin
abstract fun setFontRequest(block: DesignBlock, request: FontRequest, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setFontRequest(blocks: List<DesignBlock>, request: FontRequest)
```

Stores a runtime font request for this block or text range and starts resolution. The request is preserved through load/save even when unavailable. Existing URI font APIs retain their behavior. Resolution is asynchronous. Await forceLoadResources before measuring or exporting. Substitution can change layout; metric-compatible substitution is not provided. Required scope: "text/character".

### setFont

```kotlin
abstract fun setFont(block: DesignBlock, fontFileUri: Uri, typeface: Typeface)
```

```kotlin
abstract fun setFont(blocks: List<DesignBlock>, fontFileUri: Uri, typeface: Typeface)
```

Sets the given font and typeface for the text block. Existing formatting is reset. Required scope: "text/character" Saved scenes, archives, and blocks use content-based typeface IDs. Upgrade all readers to support these IDs before saving content with this engine.

### setGradientColorStops

```kotlin
abstract fun setGradientColorStops(block: DesignBlock, property: String, colorStops: List<GradientColorStop>)
```

```kotlin
abstract fun setGradientColorStops(blocks: List<DesignBlock>, property: String, colorStops: List<GradientColorStop>)
```

Set a gradient color stops property of the given design block.

### setHeightMode

```kotlin
abstract fun setHeightMode(block: DesignBlock, mode: SizeMode)
```

```kotlin
abstract fun setHeightMode(blocks: List<DesignBlock>, mode: SizeMode)
```

Set a block's mode for its height. A switch between Absolute and Percent keeps the stored height and reads it in the new mode. Set the height after the mode, without maintainCrop: otherwise the crop is adjusted from the size that the old number has in the new mode. The Auto mode on a linked text block that has a next linked block fails with BLOCK.LINKED_TEXT_BLOCK_NOT_LAST. Required scope: "layer/resize" A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with BLOCK.PAGE_SLICE_SIZE_MODE_INVALID.

### setHeight

```kotlin
abstract fun setHeight(block: DesignBlock, value: Float, maintainCrop: Boolean = false)
```

```kotlin
abstract fun setHeight(blocks: List<DesignBlock>, value: Float, maintainCrop: Boolean = false)
```

Update a block's height and optionally maintain the crop. A height in the mode SizeMode.AUTO of a block with a compound shape stretches the shape. The mode stays SizeMode.AUTO. A new height of a page with page slices goes to every page slice on a horizontal axis. On a vertical axis, it goes to the last page slice. A page slice that this shrinks stops at 25 pixels at the DPI of the scene. So the page can end up higher than asked. A height of 0 or less on a page slice fails with BLOCK.PAGE_SLICE_SIZE_INVALID. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not allow the scope "layer/resize". If the crop…

### setHovered

```kotlin
abstract fun setHovered(block: DesignBlock, hovered: Boolean)
```

Show or remove the hover highlight on a block, as a pointer over it would. Setting it to true removes the hover from every other block. Fails for invalid blocks and for blocks that cannot be selected. Note: The next pointer move over the canvas replaces this hover with the block under the pointer.

### setInAnimation

```kotlin
abstract fun setInAnimation(block: DesignBlock, animation: DesignBlock)
```

Sets the "in" animation for the given block. The animation is removed from every other block that uses it. When the "in" and "out" animations together are longer than the block, both shrink in proportion to fit.

### setIncludedInExport

```kotlin
abstract fun setIncludedInExport(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setIncludedInExport(blocks: List<DesignBlock>, enabled: Boolean)
```

Set if you want the given design block to be included in exported result. A PDF export gives no page for a page that is not included, and with exportPdfPageSlices none for such a page slice. Every export leaves out the content that such a page slice owns, except a block that spans the page slices. A PDF export fails when no page is left.

### setInstanceVariant

```kotlin
abstract fun setInstanceVariant(instance: DesignBlock, name: String, value: String)
```

```kotlin
abstract fun setInstanceVariant(blocks: List<DesignBlock>, name: String, value: String)
```

Switches an instance to the variant with this property value. Overrides stay, and layers match by name.

### setInt

```kotlin
abstract fun setInt(block: DesignBlock, property: String, value: Int)
```

```kotlin
abstract fun setInt(blocks: List<DesignBlock>, property: String, value: Int)
```

Set an int property of the given design block to the given value.

### setKeyframeTimeBase

```kotlin
abstract fun setKeyframeTimeBase(block: DesignBlock, timeBase: TimeBase)
```

```kotlin
abstract fun setKeyframeTimeBase(blocks: List<DesignBlock>, timeBase: TimeBase)
```

Set the clock that the keyframes of a block run over. On TimeBase.BLOCK, keyframe times are normalized over the block's playback duration. On TimeBase.MEDIA, they are normalized over the total duration of the video that the block shows, so each keyframe stays on its video frame when the video is trimmed, split, sped up or loops. The clock covers every keyframe track of the block. Its fill, shape and effects keep their own clock. Removing the last track of the block sets its clock back to TimeBase.BLOCK. A switch moves the keyframe times, so each keyframe stays at its moment in the first pass of the clip through its video. A switch before the video loads throws EDITOR.VIDEO_NOT_LOADED. A swi…

### setKeyframes

```kotlin
abstract fun setKeyframes(block: DesignBlock, property: String, keyframes: List<Keyframe>, mode: TrackMode = TrackMode.ABSOLUTE)
```

```kotlin
abstract fun setKeyframes(blocks: List<DesignBlock>, property: String, keyframes: List<Keyframe>, mode: TrackMode = TrackMode.ABSOLUTE)
```

Replace the keyframe track of a block property. Keyframe times are normalized over the clock of the block, 0 at its start and 1 at its end. The clock is the duration of the block, or its video after setKeyframeTimeBase. A time before 0 or after 1 lies outside the block. A split leaves such keyframes on each half, so the segment across the cut keeps its curve. The engine sorts the keyframes by time. Setting the static value of the property does not change its keyframes. The keyframes belong to the block that owns the property. Replacing a fill, shape or effect does not move them to the new block. Scaling the block or changing the design unit also converts the keyframes of length and position…

### setKind

```kotlin
abstract fun setKind(block: DesignBlock, kind: String)
```

```kotlin
abstract fun setKind(blocks: List<DesignBlock>, kind: String)
```

Set the kind of the given block, fails if the block is invalid. On a block that is linked to other text blocks, the kind pageTitle fails with BLOCK.LINKED_TEXT_PAGE_TITLE.

### setLoopAnimation

```kotlin
abstract fun setLoopAnimation(block: DesignBlock, animation: DesignBlock)
```

Sets the "loop" animation for the given block. The animation is removed from every other block that uses it.

### setLooping

```kotlin
abstract fun setLooping(block: DesignBlock, looping: Boolean)
```

```kotlin
abstract fun setLooping(blocks: List<DesignBlock>, looping: Boolean)
```

Set whether the block should start from the beginning again or stop.

### setMatte

```kotlin
abstract fun setMatte(block: DesignBlock, source: DesignBlock?, mode: MatteMode = MatteMode.ALPHA, keepSourceVisible: Boolean = false)
```

Mask a block with the rendered alpha or luminance of another block, like a track matte. A block used as a matte source is not drawn or hit on its own, unless keepSourceVisible is true. A source that one matte keeps visible and another does not is not drawn on its own. If the source draws nothing, for example because it is hidden or outside its time range, an alpha or luma matte hides the block and an inverted matte shows it whole. SVG export does not apply mattes, so a matted block exports whole. Required scope: "layer/clipping" on the block, and "layer/visibility" on the source when the source stops drawing on its own.

### setMetadata

```kotlin
abstract fun setMetadata(block: DesignBlock, key: String, value: String)
```

```kotlin
abstract fun setMetadata(blocks: List<DesignBlock>, key: String, value: String)
```

Set a metadata value of a block identified by a key. If the key does not exist, yet, it will be added.

### setMuted

```kotlin
abstract fun setMuted(block: DesignBlock, muted: Boolean)
```

```kotlin
abstract fun setMuted(blocks: List<DesignBlock>, muted: Boolean)
```

Set whether the audio of the block is muted.

### setName

```kotlin
abstract fun setName(block: DesignBlock, name: String)
```

```kotlin
abstract fun setName(blocks: List<DesignBlock>, name: String)
```

Update a block's name.

### setNativePixelBuffer

```kotlin
abstract fun setNativePixelBuffer(pixelStreamFill: DesignBlock, width: Int, height: Int): Int
```

Update the pixels of the given pixelStreamFill block. This method should be called in order to bind a new android.graphics.SurfaceTexture to the pixelStreamFill, as well as after every android.graphics.SurfaceTexture.updateTexImage invocation. Note that the native texture is created only once: all subsequent calls on the same pixel stream fill will return the same id.

### setOpacity

```kotlin
abstract fun setOpacity(block: DesignBlock, @FloatRange(from = 0.0, to = 1.0)value: Float)
```

```kotlin
abstract fun setOpacity(blocks: List<DesignBlock>, @FloatRange(from = 0.0, to = 1.0)value: Float)
```

Set the opacity of the given design block. Required scope: "layer/opacity"

### setOutAnimation

```kotlin
abstract fun setOutAnimation(block: DesignBlock, animation: DesignBlock)
```

Sets the "out" animation for the given block. The animation is removed from every other block that uses it. When the "in" and "out" animations together are longer than the block, both shrink in proportion to fit.

### setPageDurationSource

```kotlin
abstract fun setPageDurationSource(page: DesignBlock, block: DesignBlock)
```

Set a block as duration source so that the overall page duration is automatically determined by this. If no defining block is set, the page duration is calculated over all children. Only one block per page can be marked as duration source. Will automatically unmark the previously marked. Note: This is only supported for blocks that have a duration.

### setPlaceholderBehaviorEnabled

```kotlin
abstract fun setPlaceholderBehaviorEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setPlaceholderBehaviorEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the placeholder behavior for a block.

### setPlaceholderControlsButtonEnabled

```kotlin
abstract fun setPlaceholderControlsButtonEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setPlaceholderControlsButtonEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the visibility of the placeholder button for a block.

### setPlaceholderControlsOverlayEnabled

```kotlin
abstract fun setPlaceholderControlsOverlayEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setPlaceholderControlsOverlayEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the visibility of the placeholder overlay pattern for a block.

### setPlaceholderEnabled

```kotlin
abstract fun setPlaceholderEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setPlaceholderEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the placeholder function for a block.

### setPlaybackSpeed

```kotlin
abstract fun setPlaybackSpeed(block: DesignBlock, speed: Float)
```

```kotlin
abstract fun setPlaybackSpeed(blocks: List<DesignBlock>, speed: Float)
```

Sets the playback speed multiplier of a block that supports playback control. Note: This also adjusts the trim and duration of the block. Video fills running faster than 10.0x are force muted until reduced to 10.0x or below. An audio block that createAudioFromVideo extracts from a video faster than 10.0x keeps that speed and is force muted too. This function still rejects a speed above 10.0x for it. On a group, the speed changes no duration and acts only when group/composition is true: the children then run that many times faster. A clip whose duration this changes keeps its transitions, as with setDuration. Keyframes on playback/speed replace this speed while they exist, and the duration t…

### setPlaybackTime

```kotlin
abstract fun setPlaybackTime(block: DesignBlock, time: Double)
```

```kotlin
abstract fun setPlaybackTime(blocks: List<DesignBlock>, time: Double)
```

Set the playback time of the given block.

### setPlaying

```kotlin
abstract fun setPlaying(block: DesignBlock, enabled: Boolean)
```

Set whether the block should be during active playback. Note that playing a page switches the editor to the Playback edit mode. From 0.2 s after the start, a change to the position, size, rotation, fill or text of a content block ends that mode. So does a change to the opacity, adjustments, shape or volume of any block, the page included. The editor returns to the Transform edit mode, which stops the playback. While a page plays, only a change on that page counts. A change to a block on another page, or to a block that is not in the scene, keeps the playback running.

### setPositionXMode

```kotlin
abstract fun setPositionXMode(block: DesignBlock, mode: PositionMode)
```

```kotlin
abstract fun setPositionXMode(blocks: List<DesignBlock>, mode: PositionMode)
```

Set a block's mode for its x position. The position refers to the block's local space, relative to its parent with the origin at the top left. Required scope: "layer/move" A page slice takes its position from its page, so the call fails with BLOCK.POSITION_PARENT_CONTROLLED on one.

### setPositionX

```kotlin
abstract fun setPositionX(block: DesignBlock, value: Float)
```

```kotlin
abstract fun setPositionX(blocks: List<DesignBlock>, value: Float)
```

Update a block's x position. The position refers to the block's local space, relative to its parent with the origin at the top left. A page slice takes its position from its page, so the call fails with BLOCK.POSITION_PARENT_CONTROLLED on one. Required scope: "layer/move"

### setPositionYMode

```kotlin
abstract fun setPositionYMode(block: DesignBlock, mode: PositionMode)
```

```kotlin
abstract fun setPositionYMode(blocks: List<DesignBlock>, mode: PositionMode)
```

Set a block's mode for its y position. The position refers to the block's local space, relative to its parent with the origin at the top left. Required scope: "layer/move" A page slice takes its position from its page, so the call fails with BLOCK.POSITION_PARENT_CONTROLLED on one.

### setPositionY

```kotlin
abstract fun setPositionY(block: DesignBlock, value: Float)
```

```kotlin
abstract fun setPositionY(blocks: List<DesignBlock>, value: Float)
```

Update a block's y position. The position refers to the block's local space, relative to its parent with the origin at the top left. A page slice takes its position from its page, so the call fails with BLOCK.POSITION_PARENT_CONTROLLED on one. Required scope: "layer/move"

### setRotation

```kotlin
abstract fun setRotation(block: DesignBlock, radians: Float)
```

```kotlin
abstract fun setRotation(blocks: List<DesignBlock>, radians: Float)
```

Update a block's rotation. With the setting features/implicitUpdatesEnabled off, the call updates only when a block that it reads has no layout yet, as right after an undo. It reads the block, the members of a group and each transform parent. That update also lays out every other pending change. Required scope: "layer/rotate"

### setScopeEnabled

```kotlin
abstract fun setScopeEnabled(block: DesignBlock, key: String, enabled: Boolean)
```

```kotlin
abstract fun setScopeEnabled(blocks: List<DesignBlock>, key: String, enabled: Boolean)
```

Enable or disable a scope for a given block. The spread/pageCount scope belongs to a spread. A block that a Creator makes has it disabled. A scene from an older engine sets it to the block's editor/managePages value. layer/move on a page or page slice keeps its place in the reading order of the book. No move takes another page past it. The reading order lists the pages of the book, with the page slices of a spread at the place of the spread. Adding, duplicating or deleting a page passes no page. A page that moves into or out of another page passes that page. A page that leaves the book passes every page of it. layer/resize on a spread also sets its row or column layout. A global Allow of ei…

### setSelected

```kotlin
abstract fun setSelected(block: DesignBlock, selected: Boolean)
```

```kotlin
abstract fun setSelected(blocks: List<DesignBlock>, selected: Boolean)
```

Update the selection state of a block. Fails for invalid blocks. Note: Previously selected blocks remain selected. A page slice and its page are never selected together: selecting one deselects the other. Required scope: "editor/select"

### setShape

```kotlin
abstract fun setShape(block: DesignBlock, shape: DesignBlock)
```

Sets the block containing the shape properties of the given block. Note: The previous shape block is not destroyed automatically. A page with page slices takes only a rect shape. A page slice takes no line shape. The shape of a block in a component instance, and each part of it, cannot become the shape of another block (BLOCK.INSTANCE_STRUCTURE_LOCKED). Edit the component instead. A new shape can replace the compound shape of a block whose width or height mode is Auto. That axis then keeps its laid-out length in the Absolute mode. Note that this triggers an internal update. Required scope: "shape/change"

### setSoloPlaybackEnabled

```kotlin
abstract fun setSoloPlaybackEnabled(block: DesignBlock, enabled: Boolean)
```

Set whether the given block or fill should play its contents while the rest of the scene remains paused. Note: Setting this to true for one block will automatically set it to false on all other blocks.

### setSourceSet

```kotlin
abstract fun setSourceSet(block: DesignBlock, property: String, sourceSet: List<Source>)
```

```kotlin
abstract fun setSourceSet(blocks: List<DesignBlock>, property: String, sourceSet: List<Source>)
```

Set the source set of a source set property of the given block. The crop and content fill mode of the associated block will be set to the default values.

### setSpotColorForCutoutType

```kotlin
abstract fun setSpotColorForCutoutType(type: CutoutType, name: String)
```

Set the spot color assign to a cutout type. If no spot color is set, type CutoutType.SOLID is assigned "CutContour" and type CutoutType.DASHED is assigned "PerfCutContour". All cutout blocks of the given type will be immediately assigned that spot color.

### setState

```kotlin
abstract fun setState(block: DesignBlock, state: BlockState)
```

```kotlin
abstract fun setState(blocks: List<DesignBlock>, state: BlockState)
```

Set the state of a block. While an image fill is pending, the engine adds no automatic source set entries to it.

### setString

```kotlin
abstract fun setString(block: DesignBlock, property: String, value: String)
```

```kotlin
abstract fun setString(blocks: List<DesignBlock>, property: String, value: String)
```

Set a string property of the given design block to the given value.

### setStrokeColor

```kotlin
abstract fun setStrokeColor(block: DesignBlock, color: Color)
```

```kotlin
abstract fun setStrokeColor(blocks: List<DesignBlock>, color: Color)
```

Set the stroke color of the given design block. Required scope: "stroke/change"

### setStrokeCornerGeometry

```kotlin
abstract fun setStrokeCornerGeometry(block: DesignBlock, geometry: StrokeCornerGeometry)
```

```kotlin
abstract fun setStrokeCornerGeometry(blocks: List<DesignBlock>, geometry: StrokeCornerGeometry)
```

Set the stroke corner geometry of the given design block. Required scope: "stroke/change"

### setStrokeDashArray

```kotlin
abstract fun setStrokeDashArray(block: DesignBlock, dashArray: List<Float>)
```

```kotlin
abstract fun setStrokeDashArray(blocks: List<DesignBlock>, dashArray: List<Float>)
```

Set a custom dash pattern for the given design block's stroke. Semantics match SVG's stroke-dasharray: alternating on/off lengths in design-unit space. When the pattern is non-empty it overrides the preset implied by StrokeStyle. Pass an empty list to fall back to the preset. Required scope: "stroke/change"

### setStrokeDashEndCap

```kotlin
abstract fun setStrokeDashEndCap(block: DesignBlock, cap: StrokeCap)
```

```kotlin
abstract fun setStrokeDashEndCap(blocks: List<DesignBlock>, cap: StrokeCap)
```

Set the cap geometry at the trailing edge of each dash piece (excluding the line's actual end). Only takes effect when a dash pattern is active. Distinct from setStrokeEndCap, which only applies to the end of the open path itself.

### setStrokeDashOffset

```kotlin
abstract fun setStrokeDashOffset(block: DesignBlock, dashOffset: Float)
```

```kotlin
abstract fun setStrokeDashOffset(blocks: List<DesignBlock>, dashOffset: Float)
```

Set the dash offset of the given design block's stroke. Semantics match SVG's stroke-dashoffset. Ignored when the custom dash pattern is empty. Required scope: "stroke/change"

### setStrokeDashStartCap

```kotlin
abstract fun setStrokeDashStartCap(block: DesignBlock, cap: StrokeCap)
```

```kotlin
abstract fun setStrokeDashStartCap(blocks: List<DesignBlock>, cap: StrokeCap)
```

Set the cap geometry at the leading edge of each dash piece (excluding the line's actual start). Only takes effect when a dash pattern is active. Distinct from setStrokeStartCap, which only applies to the start of the open path itself.

### setStrokeEnabled

```kotlin
abstract fun setStrokeEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setStrokeEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable the stroke of the given design block. Required scope: "stroke/change"

### setStrokeEndCap

```kotlin
abstract fun setStrokeEndCap(block: DesignBlock, cap: StrokeCap)
```

```kotlin
abstract fun setStrokeEndCap(blocks: List<DesignBlock>, cap: StrokeCap)
```

Set the cap geometry at the end of an open stroked path.

### setStrokeFill

```kotlin
abstract fun setStrokeFill(block: DesignBlock, fill: DesignBlock?)
```

Paints the stroke of the given block with a fill block, for example a gradient, instead of the stroke color. Color, gradient, stripe and image fills are supported; video and pixel stream fills are rejected. An image covers the frame of the block and the part of the stroke outside it. The crop, the effects and the blur of the block apply only to its fill. Note: The previous stroke fill block is not destroyed automatically. The fill block may not be the block's own fill. A stroke color with alpha 0 still hides the stroke; the fill's own colors set the opacity otherwise. Note that on a text block, a fill clears the stroke color that letters set with setTextStrokeColor, so the fill paints the w…

### setStrokeOverprint

```kotlin
abstract fun setStrokeOverprint(block: DesignBlock, overprint: Boolean)
```

```kotlin
abstract fun setStrokeOverprint(blocks: List<DesignBlock>, overprint: Boolean)
```

Mark the stroke of the given design block as overprint for PDF export. The flag is only honored by the PDF writer when the stroke uses a spot color (Separation/DeviceN). For process-color strokes it is a silent no-op. On-screen rendering ignores the flag.

### setStrokePosition

```kotlin
abstract fun setStrokePosition(block: DesignBlock, position: StrokePosition)
```

```kotlin
abstract fun setStrokePosition(blocks: List<DesignBlock>, position: StrokePosition)
```

Set the stroke position of the given design block. Required scope: "stroke/change"

### setStrokeStartCap

```kotlin
abstract fun setStrokeStartCap(block: DesignBlock, cap: StrokeCap)
```

```kotlin
abstract fun setStrokeStartCap(blocks: List<DesignBlock>, cap: StrokeCap)
```

Set the cap geometry at the start of an open stroked path. Pair with both-ends shortcut.

### setStrokeStyle

```kotlin
abstract fun setStrokeStyle(block: DesignBlock, style: StrokeStyle)
```

```kotlin
abstract fun setStrokeStyle(blocks: List<DesignBlock>, style: StrokeStyle)
```

Set the stroke style of the given design block. Required scope: "stroke/change"

### setStrokeWidth

```kotlin
abstract fun setStrokeWidth(block: DesignBlock, width: Float)
```

```kotlin
abstract fun setStrokeWidth(blocks: List<DesignBlock>, width: Float)
```

Set the stroke width of the given design block. When the dash pattern is a preset's pattern at the old width, it is scaled to the new width. Any other dash pattern keeps its lengths. Required scope: "stroke/change"

### setTextAllowedTypefaces

```kotlin
abstract fun setTextAllowedTypefaces(block: DesignBlock, typefaceNames: List<String>)
```

Sets the typefaces that a font change may give the text block. setFont, setTypeface and a bound typeface variable then throw for any other typeface. The current font stays as it is. Required scope: "text/character"

### setTextArtwork

```kotlin
abstract fun setTextArtwork(block: DesignBlock, artwork: TextArtwork?)
```

Sets or clears artwork that renders and animates with a text block. This API is experimental.

### setTextBackgroundColorEnabled

```kotlin
abstract fun setTextBackgroundColorEnabled(block: DesignBlock, enabled: Boolean, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextBackgroundColorEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Turns the background of the text in the selected range on or off. Turning it off keeps its color, and turning it on again restores that color. Text that has no background gets the default color, sRGB (1, 0.921, 0.231, 1), when it turns on. Turning off a fully transparent black removes the background, so turning it on again gives the default color. Required scope: "fill/change"

### setTextBackgroundColor

```kotlin
abstract fun setTextBackgroundColor(block: DesignBlock, color: Color, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextBackgroundColor(blocks: List<DesignBlock>, color: Color)
```

Changes the background color of the text in the selected range to the given color, and turns the background of the range on. The background is drawn as a rectangle behind each affected text run, or as a band along the curve for text on a path. A fully transparent color keeps the background on. To remove the background, call setTextBackgroundColorEnabled with false. Unlike setTextStrokeColor, this also turns the background on. The run background is independent of the block-level background color ("backgroundColor/color"); it is drawn on top of the block-level background. Required scope: "fill/change"

### setTextBaselineShift

```kotlin
abstract fun setTextBaselineShift(block: DesignBlock, baselineShift: Float, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextBaselineShift(blocks: List<DesignBlock>, baselineShift: Float)
```

Sets the baseline shift for a grapheme range. Moves the glyphs of the range up from the baseline, or down for a negative value. The line height does not change. Required scope: "text/character"

### setTextCase

```kotlin
abstract fun setTextCase(block: DesignBlock, textCase: TextCase, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextCase(blocks: List<DesignBlock>, textCase: TextCase)
```

Sets the given text case for the selected range of text. Required scope: "text/character"

### setTextColor

```kotlin
abstract fun setTextColor(block: DesignBlock, color: Color, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextColor(blocks: List<DesignBlock>, color: Color)
```

Changes the color of the text in the selected range to the given color. A range that covers the whole text replaces a gradient, image or video fill of the block with a solid fill of the color. Required scope: "fill/change"

### setTextCursorAtScreenPoint

```kotlin
abstract fun setTextCursorAtScreenPoint(x: Float, y: Float)
```

Place the text cursor at a point on the screen, as a press there does in the Text edit mode. The screen space is the one of findBlocksAtScreenPoint.

### setTextCursorRange

```kotlin
abstract fun setTextCursorRange(range: IntRange)
```

Sets the text cursor range (selection) within the text block that is currently being edited. If from equals to, the cursor is positioned at that index.

### setTextDecoration

```kotlin
abstract fun setTextDecoration(block: DesignBlock, config: TextDecorationConfig, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextDecoration(blocks: List<DesignBlock>, config: TextDecorationConfig)
```

Sets the text decoration for the selected range of text. Required scope: "text/character"

### setTextFontSize

```kotlin
abstract fun setTextFontSize(block: DesignBlock, fontSize: Float, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextFontSize(blocks: List<DesignBlock>, fontSize: Float)
```

Changes the size of the text in the selected range to the given size. If the font size is applied to the entire text block, its font size property will be updated. Required scope: "text/character"

### setTextFontStyle

```kotlin
abstract fun setTextFontStyle(block: DesignBlock, fontStyle: FontStyle, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextFontStyle(blocks: List<DesignBlock>, fontStyle: FontStyle)
```

Changes the style of the text in the selected range to the given style. Required scope: "text/character"

### setTextFontWeightAndStyle

```kotlin
abstract fun setTextFontWeightAndStyle(block: DesignBlock, fontWeight: FontWeight, fontStyle: FontStyle, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextFontWeightAndStyle(blocks: List<DesignBlock>, fontWeight: FontWeight, fontStyle: FontStyle)
```

Changes the weight and the style of the text in the selected range in one step. Each run gets the font of its typeface with exactly this weight and style. Separate calls to setTextFontWeight and setTextFontStyle pass through a face in between, so they fail when the typeface lacks that face. Required scope: "text/character"

### setTextFontWeight

```kotlin
abstract fun setTextFontWeight(block: DesignBlock, fontWeight: FontWeight, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextFontWeight(blocks: List<DesignBlock>, fontWeight: FontWeight)
```

Changes the weight of the text in the selected range to the given weight. Required scope: "text/character"

### setTextHorizontalAlignment

```kotlin
abstract fun setTextHorizontalAlignment(block: DesignBlock, alignment: HorizontalAlignment?, paragraphIndex: Int = -1)
```

```kotlin
abstract fun setTextHorizontalAlignment(blocks: List<DesignBlock>, alignment: HorizontalAlignment?)
```

Sets the paragraph-level horizontal alignment override for one or all paragraphs of a text block. Required scope: "text/character"

### setTextHorizontalScale

```kotlin
abstract fun setTextHorizontalScale(block: DesignBlock, scale: Float, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextHorizontalScale(blocks: List<DesignBlock>, scale: Float)
```

Sets the horizontal scale of the glyphs in a grapheme range. Stretches or compresses the glyphs, their letter spacing and their kerning horizontally. The font size and the line height do not change. Text typed into the range takes the same scale. Required scope: "text/character"

### setTextKerning

```kotlin
abstract fun setTextKerning(block: DesignBlock, kerning: Float, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextKerning(blocks: List<DesignBlock>, kerning: Float)
```

Sets kerning for a grapheme range. Applies an additional offset in em units on top of the font's built-in kern. 1.0 equals the run's font size, so the offset scales proportionally with text size. Required scope: "text/character"

### setTextLineHeight

```kotlin
abstract fun setTextLineHeight(block: DesignBlock, lineHeight: Float?, paragraphIndex: Int = -1)
```

```kotlin
abstract fun setTextLineHeight(blocks: List<DesignBlock>, lineHeight: Float?)
```

Sets the line height multiplier for a specific paragraph or all paragraphs of a text block. Required scope: "text/character" The call fails with BLOCK.PROPERTY_BOUND while the line height of the block is bound to a variable.

### setTextListLevel

```kotlin
abstract fun setTextListLevel(block: DesignBlock, listLevel: Int, paragraphIndex: Int = -1)
```

```kotlin
abstract fun setTextListLevel(blocks: List<DesignBlock>, listLevel: Int)
```

Sets the list nesting level for a specific paragraph or all paragraphs of a text block. Required scope: "text/character"

### setTextListStyle

```kotlin
abstract fun setTextListStyle(block: DesignBlock, listStyle: ListStyle, paragraphIndex: Int = -1, listLevel: Int? = null)
```

```kotlin
abstract fun setTextListStyle(blocks: List<DesignBlock>, listStyle: ListStyle, listLevel: Int? = null)
```

Sets the list style for a specific paragraph or all paragraphs of a text block. Required scope: "text/character"

### setTextOnPathFlipped

```kotlin
abstract fun setTextOnPathFlipped(block: DesignBlock, flipped: Boolean)
```

```kotlin
abstract fun setTextOnPathFlipped(blocks: List<DesignBlock>, flipped: Boolean)
```

Sets whether text is placed on the opposite side of the baseline path.

### setTextOnPathOffset

```kotlin
abstract fun setTextOnPathOffset(block: DesignBlock, offset: Float)
```

```kotlin
abstract fun setTextOnPathOffset(blocks: List<DesignBlock>, offset: Float)
```

Sets the start offset along the baseline path as a proportion of the path length. Values are clamped to [-1, 1]; 1 and -1 wrap back to the path start.

### setTextOnPath

```kotlin
abstract fun setTextOnPath(block: DesignBlock, svgPath: String?)
```

```kotlin
abstract fun setTextOnPath(blocks: List<DesignBlock>, svgPath: String?)
```

Sets or clears the SVG path that defines a text block's baseline. A path on a linked text block fails with BLOCK.LINKED_TEXT_TEXT_ON_PATH. When a path is set, text is laid out as a single line along the path. Pass null to restore normal text layout. The path must be a valid single-subpath SVG path in the block's local coordinate space.

### setTextOpenTypeFeatures

```kotlin
abstract fun setTextOpenTypeFeatures(block: DesignBlock, features: List<OpenTypeFeature>, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextOpenTypeFeatures(blocks: List<DesignBlock>, features: List<OpenTypeFeature>)
```

Sets the OpenType features of a grapheme range, such as tnum for digits of equal width. The list replaces the features that the range had, and an empty list removes them. When a tag repeats, the last entry wins. The features apply after the ligature and kerning settings of the block, so an entry for liga or kern overrides them in the range. A tag that the font does not have changes nothing. EditorApi.getFontInfo lists the features of a font. Required scope: "text/character"

### setTextScriptStyle

```kotlin
abstract fun setTextScriptStyle(block: DesignBlock, scriptStyle: ScriptStyle, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextScriptStyle(blocks: List<DesignBlock>, scriptStyle: ScriptStyle)
```

Sets the given script style for the selected range of text. Superscript and subscript text is scaled down and shifted off the regular baseline. The block properties "text/superscriptFontScale", "text/superscriptVerticalShift", "text/subscriptFontScale" and "text/subscriptVerticalShift" adjust the scale and shift. Required scope: "text/character"

### setTextStrokeColor

```kotlin
abstract fun setTextStrokeColor(block: DesignBlock, color: Color, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextStrokeColor(blocks: List<DesignBlock>, color: Color)
```

Changes the stroke color of the text in the selected range to the given color. A range stroke overrides the block stroke color ("stroke/color") and the stroke fill. It is a solid color only. On a text block, a range over the whole text sets the block's "stroke/color" instead, and clears it on every letter. On a caption, a call without a range does so for every caption of its track that allows "stroke/change". A range on a caption changes only its letters. Note that a color for the whole text also removes the stroke fill of the block. Required scope: "stroke/change"

### setTextStrokeEnabled

```kotlin
abstract fun setTextStrokeEnabled(block: DesignBlock, enabled: Boolean, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextStrokeEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Turns the stroke of the text in the selected range on or off. A range stroke overrides the block stroke ("stroke/enabled"): a range with its stroke on draws it even when the block stroke is off. On a text block, a range over the whole text sets the block's "stroke/enabled" instead, and clears it on every letter. On a caption, a call without a range does so for every caption of its track that allows "stroke/change". A range on a caption changes only its letters. Required scope: "stroke/change"

### setTextStrokeWidth

```kotlin
abstract fun setTextStrokeWidth(block: DesignBlock, width: Float, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextStrokeWidth(blocks: List<DesignBlock>, width: Float)
```

Changes the stroke width of the text in the selected range to the given width. A range stroke width overrides the block stroke width ("stroke/width"). On a text block, a range over the whole text sets the block's "stroke/width" instead, and clears it on every letter. On a caption, a call without a range does so for every caption of its track that allows "stroke/change". A range on a caption changes only its letters. Required scope: "stroke/change"

### setTextTimings

```kotlin
abstract fun setTextTimings(block: DesignBlock, timings: List<TextTiming>)
```

Sets when the ranges of a text are spoken, such as one range per word of a caption. A text animator whose text_animator/selectorTiming is Past, Current or Future selects the ranges by these times. The times stay with their words when the text changes. A word replaced by one other word keeps the time of the word it replaced. An inserted word has no time, and a deleted word loses its time. split keeps each word's time on the timeline. Moving the block moves its times with it. The times count from the start of the block. After a trim of the start by d seconds, set the times again with d subtracted. The engine does not time new words. After a rewrite of the text, such as a corrected transcript,…

### setTextVariationAxes

```kotlin
abstract fun setTextVariationAxes(block: DesignBlock, axes: List<VariationAxisValue>, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTextVariationAxes(blocks: List<DesignBlock>, axes: List<VariationAxisValue>)
```

Sets the variation axis values of a grapheme range, such as wdth for the width of a variable font. The list replaces the axis values that the range had, and an empty list removes them. When a tag repeats, the last entry wins. An axis without a value keeps the value that the font file and the font weight and style select. A wght entry overrides the font weight with any value, such as 450, and setTextFontWeight does not remove it. An ital or slnt entry overrides the font style in the same way, and setTextFontStyle does not remove it either. The font clamps a value to the range of its axis, and an axis that the font does not have changes nothing. Values keep three decimals. EditorApi.getFontIn…

### setTimeOffset

```kotlin
abstract fun setTimeOffset(block: DesignBlock, offset: Double)
```

```kotlin
abstract fun setTimeOffset(blocks: List<DesignBlock>, offset: Double)
```

Set the time offset of the given block relative to its parent. The time offset controls when the block is first active in the timeline. Note: The time offset is not supported by the page block.

### setTransformLocked

```kotlin
abstract fun setTransformLocked(block: DesignBlock, locked: Boolean)
```

```kotlin
abstract fun setTransformLocked(blocks: List<DesignBlock>, locked: Boolean)
```

Update a block's transform locked state.

### setTransformParent

```kotlin
abstract fun setTransformParent(block: DesignBlock, parent: DesignBlock?)
```

```kotlin
abstract fun setTransformParent(blocks: List<DesignBlock>, parent: DesignBlock?)
```

Makes a block follow the transform of another block, or stops it from following one. The block's position, rotation and scale are then read in the local space of the transform parent, so the block moves with it. The block does not keep its place on screen when the link changes. Only the transform is inherited: opacity, visibility and the stacking order still come from the block's own parent. A hidden block can be a transform parent. When the transform parent is destroyed, the block stops following it. A block whose transform is locked can neither get nor lose a link. Required scope: "layer/move"

### setTransition

```kotlin
abstract fun setTransition(block: DesignBlock, transition: DesignBlock)
```

Assigns the outgoing transition of a clip or a page. A previously assigned transition block is detached but not destroyed automatically. Fails if the given transition block is invalid or already assigned to another block. Both the clip and its following clip on the track must support transitions, see supportsTransition. To clear a transition, use removeTransition instead. With transition/overlap=false, transitions preserve clip timing and hold endpoint frames across the cut. The property is saved in scenes, and older scenes without it use true. A group clip on either side ignores transition/overlap: the clips meet at the cut, and the saved value stays.

### setTrimLength

```kotlin
abstract fun setTrimLength(block: DesignBlock, length: Double)
```

```kotlin
abstract fun setTrimLength(blocks: List<DesignBlock>, length: Double)
```

Set the trim length of the given block or fill. The trim length is the duration of the audio or video clip that should be used for playback. Note: After reaching this value during playback, the trim region will loop. Note: This requires the video or audio clip to be loaded. Note: A clip whose duration this changes keeps its transitions, as with setDuration.

### setTrimOffset

```kotlin
abstract fun setTrimOffset(block: DesignBlock, offset: Double)
```

```kotlin
abstract fun setTrimOffset(blocks: List<DesignBlock>, offset: Double)
```

Set the trim offset of the given block or fill. Sets the time in seconds within the fill at which playback of the audio or video clip should begin. Note: This requires the video or audio clip to be loaded.

### setTypeface

```kotlin
abstract fun setTypeface(block: DesignBlock, typeface: Typeface, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun setTypeface(blocks: List<DesignBlock>, typeface: Typeface)
```

Sets the given typeface for the text block. The current formatting, e.g., bold or italic, is retained as far as possible. Some formatting might change if the new typeface does not support it, e.g. thin might change to light, bold to normal, and/or italic to non-italic. If the typeface is applied to the entire text block, its typeface property will be updated. If a run does not support the new typeface, it will fall back to the default typeface from the typeface property. Required scope: "text/character" Saved scenes, archives, and blocks use content-based typeface IDs. Upgrade all readers to support these IDs before saving content with this engine.

### setUri

```kotlin
abstract fun setUri(block: DesignBlock, property: String, value: Uri)
```

Set a uri property of the given design block to the given value.

### setVariableBinding

```kotlin
abstract fun setVariableBinding(block: DesignBlock, property: String, key: String)
```

Bind a block property to a color, number, image or typeface variable, and apply the variable's current value. Color variables bind to color properties and number variables to float properties. Image variables bind only to "fill/image/imageFileURI", "fill/image/previewFileURI" and "fill/video/fileURI". Typeface variables bind only to "text/typeface" and "caption/typeface". A direct write to a bound property fails with BLOCK.PROPERTY_BOUND until the binding is removed. A bound typeface also locks setTypeface and setFont. On a text block, a variable bound to "fill/solid/color" or the font size sets every run of the text, and setTextColor or setTextFontSize fails for any range. A variable bound…

### setVariantProperty

```kotlin
abstract fun setVariantProperty(component: DesignBlock, name: String, value: String)
```

```kotlin
abstract fun setVariantProperty(blocks: List<DesignBlock>, name: String, value: String)
```

Sets the value of a variant property on a main component.

### setVec2

```kotlin
abstract fun setVec2(block: DesignBlock, property: String, value: Vector2)
```

```kotlin
abstract fun setVec2(blocks: List<DesignBlock>, property: String, value: Vector2)
```

Set a vec2 property of the given design block to the given value. position sets position/x and position/y, and shape/position sets shape/position/x and shape/position/y, with the checks of those properties. Either both components change or neither does.

### setVisible

```kotlin
abstract fun setVisible(block: DesignBlock, visible: Boolean)
```

```kotlin
abstract fun setVisible(blocks: List<DesignBlock>, visible: Boolean)
```

Update a block's visibility. A hidden page slice hides the blocks that it owns, as a hidden parent hides its children. They show in no canvas and no export, and take no hit. It keeps its room in the page. The blocks keep their own visibility. Required scope: "layer/visibility"

### setVolume

```kotlin
abstract fun setVolume(block: DesignBlock, @FloatRange(from = 0.0, to = 1.0)volume: Float)
```

```kotlin
abstract fun setVolume(blocks: List<DesignBlock>, @FloatRange(from = 0.0, to = 1.0)volume: Float)
```

Set the audio volume of the given block.

### setWidthMode

```kotlin
abstract fun setWidthMode(block: DesignBlock, mode: SizeMode)
```

```kotlin
abstract fun setWidthMode(blocks: List<DesignBlock>, mode: SizeMode)
```

Set a block's mode for its width. A switch between Absolute and Percent keeps the stored width and reads it in the new mode. Set the width after the mode, without maintainCrop: otherwise the crop is adjusted from the size that the old number has in the new mode. The Auto mode on a linked text block that has a next linked block fails with BLOCK.LINKED_TEXT_BLOCK_NOT_LAST. Required scope: "layer/resize" A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with BLOCK.PAGE_SLICE_SIZE_MODE_INVALID.

### setWidth

```kotlin
abstract fun setWidth(block: DesignBlock, value: Float, maintainCrop: Boolean = false)
```

```kotlin
abstract fun setWidth(blocks: List<DesignBlock>, value: Float, maintainCrop: Boolean = false)
```

Update a block's width and optionally maintain the crop. A width in the mode SizeMode.AUTO of a block with a compound shape stretches the shape. The mode stays SizeMode.AUTO. A new width of a page with page slices goes to its last page slice on a horizontal axis. On a vertical axis, it goes to every page slice. A page slice that this shrinks stops at 25 pixels at the DPI of the scene. So the page can end up wider than asked. A width of 0 or less on a page slice fails with BLOCK.PAGE_SLICE_SIZE_INVALID. A page with page slices and its page slices change their size together. So the call fails while one of them has a locked transform or does not allow the scope "layer/resize". If the crop is m…

### splitCaptionAtTime

```kotlin
abstract fun splitCaptionAtTime(block: DesignBlock, atTime: Double, minimumDuration: Double = 0.1): DesignBlock
```

Splits a caption at a time into two captions, and cuts its text before a word. The caption ends at atTime. A duplicate after it in its parent starts there and gets the text from the cut on. Each word keeps its time on the timeline. The call adds one undo step. Unlike split, which gives both halves the whole text, this call also cuts the text. Styles set on a range of the text, such as a color, stay on their words. Note: With word times, the text is cut before the first word that starts at atTime or later, else before the last word. The first word always stays in the first part. Without word times, the text is cut at the word gap nearest to the place that is in proportion to atTime.

### splitCaption

```kotlin
abstract fun splitCaption(block: DesignBlock, textIndex: Int, minimumDuration: Double = 0.1): DesignBlock
```

Splits the text of a caption at a text index into two captions. The caption keeps the text before the index. A duplicate after it in its parent gets the text from the index on, and the rest of the time. Each word keeps its time on the timeline. The call adds one undo step. Unlike split, which cuts the time and gives both halves the whole text, this call cuts the text. Styles set on a range of the text, such as a color, stay on their words. Note: The first part ends where the first timed word at or after the index starts, at least minimumDuration away from both ends. Without such a word, the duration divides in proportion to the characters of each part.

### splitTableCell

```kotlin
abstract fun splitTableCell(table: DesignBlock, rowIndex: Int, columnIndex: Int, axis: String, partCount: Int)
```

Splits the cell at a zero-based coordinate into parts along the row or column axis.

### splitTable

```kotlin
abstract fun splitTable(table: DesignBlock, atRowIndex: Int): DesignBlock
```

Splits before a zero-based row index and returns the new lower table.

### split

```kotlin
abstract fun split(block: DesignBlock, atTime: Double, options: SplitOptions = SplitOptions()): DesignBlock
```

Split a block at the specified time. The original block will be trimmed to end at the split time, and the returned duplicate will start at the split time and continue to the original end time. The second half of a group holds every child and continues where the first half ends. It plays the children from the time of the cut. The split sets its playback/contentStart and changes no child. On a group with group/composition set, the time of the cut is on the group's clock. A block with a negative time offset starts at 0 after the split, where it plays. The split cuts the keyframe tracks of the block and of its fill, shape and effects, so each half plays its part of them. Their keyframe times ca…

### supportsAnimation

```kotlin
abstract fun supportsAnimation(block: DesignBlock): Boolean
```

Returns whether the block supports animation.

### supportsBackgroundColor

```kotlin
abstract fun supportsBackgroundColor(block: DesignBlock): Boolean
```

Query if the given block has background color properties.

### supportsBlendMode

```kotlin
abstract fun supportsBlendMode(block: DesignBlock): Boolean
```

Query if the given block has a blend mode.

### supportsBlurType

```kotlin
abstract fun supportsBlurType(block: DesignBlock, type: BlurType): Boolean
```

Checks whether the block accepts a blur of the given type. Every block that supports blur accepts every blur type. A group, a text and a caption blur their whole rendering.

### supportsBlur

```kotlin
abstract fun supportsBlur(block: DesignBlock): Boolean
```

Checks whether the block supports blur.

### supportsBrushStrokes

```kotlin
abstract fun supportsBrushStrokes(block: DesignBlock): Boolean
```

Queries whether the block supports brush strokes. Brush fills do.

### supportsBrushTarget

```kotlin
abstract fun supportsBrushTarget(block: DesignBlock, area: String): Boolean
```

Check whether a block supports a brush area. A graphic or a page with an image fill supports every area. A page with a color or gradient fill supports "Paint" and "Mask". A graphic with a brush fill supports "Paint" and "Mask", and one with a video fill "Paint", "Mask" and "Adjust".

### supportsContentFillMode

```kotlin
abstract fun supportsContentFillMode(block: DesignBlock): Boolean
```

Query if the given block has a content fill mode.

### supportsCrop

```kotlin
abstract fun supportsCrop(block: DesignBlock): Boolean
```

Query if the given block has crop properties.

### supportsDropShadow

```kotlin
abstract fun supportsDropShadow(block: DesignBlock): Boolean
```

Query if the given block has a drop shadow property.

### supportsDuration

```kotlin
abstract fun supportsDuration(block: DesignBlock): Boolean
```

Returns whether the block has a duration property.

### supportsEffects

```kotlin
abstract fun supportsEffects(block: DesignBlock): Boolean
```

Queries whether the block supports effects.

### supportsFill

```kotlin
abstract fun supportsFill(block: DesignBlock): Boolean
```

Query if the given block has fill color properties.

### supportsMasks

```kotlin
abstract fun supportsMasks(block: DesignBlock): Boolean
```

Checks whether the block supports masks. Graphic, text and group blocks do.

### supportsModifiers

```kotlin
abstract fun supportsModifiers(block: DesignBlock): Boolean
```

Queries whether the block supports modifiers. Every shape block does.

### supportsOpacity

```kotlin
abstract fun supportsOpacity(block: DesignBlock): Boolean
```

Query if the given block has an opacity.

### supportsPageDurationSource

```kotlin
abstract fun supportsPageDurationSource(page: DesignBlock, block: DesignBlock): Boolean
```

Returns whether the block can be marked as the element that defines the duration of the given page.

### supportsPlaceholderBehavior

```kotlin
abstract fun supportsPlaceholderBehavior(block: DesignBlock): Boolean
```

Query whether the block supports placeholder behavior.

### supportsPlaceholderControls

```kotlin
abstract fun supportsPlaceholderControls(block: DesignBlock): Boolean
```

Checks whether the block supports placeholder controls.

### supportsPlaybackControl

```kotlin
abstract fun supportsPlaybackControl(block: DesignBlock): Boolean
```

Returns whether the block supports a playback control.

### supportsPlaybackTime

```kotlin
abstract fun supportsPlaybackTime(block: DesignBlock): Boolean
```

Returns whether the block has a playback time property.

### supportsShape

```kotlin
abstract fun supportsShape(block: DesignBlock): Boolean
```

Query if the given block has a shape property.

### supportsStroke

```kotlin
abstract fun supportsStroke(block: DesignBlock): Boolean
```

Query if the given block has a stroke property.

### supportsTextAnimators

```kotlin
abstract fun supportsTextAnimators(block: DesignBlock): Boolean
```

Queries whether the block supports text animators. Text and caption blocks do.

### supportsTimeOffset

```kotlin
abstract fun supportsTimeOffset(block: DesignBlock): Boolean
```

Returns whether the block has a time offset property.

### supportsTransition

```kotlin
abstract fun supportsTransition(block: DesignBlock): Boolean
```

Checks whether a clip can own an outgoing clip-to-clip transition, or a page an outgoing page transition. Clips inside a video track qualify, group clips included, and so does every page of a scene, in every scene mode. Audio, caption and cutout blocks report false, and so do other blocks outside a video track. A group that holds only audio blocks reports false too.

### supportsTrim

```kotlin
abstract fun supportsTrim(block: DesignBlock): Boolean
```

Returns whether the block has trim properties.

### toggleBoldFont

```kotlin
abstract fun toggleBoldFont(block: DesignBlock, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun toggleBoldFont(blocks: List<DesignBlock>)
```

Toggles the font weight of the given block between bold and normal. Required scope: "text/character"

### toggleItalicFont

```kotlin
abstract fun toggleItalicFont(block: DesignBlock, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun toggleItalicFont(blocks: List<DesignBlock>)
```

Toggles the font style of the given block between italic and normal. Required scope: "text/character"

### toggleTextDecorationOverline

```kotlin
abstract fun toggleTextDecorationOverline(block: DesignBlock, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun toggleTextDecorationOverline(blocks: List<DesignBlock>)
```

Toggles the text decoration overline of the given block. Required scope: "text/character"

### toggleTextDecorationStrikethrough

```kotlin
abstract fun toggleTextDecorationStrikethrough(block: DesignBlock, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun toggleTextDecorationStrikethrough(blocks: List<DesignBlock>)
```

Toggles the text decoration strikethrough of the given block. Required scope: "text/character"

### toggleTextDecorationUnderline

```kotlin
abstract fun toggleTextDecorationUnderline(block: DesignBlock, from: Int = -1, to: Int = -1)
```

```kotlin
abstract fun toggleTextDecorationUnderline(blocks: List<DesignBlock>)
```

Toggles the text decoration underline of the given block. Required scope: "text/character"

### ungroup

```kotlin
abstract fun ungroup(block: DesignBlock)
```

Ungroups a group. The children keep their times on the timeline, so their time offsets become relative to their new parent. A group with a playback/contentStart cuts off the part before that time from each child that crosses it. A child whose video or audio has not loaded keeps that part. A caption goes onto the first caption track of the page instead, at its time, and takes the track's animations. Ungrouping creates the caption track when the page has none.

### unlinkTextBlockAfter

```kotlin
abstract fun unlinkTextBlockAfter(block: DesignBlock)
```

Removes the link after a text block. The text stays with the first block. The blocks after block stay linked as their own set, without text. A single block that remains is no longer linked. The text flows into the changed blocks during the next update. The call adds no undo step. The blocks after block get new effect and blur blocks, copies of the blocks that the linked blocks share.

### unmergeTableCell

```kotlin
abstract fun unmergeTableCell(table: DesignBlock, rowIndex: Int, columnIndex: Int)
```

Restores the constituent cells of a merged cell. A covered coordinate resolves to the same merged cell.
