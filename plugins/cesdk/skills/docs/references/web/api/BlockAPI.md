# BlockAPI

## Block Export

Export blocks to various formats like images, videos, and audio.

### export()

Exports a design block to a Blob.
The export of a page slice gives the part of its page inside the page slice, with the bleed of the page on
all four sides. At a fold, that bleed shows the content of the page slice beside it. The export of a hidden
page slice shows it and its content.
Performs an internal update to resolve the final layout for the blocks. A PNG, JPEG, WebP, TGA or raw
export renders all its strips in one engine call on the main thread, so the tab does not respond and does
not repaint until the export ends. For a large export, use `exportToStream`, or pass `worker: true`
so the export renders in a Web Worker.
A page with `playback/coverTimeEnabled` set exports at its `playback/coverTime`, and its playback time
does not change. An export of a scene shows each page at its own time.

```typescript
export(handle: DesignBlockId, options?: ExportOptions): Promise<Blob>
```

**Parameters:**
- `handle` - The design block element to export.
- `options` - The options for exporting the block type, including mime type and export settings.

**Returns:** A promise that resolves with the exported image or is rejected with an error.

### unstable_createExportSession()

Opens a session that exports many blocks of the current scene in one Web Worker.
The worker starts one engine and loads the scene once, so a batch of exports costs one engine
start and one scene load instead of one for each export. Without `Worker` or `OffscreenCanvas`
support, and in Node.js, the session exports on the main thread from the current scene.
Call `dispose` when the batch is done.

```typescript
unstable_createExportSession(): Promise<ExportSession>
```

**Returns:** A promise that resolves with the session once the worker loaded the scene.

### exportToStream()

Exports a design block into a stream, chunk by chunk. A PNG, JPEG or WebP export with
`outputProfileMode` or `embedProfiles` renders in one surface. It holds the whole encoded file in
memory before it writes the first chunk.
Performs an internal update to resolve the final layout for the blocks. A PNG, JPEG, WebP, TGA or raw
export renders in strips, one strip in each engine update, and its size is bound only by the limit of
its format. With `outputProfileMode` or `embedProfiles`, a PNG, JPEG or WebP export renders in one
surface, which `getMaxExportSize` bounds. The next strip waits until `writable` is ready for more. PNG and raw pixels are written as
the strips render, and so is a JPEG above 358 megapixels. A smaller JPEG is written at the end, because
its Huffman tables need the whole image. WebP and TGA are written at the end. A PDF is written page by page. A color mask
export is not supported here. Do not change the scene while the export runs. A later strip of another
size fails with `ENCODE.STRIP_EXPORT_SCENE_CHANGED`, but an edit that keeps the size, such as a color
change, a move or video playback, is not detected: the file then shows the scene before the edit in its
first strips and after it in the rest. The engine renders a strip only in an update of a visible tab, so
the export pauses while the tab is hidden.
A page with `playback/coverTimeEnabled` set exports at its `playback/coverTime`, and its playback time
does not change. An export of a scene shows each page at its own time.

```typescript
exportToStream(handle: DesignBlockId,
    writable: WritableStream<Uint8Array>,
    options?: ExportOptions): Promise<void>
```

**Parameters:**
- `handle` - The design block element to export.
- `writable` - Receives the file, for example a file in the origin private file system
(`FileSystemWritableFileStream`), or a Node.js file through `Writable.toWeb(fs.createWriteStream(path))`.
The stream is closed when the export succeeds and aborted when it fails.
- `options` - The options for exporting the block type, including mime type and export settings.
`onProgress` reports pages for a PDF and strips for a raster export of more than one strip.

**Returns:** A promise that resolves once the whole file is written, or is rejected with an error.

### exportPreview()

Exports a small image of a block to show in your app. A preview does not count as an export.
The image is always WebP at quality 0.8 and keeps the block's aspect ratio. A block larger than
262,144 pixels (512 × 512) in area is scaled down to fit. For a video, the preview is one still
frame. Use `export` for a file that you deliver.
Performs an internal update to resolve the final layout for the blocks. Will not complete as long
as assets are in a pending state; asset loading progresses during engine updates.
A page with `playback/coverTimeEnabled` set shows its `playback/coverTime`, and its playback time
does not change.
A preview of a scene shows each page at its own time.

```typescript
exportPreview(handle: DesignBlockId): Promise<Blob>
```

**Parameters:**
- `handle` - The design block element to preview.

**Returns:** A promise that resolves with the WebP image or is rejected with an error.

### exportWithColorMask()

Exports a design block and a color mask to two separate Blobs.
Performs an internal update to resolve the final layout for the blocks.
A page with `playback/coverTimeEnabled` set exports at its `playback/coverTime`, and its playback time
does not change.
An export of a scene shows each page at its own time.

```typescript
exportWithColorMask(handle: DesignBlockId,
    maskColorR: number,
    maskColorG: number,
    maskColorB: number,
    options?: ExportOptions): Promise<Blob[]>
```

**Parameters:**
- `handle` - The design block element to export.
- `maskColorR` - The red component of the special color mask color.
- `maskColorG` - The green component of the special color mask color.
- `maskColorB` - The blue component of the special color mask color.
- `options` - The options for exporting the block type. `onProgress` is ignored: a color
mask export reports no progress.

**Returns:** A promise that resolves with an array of the exported image and mask or is rejected with an error.

### exportVideo()

Exports a design block as a video file.

```typescript
exportVideo(handle: DesignBlockId,
    options?: VideoExportOptions): Promise<Blob>
```

**Parameters:**
- `handle` - The page or the scene to export. A scene plays its pages one after the other, in the order of
`scene.getPages`, each for its own duration. A page with a duration of zero does not appear.
A hidden page does not appear either. The pages must have the same size, otherwise the export fails.
A page transition from `setTransition` blends a page into the next one, which starts that many seconds earlier.
Any other block on a page exports alone, without its siblings and the page fill. The crop is the block's
frame without animations, and its animations play inside that crop. Its animations, video fills and children
play on the timeline of its page, and only its own sound is in the export.
- `options` - The options for exporting the video, including mime type, h264 profile, level, bitrate, time offset, duration, framerate, target width and height.

**Returns:** A promise that resolves with a video blob or is rejected with an error.

### exportVideoToStream()

Exports a design block as a video file into a stream, chunk by chunk, while the video encodes. A server can
then upload the file before the export ends, and the page holds no copy of the whole video.
The export writes each byte once. An MP4 keeps its index at the end and plays as the file of `exportVideo`
does. A WebM is a live WebM: it has no duration and no cues, so a player seeks in it slowly or not at all. No
frame renders while `writable` has no room, so a slow writer slows the export instead of filling the memory.

```typescript
exportVideoToStream(handle: DesignBlockId,
    writable: WritableStream<Uint8Array>,
    options?: VideoExportOptions): Promise<void>
```

**Parameters:**
- `handle` - The scene, a page or a block on a page to export, as for `exportVideo`.
- `writable` - Receives the file, for example a file in the origin private file system
(`FileSystemWritableFileStream`), or the writable side of a `TransformStream` whose readable side an upload reads.
The stream is closed when the export succeeds and aborted when it fails. Drop what it received on a failure.
- `options` - The options of `exportVideo`, including `mimeType`, which defaults to `'video/mp4'`.

**Returns:** A promise that resolves once the whole file is written, or is rejected with an error.

### exportAudio()

Exports a design block as an audio file.

```typescript
exportAudio(handle: DesignBlockId,
    options?: AudioExportOptions): Promise<Blob>
```

**Parameters:**
- `handle` - The design block element to export. Currently, only audio blocks are supported.
- `options` - The options for exporting the audio, including mime type, progress callback, and export settings.

**Returns:** A promise that resolves with an audio blob or is rejected with an error.

### joinVideos()

Joins the MP4 files of adjacent time ranges of one video export into one MP4 file, without a new encode.
Export the ranges with `exportVideo`, for example in parallel engines, and the audio of the whole range once
with `exportAudio` as `'audio/mp4'`. A part that a crash or a cancel stopped is exported again, and the finished
parts are kept.

```typescript
joinVideos(partURIs: string[], options?: JoinVideosOptions): Promise<Blob>
```

**Parameters:**
- `partURIs` - The URIs of the video files, in the order of their ranges. Each starts at a key frame, and all
come from exports with the same size, frame rate and encoder settings. Pass bytes as a buffer URI, see
`editor.createBuffer`. The audio track of a part is not copied.
- `options` - The audio, the MIME type, a progress callback and an abort signal.

**Returns:** A promise that resolves with the joined video. A part that cannot follow the first one rejects with
`ENCODE.VIDEO_JOIN_PART_INVALID`, and an audio file without an audio track with
`ENCODE.VIDEO_JOIN_AUDIO_INVALID`.

## Block Analysis

### getDominantColors()

Extracts the dominant colors from the rendered appearance of a block.
Performs an internal update to resolve the final layout for the block. Will not
complete as long as assets are in a pending state; asset loading progresses during
engine updates. Crops, color adjustments, and effects applied to the block are
reflected in the returned palette. Fully or mostly transparent pixels are excluded
from the analysis.

```typescript
getDominantColors(handle: DesignBlockId,
    options?: DominantColorsOptions): Promise<DominantColor[]>
```

**Parameters:**
- `handle` - The design block element to analyze. Must be attached to a scene
and render visible content.
- `options` - See `DominantColorsOptions`.

**Returns:** A promise that resolves with the dominant colors sorted by weight, descending.

## Block Lifecycle

Manage the complete lifecycle: create, find, duplicate, destroy, and serialize blocks.

### loadFromString()

Loads blocks from a serialized string.
The blocks are not attached by default and won't be visible until attached to a page or the scene.
The UUID of the loaded blocks is replaced with a new one. A damaged string, such as one with a missing key or a value of the wrong type, fails the load and adds no block.
A block with a brush Mask target saves its matte source with it. The load returns only the given blocks, and appending or inserting a block attaches its source to the block's page.

```typescript
loadFromString(content: string): Promise<DesignBlockId[]>
```

**Parameters:**
- `content` - A string representing the given blocks.

**Returns:** A promise that resolves with a list of handles representing the found blocks or an error.

### loadFromArchiveURL()

Loads blocks from a remote archive URL.
The URL should be that of a file previously saved with `block.saveToArchive`.
The blocks are not attached by default and won't be visible until attached to a page or the scene.
The UUID of the loaded blocks is replaced with a new one.

```typescript
loadFromArchiveURL(url: string,
    options?: AbortOptions): Promise<DesignBlockId[]>
```

**Parameters:**
- `url` - The URL of the blocks archive file.
- `options` - An `abortSignal` that stops the load. The load then creates no block.

**Returns:** A promise that resolves with a list of handles representing the found blocks or an error.

### loadFromURL()

Loads blocks from a URL.
The URL should point to a blocks file within an unzipped archive directory previously saved with `block.saveToArchive`.
The blocks are not attached by default and won't be visible until attached to a page or the scene.
The UUID of the loaded blocks is replaced with a new one.

```typescript
loadFromURL(url: string, options?: AbortOptions): Promise<DesignBlockId[]>
```

**Parameters:**
- `url` - The URL to the blocks file
- `options` - An `abortSignal` that stops the load. The load then creates no block.

**Returns:** A promise that resolves with a list of block handles

### saveToString()

Saves the given blocks to a serialized string.
If a page with multiple children is given, the entire hierarchy is saved.
The resources of that whole hierarchy are checked against `allowedResourceSchemes`
and are passed to `onDisallowedResourceScheme`.
Performs an internal update to lay out pending changes before the save.
While a font loads, its text is laid out with another font. When the text's size follows its
content, blocks saved before the font arrives can differ from blocks saved after it. To compare
two saves, first await `engine.block.forceLoadResources(blocks)`.
The source set entries that the engine makes are `buffer://` resources that only this engine
holds. `onDisallowedResourceScheme` gets each of them, whatever `allowedResourceSchemes` holds.
The save leaves out each entry that the callback did not move to another address, and each
fill keeps them.
A page slice has no children, so the blocks that it owns on its page are saved as its
children. A page slice on a page among `blocks` makes the update run also while
`features/implicitUpdatesEnabled` is off.
A block among `blocks` is saved once, as a block of its own.
A block that a page slice owns is saved with its Percent position and size in design units.
The copy does not follow the size of its page.

```typescript
saveToString(blocks: DesignBlockId[],
    allowedResourceSchemes?: string[],
    onDisallowedResourceScheme?: (
      url: string,
      dataHash: string
    ) => Promise<string>,
    options?: AbortOptions): Promise<string>
```

**Parameters:**
- `blocks` - The blocks to save.
- `allowedResourceSchemes` - The resource schemes to allow in the saved string. Defaults to ['buffer', 'bundle', 'http', 'https']. Add 'data' to keep `data:` URIs.
- `onDisallowedResourceScheme` - An optional callback that is called for each resource URL that has a scheme absent from
`resourceSchemesAllowed`. The `url` parameter is the resource URL and the `dataHash` parameter is the hash of the
resource's data. The callback should return a new URL for the resource, which will be used in the serialized
scene. The callback is expected to return the original URL if no persistence is needed. If the callback throws,
rejects, or returns no string, the returned promise rejects and the blocks keep their URLs.
- `options` - An `abortSignal` that stops a save that waits for `onDisallowedResourceScheme`.
Later answers of the callback change nothing then.

**Returns:** A promise that resolves to a string representing the blocks or an error.

### saveToArchive()

Saves the given blocks and their assets to a zip archive.
The archive contains all assets that were accessible when this function was called.
Blocks in the archived scene reference assets relative to the location of the scene file.
Performs an internal update to lay out pending changes before the save.
While a font loads, its text is laid out with another font. When the text's size follows its
content, blocks archived before the font arrives can differ from blocks archived after it. To
compare two archives, first await `engine.block.forceLoadResources(blocks)`, then compare the
`blocks.blocks` files inside them. Each archive entry stores the time of the save.
A page slice has no children, so the blocks that it owns on its page are archived as its
children. A page slice on a page among `blocks` makes the update run also while
`features/implicitUpdatesEnabled` is off.
A block among `blocks` is archived once, as a block of its own.
A block that a page slice owns is saved with its Percent position and size in design units.
The copy does not follow the size of its page.

```typescript
saveToArchive(blocks: DesignBlockId[], options?: AbortOptions): Promise<Blob>
```

**Parameters:**
- `blocks` - The blocks to save.
- `options` - An `abortSignal` that stops the save.

**Returns:** A promise that resolves with a Blob on success or an error on failure.

### create()

Creates a new block of a given type.
```javascript
// Create a new text block
const text = engine.block.create('text');
const page = engine.scene.getCurrentPage();
engine.block.appendChild(page, text);
// Create a new image block
const image = engine.block.create('graphic');
engine.block.setShape(image, engine.block.createShape('rect'));
const imageFill = engine.block.createFill('image');
engine.block.setFill(image, imageFill);
engine.block.setString(imageFill, 'fill/image/imageFileURI', 'https://img.ly/static/ubq_samples/sample_1.jpg');
engine.block.appendChild(page, image);
// Create a new video block
const video = engine.block.create('graphic');
engine.block.setShape(video, engine.block.createShape('rect'));
const videoFill = engine.block.createFill('video');
engine.block.setString(videoFill, 'fill/video/fileURI', 'https://cdn.img.ly/assets/demo/v3/ly.img.video/videos/pexels-drone-footage-of-a-surfer-barrelling-a-wave-12715991.mp4');
engine.block.setFill(video, videoFill);
engine.block.appendChild(page, video);
```

```typescript
create(type: DesignBlockType): DesignBlockId
```

**Parameters:**
- `type` - The type of the block that shall be created.

**Returns:** The created block's handle.

### createFromSVG()

Creates editable graphic blocks from SVG markup, such as the SVG code that Adobe Illustrator copies.
Each shape of the SVG becomes a graphic block with a vector path shape, its fill color or gradient, and its
stroke. Each text in one color on a straight line becomes a text block in its font family. More than one block
goes into a group. Embedded images, filters, masks, patterns and other text have no block of their own.
Each such part becomes a graphic block with an image fill of only that part.
A text whose font has not loaded yet is placed with the metrics of the default font, so it can move slightly
when its font arrives.
The blocks are not attached to a parent. An SVG user unit is a pixel in a scene measured in pixels. In a scene
measured in millimeters or inches it is a point, as Adobe Illustrator writes it.
CSS `@keyframes` and SMIL animations become keyframes on the blocks. An animated group becomes a hidden block
with keyframed transforms, and the parts of the group follow it. The blocks get the duration of one cycle of the
animations. The import does not set looping: to repeat an infinite animation, the caller sets looping on the
page or the blocks. An animation that cannot become keyframes logs a warning, and its element imports static.
```javascript
const group = engine.block.createFromSVG('<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100"><circle cx="50" cy="50" r="40" fill="red"/></svg>');
engine.block.appendChild(page, group);
```

```typescript
createFromSVG(svg: string): DesignBlockId
```

**Parameters:**
- `svg` - The SVG markup.

**Returns:** The group, or the only block.

### convertSVGFillToBlocks()

Replaces a block whose image fill shows an SVG with editable blocks of that SVG, as `createFromSVG` makes them.
The call loads the file of the fill first, so it also works for a block that the canvas has not drawn yet.
The new block keeps the parent and the sort order of the block. It is scaled to fit the frame of the block in
the `Contain` fill mode, and to cover it in every other fill mode, centered, with the rotation and the flips of
the block. It takes the name, the opacity, the blend mode, the visibility, the scopes, the time range and the
in, loop and out animations of the block. The crop, the shape, the stroke, the effects, the blur and
the drop shadow of the block are not kept. The block is destroyed, and the change is one undo step.
Required scope: 'lifecycle/duplicate', 'lifecycle/destroy'
```javascript
const group = await engine.block.convertSVGFillToBlocks(sticker);
```

```typescript
convertSVGFillToBlocks(id: DesignBlockId,
    options?: AbortOptions): Promise<DesignBlockId>
```

**Parameters:**
- `id` - The block whose image fill shows an SVG.
- `options` - An `abortSignal` that ends the wait.

**Returns:** A Promise of the new group, or the only block.

### duplicate()

Duplicates a block and its children.
Copies the current duration, even if initialization is pending on the original. The duplicate does not resume initialization.
A scene cannot be duplicated, and the call throws for it.
The duplicate of a page slice takes a copy of the blocks that the page slice owns on its
page. The call runs an internal update for a page slice on a page or a linked text block,
also while `features/implicitUpdatesEnabled` is off.
A block that a page slice owns gets its Percent position and size in design units in the copy.
The copy does not follow the size of its page.
With API scope enforcement enabled, an attached page slice uses its spread's `spread/pageCount` permission.
Its own `lifecycle/duplicate` flag does not control this operation, also for a copy that is not attached to the
parent.

```typescript
duplicate(id: DesignBlockId, attachToParent?: boolean): DesignBlockId
```

**Parameters:**
- `id` - The block to duplicate.
- `attachToParent` - Whether the duplicated block should be attached to the original's parent. Defaults to true.

**Returns:** The handle of the duplicate.

### destroy()

Destroys a block and its children.
A page slice destroys the blocks that it owns on its page, without a check of their scopes,
as a page destroys its children. This holds for the last page slice too: its page becomes an empty page without
page slices, at the same size. To keep the content, move the page slice out with `movePageSliceOutOfPage` first.
Destroying a page slice runs an internal update.
A child of a component instance, its shape, or a part of its compound shape, cannot be destroyed
(`BLOCK.INSTANCE_STRUCTURE_LOCKED`).
Destroying the scene removes each custom shader program that no remaining block uses.
With API scope enforcement enabled, an attached page slice uses its spread's `spread/pageCount` permission.
Its own `lifecycle/destroy` flag does not control this operation.

```typescript
destroy(id: DesignBlockId): void
```

**Parameters:**
- `id` - The block to destroy.

### forceLoadResources()

Forces the loading of resources for a set of blocks and their children.
This is useful for preloading resources. If a resource failed to load previously, it will be reloaded.
A page slice also loads the resources of the blocks that it owns on its page. The call runs no update, so a block that no update has placed on the page slice yet is left out.
Pass an empty array to load resources for every block currently known to the engine.

```typescript
forceLoadResources(ids: DesignBlockId[],
    options?: AbortOptions): Promise<void>
```

**Parameters:**
- `ids` - The blocks whose resources should be loaded. Pass an empty array to load resources for every
  block currently known to the engine.
- `options` - An `abortSignal` that ends the wait, and stops each load that no block uses and no
  other call waits for.

**Returns:** A Promise that resolves once every resource has finished loading. It rejects when a
resource fails to load, or when the file of an image fill cannot be decoded. Of a source set, the
load checks the smallest raster entry or the largest SVG entry. It does not check a CMYK JPEG that
has no color profile of its own. The state of each block then reports the result. An image that a
registered image codec decodes has loaded once the codec read its header, so its block is then
ready or in error, never pending.

### awaitDrawn()

Waits until the canvas has drawn a block with all of its content.
The wait ends with the first frame after this call that the canvas draws on the screen, while that frame draws
the block and no block of its hierarchy that it draws is pending, such as an image, a font or a video frame
that still loads. The call asks for a frame, so a scene that is already drawn and idle resolves after the next
draw. An `update()` without a draw, an export or a thumbnail does not end the wait. An engine that no canvas
draws never resolves, so end the wait with the `abortSignal` then. An open wait keeps the engine updating.
A block that the viewport culls is not drawn, so the wait resolves `false` and does not wait for the block to
scroll into view. A block with an error state is not pending, so the wait resolves `true`. A block that
`setState` holds as pending keeps the wait open until that state ends, or until an abort.

```typescript
awaitDrawn(id: DesignBlockId, options?: AbortOptions): Promise<boolean>
```

**Parameters:**
- `id` - The block to wait for, such as a page.
- `options` - An `abortSignal` that ends the wait.

**Returns:** A Promise that resolves `true` when the frame draws the block, and `false` when it does not: the
  viewport culls it, it or a parent is hidden, it is not part of the scene that the engine draws, or it is
  destroyed during the wait. It rejects when the block is invalid, or when the signal aborts.

## Block Fills

Create, configure, and manage block fills, including solid colors, gradients, and images.

### createFill()

Creates a new fill block.
```javascript
const solidColoFill = engine.block.createFill('color');
// Longhand fill types are also supported
const imageFill = engine.block.createFill('//ly.img.ubq/fill/image');
```

```typescript
createFill(type: FillType): DesignBlockId
```

**Parameters:**
- `type` - The type of the fill object that shall be created.

**Returns:** The created fill's handle.

### supportsContentFillMode()

Checks if a block supports content fill modes.

```typescript
supportsContentFillMode(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block has a content fill mode.

### setContentFillMode()

Sets the content fill mode of a block.
```javascript
engine.block.setContentFillMode(image, 'Cover');
```

```typescript
setContentFillMode(id: DesignBlockId, mode: ContentFillMode): void
```

**Parameters:**
- `id` - The block to update.
- `mode` - The content fill mode: 'Crop', 'Cover' or 'Contain'.

### getContentFillMode()

Gets the content fill mode of a block.
```javascript
engine.block.getContentFillMode(image);
```

```typescript
getContentFillMode(id: DesignBlockId): ContentFillMode
```

**Parameters:**
- `id` - The block to query.

**Returns:** The current mode: 'Crop', 'Cover' or 'Contain'.

### setContentFillHorizontalAlignment()

Sets the horizontal alignment of the content fill within a block.
Only affects 'Contain' and 'Cover' fill modes; has no visible effect in 'Crop' mode,
where the user positions the content explicitly.
```javascript
engine.block.setContentFillHorizontalAlignment(image, 'Left');
```

```typescript
setContentFillHorizontalAlignment(id: DesignBlockId,
    alignment: HorizontalContentFillAlignment): void
```

**Parameters:**
- `id` - The block to update.
- `alignment` - The horizontal alignment: 'Left', 'Center' or 'Right'.

### getContentFillHorizontalAlignment()

Gets the horizontal alignment of the content fill within a block.
```javascript
engine.block.getContentFillHorizontalAlignment(image);
```

```typescript
getContentFillHorizontalAlignment(id: DesignBlockId): HorizontalContentFillAlignment
```

**Parameters:**
- `id` - The block to query.

**Returns:** The current alignment: 'Left', 'Center' or 'Right'.

### setContentFillVerticalAlignment()

Sets the vertical alignment of the content fill within a block.
Only affects 'Contain' and 'Cover' fill modes; has no visible effect in 'Crop' mode,
where the user positions the content explicitly.
```javascript
engine.block.setContentFillVerticalAlignment(image, 'Top');
```

```typescript
setContentFillVerticalAlignment(id: DesignBlockId,
    alignment: VerticalContentFillAlignment): void
```

**Parameters:**
- `id` - The block to update.
- `alignment` - The vertical alignment: 'Top', 'Center' or 'Bottom'.

### getContentFillVerticalAlignment()

Gets the vertical alignment of the content fill within a block.
```javascript
engine.block.getContentFillVerticalAlignment(image);
```

```typescript
getContentFillVerticalAlignment(id: DesignBlockId): VerticalContentFillAlignment
```

**Parameters:**
- `id` - The block to query.

**Returns:** The current alignment: 'Top', 'Center' or 'Bottom'.

### setGradientColorStops()

Sets the color stops for a gradient property.
```javascript
engine.block.setGradientColorStops(gradientFill, 'fill/gradient/colors', [
  { color: { r: 1.0, g: 0.8, b: 0.2, a: 1.0 }, stop: 0 },
  { color: { r: 0.3, g: 0.4, b: 0.7, a: 1.0 }, stop: 1 }
]);
```

```typescript
setGradientColorStops(id: DesignBlockId,
    property: string,
    colors: GradientColorStop[]): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set, e.g. 'fill/gradient/colors'.
- `colors` - An array of gradient color stops.

### getGradientColorStops()

Gets the color stops from a gradient property.
```
engine.block.getGradientColorStops(gradientFill, 'fill/gradient/colors');
```

```typescript
getGradientColorStops(id: DesignBlockId,
    property: string): GradientColorStop[]
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The gradient colors.

### getSourceSet()

Gets the source set from a block property.
```javascript
const sourceSet = engine.block.getSourceSet(imageFill, 'fill/image/sourceSet');
```

```typescript
getSourceSet(id: DesignBlockId, property: SourceSetPropertyName): Source[]
```

**Parameters:**
- `id` - The block that should be queried.
- `property` - The name of the property to query, e.g. 'fill/image/sourceSet'.

**Returns:** The block's source set.

### setSourceSet()

Sets the source set for a block property.
The crop and content fill mode of the associated block will be reset to default values.
```javascript
engine.block.setSourceSet(imageFill, 'fill/image/sourceSet', [{
  uri: 'https://example.com/sample.jpg',
  width: 800,
  height: 600
}]);
```

```typescript
setSourceSet(id: DesignBlockId,
    property: SourceSetPropertyName,
    sourceSet: Source[]): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `sourceSet` - The block's new source set.

### addImageFileURIToSourceSet()

Adds an image file URI to a source set property.
If an image with the same width already exists in the source set, it will be replaced.
```javascript
await engine.block.addImageFileURIToSourceSet(imageFill, 'fill/image/sourceSet', 'https://example.com/sample.jpg');
```

```typescript
addImageFileURIToSourceSet(id: DesignBlockId,
    property: SourceSetPropertyName,
    uri: string,
    options?: AbortOptions): Promise<void>
```

**Parameters:**
- `id` - The block to update.
- `property` - The name of the property to modify.
- `uri` - The source to add to the source set.
- `options` - An `abortSignal` that stops the download of the image. The source set stays
unchanged then.

**Returns:** A promise that resolves when the operation is complete.

### addVideoFileURIToSourceSet()

Adds a video file URI to a source set property.
If a video with the same width already exists in the source set, it will be replaced.
```javascript
await engine.block.addVideoFileURIToSourceSet(videoFill, 'fill/video/sourceSet', 'https://example.com/sample.mp4');
```

```typescript
addVideoFileURIToSourceSet(id: DesignBlockId,
    property: SourceSetPropertyName,
    uri: string,
    options?: AbortOptions): Promise<void>
```

**Parameters:**
- `id` - The block to update.
- `property` - The name of the property to modify.
- `uri` - The source to add to the source set.
- `options` - An `abortSignal` that stops the download of the video. The source set stays
unchanged then.

**Returns:** A promise that resolves when the operation is complete.

### supportsFill()

Checks if a block supports a fill.

```typescript
supportsFill(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block supports a fill.

### isFillEnabled()

Checks if the fill of a block is enabled.
On a later linked block, the call reads the fill of the first linked block.
The flag does not depend on an attached fill block. It defaults to true, so a fresh graphic
reports its fill as enabled while `getFill` returns `null`.
```javascript
engine.block.isFillEnabled(block);
```

```typescript
isFillEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose fill state should be queried.

**Returns:** The fill state.

### setFillEnabled()

Enables or disables the fill of a block.
On a later linked block, the call changes the fill of the first linked block. It needs the scope on both blocks.
```javascript
engine.block.setFillEnabled(block, false);
```

```typescript
setFillEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose fill should be enabled or disabled.
- `enabled` - If true, the fill will be enabled.

### getFillOverprint()

Queries whether the fill of a block is marked as overprint for PDF export.
```javascript
const overprint = engine.block.getFillOverprint(block);
```

```typescript
getFillOverprint(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose fill overprint flag should be queried.

**Returns:** The fill overprint flag.

### setFillOverprint()

Marks the fill of a block as overprint for PDF export.
The PDF writer honors the flag for a spot color fill and for an opaque image fill.
The image must draw without opacity, blend mode, effects, blur or a drop shadow.
Any other fill ignores it.
On-screen rendering ignores the flag.
```javascript
engine.block.setFillOverprint(block, true);
```

```typescript
setFillOverprint(id: DesignBlockId, overprint: boolean): void
```

**Parameters:**
- `id` - The block whose fill overprint flag should be set.
- `overprint` - If true, the fill is marked as overprint in exported PDFs.

### getFill()

Gets the fill block attached to a given block.
On a later linked block, the call reads the fill of the first linked block.
For example, a graphic has no fill right after `create('graphic')`, although `isFillEnabled`
returns true.
```javascript
const fill = engine.block.getFill(block);
if (fill !== null) {
  const fillType = engine.block.getType(fill);
}
```

```typescript
getFill(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block whose fill block should be returned.

**Returns:** The block that currently defines the given block's fill, or `null` if unset.

### setFill()

Sets the fill block for a given block.
On a later linked block, the call changes the fill of the first linked block.
It needs `fill/change` on both blocks, and `fill/changeType` on the first block.
The previous fill block is not destroyed automatically.
On a page slice, the call also enables the fill, because a new page slice has its fill disabled.

```typescript
setFill(id: DesignBlockId, fill: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose fill should be changed.
- `fill` - The new fill block.

### setFillSolidColor()

Sets the solid fill color of a block.
On a later linked block, the call changes the fill of the first linked block. It needs the scope on both blocks.

```typescript
setFillSolidColor(id: DesignBlockId,
    r: number,
    g: number,
    b: number,
    a?: number): void
```

**Parameters:**
- `id` - The block whose fill color should be set.
- `r` - The red color component in the range of 0 to 1.
- `g` - The green color component in the range of 0 to 1.
- `b` - The blue color component in the range of 0 to 1.
- `a` - The alpha color component in the range of 0 to 1. Defaults to 1.

### getFillSolidColor()

Gets the solid fill color of a block as RGBA values.
On a later linked block, the call reads the fill of the first linked block.

```typescript
getFillSolidColor(id: DesignBlockId): RGBA
```

**Parameters:**
- `id` - The block whose fill color should be queried.

**Returns:** The fill color.

### unstable_setImportedImageDefinition()

Attaches the color definition found beside the fill's current JPEG bytes.
The engine then decodes the JPEG samples in the given color space, instead of reading the
JPEG's own metadata. Finish writing an image buffer before calling this method.
The definition describes the image bytes it was read from, so it applies only while the image
still holds them. A write that changes the bytes switches it off, and writing the same bytes
back switches it on again. `unstable_getImportedImageDefinition` throws while it is off.
Raw image-buffer writes do not change recorded definitions or create undoable image bytes.
Remote content must stay unchanged while the definition is attached.
The engine owns mask bytes and reuses identical content. Change a mask only through this method.
A write to a mask buffer makes the mask fail its hash check, so it no longer decodes.
An undo step retains its recorded metadata and mask bytes.
Masks are dependent image assets. Scene and block strings store their URLs and metadata, not their bytes.
Use `onDisallowedResourceScheme` to persist mask bytes and return durable URLs, or save an archive that includes them.
Allowing the buffer scheme does not persist bytes; the destination engine must restore those buffers separately.
Missing or mismatched masks fail to decode.
The engine owns the bytes of an ICC profile and reuses identical content. It frees the profile buffer when no
image, undo step or export uses it. Scene and block strings store the profile URL, not its bytes, so persist the
bytes as for a mask. A write to a profile buffer makes the profile fail its hash check. An image whose profile
buffer the engine freed draws with the default profile of the color space that its JPEG declares, and logs a
warning. When the image bytes are in a buffer, a load gives the image that color space. An image at another URL
keeps its definition. So restore the buffers of a scene string before you load it.

```typescript
unstable_setImportedImageDefinition(id: DesignBlockId,
    definition: ImportedImageDefinitionInput): void
```

**Parameters:**
- `id` - The image fill.
- `definition` - The color definition of the fill's current image.

### getImageFillColorProfile()

Reads the ICC profile of the fill's image.
The profile of an imported image definition comes first. A definition without a profile returns
`null`, because it replaces the profile that the file embeds. Otherwise the profile is the one
that the original JPEG, PNG or WebP file embeds. A fill with a source set reads its largest source.
The image must be loaded. This method starts no download, so await
`engine.block.forceLoadResources()` first.
A PNG, JPEG or WebP export reads the Output/RGB slot, and a Gray PNG or JPEG export the
Output/Gray slot. A CMYK JPEG export reads the Output/CMYK slot. An export fails with
`COLOR.OUTPUT_PROFILE_NOT_CONVERTIBLE` for a profile that cannot be an export target, such as
that of some scanners. A scene that loads without the bytes of an imported profile can drop it,
and this method then returns `null`.
```javascript
const profile = engine.block.getImageFillColorProfile(fill);
if (profile?.space === 'RGB') {
  engine.scene.setDocumentColorProfileFromData(
    { role: 'Output', space: 'RGB' },
    profile.data
  );
}
```

```typescript
getImageFillColorProfile(id: DesignBlockId): ImageColorProfile | null
```

**Parameters:**
- `id` - The image fill.

**Returns:** The profile, or `null` when the image has no RGB, CMYK or Gray profile of its own or its
profile is malformed.

### unstable_getImportedImageDefinition()

Reads the color definition of the fill's current image.

```typescript
unstable_getImportedImageDefinition(id: DesignBlockId): ImportedImageDefinitionInfo
```

**Parameters:**
- `id` - The image fill.

**Returns:** The definition of the current image bytes.

## Block Audio

### getAudioTrackCountFromVideo()

Gets the number of available audio tracks in a video fill block.
```javascript
const trackCount = engine.block.getAudioTrackCountFromVideo(videoBlock);
console.log(`Video has ${trackCount} audio tracks`);
```

```typescript
getAudioTrackCountFromVideo(videoFillBlock: DesignBlockId): number
```

**Parameters:**
- `videoFillBlock` - The video fill block to examine.

**Returns:** The number of audio tracks.

### createAudioFromVideo()

Creates a new audio block by extracting a specific audio track from a video fill block.
```javascript
// Extract the first audio track (usually the main mix) with trim settings
const audioBlock = engine.block.createAudioFromVideo(videoFillBlock, 0);
// Extract full audio track without trim settings
const audioBlock = engine.block.createAudioFromVideo(videoFillBlock, 0, { keepTrimSettings: false });
// Extract a specific track, keep trim settings, and mute the original video
const dialogueTrack = engine.block.createAudioFromVideo(videoFillBlock, 1, { keepTrimSettings: true, muteOriginalVideo: true });
```
Note: The audio block can still load after this call returns. When the video file is not completely in memory,
for example an uploaded or a remote video, the audio comes from the file in the background. Until it is
complete, `unstable_isAVResourceLoaded` returns false, `forceLoadAVResource` waits for it, and the block is
pending once it is in the scene.

```typescript
createAudioFromVideo(videoFillBlock: DesignBlockId,
    trackIndex: number,
    options?: AudioFromVideoOptions): DesignBlockId
```

**Parameters:**
- `videoFillBlock` - The video fill block to extract audio from.
- `trackIndex` - The index of the audio track to extract (0-based).
- `options` - Options for the audio extraction operation.

**Returns:** The handle of the newly created audio block with extracted audio from the specified track.

### createAudiosFromVideo()

Creates multiple audio blocks by extracting all audio tracks from a video fill block.
```javascript
// Extract all audio tracks from a video with trim settings
const audioBlocks = engine.block.createAudiosFromVideo(videoFillBlock);
console.log(`Created ${audioBlocks.length} audio blocks`);
// Extract all tracks without trim settings (full audio)
const audioBlocks = engine.block.createAudiosFromVideo(videoFillBlock, { keepTrimSettings: false });
// Extract all tracks with trim settings and mute the original video
const audioBlocks = engine.block.createAudiosFromVideo(videoFillBlock, { keepTrimSettings: true, muteOriginalVideo: true });
```
Note: The audio blocks can still load after this call returns, as with `createAudioFromVideo`.

```typescript
createAudiosFromVideo(videoFillBlock: DesignBlockId,
    options?: AudioFromVideoOptions): DesignBlockId[]
```

**Parameters:**
- `videoFillBlock` - The video fill block to extract audio from.
- `options` - Options for the audio extraction operation.

**Returns:** An array of handles for the newly created audio blocks, one per track.

### separateAudio()

Moves the audio of a video clip into new audio blocks and mutes the clip.
Each audio block plays the part of its track that the clip plays, at the same time on the page. It copies the
trim, playback speed, reversed playback, looping, volume and audio fades of the video. A group that hides the
start or the end of the clip hides it in the audio too. The audio blocks go into `options.parent` at
`options.index`. The call adds no undo step.
```javascript
// Separate every audio track of the clip into the page of the clip
const audioBlocks = engine.block.separateAudio(videoBlock);
// Separate the first track into a track block, at the start, with a name
const [audioBlock] = engine.block.separateAudio(videoBlock, { trackIndex: 0, parent: track, index: 0, name: 'Audio' });
```
Note: The audio blocks can still load after this call returns, as with `createAudioFromVideo`.

```typescript
separateAudio(block: DesignBlockId,
    options?: SeparateAudioOptions): DesignBlockId[]
```

**Parameters:**
- `block` - The clip with a video fill.
- `options` - Which track to separate, where the audio blocks go and their name.

**Returns:** The new audio blocks in track order.

### getAudioInfoFromVideo()

Gets information about all audio tracks from a video fill block.
```javascript
// Get information about all audio tracks
const trackInfos = engine.block.getAudioInfoFromVideo(videoFillBlock);
console.log(`Video has ${trackInfos.length} audio tracks`);
// Display track information
trackInfos.forEach((track, index) => {
  console.log(`Track ${index}: ${track.channels} channels, ${track.sampleRate}Hz, ${track.language}`);
});
// Use track info to create audio blocks selectively
const englishTracks = trackInfos.filter(track => track.language === 'eng');
const audioBlocks = englishTracks.map(track =>
  engine.block.createAudioFromVideo(videoFillBlock, track.trackIndex)
);
```

```typescript
getAudioInfoFromVideo(videoFillBlock: DesignBlockId): AudioTrackInfo[]
```

**Parameters:**
- `videoFillBlock` - The video fill block to analyze for audio track information.

**Returns:** An array containing information about each audio track.

## Block Video

Manage time-based media like video and audio, including playback, timing, and controls.

### createCaptionsFromURI()

Creates new caption blocks from an SRT or VTT file URI.

```typescript
createCaptionsFromURI(uri: string,
    options?: AbortOptions): Promise<DesignBlockId[]>
```

**Parameters:**
- `uri` - The URI for the captions file to load. Supported file formats are: SRT and VTT.
- `options` - An `abortSignal` that stops the download of the file. No caption block is
created then.

**Returns:** A promise that resolves with a list of the created caption blocks.

### supportsDuration()

Checks if a block supports a duration property.
False for a page slice, which always lasts as long as its page.
False for a frame, a page inside another block. It shows as long as its parent, and its keyframes run over the
duration of its page. A frame of a saved scene keeps the duration it was saved with.

```typescript
supportsDuration(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true if the block supports a duration property.

### setDuration()

Sets the playback duration of a block.
The duration defines how long the block is active in the scene during playback.
Note: A clip on a track without automatic offsets keeps its transitions. The next clip of each transition moves,
with the clips that transitions join after it, until the overlap equals the transition duration again. The
overlap is at most `transition/maxDurationRatio` of either clip, half by default. With `transition/overlap`
disabled, or with a group clip on either side, the clips meet at the cut.

```typescript
setDuration(id: DesignBlockId, duration: number): void
```

**Parameters:**
- `id` - The block whose duration should be changed.
- `duration` - The new duration in seconds. Infinity is allowed; NaN or a negative value is an error.

### getDuration()

Gets the playback duration of a block. For a scene, the length of its video: the durations of its pages
without the pages hidden with `setVisible(false)`, less the overlap of each page transition.

```typescript
getDuration(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose duration should be returned.

**Returns:** The block's duration in seconds.

### setPageDurationSource()

Sets a block as the page's duration source.
This causes the page's total duration to be automatically determined by this block.

```typescript
setPageDurationSource(page: DesignBlockId, id: DesignBlockId): void
```

**Parameters:**
- `page` - The page block for which it should be enabled.
- `id` - The block that should become the duration source.

### isPageDurationSource()

Checks if a block is the duration source for its page.

```typescript
isPageDurationSource(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose duration source property should be queried.

**Returns:** true if the block is a duration source for a page.

### supportsPageDurationSource()

Checks if a block can be set as the page's duration source.

```typescript
supportsPageDurationSource(page: DesignBlockId, id: DesignBlockId): boolean
```

**Parameters:**
- `page` - The page to check against.
- `id` - The block to query.

**Returns:** true, if the block can be marked as the page's duration source.

### removePageDurationSource()

Removes a block as the page's duration source.
If a scene or page is given, it is deactivated for all blocks within it.

```typescript
removePageDurationSource(id: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose duration source property should be removed.

### supportsTimeOffset()

Checks if a block supports a time offset.

```typescript
supportsTimeOffset(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block supports a time offset.

### setTimeOffset()

Sets the time offset of a block relative to its parent.
The time offset controls when the block first becomes active in the timeline.

```typescript
setTimeOffset(id: DesignBlockId, offset: number): void
```

**Parameters:**
- `id` - The block whose time offset should be changed.
- `offset` - The new time offset in seconds.

### getTimeOffset()

Gets the time offset of a block relative to its parent.

```typescript
getTimeOffset(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose time offset should be queried.

**Returns:** The time offset of the block in seconds.

### getPlayedTimeOffset()

Gets the time on the page at which a block starts to play.
A time offset is relative to the parent. This adds the offsets of the tracks and groups around the block, and takes
away the content start of each group. It counts a negative offset as 0, as playback does. A block that its groups
cut off entirely plays nothing. Its time then lies at the start or the end of the time its groups play.
Runs an internal update that lays out pending changes.
```javascript
const start = engine.block.getPlayedTimeOffset(clip);
const end = start + engine.block.getPlayedDuration(clip);
```

```typescript
getPlayedTimeOffset(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The page time in seconds.

### getPlayedDuration()

Gets how long a block plays on its page.
The duration of the block, cut to the time in which each track and group around it plays, as playback does. It
is 0 for a block that its groups cut off entirely. Runs an internal update that lays out pending changes.

```typescript
getPlayedDuration(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The duration in seconds.

### supportsTrim()

Checks if a block supports trim properties.

```typescript
supportsTrim(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block supports trim properties.

### setTrimOffset()

Sets the trim offset of a block's media content.
This sets the time within the media clip where playback should begin.

```typescript
setTrimOffset(id: DesignBlockId, offset: number): void
```

**Parameters:**
- `id` - The block whose trim should be updated.
- `offset` - The new trim offset, in timeline seconds. At speed 2, an offset of 1 skips 2 seconds of the source.

### getTrimOffset()

Gets the trim offset of a block's media content.

```typescript
getTrimOffset(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose trim offset should be queried.

**Returns:** the trim offset in seconds.

### setTrimLength()

Sets the trim length of a block's media content.
This is the duration of the media clip that should be used for playback.
Note: A clip whose duration this changes keeps its transitions, as with `setDuration`.

```typescript
setTrimLength(id: DesignBlockId, length: number): void
```

**Parameters:**
- `id` - The object whose trim length should be updated.
- `length` - The new trim length in seconds.

### getTrimLength()

Gets the trim length of a block's media content.

```typescript
getTrimLength(id: DesignBlockId): number
```

**Parameters:**
- `id` - The object whose trim length should be queried.

**Returns:** The trim length of the object in seconds.

### splitCaption()

Splits the text of a caption at a text index into two captions.
The caption keeps the text before the index. A duplicate after it in its parent gets the text from the index on,
and the rest of the time. Each word keeps its time on the timeline. The call adds one undo step. Unlike `split`,
which cuts the time and gives both halves the whole text, this call cuts the text.
Styles set on a range of the text, such as a color, stay on their words.
The first part ends where the first timed word at or after the index starts, at least `minimumDuration` away from
both ends. Without such a word, the duration divides in proportion to the characters of each part.
```javascript
const second = engine.block.splitCaption(caption, 12);
```

```typescript
splitCaption(id: DesignBlockId,
    textIndex: number,
    options?: SplitCaptionOptions): DesignBlockId
```

**Parameters:**
- `id` - The caption to split.
- `textIndex` - The UTF-16 index of the first character of the second part, like the other text range calls.
- `options` - The shortest part the split may give.

**Returns:** The second part.

### splitCaptionAtTime()

Splits a caption at a time into two captions, and cuts its text before a word.
The caption ends at `atTime`. A duplicate after it in its parent starts there and gets the text from the cut on.
Each word keeps its time on the timeline. The call adds one undo step. Unlike `split`, which gives both halves the
whole text, this call also cuts the text.
Styles set on a range of the text, such as a color, stay on their words.
With word times, the text is cut before the first word that starts at `atTime` or later, else before the last
word. The first word always stays in the first part. Without word times, the text is cut at the word gap nearest
to the place that is in proportion to `atTime`.
```javascript
const second = engine.block.splitCaptionAtTime(caption, 1.5);
```

```typescript
splitCaptionAtTime(id: DesignBlockId,
    atTime: number,
    options?: SplitCaptionOptions): DesignBlockId
```

**Parameters:**
- `id` - The caption to split.
- `atTime` - The time in seconds from the start of the caption, like `split`.
- `options` - The shortest part the split may give.

**Returns:** The second part.

### mergeCaptionWithPrevious()

Merges a caption with the caption before it in its parent.
The merged text is the previous text, one space when both texts are not empty, and the text of the caption. The
merged caption starts where the previous one starts and lasts until the later of the two ends. Each word keeps its
time on the timeline. The other caption is destroyed. The call adds one undo step.
Styles set on a range of the text, such as a color, stay on their words.
```javascript
const { caption: merged, textIndex } = engine.block.mergeCaptionWithPrevious(caption);
```

```typescript
mergeCaptionWithPrevious(id: DesignBlockId,
    options?: MergeCaptionOptions): CaptionMerge
```

**Parameters:**
- `id` - The caption to merge into the one before it.
- `options` - Which of the two captions stays.

**Returns:** The caption that stays, and the UTF-16 index where the text of the merged caption starts in it.

### exportCaptions()

Writes the captions of a caption track as a SubRip (SRT) or WebVTT file.
Each cue starts and ends where its caption plays on the page, so the file fits a video export of the page. A
hidden or empty caption, and the part of a caption after the end of the page, are left out.
A hidden caption track still exports its cues. WebVTT keeps the word
timings of each caption as inline timestamps. One caption track holds the captions of one language: read
`caption/languageTag` to name the file. To keep the captions out of the video, call
`setIncludedInExport(track, false)` before the video export.
```javascript
const srt = engine.block.exportCaptions(captionTrack, 'text/srt');
const blob = new Blob([srt], { type: 'text/srt' });
```

```typescript
exportCaptions(id: DesignBlockId, mimeType?: CaptionMimeType): string
```

**Parameters:**
- `id` - The caption track, or a caption on it.
- `mimeType` - The file format. Defaults to `'text/srt'`.

**Returns:** The file in UTF-8.

### setCaptionStart()

Moves the start of a caption and keeps its end, as a trim of the start does.
Each word keeps its time on the timeline, so a later start gives the words earlier times. A word before the new
start keeps a negative time. The call adds one undo step. Unlike `setTimeOffset`, which moves the whole caption
with its end and its words, this call keeps the end.
```javascript
engine.block.setCaptionStart(caption, 2.5);
```

```typescript
setCaptionStart(id: DesignBlockId, timeOffset: number): void
```

**Parameters:**
- `id` - The caption to trim.
- `timeOffset` - The new start in seconds on the timeline, before the end of the caption.

### setPlaying()

Sets whether a block should play its content during active playback.
Note that playing a page switches the editor to the Playback edit mode. From 0.2 s after the start, a change to the position, size, rotation, fill or text of a content block ends that mode. So does a change to the opacity, adjustments, shape or volume of any block, the page included. The editor returns to the Transform edit mode, which stops the playback. While a page plays, only a change on that page counts. A change to a block on another page, or to a block that is not in the scene, keeps the playback running.

```typescript
setPlaying(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block that should be updated.
- `enabled` - Whether the block should be playing its contents.

### isPlaying()

Checks if a block is playing its content.

```typescript
isPlaying(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** whether the block is playing during playback.

### supportsPlaybackTime()

Checks if a block supports a playback time property.

```typescript
supportsPlaybackTime(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** whether the block supports a playback time property.

### setPlaybackTime()

Sets the current playback time of a block's content.

```typescript
setPlaybackTime(id: DesignBlockId, time: number): void
```

**Parameters:**
- `id` - The block whose playback time should be updated.
- `time` - The new playback time of the block in seconds.

### getPlaybackTime()

Gets the current playback time of a block's content.
During an export, this returns the time of the playhead and not the time of the exported frame.

```typescript
getPlaybackTime(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The playback time of the block in seconds.

### setSoloPlaybackEnabled()

Enables or disables solo playback for a block.
When enabled, only this block's content will play while the rest of the scene remains paused.
```javascript
engine.block.setSoloPlaybackEnabled(videoFill, true);
```

```typescript
setSoloPlaybackEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block or fill to update.
- `enabled` - Whether solo playback should be enabled.

### isSoloPlaybackEnabled()

Checks if solo playback is enabled for a block.
```javascript
engine.block.isSoloPlaybackEnabled(videoFill);
```

```typescript
isSoloPlaybackEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block or fill to query.

**Returns:** Whether solo playback is enabled for this block.

### supportsPlaybackControl()

Checks if a block supports playback controls.

```typescript
supportsPlaybackControl(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** Whether the block supports playback control.

### setLooping()

Sets whether a block's media content should loop.

```typescript
setLooping(id: DesignBlockId, looping: boolean): void
```

**Parameters:**
- `id` - The block or video fill to update.
- `looping` - Whether the block should loop to the beginning or stop.

### isLooping()

Checks if a block's media content is set to loop.

```typescript
isLooping(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** Whether the block is looping.

### setMuted()

Sets whether the audio of a block is muted.

```typescript
setMuted(id: DesignBlockId, muted: boolean): void
```

**Parameters:**
- `id` - The block or video fill to update.
- `muted` - Whether the audio should be muted.

### isForceMuted()

Checks if a block's audio is muted due to engine rules.

```typescript
isForceMuted(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** Whether the block is force muted.

### isMuted()

Checks if a block's audio is muted.

```typescript
isMuted(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** Whether the block is muted.

### setVolume()

Sets the audio volume of a block.

```typescript
setVolume(id: DesignBlockId, volume: number): void
```

**Parameters:**
- `id` - The block or video fill to update.
- `volume` - The desired volume, ranging from 0.0 to 1.0.

### getVolume()

Gets the audio volume of a block.

```typescript
getVolume(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The volume, ranging from 0.0 to 1.0.

### setAudioFadeIn()

Sets an audio fade-in for a block. The audio ramps up from silence to the
block's volume over the given duration at the start of the block.

```typescript
setAudioFadeIn(id: DesignBlockId,
    duration: number,
    easing?: AnimationEasing): void
```

**Parameters:**
- `id` - The audio block or video fill to update.
- `duration` - The fade-in duration in seconds. A value of 0 disables the fade-in and negative values are clamped to 0. Positive infinity is an error.
- `easing` - The easing curve of the fade. Defaults to 'Linear'.

### setAudioFadeOut()

Sets an audio fade-out for a block. The audio ramps down from the block's
volume to silence over the given duration at the end of the block.

```typescript
setAudioFadeOut(id: DesignBlockId,
    duration: number,
    easing?: AnimationEasing): void
```

**Parameters:**
- `id` - The audio block or video fill to update.
- `duration` - The fade-out duration in seconds. A value of 0 disables the fade-out and negative values are clamped to 0. Positive infinity is an error.
- `easing` - The easing curve of the fade. Defaults to 'Linear'.

### setPlaybackSpeed()

Sets the playback speed multiplier of a block that supports playback control.
Note: This also adjusts the trim and duration of the block.
Video fills running faster than 10.0x are force muted until reduced to 10.0x or below.
An audio block that `createAudioFromVideo` extracts from a video faster than 10.0x keeps that speed and is force
muted too. This method still rejects a speed above 10.0x for it.
On a group, the speed changes no duration and acts only when `group/composition` is true:
the children then run that many times faster.
A clip whose duration this changes keeps its transitions, as with `setDuration`.
Keyframes on `playback/speed` replace this speed while they exist, and the duration then stays as set.

```typescript
setPlaybackSpeed(id: DesignBlockId, speed: number): void
```

**Parameters:**
- `id` - The block, video fill or group to update.
- `speed` - The desired playback speed multiplier. Valid range is [0.25, 10.0] for audio blocks and
[0.25, infinity) for video fills and groups.

### getPlaybackSpeed()

Gets the playback speed multiplier of a block that supports playback control.

```typescript
getPlaybackSpeed(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The playback speed multiplier.

### forceLoadAVResource()

Forces the loading of a block's audio/video resource.
If the resource failed to load previously, it will be reloaded.
A `buffer://` source loads like a file. The call finishes once the engine can read the video, audio or
Lottie in the buffer, with the images that a Lottie references. It fails when the buffer holds no file that it
can read. A missing or empty buffer, or raw audio samples on an audio block, finish at once.

```typescript
forceLoadAVResource(id: DesignBlockId, options?: AbortOptions): Promise<void>
```

**Parameters:**
- `id` - The video fill or audio block whose resource should be loaded.
- `options` - An `abortSignal` that ends the wait. It stops the download, unless a block or another
  call needs the file. The engine reads every video fill at each update, so the download of a video fill
  goes on.

**Returns:** A Promise that resolves once the resource has finished loading.

### unstable_isAVResourceLoaded()

Checks if a block's audio/video resource is loaded.
A `buffer://` source counts as loaded once the engine has read its file, with the images that a Lottie
references. A missing or empty buffer, or raw audio samples on an audio block, count as loaded.

```typescript
unstable_isAVResourceLoaded(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The video fill or audio block.

**Returns:** The loading state of the resource.

### getAVResourceTotalDuration()

Gets the total duration of a block's audio/video resource.

```typescript
getAVResourceTotalDuration(id: DesignBlockId): number
```

**Parameters:**
- `id` - The video fill or audio block.

**Returns:** The video or audio file duration in seconds.

### getVideoWidth()

Gets the width of a block's video resource.

```typescript
getVideoWidth(id: DesignBlockId): number
```

**Parameters:**
- `id` - The video fill block.

**Returns:** The video width in pixels, or 0 for a file without a video track.

### getVideoHeight()

Gets the height of a block's video resource.

```typescript
getVideoHeight(id: DesignBlockId): number
```

**Parameters:**
- `id` - The video fill block.

**Returns:** The video height in pixels, or 0 for a file without a video track.

### generateVideoThumbnailSequence()

Generate a sequence of thumbnails for the given video fill or design block.
Note: Only one request per design block runs at a time. A second request for the same block
waits for the first to finish instead of failing.
Note: Thumbnails decode no video while a video export runs or the app is paused.
Requests for video fills decode at most two video files at a time, and other files wait in
the order of their requests. Requests for one file share its decoder and its decoded frames.
Block thumbnails decode first. Frames can arrive in any order.
Note: In a browser, a request for a video fill fails with `CODEC.VIDEO_DECODER_REFUSED` when
the browser gives no video decoder for 5 seconds. Request the frames again later.
Note: A cancel stops the frames that have not arrived yet.
Note: A frame arrives at the end of an engine update. An engine call inside `onFrame` sees the
scene without the state that the thumbnail renders with. For an argument that this call
rejects, `onFrame` runs before the call returns.

```typescript
generateVideoThumbnailSequence(id: DesignBlockId,
    thumbnailHeight: number,
    timeBegin: number,
    timeEnd: number,
    numberOfFrames: number,
    onFrame: (frameIndex: number, result: BrowserImageData | Error) => void): () => void
```

**Parameters:**
- `id` - The video fill or design block.
- `thumbnailHeight` - The height of each thumbnail.
- `timeBegin` - The start time in seconds for the thumbnail sequence.
- `timeEnd` - The end time in seconds for the thumbnail sequence.
- `numberOfFrames` - The number of frames to generate.
- `onFrame` - A callback that receives the frame index and image data. In Node.js the image
data is a plain object with the fields of `ImageData`.

**Returns:** A function to cancel the thumbnail generation request.

### generateAudioThumbnailSequence()

Generate a thumbnail sequence for the given audio block or video fill.
A thumbnail in this case is a chunk of samples in the range of 0 to 1.
In case stereo data is requested, the samples are interleaved, starting with the left channel.
Note: `numberOfSamples` counts samples per channel. The callback fires
`ceil(numberOfSamples / samplesPerChunk)` times and the last chunk may be shorter.
Note: The `Float32Array` is a view into engine memory that is only valid for the duration of
the callback. Copy it before storing it.
Note: A chunk arrives at the end of an engine update, and no chunk arrives after a cancel. For
an argument that this call rejects, `onChunk` runs before the call returns.

```typescript
generateAudioThumbnailSequence(id: DesignBlockId,
    samplesPerChunk: number,
    timeBegin: number,
    timeEnd: number,
    numberOfSamples: number,
    numberOfChannels: number,
    onChunk: (chunkIndex: number, result: Float32Array | Error) => void): () => void
```

**Parameters:**
- `id` - The audio block or video fill.
- `samplesPerChunk` - The number of samples per chunk.
- `timeBegin` - The start time in seconds for the thumbnail sequence.
- `timeEnd` - The end time in seconds for the thumbnail sequence.
- `numberOfSamples` - The total number of samples to generate.
- `numberOfChannels` - The number of channels in the output (1 for mono, 2 for stereo).
- `onChunk` - A callback that receives the chunk index and sample data.

**Returns:** A function to cancel the thumbnail generation request.

### setNativePixelBuffer()

Updates a pixel stream fill block with a new pixel buffer.

```typescript
setNativePixelBuffer(id: number, buffer: BrowserPixelSource): void
```

**Parameters:**
- `id` - The pixel stream fill block.
- `buffer` - A canvas or video element to use as the pixel source.

## Block State

Query the intrinsic state or identity of a block, such as its name, UUID, or lock status.

### getType()

Gets the longhand type of a given block.

```typescript
getType(id: DesignBlockId): ObjectTypeLonghand
```

**Parameters:**
- `id` - The block to query.

**Returns:** The block's type.

### setName()

Sets the name of a block.

```typescript
setName(id: DesignBlockId, name: string): void
```

**Parameters:**
- `id` - The block to update.
- `name` - The name to set.

### getName()

Gets the name of a block.

```typescript
getName(id: DesignBlockId): string
```

**Parameters:**
- `id` - The block to query.

**Returns:** The block's name.

### getUUID()

Gets the unique universal identifier (UUID) of a block.

```typescript
getUUID(id: DesignBlockId): string
```

**Parameters:**
- `id` - The block to query.

**Returns:** The block's UUID.

### isValid()

Checks if a block handle is valid.
A block becomes invalid once it has been destroyed.
Note that a block belongs to the engine that created it. Another engine can hand out the same
number for a different block, so this check does not detect a block from another engine.

```typescript
isValid(id: DesignBlockId | null): boolean
```

**Parameters:**
- `id` - The block to query, or `null`, such as an empty slot of `getFill`.

**Returns:** True, if the block is valid. False for `null`.

### referencesAnyVariables()

Checks if a block references any text variables.
This check does not recurse into children and ignores variable bindings.

```typescript
referencesAnyVariables(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to inspect.

**Returns:** true if the block references variables and false otherwise.

### findAllReferencedVariables()

Gets the names of the text variables that a block reads.
A text or caption block reads the name in each `{{ }}` token of its text and of the
keyframes of its text: the content of the token without the whitespace around it. A token
also reads a text variable whose name differs from its content only in an unneeded emoji
variation selector. A page reads the names in its two title templates, which the engine
evaluates. A title token or statement can hold an expression, such as
`{{ default(name, "none") }}` or `{% if name %}`, and the title reads the names in it. A
title token whose content is the name of a text variable reads that variable. The names that
a `for` or `set` statement of a title provides are left out. So are `scene_root` and the
names that start with `ubq.`, which the engine fills. A name is listed whether a variable of
that name exists or not. This check does not recurse into children and ignores variable
bindings.

```typescript
findAllReferencedVariables(id: DesignBlockId): string[]
```

**Parameters:**
- `id` - The block to inspect.

**Returns:** The names, each once, in the order of their first use.

### isIncludedInExport()

Checks if a block is included in exports.

```typescript
isIncludedInExport(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block is included on the exported result, false otherwise.

### setIncludedInExport()

Sets whether a block should be included in exports.
A PDF export gives no page for a page that is not included, and with `exportPdfPageSlices` none for such a page
slice. Every export leaves out the content that such a page slice owns, except a block that spans the page slices.
A PDF export fails when no page is left.

```typescript
setIncludedInExport(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose exportable state should be set.
- `enabled` - If true, the block will be included on the exported result.

### isVisibleAtCurrentPlaybackTime()

Checks if a block is visible at the current scene playback time.

```typescript
isVisibleAtCurrentPlaybackTime(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** Whether the block should be visible on the canvas at the current playback time.

### getState()

Gets the current state of a block.
A block's state is determined by its own state and that of its shape, fill, and effects.
A block whose CMYK or spot color needs the document CMYK profile is pending while that
profile loads.
With soft proofing on, a block that draws inside a page is pending while the proof profile
loads. It reports a `SoftProof` error only when it has no other error or pending state.
Runs an engine update for a resource that nothing asked for yet,
while the scene has a change to lay out.
A font set just before this call is then reported as pending.
An 'Error' state carries the catalog error of the failed load in `engineError` when the
engine knows it, such as a `.lottie` archive that cannot be read or a video that cannot be
decoded. It has the same fields as a thrown engine error.
```javascript
const state = engine.block.getState(block);
if (state.type === 'Error' && state.engineError) {
  console.log(state.engineError.code, state.engineError.message);
}
```

```typescript
getState(id: DesignBlockId): BlockState
```

**Parameters:**
- `id` - The block to query.

**Returns:** The block's state: 'Ready', 'Pending', or 'Error'.

### setState()

Sets the state of a block.
```javascript
engine.block.setState(video, {type: 'Pending', progress: 0.5});
engine.block.setState(page, {type: 'Ready'});
engine.block.setState(image, {type: 'Error', error: 'ImageDecoding'});
```
While an image fill is pending, the engine adds no automatic source set entries to it.

```typescript
setState(id: DesignBlockId, state: BlockState): void
```

**Parameters:**
- `id` - The block whose state should be set.
- `state` - The new state to set.

## Block Kind

Get and set a block's 'kind' identifier for custom categorization.

### getKind()

Gets the kind of a given block.
```javascript
const kind = engine.block.getKind(block);
```

```typescript
getKind(id: DesignBlockId): string
```

**Parameters:**
- `id` - The block to query.

**Returns:** The block's kind.

### setKind()

Sets the kind of a given block, a custom string for categorization of blocks.
```javascript
engine.block.setKind(text, 'title');
```
On a block that is linked to other text blocks, the kind `pageTitle` fails with `BLOCK.LINKED_TEXT_PAGE_TITLE`.

```typescript
setKind(id: DesignBlockId, kind: string): void
```

**Parameters:**
- `id` - The block whose kind should be changed.
- `kind` - The new kind.

## Block Selection & Visibility

### select()

Selects a block, deselecting all others.

```typescript
select(id: DesignBlockId): void
```

**Parameters:**
- `id` - The block to be selected.

### setSelected()

Sets the selection state of a block.
A page slice and its page are never selected together: selecting one deselects the other.

```typescript
setSelected(id: DesignBlockId, selected: boolean): void
```

**Parameters:**
- `id` - The block to query.
- `selected` - Whether or not the block should be selected.

### isSelected()

Gets the selection state of a block.

```typescript
isSelected(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if the block is selected, false otherwise.

### setHovered()

Shows or removes the hover highlight on a block, as a pointer over it would.
Setting it to true removes the hover from every other block. The next pointer move over the canvas replaces
this hover with the block under the pointer.

```typescript
setHovered(id: DesignBlockId, hovered: boolean): void
```

**Parameters:**
- `id` - The block to hover.
- `hovered` - Whether the block is hovered.

### isHovered()

Gets the hover state of a block.

```typescript
isHovered(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if the block is hovered, false otherwise.

### findAllSelected()

Finds all currently selected blocks.

```typescript
findAllSelected(): DesignBlockId[]
```

**Returns:** An array of block ids.

### isVisible()

Gets the visibility state of a block.
Reports the visibility you set, not the current view. A page that single page mode
takes out of view stays visible; use `scene.getCurrentPages` to read the view.

```typescript
isVisible(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if visible, false otherwise.

### setVisible()

Sets the visibility state of a block.
A hidden page slice hides the blocks that it owns, as a hidden parent hides its children. They show in no
canvas and no export, and take no hit. It keeps its room in the page. The blocks keep their own visibility.

```typescript
setVisible(id: DesignBlockId, visible: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `visible` - Whether the block shall be visible.

## Block Events

Subscribe to user actions and state changes related to blocks.

### onSelectionChanged()

Subscribes to changes in the selection. A pick, a change or the end of the active subshape of the selected block
counts as a change. See `getActiveSubshape`. A change of the selected ruler guide counts too. See
`engine.guide.getSelected`.

```typescript
onSelectionChanged(callback: () => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update if the selection has changed.

**Returns:** A method to unsubscribe.

### onClicked()

Subscribes to block click events.

```typescript
onClicked(callback: (id: DesignBlockId) => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update if a block has been clicked.

**Returns:** A method to unsubscribe.

### onClickedWithCount()

Subscribes to block click events with the number of cohesive clicks or
taps: 1 for a single click or tap, 2 for the second click of a double
click, and so on. Clicks count together when each follows the previous one within 500 ms
and 30 px, or 60 px for taps.
Each click of a double click arrives, the first one with a count of 1.
For one event per click sequence, use `onClickConfirmed`.
```javascript
const unsubscribe = engine.block.onClickedWithCount((id, clickCount) => {
  if (clickCount === 2) engine.block.select(id);
});
```

```typescript
onClickedWithCount(callback: (id: DesignBlockId, clickCount: number) => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update with the clicked block and the click count.

**Returns:** A method to unsubscribe.

### onClickConfirmed()

Subscribe to the end of each click or tap sequence on a block, so a double
tap does not arrive as two single taps.
The callback runs once for each sequence, with the block and the final
click count: 1 for a confirmed single click or tap, 2 for a double click or
tap, and so on. It counts as `onClickedWithCount` does, but from 1 again
when a click lands on another block. The call comes once no further click
can continue the sequence: up to 500 ms after the last release, or at once
when the next press is too far away or becomes a drag.
```javascript
const unsubscribe = engine.block.onClickConfirmed((id, clickCount) => {
  if (clickCount === 1) engine.block.select(id);
  if (clickCount === 2) engine.editor.setEditMode('Text');
});
```

```typescript
onClickConfirmed(callback: (id: DesignBlockId, clickCount: number) => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update that ends the sequence, with the block and the click count.

**Returns:** A method to unsubscribe.

### onStateChanged()

Subscribes to state changes for a set of blocks.
The state is determined by the block and its associated shape, fill, and effects.
```javascript
const unsubscribe = engine.block.onStateChanged([], (blocks) => {
  blocks.forEach(block => console.log(block));
});
```

```typescript
onStateChanged(ids: DesignBlockId[],
    callback: (ids: DesignBlockId[]) => void): () => void
```

**Parameters:**
- `ids` - A list of block IDs to monitor. If empty, all blocks are monitored.
- `callback` - The function to call when a state changes.

**Returns:** A function to unsubscribe from the event.

## Block Groups

Create and manage groups of blocks.

### isGroupable()

Checks if a set of blocks can be grouped.
A scene block, a page or a page slice cannot be grouped, and neither can a block together
with a group it sits inside, which would make that group a child of itself.
A caption or a caption track cannot be grouped either, because a caption plays from the
caption track of its page. A camera cannot be grouped, because a scene finds its camera
among its own children.
Blocks that already belong to a group can be grouped again, which is how a
group inside a group is made.
```javascript
const groupable = engine.block.isGroupable([block1, block2])
```

```typescript
isGroupable(ids: DesignBlockId[]): boolean
```

**Parameters:**
- `ids` - An array of block ids.

**Returns:** Whether the blocks can be grouped together.

### group()

Groups multiple blocks into a new group block.
The blocks keep their times on the timeline.
The group spans from the earliest start to the latest end of the blocks, and their time offsets
become relative to the group.
A block in a group with a `playback/contentStart` first drops the part before that time, which the group
does not play.
Grouping does not change the children's positions: they stay relative to the group's parent,
not to the group. In nested groups, they stay relative to the first ancestor that is not a
group. The engine computes the group's position and size from the children's combined bounds.
Moving the group moves all of its children by the same offset.
The new group denies each scope that the current role denies for one of the blocks,
so a group never allows a move or a delete that a block denies.
```javascript
if (engine.block.isGroupable([block1, block2])) {
  const group = engine.block.group([block1, block2]);
}
```

```typescript
group(ids: DesignBlockId[]): DesignBlockId
```

**Parameters:**
- `ids` - A non-empty array of block ids.

**Returns:** The block id of the created group.

### ungroup()

Ungroups a group block, releasing its children.
The children keep their times on the timeline, so their time offsets become relative to their new parent.
A group with a `playback/contentStart` cuts off the part before that time from each child that crosses it.
A child whose video or audio has not loaded keeps that part.
A caption goes onto the first caption track of the page instead, at its time, and takes the
track's animations. Ungrouping creates the caption track when the page has none.
Note that ungrouping destroys each child that the group played nothing of, when its `lifecycle/destroy` scope
allows a destroy. Such a child ends before the content start, or starts where the group stops playing.
A child that another block follows or uses as a matte or an effect source stays, and so does every
child while `playback/showAllBlocks` is on.
Ungrouping removes the group, so it needs the group's `lifecycle/destroy` scope.
```javascript
engine.block.ungroup(group);
```

```typescript
ungroup(id: DesignBlockId): void
```

**Parameters:**
- `id` - The group id from a previous call to `group`.

### enterGroup()

Changes selection to a block within a selected group.
Nothing happens if the target is not a group.
```javascript
engine.block.enterGroup(group);
```

```typescript
enterGroup(id: DesignBlockId): void
```

**Parameters:**
- `id` - The group id from a previous call to `group`.

### exitGroup()

Changes selection from a block to its parent group.
Nothing happens if the block is not part of a group.
```javascript
engine.block.exitGroup(member1);
```

```typescript
exitGroup(id: DesignBlockId): void
```

**Parameters:**
- `id` - A block id.

## Block Boolean Operations

Combine multiple blocks into a single new block using boolean path operations.

### isCombinable()

Checks if a set of blocks can be combined using a boolean operation.
Only graphics blocks, text blocks and exclusion areas can be combined. An exclusion area combines only with
another exclusion area.
All blocks must have the "lifecycle/duplicate" scope enabled.
A block with children cannot be combined, because its children would go with it.

```typescript
isCombinable(ids: DesignBlockId[]): boolean
```

**Parameters:**
- `ids` - An array of block ids.

**Returns:** Whether the blocks can be combined.

### combine()

Performs a boolean operation on a set of blocks.
All blocks must be combinable. See `isCombinable`.
The parent, fill and sort order of the new block is that of the prioritized block.
When the prioritized block has no fill, the new block has none.
When performing a `Union` or `XOR`, the operation is performed pair-wise starting with the frontmost block.
When performing a `Difference` or an `Intersection`, the operation is performed pair-wise starting with the
bottommost block. The prioritized block is the block where the operation starts, and for `Merge` the frontmost
block.
`Merge` performs no boolean operation. The outline of each block stays a contour of its own, bottom first, and
the new vector path has the fill rule `NonZero`. So it draws as a compound shape in `Merge` mode.
With the `editable` option, the new block is a combination. Its shape is a compound shape with a part for each
block, bottom first, and `shape/compound/mode` holds the operation. A graphic gives its shape without its stroke.
A text gives the vector path of its letters, and a line the vector path of its centre line. A part keeps the
display names of its block: its name and its `fallback-name` metadata. `fallback-name` is the name that a block
without a name shows, and the web editor sets it for a library asset. A text without `fallback-name` gives all its
words on one line. A part keeps no other metadata, and not the kind or the look of its block. So
`releaseCombination` gives each part back with the look of the combination.
The new block draws the fill and the stroke of the prioritized block around the result. A line, or another
block that draws its body with its stroke, gives its stroke and no fill. So the lines of a `Merge` draw as
strokes. The frame of the new block fits the outline of the result, without its stroke. So an area that is cut
out does not count. `convertToShape` makes a stroke a shape before.
The new block is selected when one of the blocks was, as a new group is.
Required scope: "lifecycle/duplicate".
Note that this triggers an internal update to lay the blocks out.
```javascript
const combination = engine.block.combine([rect, ellipse], 'Union', { editable: true });
```

```typescript
combine(ids: DesignBlockId[],
    op: BooleanOperation,
    options?: CombineOptions): DesignBlockId
```

**Parameters:**
- `ids` - The blocks to combine. They will be destroyed if "lifecycle/destroy" scope is enabled.
- `op` - The boolean operation to perform.
- `options` - The options of the combination.

**Returns:** The newly created block.

### isCombination()

Checks whether a block is a combination: a design block whose shape is a compound shape.
The result of `combine` with the `editable` option is one, and so is every other block with a compound shape.
Pass the design block, not its compound shape.

```typescript
isCombination(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to check.

**Returns:** Whether the block is a combination.

### addToCombination()

Adds blocks and parts to a combination as its topmost parts, in their order on the page.
Each block becomes a part as with `combine` with the `editable` option, and keeps its place on the canvas. A
combination among the blocks becomes a nested part. The combination keeps its look and its size modes,
and a frame that fits its outline fits the new one. The blocks are destroyed.
A block with children cannot join, because its children would go with it.
A part of any combination moves here, also from or to another level of the same one. It keeps its id and its
place on the canvas, and its placement keyframes move with it. A combination that loses its last part goes.
For the fill rule of a combination with a single part, see `releaseCombination`.
The combination can be a nested part that is a compound shape. Pass its shape id.
A combination in a component instance keeps its parts (`BLOCK.INSTANCE_STRUCTURE_LOCKED`).
Required scopes: "shape/change" on the combination and on the combination that each part leaves;
"lifecycle/duplicate" and "lifecycle/destroy" on each block; "lifecycle/destroy" on a combination that loses its
last part.
Note that this triggers an internal update to lay the blocks out.
```javascript
const [part] = engine.block.addToCombination(combination, [star]);
```

```typescript
addToCombination(id: DesignBlockId, ids: DesignBlockId[]): DesignBlockId[]
```

**Parameters:**
- `id` - The combination, see `isCombination`, or a nested part that is a compound shape.
- `ids` - The blocks and parts to add. Each block must be combinable with the combination, see `isCombinable`.

**Returns:** The part of each block and each part, in the order of the list.

### releaseCombination()

Takes parts out of a combination and makes each a block again, where the part is on the canvas.
Each part becomes the shape of a new block with the look of the combination. The new block takes the display names
of the part: its name and its `fallback-name` metadata. That block is a graphic, or an exclusion area for a
combination of exclusion areas. The frame of the block takes the size that the part is drawn at. A part that moves
with keyframes takes its place at the current time, and its shape loses the keyframes of that place. The part of a
text stays the vector path of its letters, and the part of a line the vector path of its centre line. An open part,
such as a line, draws with a centre stroke. When the combination has no stroke, the block gets one in the first
color of the fill. A nested combination becomes a combination with the size mode Auto on both axes. A nested
combination whose last part leaves goes too.
When no part stays, the combination is destroyed and the blocks take its place. So a combination without parts is
destroyed, and the call returns no block. Otherwise the blocks go directly above it, and the combination keeps the
parts that stay, also a single one. Its frame fits them on each axis whose size mode is Auto.
Outside Merge, the combination takes the fill rule of a single part into `shape/compound/fillRule`, so the part
draws as it did. The fill rule is `NonZero` again when `addToCombination` adds a part to it.
A combination in a component instance keeps its parts (`BLOCK.INSTANCE_STRUCTURE_LOCKED`).
Required scopes: "shape/change" on the combination, and "lifecycle/destroy" when it is destroyed.
Note that this triggers an internal update to lay the combination out.
```javascript
const blocks = engine.block.releaseCombination(combination);
```

```typescript
releaseCombination(id: DesignBlockId,
    parts?: DesignBlockId[] | null): DesignBlockId[]
```

**Parameters:**
- `id` - The combination. See `isCombination`.
- `parts` - The parts to release, from `getSubshapes` of its compound shape or of a nested one, at any depth. A
part inside another listed part goes with that part. `undefined` or `null` releases every part of the compound
shape.

**Returns:** The new blocks of the released parts, in part order.

### flattenCombination()

Replaces the compound shape of a combination with one vector path of its outline.
The block keeps its id, name, look, frame, rotation, own keyframes and animations. The parts are destroyed. The
outline keeps the shape that it has at the current time. So the keyframes of the compound shape, of its parts at
every level and of their modifiers go.
An axis in the Auto mode keeps its laid-out length in the Absolute mode.
A block that is not attached to a scene, such as a copy from `duplicate` that is not attached, flattens too. Its
outline is then drawn in the coordinate space of its compound shape.
A combination in a component instance keeps its parts (`BLOCK.INSTANCE_STRUCTURE_LOCKED`).
Required scope: "shape/change".
Note that this triggers an internal update to lay the combination out, when it is attached to a scene.

```typescript
flattenCombination(id: DesignBlockId): void
```

**Parameters:**
- `id` - The combination. See `isCombination`.

### isConvertibleToShape()

Checks whether a block can be converted to a shape with `convertToShape`.
A text block can, unless it shows a background, and so can a graphic with a shape and a visible stroke. The block
must have the "lifecycle/duplicate" and "lifecycle/destroy" scopes enabled. A combination cannot be converted;
flatten it first with `flattenCombination`.

```typescript
isConvertibleToShape(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to check.

**Returns:** Whether the block can be converted to a shape.

### convertToShape()

Replaces a text block, or a graphic with a stroke, with vector path shapes.
The letters of a text become their outlines, and a stroke becomes a shape of its own. A hidden fill gives no shape.
Each shape keeps the position, the rotation, the flips and the frame of the block. Its frame grows only to cover a
stroke beyond the frame. When both the fill and the stroke show, and they differ, the result is a group: the fill
shape below the stroke shape. The group takes the opacity, the blend mode and a uniform blur in the `Block` mode,
so they apply to both shapes at once. The fill shape takes the drop shadow, because a group has none, and any other
blur, which blurs only the fill. So the part of the stroke beyond the fill casts no shadow. Each shape takes the
effects, the placeholder behavior and the time range. Otherwise the result is one shape that takes all of them. A
stroke shape is filled with the stroke's fill, or with its color. A text shape is filled with what its first letter
shows: its own color, or the gradient, image or video of the text. The fill shape keeps the crop and the fill mode
of an image. The result takes the name, the visibility, the scopes and the in, loop and out animations of the
block. It also takes the `fallback-name` metadata of the block, or the words of a text, as `combine` gives them to
a part. It takes the parent and the sort order of the block, and the block is destroyed. The keyframes of the block
and of its shape are not kept, and neither is a text animation. A combination cannot be converted. Flatten it
first.
Required scopes: "lifecycle/duplicate", "lifecycle/destroy".
Note that this triggers an internal update to lay the block out. When that update removes the block, such as an
emptied text whose editing ends, the call throws.

```typescript
convertToShape(id: DesignBlockId): DesignBlockId
```

**Parameters:**
- `id` - The block to convert. See `isConvertibleToShape`.

**Returns:** The new shape or group.

## Block Exploration

Find blocks by properties like name, type, or kind.

### findByName()

Finds all blocks with a given name.

```typescript
findByName(name: string): DesignBlockId[]
```

**Parameters:**
- `name` - The name to search for.

**Returns:** A list of block ids.

### findByType()

Finds all blocks with a given type.
For the stack type, the result holds the scene when the scene arranges its pages. Do not destroy that
block: it is the scene. The `'stack'` type is deprecated: use the scene from `engine.scene.get()`
instead. The `stack/axis`, `stack/spacing` and `stack/spacingInScreenspace` properties are deprecated:
use `scene/autoLayout`, `scene/pageSpacing` and `scene/pageSpacingInScreenspace` on the scene instead.

```typescript
findByType(type: ObjectType): DesignBlockId[]
```

**Parameters:**
- `type` - The type to search for.

**Returns:** A list of block ids.

### findByKind()

Finds all blocks with a given kind.
```javascript
const allTitles = engine.block.findByKind('title');
```

```typescript
findByKind(kind: string): DesignBlockId[]
```

**Parameters:**
- `kind` - The kind to search for.

**Returns:** A list of block ids.

### findAll()

Finds all blocks known to the engine.

```typescript
findAll(): DesignBlockId[]
```

**Returns:** A list of block ids.

### findAllPlaceholders()

Finds all placeholder blocks in the current scene.

```typescript
findAllPlaceholders(): DesignBlockId[]
```

**Returns:** A list of block ids.

### findAllUnused()

Finds all blocks that are not attached to any scene.
A block is considered unused when it has no path to a scene (no scene
reference and no ancestor that belongs to a scene) and is not itself a
scene. Generated blocks and render blocks (fills, effects, shapes, blurs)
are excluded, matching the behaviour of {@link BlockAPI.findAll}.
This is useful for cleanup workflows and for filtering the URIs returned
by {@link EditorAPI.findAllMediaURIs} before relocating resources.

```typescript
findAllUnused(): DesignBlockId[]
```

**Returns:** A list of block ids that are not attached to any scene.

### findAllInExclusionAreas()

Get all blocks that overlap an exclusion area on their page.
The engine never moves a block to satisfy an exclusion area. A scene loaded from a file, or laid out
through the API, can legitimately overlap one, and silently repositioning it would lose the
author's layout. Use this to warn or to highlight instead.
An exclusion area that is hidden, or that is not on a page, reports nothing. `exclusionArea/constrains` is not
read: an advisory exclusion area has no push, so a warning is the only thing it has. A group that
straddles an exclusion area is reported instead of the blocks inside it.

```typescript
findAllInExclusionAreas(): DesignBlockId[]
```

**Returns:** A list of block ids that overlap an exclusion area, sorted ascending.

## Block Shapes

Create and configure shape blocks and geometric forms.

### createShape()

Creates a new shape block of a given type.
```javascript
const star = engine.block.createShape('star');
// Longhand shape types are also supported
const rect = engine.block.createShape('//ly.img.ubq/shape/rect');
```

```typescript
createShape(type: ShapeType): DesignBlockId
```

**Parameters:**
- `type` - The type of the shape object that shall be created.

**Returns:** The created shape's handle.

### supportsShape()

Checks if a block supports having a shape.

```typescript
supportsShape(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block has a shape property, an error otherwise.

### getShape()

Gets the shape block attached to a given block.
For example, a graphic has no shape right after `create('graphic')`.

```typescript
getShape(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block whose shape block should be returned.

**Returns:** The block that currently defines the given block's shape, or `null` if unset.

### setShape()

Sets the shape block for a given block.
Note that the previous shape block is not destroyed automatically.
The new shape is disconnected from its previously attached block.
The shape of a block in a component instance, and each part of it, cannot become the shape of another block
(`BLOCK.INSTANCE_STRUCTURE_LOCKED`). Edit the component instead.
A page with page slices takes only a rect shape.
A page slice takes no line shape.
A new shape can replace the compound shape of a block whose width or height mode is Auto. That axis then keeps
its laid-out length in the Absolute mode. Note that this triggers an internal update.

```typescript
setShape(id: DesignBlockId, shape: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose shape should be changed.
- `shape` - The new shape.

### getSubshapes()

Gets the subshapes of a compound shape, in the order in which they combine.
```javascript
const compound = engine.block.createShape('compound');
engine.block.appendSubshape(compound, engine.block.createShape('rect'));
const subshapes = engine.block.getSubshapes(compound);
```

```typescript
getSubshapes(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The compound shape block to query.

**Returns:** The subshape blocks.

### insertSubshape()

Inserts a subshape into a compound shape at a given index.
A compound shape in a component instance keeps its subshapes: edit the component instead.
The subshape at index 0 is the base, and each later subshape combines with the result so far by
`shape/compound/mode`. The placement properties of the subshape (`shape/position/x`, `shape/width`,
`shape/rotation`, ...) place it in the compound's coordinate space.
A shape has one owner, so the subshape is detached from its previous block or compound shape.
Line shapes cannot be subshapes. The call fails when the shape tree would nest more than 128 shapes.

```typescript
insertSubshape(id: DesignBlockId,
    subshapeId: DesignBlockId,
    index: number): void
```

**Parameters:**
- `id` - The compound shape block.
- `subshapeId` - The shape block to insert.
- `index` - The index in the range [0, number of subshapes].

### appendSubshape()

Appends a subshape to a compound shape.
A shape has one owner, so the subshape is detached from its previous block or compound shape.
Line shapes cannot be subshapes. The call fails when the shape tree would nest more than 128 shapes.

```typescript
appendSubshape(id: DesignBlockId, subshapeId: DesignBlockId): void
```

**Parameters:**
- `id` - The compound shape block.
- `subshapeId` - The shape block to append.

### removeSubshape()

Removes the subshape at a given index from a compound shape. The subshape is not destroyed.
A compound shape in a component instance keeps its subshapes: edit the component instead.

```typescript
removeSubshape(id: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The compound shape block.
- `index` - The index of the subshape to remove.

### replaceSubshape()

Replaces a subshape of a compound shape, at any depth of nested compound shapes.
The new subshape takes the index, the box and the placement with its keyframes. It also takes the display names of
the old subshape, its name and its `fallback-name` metadata, and the active state. The properties of the old
outline, such as its corner radius, and its modifiers do not move. The old
subshape is not destroyed. A shape has one owner, so the new subshape is detached from its previous block or
compound shape.
For the fill rule of a compound shape with a single part, see `releaseCombination`.
A combination in a component instance keeps its parts (`BLOCK.INSTANCE_STRUCTURE_LOCKED`).
Required scope: "shape/change".
```javascript
const star = engine.block.createShape('star');
engine.block.replaceSubshape(part, star);
engine.block.destroy(part);
```

```typescript
replaceSubshape(id: DesignBlockId, newSubshapeId: DesignBlockId): void
```

**Parameters:**
- `id` - The subshape to replace, as `getSubshapes` returns it.
- `newSubshapeId` - The shape block that takes its place.
Line shapes are not supported. The call fails when the shape tree would nest more than 128 shapes.

### setActiveSubshape()

Edits one subshape of a block's compound shape with the transform handles, in place of the block.
The call selects the block and deselects every other block. The selection frame and the handles then move, resize
and rotate the subshape, and the block stays in place. The engine does not save the active subshape. A change of it
makes no undo step. When none stays active, an undo restores the one of its step with the selection. A deselection of
the block ends it, and so does an edit mode other than Transform and Vector, such as Crop.
The call checks no scope, as `select` does. The gestures and the calls that change a subshape
need "shape/change".
```javascript
const [first] = engine.block.getSubshapes(engine.block.getShape(graphic));
engine.block.setActiveSubshape(graphic, first);
```

```typescript
setActiveSubshape(id: DesignBlockId, subshapeId: DesignBlockId | null): void
```

**Parameters:**
- `id` - The block whose shape is a compound shape.
- `subshapeId` - A subshape that `getSubshapes` returns for that compound shape or for a compound shape
nested in it. `null` edits the block again.

### getActiveSubshape()

Gets the subshape of a block's compound shape that the transform handles edit.

```typescript
getActiveSubshape(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block to query.

**Returns:** The active subshape, or `null` if the handles edit the block itself.

## Block Components

### convertToComponent()

Makes a block a main component, so that instances can follow it.

```typescript
convertToComponent(block: DesignBlockId): void
```

**Parameters:**
- `block` - The block.

### isComponent()

Checks whether a block is a main component.

```typescript
isComponent(block: DesignBlockId): boolean
```

**Parameters:**
- `block` - The block.

**Returns:** The result.

### createInstance()

Creates an instance of a main component. Attach it with `appendChild`. An instance follows every property that it does not override. It does not follow the parts of a combination, nor the size of an axis that fits them. Its children cannot be added, reordered or destroyed. Hide a child with `setVisible`.

```typescript
createInstance(component: DesignBlockId): DesignBlockId
```

**Parameters:**
- `component` - The component.

**Returns:** The result.

### isInstance()

Checks whether a block is the top block of an instance.

```typescript
isInstance(block: DesignBlockId): boolean
```

**Parameters:**
- `block` - The block.

**Returns:** The result.

### getMainComponent()

Gets the main component of an instance.

```typescript
getMainComponent(instance: DesignBlockId): DesignBlockId
```

**Parameters:**
- `instance` - The instance.

**Returns:** The result.

### detachInstance()

Turns an instance into plain blocks that no longer follow the main component.

```typescript
detachInstance(instance: DesignBlockId): void
```

**Parameters:**
- `instance` - The instance.

### resetInstance()

Removes all overrides of an instance.

```typescript
resetInstance(instance: DesignBlockId): void
```

**Parameters:**
- `instance` - The instance.

### combineAsVariants()

Moves main components into a new container as variants of one component.

```typescript
combineAsVariants(components: DesignBlockId[]): DesignBlockId
```

**Parameters:**
- `components` - The components.

**Returns:** The result.

### setVariantProperty()

Sets the value of a variant property on a main component.

```typescript
setVariantProperty(component: DesignBlockId,
    name: string,
    value: string): void
```

**Parameters:**
- `component` - The component.
- `name` - The name.
- `value` - The value.

### getVariantProperty()

Gets the value of a variant property of a main component.

```typescript
getVariantProperty(component: DesignBlockId, name: string): string
```

**Parameters:**
- `component` - The component.
- `name` - The name.

**Returns:** The result.

### findAllVariantProperties()

Gets the sorted names of the variant properties of a main component.

```typescript
findAllVariantProperties(component: DesignBlockId): string[]
```

**Parameters:**
- `component` - The component.

**Returns:** The result.

### setInstanceVariant()

Switches an instance to the variant with this property value. Overrides stay, and layers match by name.

```typescript
setInstanceVariant(instance: DesignBlockId,
    name: string,
    value: string): void
```

**Parameters:**
- `instance` - The instance.
- `name` - The name.
- `value` - The value.

### addComponentProperty()

Publishes a property of a block inside a main component under a name that instances can set.

```typescript
addComponentProperty(component: DesignBlockId,
    name: string,
    target: DesignBlockId,
    property: string): void
```

**Parameters:**
- `component` - The component.
- `name` - The name.
- `target` - The target.
- `property` - The property.

### findAllComponentProperties()

Gets the sorted names of the published properties of a main component.

```typescript
findAllComponentProperties(component: DesignBlockId): string[]
```

**Parameters:**
- `component` - The component.

**Returns:** The result.

### setComponentProperty()

Sets a published property on an instance as text. This is an override.

```typescript
setComponentProperty(instance: DesignBlockId,
    name: string,
    value: string): void
```

**Parameters:**
- `instance` - The instance.
- `name` - The name.
- `value` - The value.

### getComponentProperty()

Gets a published property of an instance as text.

```typescript
getComponentProperty(instance: DesignBlockId, name: string): string
```

**Parameters:**
- `instance` - The instance.
- `name` - The name.

**Returns:** The result.

## Block Appearance

Control general appearance, including opacity, blend modes, flipping, and other visual properties.

### isClipped()

Gets the clipped state of a block.
If true, the block should clip its contents to its frame.

```typescript
isClipped(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if clipped, false otherwise.

### setClipped()

Sets the clipped state of a block.
Only pages and page slices clip. Clipping any other block type throws an error, and unclipping it succeeds.
A clipped page slice cuts the blocks that it owns at its folds and at the page edges with their bleed. A click beside the page still selects them.

```typescript
setClipped(id: DesignBlockId, clipped: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `clipped` - Whether the block should clip its contents to its frame.

### getMatte()

Gets the matte of a block.

```typescript
getMatte(id: DesignBlockId): BlockMatte | null
```

**Parameters:**
- `id` - The block to query. Graphic, text and group blocks are supported.

**Returns:** The matte source, mode and whether the source stays visible, or `null` when the block has no matte.

### setMatte()

Masks a block with the rendered alpha or luminance of another block, like a track matte.
A block used as a matte source is not drawn or hit on its own, unless `keepSourceVisible` is `true`. A source
that one matte keeps visible and another does not is not drawn on its own. If the source draws nothing, for
example because it is hidden or outside its time range, an `'Alpha'` or `'Luma'` matte hides the block and an
inverted matte shows it whole. SVG export does not apply mattes, so a matted block exports whole.
Required scope: 'layer/clipping' on the block, and 'layer/visibility' on the source when the source stops drawing
on its own.

```typescript
setMatte(id: DesignBlockId,
    source: DesignBlockId | null,
    mode?: MatteMode,
    options?: { keepSourceVisible?: boolean }): void
```

**Parameters:**
- `id` - The block to mask. Graphic, text and group blocks are supported.
- `source` - The block whose rendering masks the block, or `null` to remove the matte. It must be on the
same page as the block, or both must be on no page. It may not be the block itself, one of its parents, or a
block that the block or one of its parents masks, or a block that contains such a block.
- `mode` - The channel of the source that masks the block. Defaults to `'Alpha'`.
- `options` - With `keepSourceVisible`, the source keeps drawing and being hit on its own, like the base of a
Photoshop clipping group. The block then shows only where the source draws. A source with an opacity below 1
fades itself and the blocks that it clips right above it as one group. Defaults to `false`.

### getFlipHorizontal()

Gets the horizontal flip state of a block.

```typescript
getFlipHorizontal(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** A boolean indicating whether the block is flipped horizontally.

### getFlipVertical()

Gets the vertical flip state of a block.

```typescript
getFlipVertical(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** A boolean indicating whether the block is flipped vertically.

### setFlipHorizontal()

Sets the horizontal flip state of a block.
With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that
it reads has no layout yet, as right after an undo.
It reads the block, the members of a group and each transform parent. That update also lays out
every other pending change.
A flip to the current value changes nothing and runs no update.
The block is mirrored around the center of its frame, so its rendered bounds do not move. For a
block without rotation, anchor or skew, turning the flip on moves `getPositionX` and
`getFrameX` to the visual right edge (x + width). Turning it off moves them back.
`getGlobalBoundingBoxX` stays the
same.

```typescript
setFlipHorizontal(id: DesignBlockId, flip: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `flip` - If the flip should be enabled.

### setFlipVertical()

Sets the vertical flip state of a block.
With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that
it reads has no layout yet, as right after an undo.
It reads the block, the members of a group and each transform parent. That update also lays out
every other pending change.
A flip to the current value changes nothing and runs no update.
The block is mirrored around the center of its frame, so its rendered bounds do not move. For a
block without rotation, anchor or skew, turning the flip on moves `getPositionY` and
`getFrameY` to the visual bottom edge (y + height). Turning it off moves them back.
`getGlobalBoundingBoxY` stays the
same.

```typescript
setFlipVertical(id: DesignBlockId, flip: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `flip` - If the flip should be enabled.

### supportsOpacity()

Checks if a block supports opacity.

```typescript
supportsOpacity(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block supports opacity.

### setOpacity()

Sets the opacity of a block.

```typescript
setOpacity(id: DesignBlockId, opacity: number): void
```

**Parameters:**
- `id` - The block whose opacity should be set.
- `opacity` - The opacity to be set. The valid range is 0 to 1.

### getOpacity()

Gets the opacity of a block.

```typescript
getOpacity(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose opacity should be queried.

**Returns:** The opacity value.

### supportsBlendMode()

Checks if a block supports blend modes.
False for a page slice, which draws no blend mode.

```typescript
supportsBlendMode(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block supports blend modes.

### setBlendMode()

Sets the blend mode of a block.

```typescript
setBlendMode(id: DesignBlockId, blendMode: BlendMode): void
```

**Parameters:**
- `id` - The block whose blend mode should be set.
- `blendMode` - The blend mode to be set.

### getBlendMode()

Gets the blend mode of a block.

```typescript
getBlendMode(id: DesignBlockId): BlendMode
```

**Parameters:**
- `id` - The block whose blend mode should be queried.

**Returns:** The blend mode.

### supportsBackgroundColor()

Checks if a block supports a background color.

```typescript
supportsBackgroundColor(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block supports a background color.

### setBackgroundColorEnabled()

Enables or disables the background of a block.
```javascript
engine.block.setBackgroundColorEnabled(block, true);
```

```typescript
setBackgroundColorEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose background should be enabled or disabled.
- `enabled` - If true, the background will be enabled.

### isBackgroundColorEnabled()

Checks if the background of a block is enabled.
```javascript
const backgroundColorIsEnabled = engine.block.isBackgroundColorEnabled(block);
```

```typescript
isBackgroundColorEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose background state should be queried.

**Returns:** True, if background is enabled.

## Block Animations

Create and manage animations and timeline-based effects.

### setKeyframes()

Replaces the keyframes of a block property.
Keyframe times are normalized over the clock of the block, 0 at its start and 1 at its end. The clock is the
block's duration, or its video after `setKeyframeTimeBase`. A fill, shape or effect uses the duration of the block
it is attached to. A time before 0 or after 1 lies outside the block. A split leaves such keyframes on each half,
so the segment across the cut keeps its curve. The keyframes are sorted by time. Setting the static value of the
property does not change its keyframes.
The keyframes belong to the block that owns the property. Replacing a fill, shape or effect does not move them
to the new block. Scaling the block or changing the design unit also converts the keyframes of length
and position properties, such as corner radii and `position`. Rotating or flipping the block turns or mirrors
the keyframes of its position, rotation and skew with it. A group's keyframes turn with the group. A turn other
than a half turn joins `position/x` and `position/y` tracks into one `position` track. They must share the
mode, the times and the easings, and no `position` track may exist. Other axis tracks cannot turn: their Absolute
values move with the block, and their Relative values stay.
A `rotation` track turns a graphic or text without an anchor around its frame center, as `setRotation` does.
With `transform/anchor/x` or `transform/anchor/y` set, even to 0, it turns around the anchor.
The vec2 properties `position` (a block) and `shape/position` (a shape) animate the `/x` and `/y` properties
together. Their `spatialOut` and `spatialIn` tangents curve the motion path. `getVec2` and `setVec2` read and
write their static value. A `position/x` or `position/y` track overrides that axis of a `position` track.
Position keyframes are in design units, also when the position mode is `'Percent'`.
```javascript
const fill = engine.block.getFill(block);
engine.block.setKeyframes(fill, 'fill/color/value', [
  { time: 0, value: { type: 'Color', value: { r: 1, g: 0, b: 0, a: 1 } } },
  { time: 1, value: { type: 'Color', value: { r: 0, g: 0, b: 1, a: 1 } }, easing: { type: 'Hold' } }
]);
```
On the `'Media'` clock a keyframe time is a fraction of the video, not of the block. `getKeyframeTimeAt` converts
a playback time of the block to it.
Required scope: 'appearance/animation' and the scope that the setter of the property needs, such as 'layer/move'
for `position` or 'layer/rotate' for `rotation`. A `transform/scale/x` or `transform/scale/y` keyframe that shows a
scale with another sign than the static scale also needs 'layer/flip'.

```typescript
setKeyframes(id: DesignBlockId,
    property: string,
    keyframes: Keyframe[],
    mode?: TrackMode): void
```

**Parameters:**
- `id` - The block that owns the property, for example a graphic, fill, shape or effect block.
- `property` - The property path. `isPropertyAnimatable` must return true for it.
- `keyframes` - At least one keyframe, with unique finite times and values of the property's kind.
- `mode` - `'Absolute'` replaces the static value, `'Relative'` adds to it. Relative needs a float or vec2
property. Defaults to `'Absolute'`.

### getKeyframes()

Gets the keyframes of a block property, sorted by time.
The times are on the clock of the block, as `getKeyframeTimeBase` returns it. `getTimeOfKeyframe` converts one to
a playback time of the block.

```typescript
getKeyframes(id: DesignBlockId, property: string): Keyframe[]
```

**Parameters:**
- `id` - The block that owns the property.
- `property` - The animatable property path.

**Returns:** The keyframes, or an empty array for an animatable property without keyframes.

### getKeyframeMode()

Gets the mode of the keyframes of a block property.

```typescript
getKeyframeMode(id: DesignBlockId, property: string): TrackMode
```

**Parameters:**
- `id` - The block that owns the property.
- `property` - The animatable property path.

**Returns:** The mode.

### getAnimatedValue()

Gets the value that the keyframes give a block property at a time.
A Relative track adds the static value. A property without keyframes gives its static value.
A `position/x` or `position/y` track overrides that axis of a `position` track. Without its
own track, `position/x` gives the x of the `position` track. An angle is in the angle unit of
the scene. Animation presets and the turn along a motion path are not included. A `rotation`
track also moves a block without an anchor, so that it turns around its frame centre. That
move is not included either.

```typescript
getAnimatedValue(id: DesignBlockId,
    property: string,
    time: number): KeyframeValue
```

**Parameters:**
- `id` - The block that owns the property.
- `property` - The animatable property path, e.g. `opacity`.
- `time` - The normalized time over the block's `playback/duration`, from 0 to 1. On the
`'Media'` clock the engine finds the time of the video that the block shows then, as playback does.

**Returns:** The value, of the property's kind.

### removeKeyframes()

Removes the keyframes of a block property, so its static value applies again.
Removing from an animatable property without keyframes does nothing. Throws
`BLOCK.KEYFRAMES_PROPERTY_NOT_ANIMATABLE` when the property has no keyframes and
`isPropertyAnimatable` returns false.
Required scope: the scopes that `setKeyframes` needs for the removed track.

```typescript
removeKeyframes(id: DesignBlockId, property: string): void
```

**Parameters:**
- `id` - The block that owns the property.
- `property` - The animatable property path.

### getAnimatedProperties()

Lists the properties of a block that have keyframes.

```typescript
getAnimatedProperties(id: DesignBlockId): string[]
```

**Parameters:**
- `id` - The block to query.

**Returns:** The property paths, sorted.

### isPropertyAnimatable()

Checks whether a property of a block can have keyframes.

```typescript
isPropertyAnimatable(id: DesignBlockId, property: string): boolean
```

**Parameters:**
- `id` - The block to query.
- `property` - The property path.

**Returns:** True when the block has the property and it is animatable. False for a property the block does not
have.

### setKeyframeTimeBase()

Sets the clock that the keyframes of a block run over.
On `'Block'`, keyframe times are normalized over the block's playback duration. On `'Media'`, they are normalized
over the total duration of the video that the block shows, so each keyframe stays on its video frame when the
video is trimmed, split, sped up or loops. The clock covers every keyframe track of the block. Its fill, shape and
effects keep their own clock. Removing the last track of the block sets its clock back to `'Block'`. A switch
moves the keyframe times, so each keyframe stays at its moment in the first pass of the clip through its video. A
switch before the video loads throws `EDITOR.VIDEO_NOT_LOADED`. A switch to `'Block'` on a block that no longer
shows a video keeps the keyframe times as they are.
Keyframe times in video terms, such as from tracking data, go in after the switch to `'Media'`. Set before it,
they are taken as block times and move with the trim and the speed.
```javascript
engine.block.setKeyframes(videoGraphic, 'opacity', [
  { time: 0, value: { type: 'Float', value: 0 } },
  { time: 0.5, value: { type: 'Float', value: 1 } }
]);
engine.block.setKeyframeTimeBase(videoGraphic, 'Media');
```
Required scope: 'appearance/animation'.

```typescript
setKeyframeTimeBase(id: DesignBlockId, timeBase: TimeBase): void
```

**Parameters:**
- `id` - The block whose keyframes the clock drives.
- `timeBase` - The clock.

### getKeyframeTimeBase()

Gets the clock that the keyframes of a block run over.

```typescript
getKeyframeTimeBase(id: DesignBlockId): TimeBase
```

**Parameters:**
- `id` - The block to query.

**Returns:** The clock. A block without keyframes runs on `'Block'`.

### getKeyframeTimeAt()

Gets the keyframe time that a block shows at a time of its playback.
On the `'Block'` clock this is the time itself. On the `'Media'` clock it is the time of the video that the block
shows then, so it follows the trim, the speed and the looping of the video.

```typescript
getKeyframeTimeAt(id: DesignBlockId, time: number): number
```

**Parameters:**
- `id` - The block whose keyframes run on the clock.
- `time` - The normalized time over the block's `playback/duration`, from 0 to 1.

**Returns:** The keyframe time.

### getTimeOfKeyframe()

Gets the first time of its playback at which a block shows a keyframe time, the inverse of `getKeyframeTimeAt`.
A looping video shows the keyframe time again later.

```typescript
getTimeOfKeyframe(id: DesignBlockId, keyframeTime: number): number
```

**Parameters:**
- `id` - The block whose keyframes run on the clock.
- `keyframeTime` - A keyframe time, as `getKeyframes` gives it.

**Returns:** The normalized time over the block's `playback/duration`, from 0 to 1.

### createAnimation()

Creates a new animation block.

```typescript
createAnimation(type: AnimationType): DesignBlockId
```

**Parameters:**
- `type` - The type of animation to create.

**Returns:** The handle of the new animation instance.

### supportsAnimation()

Checks if a block supports animation.

```typescript
supportsAnimation(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** Whether the block supports animation.

### setInAnimation()

Sets the "in" animation of a block.
The animation is removed from every other block that uses it.
When the "in" and "out" animations together are longer than the block, both shrink in proportion to fit.

```typescript
setInAnimation(id: DesignBlockId, animation: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose "in" animation should be set.
- `animation` - The animation to set.

### setLoopAnimation()

Sets the "loop" animation of a block.
The animation is removed from every other block that uses it.

```typescript
setLoopAnimation(id: DesignBlockId, animation: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose "loop" animation should be set.
- `animation` - The animation to set.

### setOutAnimation()

Sets the "out" animation of a block.
The animation is removed from every other block that uses it.
When the "in" and "out" animations together are longer than the block, both shrink in proportion to fit.

```typescript
setOutAnimation(id: DesignBlockId, animation: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose "out" animation should be set.
- `animation` - The animation to set.

### getInAnimation()

Gets the "in" animation of a block.

```typescript
getInAnimation(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block whose "in" animation should be queried.

**Returns:** The "in" animation of the block, or `null` if unset.

### getLoopAnimation()

Gets the "loop" animation of a block.

```typescript
getLoopAnimation(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block whose "loop" animation should be queried.

**Returns:** The "loop" animation of the block, or `null` if unset.

### getOutAnimation()

Gets the "out" animation of a block.

```typescript
getOutAnimation(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block whose "out" animation should be queried.

**Returns:** The "out" animation of the block, or `null` if unset.

## Block Brush Strokes

### createBrushStroke()

Creates a new brush stroke block. Set its points with `setBrushStrokePoints` and add it to a brush fill with
`appendBrushStroke` or `insertBrushStroke`.
```javascript
const fill = engine.block.createFill('brush');
const stroke = engine.block.createBrushStroke();
engine.block.setBrushStrokePoints(stroke, [{ x: 10, y: 10 }, { x: 200, y: 120 }]);
engine.block.appendBrushStroke(fill, stroke);
```

```typescript
createBrushStroke(): DesignBlockId
```

**Returns:** The handle of the new brush stroke.

### supportsBrushStrokes()

Checks whether a block supports brush strokes. Brush fills do.

```typescript
supportsBrushStrokes(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if the block supports brush strokes.

### getBrushStrokes()

Gets the brush strokes of a brush fill, in the order they are drawn.

```typescript
getBrushStrokes(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The brush fill to query.

**Returns:** The brush strokes of the fill.

### getBrushReplayDuration()

Gets how long a replay of a brush fill takes, in seconds of playback time.
The strokes show one after the other, each at its `brush_stroke/startTime` or when the stroke before it ends, if
that is later. The pauses between points, and the pause before a stroke with `Recorded` timing, count at most
`fill/brush/replay/maxPause`. The result is divided by `fill/brush/replay/speed`.

```typescript
getBrushReplayDuration(id: DesignBlockId): number
```

**Parameters:**
- `id` - The brush fill to query.

**Returns:** The duration in seconds, 0 without points.

### insertBrushStroke()

Inserts a brush stroke into a brush fill's strokes at a given index. Later strokes draw on top of earlier ones.
A brush stroke belongs to one fill at a time. A stroke that already belongs to this fill moves to the index and
keeps its identity. When the fill's resolution differs from 1024 x 1024, the points of a stroke set before the
insert keep their position in px.
Required scope: 'fill/change'

```typescript
insertBrushStroke(id: DesignBlockId,
    strokeId: DesignBlockId,
    index: number): void
```

**Parameters:**
- `id` - The brush fill to update.
- `strokeId` - The brush stroke to insert.
- `index` - The index at which the brush stroke shall be inserted.

### appendBrushStroke()

Appends a brush stroke to a brush fill's strokes. A brush stroke belongs to one fill at a time.
Required scope: 'fill/change'

```typescript
appendBrushStroke(id: DesignBlockId, strokeId: DesignBlockId): void
```

**Parameters:**
- `id` - The brush fill to update.
- `strokeId` - The brush stroke to append.

### removeBrushStroke()

Removes the brush stroke at a given index from a brush fill and destroys it.
Required scope: 'fill/change'

```typescript
removeBrushStroke(id: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The brush fill to update.
- `index` - The index of the brush stroke to remove.

### setBrushStrokePoints()

Sets the points of a brush stroke, in the content space of its fill. A position keeps 1/4096 of the fill's
resolution, and a pressure keeps 1/255. A stroke without a fill stores its points against a resolution of
1024 x 1024.

```typescript
setBrushStrokePoints(id: DesignBlockId, points: BrushPoint[]): void
```

**Parameters:**
- `id` - The brush stroke to update.
- `points` - The points in px. `pressure` is from 0 to 1 and defaults to 1. `t` is the time since the stroke
started, in ms, and defaults to 0.

### getBrushStrokePoints()

Gets the points of a brush stroke, in the content space of its fill.

```typescript
getBrushStrokePoints(id: DesignBlockId): Required<BrushPoint>[]
```

**Parameters:**
- `id` - The brush stroke to query.

**Returns:** The points in px, with the pressure from 0 to 1 and the time since the stroke started in ms.

## Block Brush

### supportsBrushTarget()

Checks whether a block supports a brush area.
A graphic or a page with an image fill supports every area. A page with a color or gradient fill supports
`Paint` and `Mask`. A graphic with a brush fill supports `Paint` and `Mask`, and one with a video fill `Paint`,
`Mask` and `Adjust`. Other blocks support none.
```javascript
if (engine.block.supportsBrushTarget(photo, 'Retouch')) {
  // Show the retouch tools.
}
```

```typescript
supportsBrushTarget(id: DesignBlockId, area: BrushArea): boolean
```

**Parameters:**
- `id` - The block to query.
- `area` - The brush area.

**Returns:** True if the block supports the area.

### getBrushTarget()

Gets the brush fill that holds the strokes of a brush area of a block.
`Paint` and `Retouch` strokes belong to the block: they move, crop, duplicate and delete with it. A brush fill
block paints into its own fill. `Mask` strokes are in the brush block that is the block's matte. On a page
they belong to the page and erase its fill, not its children. `Adjust` strokes are the mask of one effect of the
block, which then applies only where they cover it.
```javascript
const paint = engine.block.getBrushTarget(photo, 'Paint', { create: true });
const blurMask = engine.block.getBrushTarget(photo, 'Adjust', { effect: 'blur', create: true });
```

```typescript
getBrushTarget(id: DesignBlockId,
    area: BrushArea,
    options?: { effect?: BrushTargetEffect; create?: boolean }): DesignBlockId | null
```

**Parameters:**
- `id` - The block.
- `area` - The brush area.
- `options` - `effect`: for `Adjust`, the effect type as `createEffect` takes it, or `'blur'` for the blur of
the block. It can also be a preset: `'sharpen'`, `'dodge'`, `'burn'`, `'saturation'`, `'desaturation'` or
`'temperature'`. Each preset makes an effect and a mask of its own.
`create`: whether to make the target when the block has none. Defaults to false.
A target made before the block's image has loaded gets a placeholder resolution. It takes the image size when the
image loads, and its strokes keep their place on the frame. Read the resolution again before placing points.

**Returns:** The brush fill, or null when the block has none and `create` is false.

### listBrushTargets()

Lists the brush targets that a block has: `Paint`, `Mask`, the `Adjust` targets in effect order and `Retouch`.

```typescript
listBrushTargets(id: DesignBlockId): BrushTarget[]
```

**Parameters:**
- `id` - The block to query.

**Returns:** The targets, empty for a block without any.

### removeBrushTarget()

Removes the brush target of an area from a block, with its strokes.
`Mask` removes the matte and destroys its brush block, or on a page its strokes. `Adjust` removes the mask of the
effect and keeps the effect. `Paint` on a brush fill block removes its strokes. A block without the target stays as
it is.

```typescript
removeBrushTarget(id: DesignBlockId,
    area: BrushArea,
    options?: { effect?: BrushTargetEffect }): void
```

**Parameters:**
- `id` - The block.
- `area` - The brush area.
- `options` - `effect`: for `Adjust`, the effect type, or `'blur'`.

### placeBrushResult()

Places the result of an image pipeline above a block, without changing the block. The new graphic has the
position, size, rotation, crop and fill mode of the block and an image fill of the URI. On a page, it lies on the
page at its top left corner, under the page's children.
The placement is one undo step of its own.

```typescript
placeBrushResult(id: DesignBlockId, uri: string): DesignBlockId
```

**Parameters:**
- `id` - A graphic or a page with an image fill.
- `uri` - The URI of the result image.

**Returns:** The new block.

### exportBrushInputs()

Exports what an image pipeline needs from a block, as PNG images in one pixel grid: the fill space of the block's
target of the area.
- `paint`: the target's Paint-mode strokes on transparent.
- `mask`: its coverage as grey on black. `dilate` grows it, then `feather` softens it.
- `composite`: the block's image with its Retouch and Paint strokes, without effects.
- `image`: the block's image.
The call waits for the block's resources as an export does, and for the tip images and base mask of
the target of `area`. It stops waiting after the setting `exportPendingTimeoutSeconds`, 60 s by default.
A tip image that fails to load draws the round tip. A base mask that fails to load ends the call with the
error of the target.
```javascript
const { mask, image } = await engine.block.exportBrushInputs(photo, {
  area: 'Mask',
  parts: ['mask', 'image'],
  dilate: 4,
  feather: 8
});
```

```typescript
exportBrushInputs(id: DesignBlockId,
    options: BrushInputsOptions): Promise<Partial<Record<BrushInputPart, Blob>>>
```

**Parameters:**
- `id` - A block that supports the area.
- `options` - The area (default `'Paint'`), the parts, the size (default: the fill resolution), the mask's
`dilate` and `feather` radii in px of the fill (default 0), and an `abortSignal` that cancels the export.

**Returns:** A promise that resolves with one PNG blob per requested part.

### pickColor()

Picks the colour that a block shows at a point: its fill with its brush strokes, effects and opacity. The block
renders on its own, at one pixel per unit of its frame, so blocks above or below it do not count.
The call renders the block as an export does, which can take as long as an export of the block.
```javascript
const color = await engine.block.pickColor(photo, 120, 80);
engine.editor.setSettingColor('brush/color', color);
```

```typescript
pickColor(id: DesignBlockId, x: number, y: number): Promise<RGBAColor>
```

**Parameters:**
- `id` - The block to pick from.
- `x` - The horizontal position in the block's frame, from 0 to its width.
- `y` - The vertical position in the block's frame, from 0 to its height.

**Returns:** A promise that resolves with the colour in sRGB, with the alpha where the block is transparent.

## Block Masks

Cut blocks down to the shapes of their masks.

### getBlockPointAtScreenPoint()

Maps a point on the screen into the local design units of a block, as the editor draws the block.
Pass the result to `getFillImagePoint`, for example from a pointer event.
The screen space is the one of `findBlocksAtScreenPoint`.
Note that this runs an internal update that lays out pending changes, because the result depends on the
laid-out frame.

```typescript
getBlockPointAtScreenPoint(id: DesignBlockId,
    x: number,
    y: number): { x: number; y: number }
```

**Parameters:**
- `id` - The block whose plane the point maps onto.
- `x` - The x coordinate of the point in screen space.
- `y` - The y coordinate of the point in screen space.

**Returns:** The point in the block's local design units. It can lie outside the block.

### getFillImagePoint()

Maps a point of a block to its position on the image of the block's image fill, through the crop.
(0, 0) is the top left corner of the image and (1, 1) the bottom right corner. Multiply by the pixel size of the
image to get the pixel, for example to send a clicked point to a segmentation service.
Note that this runs an internal update that lays out pending changes, because the result depends on the
laid-out frame.

```typescript
getFillImagePoint(id: DesignBlockId,
    point: { x: number; y: number }): { x: number; y: number }
```

**Parameters:**
- `id` - A block with an image fill.
- `point` - The point in the local design units of the block, as `getBlockPointAtScreenPoint` gives it.

**Returns:** The position on the image. A point outside the image gives a value outside [0, 1].

### createMask()

Creates a new mask block.
A mask cuts its block down to the area of the mask's shape. Give the mask a shape with `setShape`; a mask
without a shape has no effect. The shape is evaluated in the frame of the block that the mask is attached to.
The mask properties are `mask/mode`, `mask/opacity`, `mask/feather`, `mask/expansion` and `mask/inverted`.
```javascript
const mask = engine.block.createMask();
engine.block.setShape(mask, engine.block.createShape('ellipse'));
engine.block.appendMask(block, mask);
```

```typescript
createMask(): DesignBlockId
```

**Returns:** The created mask's handle.

### supportsMasks()

Checks if a block supports masks. Graphic, text and group blocks do.

```typescript
supportsMasks(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the block supports masks, false otherwise.

### getMasks()

Gets the masks of a block, in the order in which they combine.

```typescript
getMasks(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The block to query.

**Returns:** The masks of the block.

### insertMask()

Inserts a mask into a block's masks at a given index.
Required scope: 'layer/clipping'

```typescript
insertMask(id: DesignBlockId, maskId: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The block to mask.
- `maskId` - The mask to insert. A mask can be used by more than one block.
- `index` - The index in the range [0, number of masks]. The masks combine in the order of their indices.

### appendMask()

Appends a mask to a block's masks.
Required scope: 'layer/clipping'

```typescript
appendMask(id: DesignBlockId, maskId: DesignBlockId): void
```

**Parameters:**
- `id` - The block to mask.
- `maskId` - The mask to append. A mask can be used by more than one block.

### removeMask()

Removes the mask at the given index from a block's masks. The mask block is not destroyed.
Required scope: 'layer/clipping'

```typescript
removeMask(id: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The block to remove the mask from.
- `index` - The index of the mask.

## Block Layout

Structure designs by positioning, sizing, layering, aligning, and distributing blocks.

### isTransformLocked()

Gets the transform-locked state of a block.
If true, the block's transform can't be changed. The lock covers the static
transform: keyframe tracks on the position, rotation, size, scale, anchor or
skew still animate a locked block.

```typescript
isTransformLocked(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if transform locked, false otherwise.

### isLineOrigin()

Checks whether a graphic block originated as a line shape. Survives the
line's conversion to a vector path during vector-edit; resets only when
the shape is replaced by a non-line shape via `setShape`.

```typescript
isLineOrigin(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if the block originated as a line shape, false otherwise.

### setTransformLocked()

Sets the transform-locked state of a block.

```typescript
setTransformLocked(id: DesignBlockId, locked: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `locked` - Whether the block's transform should be locked.

### getPositionX()

Gets the X position of a block.
The position is the block's local origin: the top-left corner of its untransformed frame, in
the coordinate space of its parent. Rotation turns the block, and a flip mirrors it, around the
center of its frame. So for a rotated or flipped block, the position is not the visual left
edge. Use `getGlobalBoundingBoxX` for the axis-aligned visual bounds.

```typescript
getPositionX(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The value of the x position.

### getPositionXMode()

Gets the mode for the block's X position.
On a page slice the mode is 'Auto', because the page sets its position.

```typescript
getPositionXMode(id: DesignBlockId): PositionXMode
```

**Parameters:**
- `id` - The block to query.

**Returns:** The current mode for the x position: 'Absolute' or 'Percent'.

### getPositionY()

Gets the Y position of a block.
The position is the block's local origin: the top-left corner of its untransformed frame, in
the coordinate space of its parent. Rotation turns the block, and a flip mirrors it, around the
center of its frame. So for a rotated or flipped block, the position is not the visual top
edge. Use `getGlobalBoundingBoxY` for the axis-aligned visual bounds.

```typescript
getPositionY(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The value of the y position.

### getPositionYMode()

Gets the mode for the block's Y position.
On a page slice the mode is 'Auto', because the page sets its position.

```typescript
getPositionYMode(id: DesignBlockId): PositionYMode
```

**Parameters:**
- `id` - The block to query.

**Returns:** The current mode for the y position: 'Absolute' or 'Percent'.

### setPositionX()

Sets the X position of a block.
The position refers to the block's local space, relative to its parent with the origin at the top left.
A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one.
```javascript
engine.block.setPositionX(block, 0.25);
```

```typescript
setPositionX(id: DesignBlockId, value: number): void
```

**Parameters:**
- `id` - The block to update.
- `value` - The value of the x position.

### setPositionXMode()

Sets the mode for the block's X position.
```javascript
engine.block.setPositionXMode(block, 'Percent');
```
A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one.

```typescript
setPositionXMode(id: DesignBlockId, mode: PositionXMode): void
```

**Parameters:**
- `id` - The block to update.
- `mode` - The x position mode: 'Absolute' or 'Percent'.

### setPositionY()

Sets the Y position of a block.
The position refers to the block's local space, relative to its parent with the origin at the top left.
A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one.
```javascript
engine.block.setPositionY(block, 0.25);
```

```typescript
setPositionY(id: DesignBlockId, value: number): void
```

**Parameters:**
- `id` - The block to update.
- `value` - The value of the y position.

### setPositionYMode()

Sets the mode for the block's Y position.
```javascript
engine.block.setPositionYMode(block, 'Absolute');
```
A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one.

```typescript
setPositionYMode(id: DesignBlockId, mode: PositionYMode): void
```

**Parameters:**
- `id` - The block to update.
- `mode` - The y position mode: 'Absolute' or 'Percent'.

### setAlwaysOnTop()

Sets a block to always be rendered on top of its siblings.
If true, this block's sorting order is automatically adjusted to be higher than all other siblings without this property.
A page slice fails with `BLOCK.TYPE_CANNOT_BE_ARRANGED`, because its place in the page is its reading order.

```typescript
setAlwaysOnTop(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - the block to update.
- `enabled` - whether the block shall be always-on-top.

### setAlwaysOnBottom()

Sets a block to always be rendered below its siblings.
If true, this block's sorting order is automatically adjusted to be lower than all other siblings without this property.
A page slice fails with `BLOCK.TYPE_CANNOT_BE_ARRANGED`, because its place in the page is its reading order.

```typescript
setAlwaysOnBottom(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - the block to update.
- `enabled` - whether the block shall always be below its siblings.

### isAlwaysOnTop()

Checks if a block is set to always be on top.

```typescript
isAlwaysOnTop(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - the block to query.

**Returns:** true if the block is set to be always-on-top, false otherwise.

### isAlwaysOnBottom()

Checks if a block is set to always be on the bottom.

```typescript
isAlwaysOnBottom(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - the block to query.

**Returns:** true if the block is set to be always-on-bottom, false otherwise.

### bringToFront()

Brings a block to the front of its siblings.
Updates the sorting order so that the given block has the highest sorting order.
With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it
passes.

```typescript
bringToFront(id: DesignBlockId): void
```

**Parameters:**
- `id` - The id of the block to bring to the front.

### sendToBack()

Sends a block to the back of its siblings.
Updates the sorting order so that the given block has the lowest sorting order.
With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it
passes.

```typescript
sendToBack(id: DesignBlockId): void
```

**Parameters:**
- `id` - The id of the block to send to the back.

### bringForward()

Brings a block one layer forward.
Updates the sorting order to be higher than its next sibling.
With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it
passes.

```typescript
bringForward(id: DesignBlockId): void
```

**Parameters:**
- `id` - The id of the block to bring forward.

### sendBackward()

Sends a block one layer backward.
Updates the sorting order to be lower than its previous sibling.
With API scope enforcement enabled, reordering a page requires `layer/move` on that page and on every page that it
passes.

```typescript
sendBackward(id: DesignBlockId): void
```

**Parameters:**
- `id` - The id of the block to send backward.

### getRotation()

Gets the rotation of a block in the scene's angle unit (radians by default).
The angle unit is configured via `engine.scene.setAngleUnit()`.

```typescript
getRotation(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The block's rotation around its center in the scene's angle unit (radians by default).

### setRotation()

Sets the rotation of a block in the scene's angle unit (radians by default).
Rotation is applied around the block's center. The angle unit is configured via
`engine.scene.setAngleUnit()`.
With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that
it reads has no layout yet, as right after an undo.
It reads the block, the members of a group and each transform parent. That update also lays out
every other pending change.

```typescript
setRotation(id: DesignBlockId, radians: number): void
```

**Parameters:**
- `id` - The block to update.
- `radians` - The new rotation in the scene's angle unit (radians by default).

### getWidth()

Gets the width of a block in the current width mode.
```javascript
const width = engine.block.getWidth(block);
```

```typescript
getWidth(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The value of the block's width.

### getWidthMode()

Gets the mode for the block's width.
```javascript
const widthMode = engine.block.getWidthMode(block);
```

```typescript
getWidthMode(id: DesignBlockId): WidthMode
```

**Parameters:**
- `id` - The block to query.

**Returns:** The current mode for the width: 'Absolute', 'Percent' or 'Auto'.

### getHeight()

Gets the height of a block in the current height mode.
```javascript
const height = engine.block.getHeight(block);
```

```typescript
getHeight(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The value of the block's height.

### getHeightMode()

Gets the mode for the block's height.
```javascript
const heightMode = engine.block.getHeightMode(block);
```

```typescript
getHeightMode(id: DesignBlockId): HeightMode
```

**Parameters:**
- `id` - The block to query.

**Returns:** The current mode for the height: 'Absolute', 'Percent' or 'Auto'.

### setWidth()

Sets the width of a block in the current width mode.
If the crop is maintained, the crop values will be automatically adjusted.
A width in the mode `Auto` of a block with a compound shape stretches the shape. The mode stays `Auto`.
A new width of a page with page slices goes to its last page slice on a horizontal axis.
On a vertical axis, it goes to every page slice. A page slice that this shrinks stops at 25 pixels at the DPI of
the scene. So the page can end up wider than asked. A width of 0 or less on a page slice fails with
`BLOCK.PAGE_SLICE_SIZE_INVALID`.
A page with page slices and its page slices change their size together. So the call fails while one of them has
a locked transform or does not allow the scope 'layer/resize'.
```javascript
engine.block.setWidth(block, 2.5, true);
```

```typescript
setWidth(id: DesignBlockId, value: number, maintainCrop?: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `value` - The new width of the block.
- `maintainCrop` - Whether or not the crop values, if available, should be automatically adjusted.
A Percent size, left or top stays Percent.

### setWidthMode()

Sets the mode for the block's width.
The Auto mode on a linked text block that has a next linked block fails with `BLOCK.LINKED_TEXT_BLOCK_NOT_LAST`.
A switch between Absolute and Percent keeps the stored width and reads it in the new mode. Set the width
after the mode, without `maintainCrop`: otherwise the crop is adjusted from the size that the old number has
in the new mode. `setSize` changes the mode and the size in one call.
```javascript
engine.block.setWidthMode(block, 'Percent');
```
A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with `BLOCK.PAGE_SLICE_SIZE_MODE_INVALID`.
A block whose shape is a compound shape keeps its laid-out width when its width leaves the Auto mode. Note that
this triggers an internal update.

```typescript
setWidthMode(id: DesignBlockId, mode: WidthMode): void
```

**Parameters:**
- `id` - The block to update.
- `mode` - The width mode: 'Absolute', 'Percent' or 'Auto'.

### setHeight()

Sets the height of a block in the current height mode.
If the crop is maintained, the crop values will be automatically adjusted.
A height in the mode `Auto` of a block with a compound shape stretches the shape. The mode stays `Auto`.
A new height of a page with page slices goes to every page slice on a horizontal axis.
On a vertical axis, it goes to the last page slice. A page slice that this shrinks stops at 25 pixels at the
DPI of the scene. So the page can end up higher than asked. A height of 0 or less on a page slice fails
with `BLOCK.PAGE_SLICE_SIZE_INVALID`.
A page with page slices and its page slices change their size together. So the call fails while one of them has
a locked transform or does not allow the scope 'layer/resize'.
```javascript
engine.block.setHeight(block, 0.5);
engine.block.setHeight(block, 2.5, true);
```

```typescript
setHeight(id: DesignBlockId, value: number, maintainCrop?: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `value` - The new height of the block.
- `maintainCrop` - Whether or not the crop values, if available, should be automatically adjusted.
A Percent size, left or top stays Percent.

### setHeightMode()

Sets the mode for the block's height.
The Auto mode on a linked text block that has a next linked block fails with `BLOCK.LINKED_TEXT_BLOCK_NOT_LAST`.
A switch between Absolute and Percent keeps the stored height and reads it in the new mode. Set the height
after the mode, without `maintainCrop`: otherwise the crop is adjusted from the size that the old number has
in the new mode. `setSize` changes the mode and the size in one call.
```javascript
engine.block.setHeightMode(block, 'Percent');
```
A page slice, and a page that holds page slices, take only the Absolute mode. Another mode fails with `BLOCK.PAGE_SLICE_SIZE_MODE_INVALID`.
A block whose shape is a compound shape keeps its laid-out height when its height leaves the Auto mode. Note that
this triggers an internal update.

```typescript
setHeightMode(id: DesignBlockId, mode: HeightMode): void
```

**Parameters:**
- `id` - The block to update.
- `mode` - The height mode: 'Absolute', 'Percent' or 'Auto'.

### getFrameX()

Gets the final calculated X position of a block's frame.
The position is only available after an internal update loop.
```javascript
const frameX = engine.block.getFrameX(block);
```

```typescript
getFrameX(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The layout position on the x-axis.

### getFrameY()

Gets the final calculated Y position of a block's frame.
The position is only available after an internal update loop.
```javascript
const frameY = engine.block.getFrameY(block);
```

```typescript
getFrameY(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The layout position on the y-axis.

### getFrameWidth()

Gets the final calculated width of a block's frame.
The width is only available after an internal update loop.
```javascript
const frameWidth = engine.block.getFrameWidth(block);
```

```typescript
getFrameWidth(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The layout width.

### getFrameHeight()

Gets the final calculated height of a block's frame.
The height is only available after an internal update loop.
```javascript
const frameHeight = engine.block.getFrameHeight(block);
```

```typescript
getFrameHeight(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block to query.

**Returns:** The layout height.

### hasTransformAnchor()

Checks whether a block has its own anchor.
Setting `transform/anchor/x` or `transform/anchor/y`, even to 0, or giving one of them keyframes, gives a block
an anchor. A `rotation` keyframe track turns a block with an anchor around the anchor, and a block without one
around its frame center, as `setRotation` does.

```typescript
hasTransformAnchor(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - A graphic, text, caption or group block.

**Returns:** Whether the block has an anchor.

### setCornerPin()

Pins the four corners of a block's frame onto a quad, so the block draws in perspective.
The block keeps its position, size and rotation. The quad is stored in the `transform/cornerPin` properties as
fractions of the frame, so a later resize keeps its shape.
Note that this call performs an internal update to resolve the block's layout, as `setFlipHorizontal` does.
Required scope: 'layer/resize'

```typescript
setCornerPin(id: DesignBlockId, quad: number[]): void
```

**Parameters:**
- `id` - The graphic, text or caption block to pin.
- `quad` - The corners in the parent's coordinates, in the order top left, top right, bottom right, bottom
left, as one flat list of 8 numbers, `x` then `y` for each corner. The quad must be strictly convex: no crossing edges, no inward corner, no three corners
on a line.

### getCornerPin()

Gets the quad that a block's frame corners are pinned onto.
Note that this call performs an internal update to resolve the block's layout, as `setFlipHorizontal` does.

```typescript
getCornerPin(id: DesignBlockId): number[]
```

**Parameters:**
- `id` - The graphic, text or caption block to query.

**Returns:** The corners in the parent's coordinates, in the order top left, top right, bottom right, bottom left,
as one flat list of 8 numbers, `x` then `y` for each corner. Without a pin, they are the corners of the frame.

### resetCornerPin()

Puts a block's corner pin back onto the corners of its frame.
Required scope: 'layer/resize'

```typescript
resetCornerPin(id: DesignBlockId): void
```

**Parameters:**
- `id` - The graphic, text or caption block to reset.

### hasCornerPin()

Checks whether a block's corner pin moves any corner away from its frame.

```typescript
hasCornerPin(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True when a corner pin warps the block. False for a block type that has no corner pin.

### getGlobalBoundingBoxX()

Gets the X position of the block's global bounding box.
The position is in the scene's global coordinate space, with the origin at the top left.
A block with a transform parent is placed where its transform parents are at the current playback time.
Its own transform stays static, like that of every other block. For such a block the call evaluates the
animations of its transform parents at that time.
```javascript
const globalX = engine.block.getGlobalBoundingBoxX(block);
```

```typescript
getGlobalBoundingBoxX(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose bounding box should be calculated.

**Returns:** The x coordinate of the axis-aligned bounding box.

### getGlobalBoundingBoxY()

Gets the Y position of the block's global bounding box.
The position is in the scene's global coordinate space, with the origin at the top left.
A block with a transform parent is placed where its transform parents are at the current playback time.
Its own transform stays static, like that of every other block. For such a block the call evaluates the
animations of its transform parents at that time.
```javascript
const globalY = engine.block.getGlobalBoundingBoxY(block);
```

```typescript
getGlobalBoundingBoxY(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose bounding box should be calculated.

**Returns:** The y coordinate of the axis-aligned bounding box.

### getGlobalBoundingBoxWidth()

Gets the width of the block's global bounding box.
The width is in the scene's global coordinate space.
A block with a transform parent is placed where its transform parents are at the current playback time.
Its own transform stays static, like that of every other block. For such a block the call evaluates the
animations of its transform parents at that time.
```javascript
const globalWidth = engine.block.getGlobalBoundingBoxWidth(block);
```

```typescript
getGlobalBoundingBoxWidth(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose bounding box should be calculated.

**Returns:** The width of the axis-aligned bounding box.

### getGlobalBoundingBoxHeight()

Gets the height of the block's global bounding box.
The height is in the scene's global coordinate space.
A block with a transform parent is placed where its transform parents are at the current playback time.
Its own transform stays static, like that of every other block. For such a block the call evaluates the
animations of its transform parents at that time.
```javascript
const globalHeight = engine.block.getGlobalBoundingBoxHeight(block);
```

```typescript
getGlobalBoundingBoxHeight(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose bounding box should be calculated.

**Returns:** The height of the axis-aligned bounding box.

### getScreenSpaceBoundingBoxXYWH()

Gets the screen-space bounding box for a set of blocks.
A subshape of a block in the scene, at any depth of nested compound shapes, counts with the box in which the block
draws it.
```javascript
const boundingBox = engine.block.getScreenSpaceBoundingBoxXYWH([block]);
```

```typescript
getScreenSpaceBoundingBoxXYWH(ids: DesignBlockId[]): XYWH
```

**Parameters:**
- `ids` - The block to query.

**Returns:** The position and size of the bounding box.

### findBlocksAtScreenPoint()

Finds the blocks under a point on the screen, as a click there would hit them.
The screen space is the one of `getScreenSpaceBoundingBoxXYWH`. Hidden and generated blocks are not hit. A
transparent pixel or a bounding box hit sorts behind a conclusive hit.
```javascript
const [x, y] = engine.block.getScreenSpaceBoundingBoxXYWH([block]);
const hits = engine.block.findBlocksAtScreenPoint(x + 1, y + 1);
```

```typescript
findBlocksAtScreenPoint(x: number, y: number): DesignBlockId[]
```

**Parameters:**
- `x` - The x coordinate of the point in screen space.
- `y` - The y coordinate of the point in screen space.

**Returns:** The hit blocks, front-most first, pages included.

### addScreenAnchor()

Tracks a point of a block on screen, for a control that the app draws over the canvas.
After each update, `onScreenAnchorsChanged` gets the positions of the anchors that moved or changed their
state, in the frame that the engine drew. The first position of a new anchor comes with the
next update. The engine does not save anchors with the scene, and undo does not change them.
An anchor stays on its block when a loaded scene has that block. Otherwise it comes once with the state
`Removed`.
The anchors follow the depth and the page camera of the block, also when a track animates them. They follow its
keyframes and other animations as the engine draws them, only in a scene without depth, corner pins or a page
camera view. Otherwise they stay where the layout places the block, as the selection frame does.
```javascript
// A button 8 units below the bottom center of a page.
const anchor = engine.block.addScreenAnchor(page, 0.5, 1, 0, 8);
```

```typescript
addScreenAnchor(id: DesignBlockId,
    x: number,
    y: number,
    offsetX?: number | null,
    offsetY?: number | null): ScreenAnchor
```

**Parameters:**
- `id` - The block to track. It must be part of the scene and have a frame.
- `x` - The horizontal position of the anchor point in the block frame: 0 is its left edge, 1 its right edge.
A value outside 0 to 1 gives a point outside the block. The point turns and scales with the block.
- `y` - The vertical position of the anchor point: 0 is the top edge of the block, 1 its bottom edge.
- `offsetX` - Added to the anchor point on screen, in the screen space of `getScreenSpaceBoundingBoxXYWH`.
So a control keeps its distance to the block at each zoom level. Defaults to 0.
- `offsetY` - Added to the anchor point on screen, in the same screen space. Defaults to 0.

**Returns:** The handle of the anchor.

### removeScreenAnchor()

Stops tracking a screen anchor. The subscribers get no update for it.
```javascript
engine.block.removeScreenAnchor(anchor);
```

```typescript
removeScreenAnchor(anchor: ScreenAnchor): void
```

**Parameters:**
- `anchor` - The handle that `addScreenAnchor` returned.

### alignHorizontally()

Aligns blocks horizontally.
Aligns multiple blocks within their bounding box or a single block to its parent.
On a page with page slices, a single block aligns to the page slice that holds it.
A block that crosses a fold or does not fit in its page slice aligns to the whole page.
A block with `spansPageSlices` set also aligns to the whole page.

```typescript
alignHorizontally(ids: DesignBlockId[],
    horizontalBlockAlignment: TextHorizontalAlignment): void
```

**Parameters:**
- `ids` - A non-empty array of block ids.
- `horizontalBlockAlignment` - How they should be aligned: 'Left', 'Right', or 'Center'.

### alignVertically()

Aligns blocks vertically.
Aligns multiple blocks within their bounding box or a single block to its parent.
On a page with page slices, a single block aligns to the page slice that holds it.
A block that crosses a fold or does not fit in its page slice aligns to the whole page.
A block with `spansPageSlices` set also aligns to the whole page.

```typescript
alignVertically(ids: DesignBlockId[],
    verticalBlockAlignment: TextVerticalAlignment): void
```

**Parameters:**
- `ids` - A non-empty array of block ids.
- `verticalBlockAlignment` - How they should be aligned: 'Top', 'Bottom', or 'Center'.

### distributeHorizontally()

Distributes blocks horizontally with even spacing.
Distributes multiple blocks horizontally within their bounding box.

```typescript
distributeHorizontally(ids: DesignBlockId[]): void
```

**Parameters:**
- `ids` - A non-empty array of block ids.

### distributeVertically()

Distributes blocks vertically with even spacing.
Distributes multiple blocks vertically within their bounding box.

```typescript
distributeVertically(ids: DesignBlockId[]): void
```

**Parameters:**
- `ids` - A non-empty array of block ids.

### fillParent()

Resizes and positions a block to fill its parent.
The crop values of the block are reset if it can be cropped. A block that follows a transform parent stops
following it.
A page slice takes its position from its page, so the call fails with `BLOCK.POSITION_PARENT_CONTROLLED` on one.
A page with page slices and its page slices change their size together. So the call fails while one of them has
a locked transform or does not allow the scope 'layer/resize'.

```typescript
fillParent(id: DesignBlockId): void
```

**Parameters:**
- `id` - The block that should fill its parent.

### resizeContentAware()

Resizes blocks while adjusting content to fit.
The content of the blocks is automatically adjusted to fit the new dimensions.
Full-page blocks are resized to remain as full-page afterwards, while the blocks that are not full-page get resized as a group to the same scale factor and centered.
A page with page slices scales every page slice by one factor.
Full-page blocks still fill the spread. Other content uses one scale factor.
It stays relative to the center of its page slice.
A page slice returns an error. Use `resizePageSlicesContentAware` for it.
A spread with a zero width or height returns an error.
A page with page slices and its page slices change their size together. So the call fails while one of them has
a locked transform or does not allow the scope 'layer/resize'.
```javascript
const pages = engine.scene.getPages();
engine.block.resizeContentAware(pages, width: 100.0, 100.0);
```
Performs an internal update to lay out pending changes, also with the setting `features/implicitUpdatesEnabled`
off. A block with no layout on a page that single page mode hides returns an error.

```typescript
resizeContentAware(ids: DesignBlockId[], width: number, height: number): void
```

**Parameters:**
- `ids` - The blocks to resize.
- `width` - The new width of the blocks.
- `height` - The new height of the blocks.

### resizePageSlicesContentAware()

Resizes the given page slices, or each page slice of the given pages, to a size, and scales their content with them.
The content of each page slice scales with its own page slice, as for a fixed size page preset.
A page without page slices takes the size, as for `resizeContentAware`.
A width or height that is left out, or `null`, keeps the value of each page slice. So the page slices of a row
keep different widths, and those of a column different heights. With both left out, nothing changes.
Pages without page slices share one content scale when both sides are set, as for `resizeContentAware`. With a
side left out, each of them scales its content by its own factor, also when their new sizes are equal.
A hidden page slice takes the size too, and keeps its room in the page.
A single page slice takes the size too. The other page slices of its page then get only the side that they share.
That is the height in a row and the width in a column. Their content scales with them. A listed page includes all
its page slices. A block that is neither a page nor a page slice returns an error.
A page with page slices and its page slices change their size together. So the call fails while one of them has
a locked transform or does not allow the scope 'layer/resize'.
```javascript
// Each page of the spread becomes 210 wide and keeps its height.
engine.block.resizePageSlicesContentAware([spread], { width: 210 });
// Only the first page of the spread becomes 210 wide.
const [firstPage] = engine.block.getPageSlices(spread);
engine.block.resizePageSlicesContentAware([firstPage], { width: 210 });
```
Performs an internal update to lay out pending changes, also with the setting `features/implicitUpdatesEnabled`
off. A block with no layout on a page that single page mode hides returns an error.

```typescript
resizePageSlicesContentAware(ids: DesignBlockId[],
    size: {
      width?: number | null;
      height?: number | null;
    }): void
```

**Parameters:**
- `ids` - The pages or page slices to resize.
- `size` - The new width and height of each page slice. Leave out a side to keep it.

### scale()

Scales a block and its children proportionally.
This updates the position, size and style properties (e.g. stroke width) of
the block and its children around the specified anchor point.
With the setting `features/implicitUpdatesEnabled` off, the call updates only when a block that
it reads has no layout yet, as right after an undo.
It reads the block, every child of it and each transform parent. That update also lays out
every other pending change.
```javascript
// Scale a block to double its size, anchored at the center.
engine.block.scale(block, 2.0, 0.5, 0.5);
```
Scaling a page slice changes its size, and the page places its page slices again.
A scale of 0 or less on a page slice fails with `BLOCK.PAGE_SLICE_SIZE_INVALID`.
A page with page slices and its page slices change their size together. So the call fails while one of them has
a locked transform or does not allow the scope 'layer/resize'.

```typescript
scale(id: DesignBlockId,
    scale: number,
    anchorX?: number,
    anchorY?: number): void
```

**Parameters:**
- `id` - The block that should be scaled.
- `scale` - The scale factor to be applied to the current properties of the block.
- `anchorX` - The relative position along the width of the block around which the scaling should occur (0=left, 0.5=center, 1=right). Defaults to 0.
- `anchorY` - The relative position along the height of the block around which the scaling should occur (0=top, 0.5=center, 1=bottom). Defaults to 0.

## Helper

Convenient high-level functions that combine multiple operations into single, easy-to-use methods for common tasks like adding media, applying effects, and positioning blocks.

### setSize()

Update a block's size.
A size mode of Auto on a linked text block that has a next linked block fails with
`BLOCK.LINKED_TEXT_BLOCK_NOT_LAST`.
The size of a group is always Absolute: a group takes `width` and `height` in design units and no `sizeMode`.
A group keeps its aspect ratio, so `height` decides its size.
A width or a height of 0 or less on a page slice fails with `BLOCK.PAGE_SLICE_SIZE_INVALID`.
A page with page slices and its page slices change their size together. So the call fails while one of them has
a locked transform or does not allow the scope 'layer/resize'.

```typescript
setSize(id: DesignBlockId,
    width: number,
    height: number,
    options?: {
      maintainCrop?: boolean;
      sizeMode?: SizeMode;
    }): void
```

**Parameters:**
- `id` - The block to update.
- `width` - The new width of the block, in `sizeMode` if it is set and in the block's width mode otherwise.
- `height` - The new height of the block, in `sizeMode` if it is set and in the block's height mode
  otherwise.
- `options` - Optional parameters for the size. Properties:
  - `maintainCrop` - Whether or not the crop values, if available, should be automatically adjusted.
    A Percent size, left or top stays Percent. With a `sizeMode`, the crop is adjusted from the frame that the
    block has before the call. The call can run an internal update before it changes the block.
  - `sizeMode` - The size mode: Absolute, Percent or Auto. `width` and `height` are in this mode. Auto holds
    no size, so `width` and `height` make both axes Absolute again. The axes of a block with a
    compound shape stay Auto.

### setPosition()

Update a block's position.

```typescript
setPosition(id: DesignBlockId,
    x: number,
    y: number,
    options?: {
      positionMode?: PositionMode;
    }): void
```

**Parameters:**
- `id` - The block to update.
- `x` - The new x position of the block.
- `y` - The new y position of the block.
- `options` - Optional parameters for the position. Properties:
  - `positionMode` - The position mode: absolute, percent or undefined.

### addImage()

Adds an image to the current page. The image will be automatically loaded
and sized appropriately. In Video mode, timeline and animation options can be applied.
Without `size`, the image is sized by the browser, or by the engine for formats that a registered
image codec decodes.

```typescript
addImage(url: string, options?: AddImageOptions): Promise<DesignBlockId>
```

**Parameters:**
- `url` - URL or path to the image file
- `options` - Configuration options for the image

**Returns:** Promise that resolves to the ID of the created image block

### addVideo()

Adds a video block to the current scene page. The video will be positioned and sized
according to the provided parameters. Timeline and animation effects can be applied.

```typescript
addVideo(url: string,
    width: number,
    height: number,
    options?: AddVideoOptions): Promise<DesignBlockId>
```

**Parameters:**
- `url` - URL or path to the video file
- `width` - Width of the video in scene design units
- `height` - Height of the video in scene design units
- `options` - Configuration options for the video

**Returns:** Promise that resolves to the ID of the created video block

### applyAnimation()

Applies an animation to a block.

```typescript
applyAnimation(block: DesignBlockId, animation?: AnimationOptions): void
```

**Parameters:**
- `block` - The ID of the block to apply the animation to
- `animation` - The animation configuration options

### applyDropShadow()

Applies a drop shadow effect to any block.

```typescript
applyDropShadow(block: DesignBlockId, options?: DropShadowOptions): void
```

**Parameters:**
- `block` - The ID of the block to apply the shadow to
- `options` - Shadow configuration options. If not provided, enables shadow with default settings

### generateThumbnailAtTimeOffset()

Generates a thumbnail image of the scene at a specific time.

```typescript
generateThumbnailAtTimeOffset(height: number, time: number): Promise<Blob>
```

**Parameters:**
- `height` - Height of the thumbnail in scene design units (maximum 512)
- `time` - Time position in seconds to capture the thumbnail

**Returns:** Promise that resolves to a Blob containing the PNG thumbnail image

### getBackgroundTrack()

Gets the background track of the current scene.
The background track is the track that determines the page duration.

```typescript
getBackgroundTrack(): DesignBlockId | null
```

**Returns:** The ID of the background track, or null if none exists

### moveToBackgroundTrack()

Moves a block to the background track.
This is useful for organizing content in video scenes where you want
certain elements to be part of the background layer.
The background track is the track that determines the page duration.
If no background track exists, one will be created automatically.

```typescript
moveToBackgroundTrack(block: DesignBlockId): void
```

**Parameters:**
- `block` - The ID of the block to move to the background track

## Block Hierarchies

Manage parent-child relationships and the scene graph structure.

### getParent()

Gets the parent of a block.

```typescript
getParent(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block to query.

**Returns:** The parent's handle or null if the block has no parent.

### setTransformParent()

Makes a block follow the transform of another block, or stops it from following one.
The block's position, rotation and scale are then read in the local space of the transform parent, so the block
moves with it. The block does not keep its place on screen when the link changes. Only the transform is
inherited: opacity, visibility and the stacking order still come from the block's own parent. A hidden block can
be a transform parent. When the transform parent is destroyed, the block stops following it. A block whose
transform is locked can neither get nor lose a link.
Required scope: 'layer/move'

```typescript
setTransformParent(id: DesignBlockId, parent: DesignBlockId | null): void
```

**Parameters:**
- `id` - The graphic or text block that follows.
- `parent` - The graphic or text block to follow, or `null` to remove the link.

### getTransformParent()

Gets the block whose transform a block follows.

```typescript
getTransformParent(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block to query.

**Returns:** The transform parent, or `null` if the block follows none.

### getOwningPageSlice()

Gets the page slice that owns a block on its page.
A page slice has no children, so the block is a child of the page, or of a group on the page. The page slice
under the center of the block owns it. On a fold, the earlier page slice owns it. A block outside the page
belongs to the nearest page slice. A block in a group belongs where its group does.
The call runs an internal update when the block has no frame. It does the same when the page has page slices
that no update laid out yet.

```typescript
getOwningPageSlice(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block to query.

**Returns:** The page slice, or `null` for a block that is not on a page with page slices. A page and a page slice
also give `null`.

### getPageSlices()

Gets the page slices of a page, in reading order.
The list holds hidden page slices too. It is the order of the page slices among the children of the page.

```typescript
getPageSlices(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The page to query.

**Returns:** The page slices. An empty list for a block without page slices.

### getChildren()

Gets all direct children of a block.
Children are sorted in their rendering order: Last child is rendered in front of other children.
For a scene that arranges its pages, the list leaves out the camera.

```typescript
getChildren(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The block to query.

**Returns:** A list of block ids.

### insertChild()

Inserts a child block at a specific index.
An audio, text or caption block takes no children, so a call with such a parent fails.
A move fails when it would put a block with a matte inside its matte source, or on another page than its source.
A camera can only be a child of its own scene, and it takes no children. A page slice takes no children, and it can
only be a child of a page with a rect shape. A video scene takes no page slice.
A page slice that a block load or `duplicate` returns holds the blocks that it was saved
with. The next update moves them onto the page, into the new place of the page slice.
A page slice that is larger across the axis than the page slices of its new page resizes them and the page. A
smaller one takes their size. So the call fails while a block that it resizes has a locked transform or does not
allow the scope 'layer/resize'.
The first page slice of a page gives the page its size across the axis, so the same holds for the page.
With API scope enforcement enabled, adding a page slice requires `spread/pageCount` on its spread. Transferring a
slice requires `spread/pageCount` on both spreads. Reordering or transferring a page requires `layer/move` on that
page and on every page that it passes in the reading order of the book. A new page passes no page. A page that
moves into or out of another page passes that page. A page that leaves the book passes every page of it.
A block that holds a page, such as a group, passes the same pages as that page.
For a scene that arranges its pages, the index counts the children without the camera.

```typescript
insertChild(parent: DesignBlockId, child: DesignBlockId, index: number): void
```

**Parameters:**
- `parent` - The block whose children should be updated.
- `child` - The child to insert. Can be an existing child of `parent`.
- `index` - The index to insert or move to.

### appendChild()

Appends a child block to a parent.
An audio, text or caption block takes no children, so a call with such a parent fails.
A move fails when it would put a block with a matte inside its matte source, or on another page than its source.
A camera can only be a child of its own scene, and it takes no children. A page slice takes no children, and it can
only be a child of a page with a rect shape. A video scene takes no page slice.
A page slice that a block load or `duplicate` returns holds the blocks that it was saved
with. The next update moves them onto the page, into the new place of the page slice.
A page slice that is larger across the axis than the page slices of its new page resizes them and the page. A
smaller one takes their size. So the call fails while a block that it resizes has a locked transform or does not
allow the scope 'layer/resize'.
The first page slice of a page gives the page its size across the axis, so the same holds for the page.
With API scope enforcement enabled, adding a page slice requires `spread/pageCount` on its spread. Transferring a
slice requires `spread/pageCount` on both spreads. Reordering or transferring a page requires `layer/move` on that
page and on every page that it passes in the reading order of the book. A new page passes no page. A page that
moves into or out of another page passes that page. A page that leaves the book passes every page of it.
A block that holds a page, such as a group, passes the same pages as that page.

```typescript
appendChild(parent: DesignBlockId, child: DesignBlockId): void
```

**Parameters:**
- `parent` - The block whose children should be updated.
- `child` - The child to insert. Can be an existing child of `parent`.

## Tables

### getRowCount()

Returns the number of row tracks.

```typescript
getRowCount(table: DesignBlockId): number
```

**Parameters:**
- `table` - The table block ID.

### getColumnCount()

Returns the number of column tracks.

```typescript
getColumnCount(table: DesignBlockId): number
```

**Parameters:**
- `table` - The table block ID.

### getTableCell()

Returns the cell’s content block. A covered coordinate resolves to the merged cell’s anchor.

```typescript
getTableCell(table: DesignBlockId,
    rowIndex: number,
    columnIndex: number): DesignBlockId
```

**Parameters:**
- `table` - The table block ID.
- `rowIndex` - The zero-based row coordinate.
- `columnIndex` - The zero-based column coordinate.

### getTableCellRowSpan()

Returns the row span of the cell, including from a covered coordinate.

```typescript
getTableCellRowSpan(table: DesignBlockId,
    rowIndex: number,
    columnIndex: number): number
```

**Parameters:**
- `table` - The table block ID.
- `rowIndex` - The zero-based row coordinate.
- `columnIndex` - The zero-based column coordinate.

### getTableCellColumnSpan()

Returns the column span of the cell, including from a covered coordinate.

```typescript
getTableCellColumnSpan(table: DesignBlockId,
    rowIndex: number,
    columnIndex: number): number
```

**Parameters:**
- `table` - The table block ID.
- `rowIndex` - The zero-based row coordinate.
- `columnIndex` - The zero-based column coordinate.

### insertTableRows()

Inserts rows before the given zero-based boundary. The last boundary appends.
New cells start empty and inherit styles from the previous row, or the next row when inserted at the start.

```typescript
insertTableRows(table: DesignBlockId,
    atRowIndex: number,
    rowCount: number): void
```

**Parameters:**
- `table` - The table block ID.
- `atRowIndex` - The zero-based row boundary.
- `rowCount` - The number of consecutive rows.

### appendTableRows()

Appends rows after the last row.
New cells start empty and inherit their styles from the last row.

```typescript
appendTableRows(table: DesignBlockId, rowCount: number): void
```

**Parameters:**
- `table` - The table block ID.
- `rowCount` - The number of consecutive rows.

### deleteTableRows()

Deletes consecutive rows starting at the given zero-based index.

```typescript
deleteTableRows(table: DesignBlockId,
    startRowIndex: number,
    rowCount: number): void
```

**Parameters:**
- `table` - The table block ID.
- `startRowIndex` - The zero-based index of the first row.
- `rowCount` - The number of consecutive rows.

### moveTableRows()

Moves consecutive rows. The zero-based destination is measured after removing the moved rows.

```typescript
moveTableRows(table: DesignBlockId,
    startRowIndex: number,
    rowCount: number,
    destinationRowIndex: number): void
```

**Parameters:**
- `table` - The table block ID.
- `startRowIndex` - The zero-based index of the first row.
- `rowCount` - The number of consecutive rows.
- `destinationRowIndex` - The destination row index after the move removes the selected rows.

### resizeTableRows()

Sets the minimum height in design units. Rows can still grow to fit their content.

```typescript
resizeTableRows(table: DesignBlockId,
    startRowIndex: number,
    rowCount: number,
    minRowHeight: number): void
```

**Parameters:**
- `table` - The table block ID.
- `startRowIndex` - The zero-based index of the first row.
- `rowCount` - The number of consecutive rows.
- `minRowHeight` - The minimum row height in design units.

### insertTableColumns()

Inserts columns before the given zero-based boundary. The last boundary appends.
New cells start empty and inherit styles from the previous column,
or the next column when inserted at the start.

```typescript
insertTableColumns(table: DesignBlockId,
    atColumnIndex: number,
    columnCount: number): void
```

**Parameters:**
- `table` - The table block ID.
- `atColumnIndex` - The zero-based column boundary.
- `columnCount` - The number of consecutive columns.

### appendTableColumns()

Appends columns after the last column.
New cells start empty and inherit their styles from the last column.

```typescript
appendTableColumns(table: DesignBlockId, columnCount: number): void
```

**Parameters:**
- `table` - The table block ID.
- `columnCount` - The number of consecutive columns.

### deleteTableColumns()

Deletes consecutive columns starting at the given zero-based index.

```typescript
deleteTableColumns(table: DesignBlockId,
    startColumnIndex: number,
    columnCount: number): void
```

**Parameters:**
- `table` - The table block ID.
- `startColumnIndex` - The zero-based index of the first column.
- `columnCount` - The number of consecutive columns.

### moveTableColumns()

Moves consecutive columns. The zero-based destination is measured after removing the moved columns.

```typescript
moveTableColumns(table: DesignBlockId,
    startColumnIndex: number,
    columnCount: number,
    destinationColumnIndex: number): void
```

**Parameters:**
- `table` - The table block ID.
- `startColumnIndex` - The zero-based index of the first column.
- `columnCount` - The number of consecutive columns.
- `destinationColumnIndex` - The destination column index after the move removes the selected columns.

### resizeTableColumns()

Sets the exact width in design units.

```typescript
resizeTableColumns(table: DesignBlockId,
    startColumnIndex: number,
    columnCount: number,
    columnWidth: number): void
```

**Parameters:**
- `table` - The table block ID.
- `startColumnIndex` - The zero-based index of the first column.
- `columnCount` - The number of consecutive columns.
- `columnWidth` - The column width in design units.

### mergeTableCells()

Merges a rectangle of complete cells. Start indices are zero-based and end indices are exclusive.

```typescript
mergeTableCells(table: DesignBlockId,
    startRowIndex: number,
    startColumnIndex: number,
    endRowIndexExclusive: number,
    endColumnIndexExclusive: number): void
```

**Parameters:**
- `table` - The table block ID.
- `startRowIndex` - The zero-based index of the first row.
- `startColumnIndex` - The zero-based index of the first column.
- `endRowIndexExclusive` - The exclusive row boundary.
- `endColumnIndexExclusive` - The exclusive column boundary.

### unmergeTableCell()

Restores the constituent cells of a merged cell. A covered coordinate resolves to the same merged cell.

```typescript
unmergeTableCell(table: DesignBlockId,
    rowIndex: number,
    columnIndex: number): void
```

**Parameters:**
- `table` - The table block ID.
- `rowIndex` - The zero-based row coordinate.
- `columnIndex` - The zero-based column coordinate.

### splitTableCell()

Splits the cell at a zero-based coordinate into parts along the `row` or `column` axis.

```typescript
splitTableCell(table: DesignBlockId,
    rowIndex: number,
    columnIndex: number,
    axis: 'row' | 'column',
    partCount: number): void
```

**Parameters:**
- `table` - The table block ID.
- `rowIndex` - The zero-based row coordinate.
- `columnIndex` - The zero-based column coordinate.
- `axis` - The split direction, either `row` or `column`.
- `partCount` - The number of resulting cells.

### splitTable()

Splits before a zero-based row index and returns the new lower table.

```typescript
splitTable(table: DesignBlockId, atRowIndex: number): DesignBlockId
```

**Parameters:**
- `table` - The table block ID.
- `atRowIndex` - The zero-based row boundary.

### joinTables()

Appends the rows of another table, then invalidates its block ID.

```typescript
joinTables(table: DesignBlockId, otherTable: DesignBlockId): void
```

**Parameters:**
- `table` - The table block ID.
- `otherTable` - The table block whose rows are appended.

## Block Properties

Get and set any block property by name using low-level, generic accessors.

### setVariableBinding()

Binds a block property to a color, number, image or typeface variable.
The property takes the variable's current value at once, and follows every later
change of the variable. Color variables bind to color properties and number variables to
float properties. Image variables bind only to `fill/image/imageFileURI`,
`fill/image/previewFileURI` and `fill/video/fileURI`. Typeface variables bind only to
`text/typeface` and `caption/typeface`. A direct write to a bound property fails with
`BLOCK.PROPERTY_BOUND` until the binding is removed. A bound typeface also locks
`setTypeface` and `setFont`. On a text block, a variable bound to `fill/solid/color` or
the font size sets every run of the text, and `setTextColor` or `setTextFontSize` fails
for any range. A variable bound to the line height also clears the line height of each
paragraph of the block, and `setTextLineHeight` fails. The other captions of a caption's
track take only the line height of the block. All linked text blocks hold the same
stroke, drop shadow, background color, opacity and blend mode. A binding of one of these
properties fails with `BLOCK.PROPERTY_BOUND` while another linked block binds it to
another variable. Keyframes, undo and scene loads still
change a bound property. Changing the design unit converts a bound length. A number variable whose bound properties all
hold its value converts with them. Otherwise the variable keeps its value, and the
next variable write sets the lengths in the new unit.
The call writes the property. So it can run an internal update, as
`engine.variable.setNumber` and `engine.variable.setImage` can.
The alpha of a color property, such as `fill/color/value/alpha`, binds to a number
variable apart from the color. A color variable bound to the color alone sets the whole
color, its alpha included. It keeps an existing binding of the alpha, and the own alpha
that `removeVariableBinding` of the alpha gave the block. Binding the alpha to the color
variable of its color sets the whole color again. A number variable writes nothing while
the color is CMYK, spot or Gray, and the binding stays. While a number variable binds the
alpha, a write of the whole color keeps the bound alpha.
```javascript
engine.variable.setColor('brand', { r: 1, g: 0, b: 0, a: 1 });
engine.block.setVariableBinding(colorFill, 'fill/color/value', 'brand');
engine.variable.setNumber('brandOpacity', 0.8);
engine.block.setVariableBinding(colorFill, 'fill/color/value/alpha', 'brandOpacity');
```

```typescript
setVariableBinding(id: DesignBlockId, property: string, key: string): void
```

**Parameters:**
- `id` - The block that has the property.
- `property` - The property path.
- `key` - The key of an existing color, number, image or typeface variable.

### getVariableBinding()

Gets the variable that a block property is bound to.
The alpha of a color property, such as `fill/color/value/alpha`, returns its number
variable. Without one, it returns the color variable that sets the whole color.

```typescript
getVariableBinding(id: DesignBlockId, property: string): string | null
```

**Parameters:**
- `id` - The block that has the property.
- `property` - The property path.

**Returns:** The variable key, or null if the property is not bound.

### removeVariableBinding()

Removes the variable binding of a block property. The property keeps its current value.
Removing the binding of the alpha of a bound color property, such as
`fill/color/value/alpha`, keeps the color bound. The current alpha becomes the own alpha
of the block, also when the color variable set it. Removing the binding of the color
keeps a binding of its alpha.

```typescript
removeVariableBinding(id: DesignBlockId, property: string): void
```

**Parameters:**
- `id` - The block that has the property.
- `property` - The property path.

### findAllVariableBindings()

Gets the properties of a block that are bound to a variable.

```typescript
findAllVariableBindings(id: DesignBlockId): string[]
```

**Parameters:**
- `id` - The block to inspect.

**Returns:** The bound property paths.

### getBindableVariableType()

Gets the type of the variables that `setVariableBinding` binds to a property of a block.
Color variables bind to color properties and number variables to float properties. Image
variables bind only to `fill/image/imageFileURI`, `fill/image/previewFileURI` and
`fill/video/fileURI`. Typeface variables bind only to `text/typeface` and
`caption/typeface`. String variables bind to no property. The alpha of a color property,
such as `fill/color/value/alpha`, is a float property, so it reports number variables.
```javascript
engine.block.getBindableVariableType(colorFill, 'fill/color/value'); // 'Color'
engine.block.getBindableVariableType(colorFill, 'fill/color/value/alpha'); // 'Number'
engine.block.getBindableVariableType(text, 'text/text'); // null
```

```typescript
getBindableVariableType(id: DesignBlockId,
    property: string): VariableType | null
```

**Parameters:**
- `id` - The block that has the property.
- `property` - The property path.

**Returns:** The variable type, or null when no variable binds to the property or the block
does not have it.

### unstable_findLockingVariableBinding()

Finds the variable binding that makes the engine refuse an edit of a block.
A setter that makes the edit fails with `BLOCK.PROPERTY_BOUND` for the same property and
variable. The result is the first locking binding: other bindings can lock the edit too.
Scopes and the transform lock are not checked. "Below" means a block at any depth below
the block.
- `'Move'`: `position/x` or `position/y` of the block is bound, or of a block below a
  group. `setPositionX` and `setPositionY` refuse the bound axis, and both axes of a group.
- `'MoveX'`: `position/x` of the block is bound, or what locks `'Move'` of a group.
  `setPositionX` refuses. `'MoveY'` does the same for `position/y` and `setPositionY`.
- `'Resize'`: `width` or `height` of the block is bound. The edit covers `setWidth`,
  `setHeight` and `setSize` without `maintainCrop`. `setWidth` and `setHeight` refuse their
  own bound axis, and `setSize` refuses the whole call when either axis is bound. They scale
  a group, so `'Scale'` locks a group too. With `maintainCrop`, they need `'Crop'` as well.
  An editor that resizes a block from its start edge moves the block, so it asks for
  `'Move'` too.
- `'ResizeWidth'`: `width` of the block is bound, or what locks `'Scale'` of a group.
  `setWidth` refuses. `'ResizeHeight'` does the same for `height` and `setHeight`.
- `'Rotate'`: `rotation`, `position/x` or `position/y` of the block is bound, or of a block
  below a group. `setRotation` turns the block about its centre, which moves it.
- `'Flip'`: `position/x`, `position/y`, `rotation`, `transform/rotation/x`,
  `transform/rotation/y`, `transform/skew`, `transform/skewAxis`, `transform/scale/x` or
  `transform/scale/y` of the block is bound, or of a block below a group.
  `setFlipHorizontal` and `setFlipVertical` refuse.
- `'Scale'`: one of these lengths is bound, on the block or on a block below it. That is
  the size, the position, the transform anchor, the stroke width, the stroke dash offset and
  the drop shadow offset. It is also the corner radius and the padding of a background
  color. For a text or a caption, it is also the font size and the automatic font size
  limits. For a page, it is also the margins, the safety insets and the grid spacing. A
  length of a shape, effect, mask, modifier or text animator of such a block counts too, and
  below a page `transform/z`. `scale`, `resizeContentAware` and a size or aspect ratio preset
  refuse.
- `'Crop'`: `crop/scaleX`, `crop/scaleY`, `crop/scaleRatio`, `crop/rotation`,
  `crop/translationX` or `crop/translationY` of the block is bound. On a page with the
  setting `page/moveChildrenWhenCroppingFill`, a crop moves the blocks of the page. So a
  `'Scale'` lock or a bound `rotation` below the page locks its crop too. The crop setters,
  `resetCrop`, `adjustCropToFillFrame` and `setContentFillMode` refuse.
```javascript
const lock = engine.block.unstable_findLockingVariableBinding(block, 'Rotate');
if (lock != null) {
  console.log(`${lock.property} of block ${lock.block} follows ${lock.variable}`);
}
```

```typescript
unstable_findLockingVariableBinding(id: DesignBlockId,
    edit: BlockEdit): VariableBinding | null
```

**Parameters:**
- `id` - The block that the edit changes.
- `edit` - The edit to check.

**Returns:** The binding that locks the edit, or null if no binding locks it.

### findAllProperties()

Gets all available properties of a block.
Each color property, such as `fill/color/value`, comes with the float property
`fill/color/value/alpha`. It reads and writes the alpha of the color, from 0 to 1, and
keeps the other components. A CMYK, spot or Gray color reads 1, and a write of another value
fails with `BLOCK.COLOR_ALPHA_UNSUPPORTED`. On a text, a write of
`fill/solid/color/alpha` sets the alpha of every run.

```typescript
findAllProperties(id: DesignBlockId): string[]
```

**Parameters:**
- `id` - The block whose properties should be queried.

**Returns:** A list of the property names.

### hasSameValue()

Checks whether every block of a list holds the same value of a property.
A text block whose runs hold more than one font size (`text/fontSize`) or text color (`fill/solid/color`)
counts as different, also as the only block of the list. So does a text whose runs hold more than one stroke
state, color or width (`stroke/enabled`, `stroke/color`, `stroke/width`). A text compares the stroke that its
letters draw. An empty list holds the same value.
```javascript
// Show a mixed state when the selected blocks differ in opacity.
const mixed = !engine.block.hasSameValue(engine.block.findAllSelected(), 'opacity');
```

```typescript
hasSameValue(ids: DesignBlockId[], property: string): boolean
```

**Parameters:**
- `ids` - The blocks to compare.
- `property` - The property to compare, as for `getFloat` and the other getters by name.

**Returns:** Whether every block holds the same value.

### findBlocksWithProperty()

Finds the blocks of a list that a list call setting a property would take.
Keeps each block that has the property and passes every check of that call: its scope, its variable binding and
the checks of the setter of the property. A list call with the result changes every block for a value that the
property takes. A block that the list repeats is kept once.
Scopes count only while the `debug/enforceScopesInAPIs` setting is on.
For the alpha of a color property, such as `fill/color/value/alpha`, it keeps only the blocks
whose color is sRGB. A CMYK, spot or Gray color takes only an alpha of 1.
```javascript
// Change the opacity of every selected block that allows it, and skip the others.
const blocks = engine.block.findBlocksWithProperty(engine.block.findAllSelected(), 'opacity');
engine.block.setFloat(blocks, 'opacity', 0.5);
```

```typescript
findBlocksWithProperty(ids: DesignBlockId[],
    property: string): DesignBlockId[]
```

**Parameters:**
- `ids` - The blocks to filter.
- `property` - The property to set, as for `setFloat` and the other setters by name.

**Returns:** The blocks that a list call takes, in their order.

### isPropertyReadable()

Checks if a property is readable.

```typescript
isPropertyReadable(property: string): boolean
```

**Parameters:**
- `property` - The name of the property to check.

**Returns:** Whether the property is readable. Returns false for unknown properties.

### isPropertyWritable()

Checks if a property is writable.

```typescript
isPropertyWritable(property: string): boolean
```

**Parameters:**
- `property` - The name of the property to check.

**Returns:** Whether the property is writable. Returns false for unknown properties.

### getPropertyType()

Gets the type of a property by its name.

```typescript
getPropertyType(property: string): PropertyType
```

**Parameters:**
- `property` - The name of the property whose type should be queried.

**Returns:** The property type.

### getEnumValues<T = string>()

Gets all possible values of an enum property.

```typescript
getEnumValues<T = string>(enumProperty: string): T[]
```

**Parameters:**
- `enumProperty` - The name of the property whose enum values should be queried.

**Returns:** A list of the enum value names as a string array.

### setBool()

Sets a boolean property on a block.
On a linked text block, `text/automaticFontSizeEnabled` true fails with `BLOCK.LINKED_TEXT_AUTOMATIC_FONT_SIZE`.
On a linked text block that has a next linked block, `text/clipLinesOutsideOfFrame` false fails with
`BLOCK.LINKED_TEXT_BLOCK_NOT_LAST`.
```javascript
engine.block.setBool(scene, 'scene/aspectRatioLock', false);
```

```typescript
setBool(id: DesignBlockId, property: BoolPropertyName, value: boolean): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The value to set.

### getBool()

Gets a boolean property from a block.
```javascript
engine.block.getBool(scene, 'scene/aspectRatioLock');
```

```typescript
getBool(id: DesignBlockId, property: BoolPropertyName): boolean
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value of the property.

### setInt()

Sets an integer property on a block.
```javascript
engine.block.setInt(starShape, 'shape/star/points', points + 2);
```

```typescript
setInt(id: DesignBlockId, property: IntPropertyName, value: number): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The value to set.

### getInt()

Gets an integer property from a block.
```javascript
engine.block.setInt(starShape, 'shape/star/points', points + 2);
```

```typescript
getInt(id: DesignBlockId, property: IntPropertyName): number
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value of the property.

### setFloat()

Sets a float property on a block.
The alpha of a color property, such as `fill/color/value/alpha`, sets only the alpha of
that color, from 0 to 1. A CMYK, spot or Gray color has no alpha, so any other value than 1
fails with `BLOCK.COLOR_ALPHA_UNSUPPORTED`.
```javascript
engine.block.setFloat(text, "text/letterSpacing", 0.2);
engine.block.setFloat(text, "text/lineHeight", 1.2);
```

```typescript
setFloat(id: DesignBlockId, property: FloatPropertyName, value: number): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The value to set.

### getFloat()

Gets a float property from a block.
The alpha of a color property, such as `fill/color/value/alpha`, reads the alpha of that
color, or 1 for a CMYK, spot or Gray color.
```javascript
engine.block.getFloat(starShape, 'shape/star/innerDiameter');
```

```typescript
getFloat(id: DesignBlockId, property: FloatPropertyName): number
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value of the property.

### setDouble()

Sets a double-precision float property on a block.
```javascript
engine.block.setDouble(audio, 'playback/duration', 1.0);
```

```typescript
setDouble(id: DesignBlockId,
    property: DoublePropertyName,
    value: number): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The value to set.

### getDouble()

Gets a double-precision float property from a block.
```javascript
engine.block.getDouble(audio, 'playback/duration');
```

```typescript
getDouble(id: DesignBlockId, property: DoublePropertyName): number
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value of the property.

### setVec2()

Sets a vec2 property on a block. `position` sets `position/x` and `position/y`, and `shape/position` sets
`shape/position/x` and `shape/position/y`, with the checks of those properties. Either both components change
or neither does.
```javascript
engine.block.setVec2(block, 'position', { x: 100, y: 50 });
```

```typescript
setVec2(id: DesignBlockId, property: Vec2PropertyName, value: Vec2): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The value to set.

### getVec2()

Gets a vec2 property from a block.
```javascript
const { x, y } = engine.block.getVec2(block, 'position');
```

```typescript
getVec2(id: DesignBlockId, property: Vec2PropertyName): Vec2
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value of the property.

### setString()

Sets a string property on a block.
```javascript
engine.block.setString(text, 'text/text', 'Hello World');
engine.block.setString(imageFill, 'fill/image/imageFileURI', 'https://example.com/sample.jpg');
```

```typescript
setString(id: DesignBlockId,
    property: StringPropertyName,
    value: string): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The value to set.

### getString()

Gets a string property from a block.
```javascript
engine.block.getString(text, 'text/text');
engine.block.getString(imageFill, 'fill/image/imageFileURI');
```

```typescript
getString(id: DesignBlockId, property: StringPropertyName): string
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value of the property.

### setColor()

Sets a color property on a block.
```javascript
// Set the block's fill color to white.
engine.block.setColor(colorFill, 'fill/color/value', { r: 1, g: 1, b: 1, a: 1 });
```

```typescript
setColor(id: DesignBlockId, property: ColorPropertyName, value: Color): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The value to set.

### getColor()

Gets a color property from a block.
```javascript
engine.block.getColor(colorFill, 'fill/color/value');
```

```typescript
getColor(id: DesignBlockId, property: ColorPropertyName): Color
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value of the property.

### setEnum<T extends keyof BlockEnumType>()

Sets an enum property on a block.
Setting `scene/mode` to `Video` fails with `BLOCK.PAGE_SLICE_IN_VIDEO_SCENE` when the scene holds a page slice.
On a linked text block, a `text/warpStyle` other than `None` fails with `BLOCK.LINKED_TEXT_TEXT_WARP`. A
`text/writingMode` on a linked text block sets the writing mode of every linked block.
```javascript
engine.block.setEnum(text, 'text/horizontalAlignment', 'Center');
engine.block.setEnum(text, 'text/verticalAlignment', 'Center');
```
With API scope enforcement enabled, changing `page/pageSliceAxis` requires `layer/resize` on the spread and on each
of its page slices.

```typescript
setEnum<T extends keyof BlockEnumType>(id: DesignBlockId,
    property: T,
    value: BlockEnumType[T]): void
```

**Parameters:**
- `id` - The block whose property should be set.
- `property` - The name of the property to set.
- `value` - The enum value as a string.

### getEnum<T extends keyof BlockEnumType>()

Gets an enum property from a block.
```javascript
engine.block.getEnum(text, 'text/horizontalAlignment');
engine.block.getEnum(text, 'text/verticalAlignment');
```

```typescript
getEnum<T extends keyof BlockEnumType>(id: DesignBlockId,
    property: T): BlockEnumType[T]
```

**Parameters:**
- `id` - The block whose property should be queried.
- `property` - The name of the property to query.

**Returns:** The value as a string.

## Event Subscriptions

### onScreenAnchorsChanged()

Subscribes to the screen positions of the screen anchors.
The callback runs at the end of each update in which an anchor moved or changed its state. It gets one update for
each of these anchors. A new subscriber gets all anchors at the end of the next update that has an anchor. An
anchor whose block was destroyed comes once with the state `Removed`, and then the engine ends it. Without a
subscriber, the engine keeps it until the next subscriber gets it. A subscriber added after that does not get it,
so an anchor that is missing from its first call has ended. With two subscribers, a callback that changes the scene
can give the second subscriber the newer updates first and the older ones after them. Move the controls in the
callback, so they show in the same frame as the canvas.
```javascript
const unsubscribe = engine.block.onScreenAnchorsChanged((updates) => {
  for (const { anchor, x, y, state } of updates) {
    const button = buttons.get(anchor);
    button.style.transform = `translate(${x}px, ${y}px)`;
    button.hidden = state !== 'Visible';
  }
});
```

```typescript
onScreenAnchorsChanged(callback: (updates: ScreenAnchorUpdate[]) => void): () => void
```

**Parameters:**
- `callback` - Gets the updates of the anchors that changed.

**Returns:** A method to unsubscribe.

## Block Selection

### selectBlocksInScreenRect()

Selects the blocks in a rectangle on the screen, as a marquee drag over it would.
Scopes, pages, groups and the selectable flags apply as for a marquee. The screen space is the one of
`findBlocksAtScreenPoint`.

```typescript
selectBlocksInScreenRect(x: number,
    y: number,
    width: number,
    height: number,
    addToSelection?: boolean): DesignBlockId[]
```

**Parameters:**
- `x` - The x coordinate of the rectangle's top-left corner in screen space.
- `y` - The y coordinate of the rectangle's top-left corner in screen space.
- `width` - The width of the rectangle in screen space.
- `height` - The height of the rectangle in screen space.
- `addToSelection` - Whether to add the blocks to the selection, as Shift does, instead of replacing it.

**Returns:** The selected blocks afterwards.

## Block Utils

Check block capabilities like alignability or distributability.

### isAlignable()

Checks if a set of blocks can be aligned.
A page slice cannot be aligned, so the result is false when `ids` holds one.

```typescript
isAlignable(ids: DesignBlockId[]): boolean
```

**Parameters:**
- `ids` - An array of block ids.

**Returns:** Whether the blocks can be aligned.

### isDistributable()

Checks if a set of blocks can be distributed.
A page slice cannot be distributed, so the result is false when `ids` holds one.

```typescript
isDistributable(ids: DesignBlockId[]): boolean
```

**Parameters:**
- `ids` - An array of block ids.

**Returns:** Whether the blocks can be distributed.

## Block Crop

Crop, scale, translate, and transform block content.

### supportsCrop()

Checks if a block supports cropping.
```javascript
engine.block.supportsCrop(image);
```

```typescript
supportsCrop(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** true, if the block supports cropping.

### setCropScaleX()

Sets the horizontal crop scale of a block.
```javascript
engine.block.setCropScaleX(image, 2.0);
```

```typescript
setCropScaleX(id: DesignBlockId, scaleX: number): void
```

**Parameters:**
- `id` - The block whose crop should be set.
- `scaleX` - The scale in x direction.

### setCropScaleY()

Sets the vertical crop scale of a block.
```javascript
engine.block.setCropScaleY(image, 1.5);
```

```typescript
setCropScaleY(id: DesignBlockId, scaleY: number): void
```

**Parameters:**
- `id` - The block whose crop should be set.
- `scaleY` - The scale in y direction.

### setCropRotation()

Sets the crop rotation of a block in the scene's angle unit (radians by default).
```javascript
engine.block.setCropRotation(image, Math.PI);
```

```typescript
setCropRotation(id: DesignBlockId, rotation: number): void
```

**Parameters:**
- `id` - The block whose crop should be set.
- `rotation` - The rotation in the scene's angle unit (radians by default).

### setCropScaleRatio()

Sets the uniform crop scale ratio of a block.
This scales the content up or down from the center of the crop frame.
On a page with a bleed, the ratio and the center of the scale include the bleed.
This needs the setting `page/imageFillCoversBleed`, which is on by default.
```javascript
engine.block.setCropScaleRatio(image, 3.0);
```

```typescript
setCropScaleRatio(id: DesignBlockId, scaleRatio: number): void
```

**Parameters:**
- `id` - The block whose crop should be set.
- `scaleRatio` - The crop scale ratio.

### setCropTranslationX()

Sets the horizontal crop translation of a block in percentage of the crop frame width.
```javascript
engine.block.setCropTranslationX(image, -1.0);
```

```typescript
setCropTranslationX(id: DesignBlockId, translationX: number): void
```

**Parameters:**
- `id` - The block whose crop should be set.
- `translationX` - The translation in x direction.

### setCropTranslationY()

Sets the vertical crop translation of a block in percentage of the crop frame height.
```javascript
engine.block.setCropTranslationY(image, 1.0);
```

```typescript
setCropTranslationY(id: DesignBlockId, translationY: number): void
```

**Parameters:**
- `id` - The block whose crop should be set.
- `translationY` - The translation in y direction.

### resetCrop()

Resets the crop of a block to its default state.
The block's content fill mode is set to 'Cover'.
```javascript
engine.block.resetCrop(image);
```

```typescript
resetCrop(id: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose crop should be reset.

### getCropScaleX()

Gets the horizontal crop scale of a block.
```javascript
const scaleX = engine.block.getCropScaleX(image);
```

```typescript
getCropScaleX(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose scale should be queried.

**Returns:** The scale on the x axis.

### getCropScaleY()

Gets the vertical crop scale of a block.
```javascript
const scaleY = engine.block.getCropScaleY(image);
```

```typescript
getCropScaleY(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose scale should be queried.

**Returns:** The scale on the y axis.

### getCropRotation()

Gets the crop rotation of a block in the scene's angle unit (radians by default).
```javascript
const cropRotation = engine.block.getCropRotation(image);
```

```typescript
getCropRotation(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose crop rotation should be queried.

**Returns:** The crop rotation in the scene's angle unit (radians by default).

### getCropScaleRatio()

Gets the uniform crop scale ratio of a block.
On a page with a bleed, a ratio of 1 means that the content covers the page and its bleed.
This needs the setting `page/imageFillCoversBleed`, which is on by default.
```javascript
const cropScaleRatio = engine.block.getCropScaleRatio(image);
```

```typescript
getCropScaleRatio(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose crop scale ratio should be queried.

**Returns:** The crop scale ratio.

### getCropTranslationX()

Gets the horizontal crop translation of a block in percentage of the crop frame width.
```javascript
const cropTranslationX = engine.block.getCropTranslationX(image);
```

```typescript
getCropTranslationX(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose translation should be queried.

**Returns:** The translation on the x axis.

### getCropTranslationY()

Gets the vertical crop translation of a block in percentage of the crop frame height.
```javascript
const cropTranslationY = engine.block.getCropTranslationY(image);
```

```typescript
getCropTranslationY(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose translation should be queried.

**Returns:** The translation on the y axis.

### adjustCropToFillFrame()

Adjusts the crop position and scale of the given image block to fill its crop frame, while maintaining the position and size of the crop frame.
On a page with a bleed, the content also covers the bleed, and the ratio includes the bleed.
This needs the setting `page/imageFillCoversBleed`, which is on by default.
With `keepScale`, the image only moves, as little as it takes to cover the frame. An image
smaller than its frame keeps its size and stays inside the frame, so a gap remains. With
`keepScale` in crop mode, an animated crop is adjusted at the playhead.
```javascript
const adjustedScaleRatio = engine.block.adjustCropToFillFrame(image, 1.0);
engine.block.adjustCropToFillFrame(image, { keepScale: true });
```

```typescript
adjustCropToFillFrame(id: DesignBlockId,
    options?: number | AdjustCropToFillFrameOptions): number
```

**Parameters:**
- `id` - The block whose crop should be adjusted.
- `options` - The minimal crop scale ratio to use, or an options object. Without it, the minimal scale ratio is 1.

**Returns:** The adjusted scale ratio.

### flipCropHorizontal()

Flips the content horizontally within its crop frame.
```javascript
engine.block.flipCropHorizontal(image);
```

```typescript
flipCropHorizontal(id: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose crop should be updated.

### flipCropVertical()

Flips the content vertically within its crop frame.
```javascript
engine.block.flipCropVertical(image);
```

```typescript
flipCropVertical(id: DesignBlockId): void
```

**Parameters:**
- `id` - The block whose crop should be updated.

### isCropAspectRatioLocked()

Checks if the crop aspect ratio is locked for a block.
When locked, crop handles will maintain the current aspect ratio during resize.
```javascript
const isLocked = engine.block.isCropAspectRatioLocked(block);
```

```typescript
isCropAspectRatioLocked(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if aspect ratio is locked, false otherwise.

### setCropAspectRatioLocked()

Sets whether the crop aspect ratio should be locked for a block.
When enabled, crop handles will maintain the current aspect ratio.
When disabled, free resizing is allowed.
```javascript
engine.block.setCropAspectRatioLocked(block, true);
```

```typescript
setCropAspectRatioLocked(id: DesignBlockId, locked: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `locked` - Whether aspect ratio should be locked.

### canRevertToOriginalRatio()

Checks whether the "Original" crop preset (`ContentAspectRatio`) can be applied to a block.
This runs the same preliminary check the apply path performs: it resolves the intrinsic
content dimensions from the block's image/video fill (an image fill resolves only from its
`sourceSet`; a video fill resolves from its `sourceSet` or the first decoded frame). Use it
to gate UI that would otherwise call the preset and fail — e.g. an unreplaced placeholder
image fill with an empty `sourceSet`.
```javascript
const canRevert = engine.block.canRevertToOriginalRatio(block);
```

```typescript
canRevertToOriginalRatio(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if the preset would resolve, false if it cannot (no/placeholder fill, empty
sourceSet, video not yet decoded, or unsupported fill type).

## Block Effects

Create, manage, and apply various visual effects to blocks.

### setCustomShaderProgram()

Assigns a registered program to every custom_shader effect or custom-shader transition of a list, all or nothing.
Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the
list repeats is changed once. An empty list changes nothing.

```typescript
setCustomShaderProgram(blocks: DesignBlockId[], id: string): void
```

**Parameters:**
- `blocks` - The effects or transitions.
- `id` - A registered program ID, or an empty string.

### setCustomShaderInputs()

Replaces the named inputs of every custom_shader effect or custom-shader transition of a list, all or nothing.
Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the
list repeats is changed once. An empty list changes nothing.

```typescript
setCustomShaderInputs(blocks: DesignBlockId[],
    inputs: CustomShaderInputBinding[]): void
```

**Parameters:**
- `blocks` - The effects or transitions.
- `inputs` - The complete list of named bindings for every block.

### createEffect()

Creates a new effect block.

```typescript
createEffect(type: EffectType): DesignBlockId
```

**Parameters:**
- `type` - The type of the effect.

**Returns:** The created effect's handle.

### supportsEffects()

Checks if a block supports effects.

```typescript
supportsEffects(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the block can render effects, false otherwise.

### getEffects()

Gets all effects attached to a block.

```typescript
getEffects(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The block to query.

**Returns:** A list of effects or an error, if the block doesn't support effects.

### insertEffect()

Inserts an effect into a block's effect list at a given index.
Linked text blocks share the effects and the blur.
So a change on one linked text block reaches every linked block.

```typescript
insertEffect(id: DesignBlockId, effectId: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The block to update.
- `effectId` - The effect to insert.
- `index` - The index at which the effect shall be inserted.

### appendEffect()

Appends an effect to a block's effect list.
Linked text blocks share the effects and the blur.
So a change on one linked text block reaches every linked block.

```typescript
appendEffect(id: DesignBlockId, effectId: DesignBlockId): void
```

**Parameters:**
- `id` - The block to append the effect to.
- `effectId` - The effect to append.

### removeEffect()

Removes an effect from a block's effect list at a given index.
Linked text blocks share the effects and the blur.
So a change on one linked text block reaches every linked block.

```typescript
removeEffect(id: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The block to remove the effect from.
- `index` - The index where the effect is stored.

### setEffectEnabled()

Sets the enabled state of an effect block.
```javascript
engine.block.setEffectEnabled(effects[0], false);
```

```typescript
setEffectEnabled(effectId: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `effectId` - The 'effect' block to update.
- `enabled` - The new state.

### isEffectEnabled()

Queries if an effect block is enabled.
```javascript
engine.block.isEffectEnabled(effects[0]);
```

```typescript
isEffectEnabled(effectId: DesignBlockId): boolean
```

**Parameters:**
- `effectId` - The 'effect' block to query.

**Returns:** True, if the effect is enabled. False otherwise.

### setEffectSource()

Sets the block that an effect reads, such as the map of a displacement map effect.
The source still draws on its own. It is read without its position and rotation, and also when it is hidden.
Required scope: 'appearance/effect' on every block the effect is attached to.
```javascript
const effect = engine.block.createEffect('displacement_map');
engine.block.setEffectSource(effect, mapBlock);
```

```typescript
setEffectSource(effectId: DesignBlockId, source: DesignBlockId | null): void
```

**Parameters:**
- `effectId` - The 'effect' block to update. Only the displacement map effect reads a source.
- `source` - A graphic, text or group block, or `null` to remove the source.

### getEffectSource()

Gets the block that an effect reads.
```javascript
const mapBlock = engine.block.getEffectSource(effect);
```

```typescript
getEffectSource(effectId: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `effectId` - The 'effect' block to query. Only the displacement map effect reads a source.

**Returns:** The source block, or `null` when the effect has no source.

## Block Text Animators

### createTextAnimator()

Creates a new text animator block.
A text animator changes the glyphs of a text block that its range selector covers: their position, scale,
rotation, skew, opacity, colors, stroke width, tracking and blur. Attach it to a text block with
`appendTextAnimator` or `insertTextAnimator`. Every property of a text animator can have keyframes.
```javascript
const animator = engine.block.createTextAnimator();
engine.block.setFloat(animator, 'text_animator/positionY', -20);
engine.block.setFloat(animator, 'text_animator/selectorEnd', 0.5);
engine.block.appendTextAnimator(text, animator);
```

```typescript
createTextAnimator(): DesignBlockId
```

**Returns:** The created text animator's handle.

### supportsTextAnimators()

Checks if a block supports text animators. Text and caption blocks do.

```typescript
supportsTextAnimators(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the block supports text animators, false otherwise.

### getTextAnimators()

Gets the text animators of a block, in the order they apply.

```typescript
getTextAnimators(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The text block to query.

**Returns:** The text animators of the block.

### insertTextAnimator()

Inserts a text animator into a block's text animators at a given index. A text animator belongs to one block
at a time.
Required scope: 'appearance/animation'

```typescript
insertTextAnimator(id: DesignBlockId,
    animatorId: DesignBlockId,
    index: number): void
```

**Parameters:**
- `id` - The text block to update.
- `animatorId` - The text animator to insert.
- `index` - The index at which the text animator shall be inserted.

### appendTextAnimator()

Appends a text animator to a block's text animators. A text animator belongs to one block at a time.
Required scope: 'appearance/animation'

```typescript
appendTextAnimator(id: DesignBlockId, animatorId: DesignBlockId): void
```

**Parameters:**
- `id` - The text block to update.
- `animatorId` - The text animator to append.

### removeTextAnimator()

Removes the text animator at a given index from a block. The text animator is not destroyed.
Required scope: 'appearance/animation'

```typescript
removeTextAnimator(id: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The text block to update.
- `index` - The index of the text animator to remove.

### setTextTimings()

Sets when the ranges of a text are spoken, such as one range per word of a caption. A text animator whose
`text_animator/selectorTiming` is `Past`, `Current` or `Future` selects the ranges by these times.
The times stay with their words when the text changes. A word replaced by one other word keeps the time of the
word it replaced. An inserted word has no time, and a deleted word loses its time. `split` keeps each word's time
on the timeline. Moving the block moves its times with it. The times count from the start of the block. After a trim
of the start by `d` seconds, set the times again with `d` subtracted.
The engine does not time new words. After a rewrite of the text, such as a corrected transcript,
set the times of the new words again.
A word is a part of the text between white space. A text in a script without spaces keeps its times only
while it does not change. A text with template variables selects no range by time.
An In animation of the Word or Character writing style follows these times. Each word animates from its start
to the next later start, and the word that starts last animates until the block ends. Each character animates
inside the time of its word. Set `textAnimationFollowTextTimings` of the animation to false to spread them
evenly.
Engines before 1.87 ignore `text_animator/selectorTiming` and select by the range. A range outside the text, such
as Percentage start and end 2, keeps a timing animator off in them.
```javascript
engine.block.replaceText(caption, 'Hello world');
engine.block.setTextTimings(caption, [
  { from: 0, to: 5, start: 0 },
  { from: 6, to: 11, start: 0.4 }
]);
```
Required scope: 'appearance/animation'

```typescript
setTextTimings(id: DesignBlockId, timings: TextTiming[]): void
```

**Parameters:**
- `id` - The text or caption block.
- `timings` - The ranges, not overlapping, in UTF-16 indices of the text, like the other text range calls.
Each `start` is in seconds from the start of the block. An empty array removes the timings.

### getTextTimings()

Gets the timed ranges of a text, as they apply to its current text.
```javascript
const timings = engine.block.getTextTimings(caption);
```

```typescript
getTextTimings(id: DesignBlockId): TextTiming[]
```

**Parameters:**
- `id` - The text or caption block.

**Returns:** The ranges sorted by `from`, or an empty array for a text without timings.

## Block Modifiers

### createModifier()

Creates a new shape modifier block.
A modifier changes the path of a shape, or draws the shape several times. Attach it to a shape with
`appendModifier` or `insertModifier`.
```javascript
const trim = engine.block.createModifier('trim');
engine.block.setFloat(trim, 'modifier/trim/end', 0.5);
engine.block.appendModifier(engine.block.getShape(graphic), trim);
```

```typescript
createModifier(type: ModifierType): DesignBlockId
```

**Parameters:**
- `type` - The type of the modifier.

**Returns:** The created modifier's handle.

### supportsModifiers()

Checks if a block supports modifiers. Every shape block does.

```typescript
supportsModifiers(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the block supports modifiers, false otherwise.

### getModifiers()

Gets the modifiers of a shape, in the order they apply to its path.

```typescript
getModifiers(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - The shape to query.

**Returns:** The modifiers of the shape.

### insertModifier()

Inserts a modifier into a shape's modifier list at a given index.
Required scope: 'shape/change' on every block that uses the shape.

```typescript
insertModifier(id: DesignBlockId,
    modifierId: DesignBlockId,
    index: number): void
```

**Parameters:**
- `id` - The shape to update.
- `modifierId` - The modifier to insert.
- `index` - The index at which the modifier shall be inserted.

### appendModifier()

Appends a modifier to a shape's modifier list.
Required scope: 'shape/change' on every block that uses the shape.

```typescript
appendModifier(id: DesignBlockId, modifierId: DesignBlockId): void
```

**Parameters:**
- `id` - The shape to update.
- `modifierId` - The modifier to append.

### removeModifier()

Removes a modifier from a shape's modifier list at a given index. The modifier is not destroyed.
Required scope: 'shape/change' on every block that uses the shape.

```typescript
removeModifier(id: DesignBlockId, index: number): void
```

**Parameters:**
- `id` - The shape to update.
- `index` - The index of the modifier to remove.

## Block Blur

Apply and configure blur effects on blocks.

### createBlur()

Creates a new blur block.

```typescript
createBlur(type: BlurType): DesignBlockId
```

**Parameters:**
- `type` - The type of blur.

**Returns:** The handle of the newly created blur.

### supportsBlur()

Checks if a block supports blur.

```typescript
supportsBlur(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the block supports blur.

### supportsBlurType()

Checks whether a block accepts a blur of the given type.
Every block that supports blur accepts every blur type. A group, a text and a caption blur their whole rendering.
```javascript
if (engine.block.supportsBlurType(text, 'linear')) {
  engine.block.setBlur(text, engine.block.createBlur('linear'));
}
```

```typescript
supportsBlurType(id: DesignBlockId, type: BlurType): boolean
```

**Parameters:**
- `id` - The block to query.
- `type` - The blur type, such as `uniform`, or a full type id.

**Returns:** True, if `setBlur` accepts a blur of `type` on the block. False, if the block supports no blur.

### setBlur()

Sets the blur effect for a block.
Linked text blocks share the effects and the blur.
So a change on one linked text block reaches every linked block.
A linear or mirrored blur that still has its default control points gets new ones at the block's mid height, when
the fill image is cropped and its size is known: a linear blur on the block edges, a mirrored blur on the page
edges, kept inside the fill image.

```typescript
setBlur(id: DesignBlockId, blurId: DesignBlockId): void
```

**Parameters:**
- `id` - The block to update.
- `blurId` - A 'blur' block to apply.

### getBlur()

Gets the blur block of a given design block.
For example, a graphic has no blur right after `create('graphic')`, although `isBlurEnabled`
returns true.
```javascript
const blur = engine.block.getBlur(block);
if (blur !== null) {
  const blurType = engine.block.getType(blur);
}
```

```typescript
getBlur(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block to query.

**Returns:** The 'blur' block, or `null` if unset.

### setBlurEnabled()

Enables or disables the blur effect on a block.
Linked text blocks share the effects and the blur.
So a change on one linked text block reaches every linked block.
```javascript
engine.block.setBlurEnabled(block, true);
```

```typescript
setBlurEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block to update.
- `enabled` - The new enabled value.

### isBlurEnabled()

Checks if blur is enabled for a block.
The flag does not depend on an attached blur block. It defaults to true, so a fresh graphic
reports its blur as enabled while `getBlur` returns `null`.
```javascript
const isBlurEnabled = engine.block.isBlurEnabled(block);
```

```typescript
isBlurEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the blur is enabled. False otherwise.

## Block Strokes

Control stroke appearance, including color, width, style, and position.

### supportsStroke()

Checks if a block supports a stroke.

```typescript
supportsStroke(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if the block supports a stroke.

### setStrokeEnabled()

Enables or disables the stroke of a block.
```javascript
engine.block.setStrokeEnabled(block, true);
```

```typescript
setStrokeEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose stroke should be enabled or disabled.
- `enabled` - If true, the stroke will be enabled.

### isStrokeEnabled()

Checks if the stroke of a block is enabled.
```javascript
const strokeIsEnabled = engine.block.isStrokeEnabled(block);
```

```typescript
isStrokeEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose stroke state should be queried.

**Returns:** True if the block's stroke is enabled.

### setStrokeOverprint()

Marks the stroke of a block as overprint for PDF export.
The flag is only honored by the PDF writer when the stroke uses a spot color
(Separation/DeviceN). For process-color strokes it is a silent no-op. On-screen
rendering ignores the flag.
```javascript
engine.block.setStrokeOverprint(block, true);
```

```typescript
setStrokeOverprint(id: DesignBlockId, overprint: boolean): void
```

**Parameters:**
- `id` - The block whose stroke overprint flag should be set.
- `overprint` - If true, the stroke is marked as overprint in exported PDFs.

### getStrokeOverprint()

Queries whether the stroke of a block is marked as overprint for PDF export.
```javascript
const overprint = engine.block.getStrokeOverprint(block);
```

```typescript
getStrokeOverprint(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose stroke overprint flag should be queried.

**Returns:** The stroke overprint flag.

### setStrokeColor()

Sets the stroke color of a block.

```typescript
setStrokeColor(id: DesignBlockId, color: Color): void
```

**Parameters:**
- `id` - The block whose stroke color should be set.
- `color` - The color to set.

### getStrokeColor()

Gets the stroke color of a block.

```typescript
getStrokeColor(id: DesignBlockId): Color
```

**Parameters:**
- `id` - The block whose stroke color should be queried.

**Returns:** The stroke color.

### setStrokeWidth()

Sets the stroke width of a block.
When the dash pattern is a preset's pattern at the old width, it is scaled to the new width. Any other
dash pattern keeps its lengths.

```typescript
setStrokeWidth(id: DesignBlockId, width: number): void
```

**Parameters:**
- `id` - The block whose stroke width should be set.
- `width` - The stroke width to be set.

### getStrokeWidth()

Gets the stroke width of a block.

```typescript
getStrokeWidth(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose stroke width should be queried.

**Returns:** The stroke's width.

### setStrokeStyle()

Sets the stroke style of a block.

```typescript
setStrokeStyle(id: DesignBlockId, style: StrokeStyle): void
```

**Parameters:**
- `id` - The block whose stroke style should be set.
- `style` - The stroke style to be set.

### getStrokeStyle()

Gets the stroke style of a block.

```typescript
getStrokeStyle(id: DesignBlockId): StrokeStyle
```

**Parameters:**
- `id` - The block whose stroke style should be queried.

**Returns:** The stroke's style.

### setStrokePosition()

Sets the stroke position of a block.

```typescript
setStrokePosition(id: DesignBlockId, position: StrokePosition): void
```

**Parameters:**
- `id` - The block whose stroke position should be set.
- `position` - The stroke position to be set.

### getStrokePosition()

Gets the stroke position of a block.

```typescript
getStrokePosition(id: DesignBlockId): StrokePosition
```

**Parameters:**
- `id` - The block whose stroke position should be queried.

**Returns:** The stroke position.

### setStrokeCornerGeometry()

Sets the stroke corner geometry of a block.

```typescript
setStrokeCornerGeometry(id: DesignBlockId,
    cornerGeometry: StrokeCornerGeometry): void
```

**Parameters:**
- `id` - The block whose stroke corner geometry should be set.
- `cornerGeometry` - The stroke corner geometry to be set.

### getStrokeCornerGeometry()

Gets the stroke corner geometry of a block.

```typescript
getStrokeCornerGeometry(id: DesignBlockId): StrokeCornerGeometry
```

**Parameters:**
- `id` - The block whose stroke corner geometry should be queried.

**Returns:** The stroke corner geometry.

### setStrokeStartCap()

Sets the cap geometry at the start of an open stroked path. Use this with
`setStrokeEndCap` to set distinct caps for each end of a stroke (for
set both ends at once and is preserved for backwards compatibility.

```typescript
setStrokeStartCap(id: DesignBlockId, cap: StrokeCap): void
```

**Parameters:**
- `id` - The block whose stroke start cap should be set.
- `cap` - The cap geometry to use at the path start.

### getStrokeStartCap()

Gets the cap geometry at the start of an open stroked path.

```typescript
getStrokeStartCap(id: DesignBlockId): StrokeCap
```

**Parameters:**
- `id` - The block whose stroke start cap should be queried.

**Returns:** The start cap.

### setStrokeEndCap()

Sets the cap geometry at the end of an open stroked path. Use this with
`setStrokeStartCap` to set distinct caps for each end of a stroke.

```typescript
setStrokeEndCap(id: DesignBlockId, cap: StrokeCap): void
```

**Parameters:**
- `id` - The block whose stroke end cap should be set.
- `cap` - The cap geometry to use at the path end.

### getStrokeEndCap()

Gets the cap geometry at the end of an open stroked path.

```typescript
getStrokeEndCap(id: DesignBlockId): StrokeCap
```

**Parameters:**
- `id` - The block whose stroke end cap should be queried.

**Returns:** The end cap.

### setStrokeDashStartCap()

Sets the cap geometry at the leading edge of each dash piece (excluding the
line's actual start). Only takes effect when a dash pattern is active.
Distinct from `setStrokeStartCap`, which only applies to the start of the
open path itself.

```typescript
setStrokeDashStartCap(id: DesignBlockId, cap: StrokeCap): void
```

**Parameters:**
- `id` - The block whose dash start cap should be set.
- `cap` - The cap geometry to use at the leading edge of each dash piece.

### getStrokeDashStartCap()

Gets the cap geometry at the leading edge of each dash piece.

```typescript
getStrokeDashStartCap(id: DesignBlockId): StrokeCap
```

**Parameters:**
- `id` - The block whose dash start cap should be queried.

**Returns:** The dash start cap.

### setStrokeDashEndCap()

Sets the cap geometry at the trailing edge of each dash piece (excluding the
line's actual end). Only takes effect when a dash pattern is active. Distinct
from `setStrokeEndCap`, which only applies to the end of the open path itself.

```typescript
setStrokeDashEndCap(id: DesignBlockId, cap: StrokeCap): void
```

**Parameters:**
- `id` - The block whose dash end cap should be set.
- `cap` - The cap geometry to use at the trailing edge of each dash piece.

### getStrokeDashEndCap()

Gets the cap geometry at the trailing edge of each dash piece.

```typescript
getStrokeDashEndCap(id: DesignBlockId): StrokeCap
```

**Parameters:**
- `id` - The block whose dash end cap should be queried.

**Returns:** The dash end cap.

### setStrokeDashArray()

Sets a custom dash pattern for the block's stroke. Semantics match SVG's
`stroke-dasharray`: alternating on/off lengths in design-unit space. When the
pattern is non-empty it overrides the preset implied by `StrokeStyle`. Pass an
empty array to fall back to the preset.

```typescript
setStrokeDashArray(id: DesignBlockId, dashArray: number[]): void
```

**Parameters:**
- `id` - The block whose stroke dash pattern should be set.
- `dashArray` - Alternating on/off lengths. Odd-length arrays are doubled to
  an even length, matching SVG behaviour.

### getStrokeDashArray()

Gets the custom dash pattern of the block's stroke.

```typescript
getStrokeDashArray(id: DesignBlockId): number[]
```

**Parameters:**
- `id` - The block whose stroke dash pattern should be queried.

**Returns:** The dash pattern, or an empty array if no custom pattern is set.

### setStrokeDashOffset()

Sets the dash offset of the block's stroke. Semantics match SVG's
`stroke-dashoffset`. Ignored when the custom dash pattern is empty.

```typescript
setStrokeDashOffset(id: DesignBlockId, dashOffset: number): void
```

**Parameters:**
- `id` - The block whose stroke dash offset should be set.
- `dashOffset` - The dash offset in design-unit space.

### getStrokeDashOffset()

Gets the dash offset of the block's stroke.

```typescript
getStrokeDashOffset(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose stroke dash offset should be queried.

**Returns:** The dash offset.

### getStrokeFill()

Gets the fill block that paints the stroke of a block.

```typescript
getStrokeFill(id: DesignBlockId): DesignBlockId | null
```

**Parameters:**
- `id` - The block whose stroke fill should be returned. Graphic blocks, pages and text blocks are
supported. Captions are not.

**Returns:** The fill block that paints the stroke, or `null` when the stroke uses its color.

### setStrokeFill()

Paints the stroke of a block with a fill block, for example a gradient, instead of the stroke color.
Color, gradient, stripe and image fills are supported; video and pixel stream fills are rejected.
An image covers the frame of the block and the part of the stroke outside it. The crop, the effects and the blur of the block apply only to its fill.
The previous stroke fill block is not destroyed automatically. The fill block may not be the block's own fill.
A stroke color with alpha 0 still hides the stroke; the fill's own colors set the opacity otherwise.
On a text block, a fill clears the stroke color that letters set with `setTextStrokeColor`, so the fill paints the
whole text.
Required scope: 'stroke/change'

```typescript
setStrokeFill(id: DesignBlockId, fill: DesignBlockId | null): void
```

**Parameters:**
- `id` - The block whose stroke should be painted. Graphic blocks, pages and text blocks are supported.
Captions are not. A linked text block refuses a fill block and accepts `null`, which removes its stroke fill.
- `fill` - The fill block, or `null` to paint the stroke with its color again.

## Block Drop Shadow

Configure drop shadow effects, including blur, color, and offset.

### supportsDropShadow()

Checks if a block supports a drop shadow.

```typescript
supportsDropShadow(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True if the block supports a drop shadow.

### setDropShadowEnabled()

Enables or disables the drop shadow of a block.
```javascript
engine.block.setDropShadowEnabled(block, true);
```

```typescript
setDropShadowEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose drop shadow should be enabled or disabled.
- `enabled` - If true, the drop shadow will be enabled.

### isDropShadowEnabled()

Checks if the drop shadow of a block is enabled.
```javascript
const dropShadowIsEnabled = engine.block.isDropShadowEnabled(block);
```

```typescript
isDropShadowEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose drop shadow state should be queried.

**Returns:** True if the block's drop shadow is enabled.

### setDropShadowColor()

Sets the drop shadow color of a block.

```typescript
setDropShadowColor(id: DesignBlockId, color: Color): void
```

**Parameters:**
- `id` - The block whose drop shadow color should be set.
- `color` - The color to set.

### getDropShadowColor()

Gets the drop shadow color of a block.

```typescript
getDropShadowColor(id: DesignBlockId): Color
```

**Parameters:**
- `id` - The block whose drop shadow color should be queried.

**Returns:** The drop shadow color.

### setDropShadowOffsetX()

Sets the drop shadow's horizontal offset.

```typescript
setDropShadowOffsetX(id: DesignBlockId, offsetX: number): void
```

**Parameters:**
- `id` - The block whose drop shadow's X offset should be set.
- `offsetX` - The X offset to be set.

### getDropShadowOffsetX()

Gets the drop shadow's horizontal offset.

```typescript
getDropShadowOffsetX(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose drop shadow's X offset should be queried.

**Returns:** The offset.

### setDropShadowOffsetY()

Sets the drop shadow's vertical offset.

```typescript
setDropShadowOffsetY(id: DesignBlockId, offsetY: number): void
```

**Parameters:**
- `id` - The block whose drop shadow's Y offset should be set.
- `offsetY` - The Y offset to be set.

### getDropShadowOffsetY()

Gets the drop shadow's vertical offset.

```typescript
getDropShadowOffsetY(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose drop shadow's Y offset should be queried.

**Returns:** The offset.

### setDropShadowBlurRadiusX()

Sets the drop shadow's horizontal blur radius.

```typescript
setDropShadowBlurRadiusX(id: DesignBlockId, blurRadiusX: number): void
```

**Parameters:**
- `id` - The block whose drop shadow's blur radius should be set.
- `blurRadiusX` - The blur radius to be set.

### getDropShadowBlurRadiusX()

Gets the drop shadow's horizontal blur radius.

```typescript
getDropShadowBlurRadiusX(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose drop shadow's blur radius should be queried.

**Returns:** The blur radius.

### setDropShadowBlurRadiusY()

Sets the drop shadow's vertical blur radius.

```typescript
setDropShadowBlurRadiusY(id: DesignBlockId, blurRadiusY: number): void
```

**Parameters:**
- `id` - The block whose drop shadow's blur radius should be set.
- `blurRadiusY` - The blur radius to be set.

### getDropShadowBlurRadiusY()

Gets the drop shadow's vertical blur radius.

```typescript
getDropShadowBlurRadiusY(id: DesignBlockId): number
```

**Parameters:**
- `id` - The block whose drop shadow's blur radius should be queried.

**Returns:** The blur radius.

### setDropShadowClip()

Sets the drop shadow's clipping behavior.
This only applies to shapes.

```typescript
setDropShadowClip(id: DesignBlockId, clip: boolean): void
```

**Parameters:**
- `id` - The block whose drop shadow's clip should be set.
- `clip` - The drop shadow's clip to be set.

### getDropShadowClip()

Gets the drop shadow's clipping behavior.

```typescript
getDropShadowClip(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose drop shadow's clipping should be queried.

**Returns:** The drop shadow's clipping state.

## Block Cutout

Create cutout operations and path-based modifications.

### createCutoutFromBlocks()

Creates a cutout block from the contours of other blocks.
The path is derived from either existing vector paths or by vectorizing the block's appearance.
Performs an internal update to lay out pending changes, as the overload with options does.

```typescript
createCutoutFromBlocks(ids: DesignBlockId[],
    vectorizeDistanceThreshold?: number,
    simplifyDistanceThreshold?: number,
    useExistingShapeInformation?: boolean): DesignBlockId
```

**Parameters:**
- `ids` - The blocks whose shape will serve as the basis for the cutout's path.
- `vectorizeDistanceThreshold` - Max deviation from the original contour during vectorization.
- `simplifyDistanceThreshold` - Max deviation for path simplification. 0 disables simplification.
- `useExistingShapeInformation` - If true, use existing vector paths.

**Returns:** The newly created block or an error.

### createCutoutFromPath()

Creates a cutout block from an SVG path string.

```typescript
createCutoutFromPath(path: string): DesignBlockId
```

**Parameters:**
- `path` - An SVG string describing a path.

**Returns:** The newly created block or an error.

### createCutoutFromOperation()

Creates a new cutout block by performing a boolean operation on existing cutout blocks.

```typescript
createCutoutFromOperation(ids: DesignBlockId[],
    op: CutoutOperation): DesignBlockId
```

**Parameters:**
- `ids` - The cutout blocks with which to perform to the operation.
- `op` - The boolean operation to perform.

**Returns:** The newly created block or an error.

## Block Text

### replaceText()

Replaces a range of text in a text block.
```javascript
engine.block.replaceText(text, 'Hello World');
engine.block.replaceText(text, 'Alex', 6, 11);
```

```typescript
replaceText(id: DesignBlockId,
    text: string,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block into which to insert the given text.
- `text` - The text which should replace the selected range in the block.
- `from` - The start index of the UTF-16 range to replace. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to replace. Defaults to the end of the current selection or text.

### getTextAsHTML()

Gets a range of a text block as HTML with its formatting, for the clipboard.
The HTML states the color, background color, weight, italic, decorations, script style, case, font size and
typeface of each run as inline CSS. It states the list style, list level and alignment of each paragraph. Other
apps read it on paste, and `replaceTextWithHTML` reads every property back. The typeface applies only when a
typeface of the scene holds its font file. The font size and the line height are CSS values, so other apps show them as the block does.
```javascript
document.addEventListener('copy', (event) => {
  event.clipboardData?.setData('text/html', engine.block.getTextAsHTML(text));
  event.preventDefault();
});
```

```typescript
getTextAsHTML(id: DesignBlockId, from?: number, to?: number): string
```

**Parameters:**
- `id` - The text block to read.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The HTML, or an empty string for an empty range.

### replaceTextWithHTML()

Replaces a range of a text block with the text and the formatting of HTML, such as the HTML of a paste.
HTML from `getTextAsHTML` sets every property it carries. Its typeface applies only when a typeface of the scene
holds its font file. Otherwise the text keeps the typeface at the cursor, with the weight and style of the source.
HTML of another app, such as Google Docs, Word, a web page or an Apple app, sets weight, italic and decorations.
It also sets the script style, case, colors, font size, letter spacing, line height, lists and alignment. A CSS
px is one pixel of a scene whose font size unit is `'Pixel'`. The text takes the first font family of the HTML
that a typeface of the asset sources has. Without such a typeface, it keeps the typeface at the cursor.
A gray, black or white that covers the largest part of the text is the default color of that app. It is not
applied, and the same rule applies to the background color. A pasted paragraph without a list keeps the list of
the target paragraph. Without the `text/character` scope, only the text is inserted, with the style at the cursor.
Without the `fill/change` scope, or when the text color is bound to a variable, no color is pasted. When the font
size, the line height or the typeface of the block is bound to a variable, it is not pasted.
While the block is being edited and no range is given, the selection is replaced and the cursor moves behind the
inserted text.
```javascript
engine.block.replaceTextWithHTML(text, '<p><b>Hello</b> <i>world</i></p>');
document.addEventListener('paste', (event) => {
  const html = event.clipboardData?.getData('text/html');
  if (html) {
    engine.block.replaceTextWithHTML(text, html);
    event.preventDefault();
  }
});
```

```typescript
replaceTextWithHTML(id: DesignBlockId,
    html: string,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block into which to insert the HTML.
- `html` - The HTML. Markup that is not supported keeps only its text.
- `from` - The start index of the UTF-16 range to replace. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to replace. If `from` is not negative and `to` is negative, the HTML
is inserted at `from`. Otherwise it defaults to the end of the current selection or text.

### removeText()

Removes a range of text from a text block.
```javascript
engine.block.removeText(text, 0, 6);
```

```typescript
removeText(id: DesignBlockId, from?: number, to?: number): void
```

**Parameters:**
- `id` - The text block from which the selected text should be removed.
- `from` - The start index of the UTF-16 range to remove. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to remove. Defaults to the end of the current selection or text.

### setTextColor()

Sets the color for a range of text. A range that covers the whole text replaces a gradient, image or video fill
of the block with a solid fill of the color.
```javascript
engine.block.setTextColor(text, { r: 0.0, g: 0.0, b: 0.0, a: 1.0 }, 1, 4);
```

```typescript
setTextColor(id: DesignBlockId,
    color: Color,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose color should be changed.
- `color` - The new color of the selected text range.
- `from` - The start index of the UTF-16 range to change. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to change. Defaults to the end of the current selection or text.

### getTextColors()

Gets the unique colors within a range of text.
```javascript
const colorsInRange = engine.block.getTextColors(text, 2, 5);
```

```typescript
getTextColors(id: DesignBlockId, from?: number, to?: number): Array<Color>
```

**Parameters:**
- `id` - The text block whose colors should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of colors.

### setTextBackgroundColor()

Sets the background color for a range of text, and turns the background of the range on.
The background is drawn as a rectangle behind each affected text run, or as a band along the curve for text
on a path.
A fully transparent color keeps the background on. To remove the background, call
`setTextBackgroundColorEnabled` with false.
Unlike `setTextStrokeColor`, this also turns the background on.
The run background is independent of the block-level background color
('backgroundColor/color'); it is drawn on top of the block-level background.
```javascript
engine.block.setTextBackgroundColor(text, { r: 1.0, g: 1.0, b: 0.0, a: 1.0 }, 1, 4);
```

```typescript
setTextBackgroundColor(id: DesignBlockId,
    color: Color,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose background color should be changed.
- `color` - The new background color of the selected text range.
- `from` - The start index of the UTF-16 range to change. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to change. Defaults to the end of the current selection or text.

### getTextBackgroundColors()

Gets the unique background colors within a range of text.
A background that is off reports its color too, so `getTextBackgroundColorEnabled` tells whether it is drawn.
Text without a background is reported as a fully transparent color.
```javascript
const backgroundColorsInRange = engine.block.getTextBackgroundColors(text, 2, 5);
```

```typescript
getTextBackgroundColors(id: DesignBlockId,
    from?: number,
    to?: number): Array<Color>
```

**Parameters:**
- `id` - The text block whose background colors should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of background colors.

### setTextBackgroundColorEnabled()

Turns the background on or off for a range of text.
Turning it off keeps its color, and turning it on again restores that color. Text that has no background gets
the default color, sRGB (1, 0.921, 0.231, 1), when it turns on. Turning off a fully transparent black removes
the background, so turning it on again gives the default color.
Required scope: 'fill/change'
```javascript
engine.block.setTextBackgroundColorEnabled(text, false, 1, 4);
```

```typescript
setTextBackgroundColorEnabled(id: DesignBlockId,
    enabled: boolean,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose background should be changed.
- `enabled` - Whether the selected text range draws its background.
- `from` - The start index of the UTF-16 range to change. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to change. Defaults to the end of the current selection or text.

### getTextBackgroundColorEnabled()

Gets the unique background states within a range of text.
Text without a background reports false.
```javascript
const backgroundStatesInRange = engine.block.getTextBackgroundColorEnabled(text, 2, 5);
```

```typescript
getTextBackgroundColorEnabled(id: DesignBlockId,
    from?: number,
    to?: number): Array<boolean>
```

**Parameters:**
- `id` - The text block whose background states should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of background states.

### setTextStrokeEnabled()

Turns the stroke on or off for a range of text.
A range stroke overrides the block stroke ('stroke/enabled'): a range with its stroke on draws it even when the
block stroke is off.
On a text block, a range over the whole text sets the block's 'stroke/enabled' instead, and clears it on every
letter. On a caption, a call without a range does so for every caption of its track that allows 'stroke/change'.
A range on a caption changes only its letters.
Required scope: 'stroke/change'
```javascript
engine.block.setTextStrokeEnabled(text, true, 1, 4);
```

```typescript
setTextStrokeEnabled(id: DesignBlockId,
    enabled: boolean,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose stroke should be changed.
- `enabled` - Whether the selected text range draws a stroke.
- `from` - The start index of the UTF-16 range to change. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to change. Defaults to the end of the current selection or text.

### getTextStrokeEnabled()

Gets the unique stroke states within a range of text.
Text that sets no stroke state of its own reports the block value ('stroke/enabled').
```javascript
const strokeStatesInRange = engine.block.getTextStrokeEnabled(text, 2, 5);
```

```typescript
getTextStrokeEnabled(id: DesignBlockId,
    from?: number,
    to?: number): Array<boolean>
```

**Parameters:**
- `id` - The text block whose stroke states should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of stroke states.

### setTextStrokeColor()

Sets the stroke color for a range of text.
A range stroke overrides the block stroke color ('stroke/color') and the block's stroke fill. It is a solid color
only.
On a text block, a range over the whole text sets the block's 'stroke/color' instead, and clears it on every
letter. On a caption, a call without a range does so for every caption of its track that allows 'stroke/change'.
A range on a caption changes only its letters.
Note that a color for the whole text also removes the stroke fill of the block.
Required scope: 'stroke/change'
```javascript
engine.block.setTextStrokeColor(text, { r: 1.0, g: 0.0, b: 0.0, a: 1.0 }, 1, 4);
```

```typescript
setTextStrokeColor(id: DesignBlockId,
    color: Color,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose stroke color should be changed.
- `color` - The new stroke color of the selected text range. Its alpha is the stroke opacity.
- `from` - The start index of the UTF-16 range to change. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to change. Defaults to the end of the current selection or text.

### getTextStrokeColors()

Gets the unique stroke colors within a range of text.
Text that sets no stroke color of its own reports the block value ('stroke/color').
```javascript
const strokeColorsInRange = engine.block.getTextStrokeColors(text, 2, 5);
```

```typescript
getTextStrokeColors(id: DesignBlockId,
    from?: number,
    to?: number): Array<Color>
```

**Parameters:**
- `id` - The text block whose stroke colors should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of stroke colors.

### setTextStrokeWidth()

Sets the stroke width for a range of text.
A range stroke width overrides the block stroke width ('stroke/width').
On a text block, a range over the whole text sets the block's 'stroke/width' instead, and clears it on every
letter. On a caption, a call without a range does so for every caption of its track that allows 'stroke/change'.
A range on a caption changes only its letters.
Required scope: 'stroke/change'
```javascript
engine.block.setTextStrokeWidth(text, 2.0, 1, 4);
```

```typescript
setTextStrokeWidth(id: DesignBlockId,
    width: number,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose stroke width should be changed.
- `width` - The new stroke width of the selected text range in design units. It must be finite and not negative.
- `from` - The start index of the UTF-16 range to change. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range to change. Defaults to the end of the current selection or text.

### getTextStrokeWidths()

Gets the unique stroke widths within a range of text.
Text that sets no stroke width of its own reports the block value ('stroke/width').
```javascript
const strokeWidthsInRange = engine.block.getTextStrokeWidths(text, 2, 5);
```

```typescript
getTextStrokeWidths(id: DesignBlockId,
    from?: number,
    to?: number): Array<number>
```

**Parameters:**
- `id` - The text block whose stroke widths should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of stroke widths in design units.

### setTextFontWeight()

Sets the font weight for a range of text.
```javascript
engine.block.setTextFontWeight(text, 'bold', 0, 5);
```

```typescript
setTextFontWeight(id: DesignBlockId,
    fontWeight: FontWeight,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose weight should be changed.
- `fontWeight` - The new weight of the selected text range.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextFontWeights()

Gets the unique font weights within a range of text.
```javascript
const fontWeights = engine.block.getTextFontWeights(text, 0, 6);
```

```typescript
getTextFontWeights(id: DesignBlockId,
    from?: number,
    to?: number): FontWeight[]
```

**Parameters:**
- `id` - The text block whose font weights should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of font weights.

### setTextFontSize()

Sets the font size for a range of text.
```javascript
// With font size only, in the scene's font size unit (points by default)
engine.block.setTextFontSize(text, 12);
// With font size and options object
engine.block.setTextFontSize(text, 16, { unit: 'Pixel' });
engine.block.setTextFontSize(text, 24, { unit: 'Point', from: 0, to: 10 });
```

```typescript
setTextFontSize(id: DesignBlockId,
    fontSize: number,
    options?: TextFontSizeOptions): void
```

**Parameters:**
- `id` - The text block whose font size should be changed.
- `fontSize` - The new font size value.
- `options` - An options object with unit, from, and to properties.

### getTextFontSizes()

Gets the unique font sizes within a range of text.
```javascript
// Get all font sizes
const fontSizes = engine.block.getTextFontSizes(text);
// Get font sizes for a range
const fontSizes = engine.block.getTextFontSizes(text, 0, 10);
// With options object
const sizesInPx = engine.block.getTextFontSizes(text, { unit: 'Pixel' });
const sizesInRange = engine.block.getTextFontSizes(text, { unit: 'Millimeter', from: 5, to: 15 });
```

```typescript
getTextFontSizes(id: DesignBlockId, options?: TextFontSizeOptions): number[]
```

**Parameters:**
- `id` - The text block whose font sizes should be returned.
- `options` - An options object with unit, from, and to properties.

**Returns:** The ordered unique list of font sizes.

### setTextFontStyle()

Sets the font style for a range of text.
```javascript
engine.block.setTextFontStyle(text, 'italic', 0, 5);
```

```typescript
setTextFontStyle(id: DesignBlockId,
    fontStyle: FontStyle,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose style should be changed.
- `fontStyle` - The new style of the selected text range.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### setTextFontWeightAndStyle()

Sets the font weight and the font style for a range of text in one step.
Each run gets the font of its typeface with exactly this weight and style. Separate calls to
`setTextFontWeight` and `setTextFontStyle` pass through a face in between, so they fail when the typeface
lacks that face.
```javascript
engine.block.setTextFontWeightAndStyle(text, 'bold', 'italic', 0, 5);
```

```typescript
setTextFontWeightAndStyle(id: DesignBlockId,
    fontWeight: FontWeight,
    fontStyle: FontStyle,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose weight and style should be changed.
- `fontWeight` - The new weight of the selected text range.
- `fontStyle` - The new style of the selected text range.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextFontStyles()

Gets the unique font styles within a range of text.
```javascript
const fontStyles = engine.block.getTextFontStyles(text);
```

```typescript
getTextFontStyles(id: DesignBlockId, from?: number, to?: number): FontStyle[]
```

**Parameters:**
- `id` - The text block whose font styles should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered unique list of font styles.

### getTextCases()

Gets the unique text cases within a range of text.
```javascript
const textCases = engine.block.getTextCases(text);
```

```typescript
getTextCases(id: DesignBlockId, from?: number, to?: number): TextCase[]
```

**Parameters:**
- `id` - The text block whose text cases should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered list of text cases.

### setTextCase()

Sets the text case for a range of text.
```javascript
engine.block.setTextCase(text, 'Titlecase');
```

```typescript
setTextCase(id: DesignBlockId,
    textCase: TextCase,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose text case should be changed.
- `textCase` - The new text case value.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextScriptStyles()

Gets the unique text script styles within a range of text.
```javascript
const scriptStyles = engine.block.getTextScriptStyles(text);
// e.g., ['Normal', 'Superscript']
```

```typescript
getTextScriptStyles(id: DesignBlockId,
    from?: number,
    to?: number): ScriptStyle[]
```

**Parameters:**
- `id` - The text block whose script styles should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered list of unique script styles.

### setTextScriptStyle()

Sets the script style for a range of text.
Superscript and subscript text is scaled down and shifted off the regular baseline.
The block properties 'text/superscriptFontScale', 'text/superscriptVerticalShift',
'text/subscriptFontScale' and 'text/subscriptVerticalShift' adjust the scale and shift.
```javascript
engine.block.setTextScriptStyle(text, 'Superscript');
```

```typescript
setTextScriptStyle(id: DesignBlockId,
    scriptStyle: ScriptStyle,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose script style should be changed.
- `scriptStyle` - The new script style.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextDecorations()

Gets the unique text decoration configurations within a range of text.
Each element of the returned array is a decoration configuration representing
a unique combination of lines, style, color, and thickness found in the range.
```javascript
const decorations = engine.block.getTextDecorations(text);
// e.g., [{ lines: ['None'] }, { lines: ['Underline'], style: 'Dashed' }]
```

```typescript
getTextDecorations(id: DesignBlockId,
    from?: number,
    to?: number): TextDecorationConfig[]
```

**Parameters:**
- `id` - The text block whose text decorations should be returned.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered list of unique decoration configurations.

### setTextDecoration()

Sets the text decoration for a range of text.
The config specifies which decoration lines, style, underline color, thickness, and offset to apply.
Use `{ lines: ['None'] }` to remove all decorations.
```javascript
engine.block.setTextDecoration(text, { lines: ['Underline'] });
engine.block.setTextDecoration(text, { lines: ['Underline', 'Strikethrough'], style: 'Dashed' });
engine.block.setTextDecoration(text, { lines: ['Overline'], style: 'Wavy', underlineThickness: 2.0 });
engine.block.setTextDecoration(text, { lines: ['None'] }); // Remove decorations
```

```typescript
setTextDecoration(id: DesignBlockId,
    config: TextDecorationConfig,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose text decoration should be changed.
- `config` - The decoration configuration to apply.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### setTextKerning()

Sets kerning for a grapheme range.
Applies an additional offset in em units on top of the font's built-in kern.
`1.0` equals the run's font size, so the offset scales proportionally with text size.
```javascript
engine.block.setTextKerning(text, 0.1); // add 10% of font size as extra spacing
engine.block.setTextKerning(text, -0.05, 0, 5); // tighten first 5 graphemes
engine.block.setTextKerning(text, 0); // reset to no extra offset
```

```typescript
setTextKerning(id: DesignBlockId,
    kerning: number,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `kerning` - Additional kerning in em units (1.0 = one full em). Use 0 for no extra offset.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextKernings()

Returns the unique kerning values across the grapheme range.
```javascript
const kernings = engine.block.getTextKernings(text); // e.g. [0] or [0.1, 0]
```

```typescript
getTextKernings(id: DesignBlockId, from?: number, to?: number): number[]
```

**Parameters:**
- `id` - The text block to query.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### setTextHorizontalScale()

Sets the horizontal scale of the glyphs in a grapheme range.
Stretches or compresses the glyphs, their letter spacing and their kerning horizontally.
The font size and the line height do not change. Text typed into the range takes the same scale.
```javascript
engine.block.setTextHorizontalScale(text, 2); // make the glyphs twice as wide
engine.block.setTextHorizontalScale(text, 0.8, 0, 5); // compress the first 5 graphemes
engine.block.setTextHorizontalScale(text, 1); // draw the glyphs as designed
```

```typescript
setTextHorizontalScale(id: DesignBlockId,
    scale: number,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `scale` - The factor from 0.01 to 10. 1 draws the glyphs as designed.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextHorizontalScales()

Returns the unique horizontal scale factors across the grapheme range, in text order.
```javascript
const scales = engine.block.getTextHorizontalScales(text); // e.g. [1] or [2, 1]
```

```typescript
getTextHorizontalScales(id: DesignBlockId,
    from?: number,
    to?: number): number[]
```

**Parameters:**
- `id` - The text block to query.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### setTextOpenTypeFeatures()

Sets the OpenType features of a text range, such as `tnum` for digits of equal width.
The list replaces the features that the range had, and an empty list removes them. When a tag repeats, the
last entry wins. The features apply after the ligature and kerning settings of the block, so an entry for
`liga` or `kern` overrides them in the range. A tag that the font does not have changes nothing.
`editor.getFontInfo` lists the features of a font.
Required scope: "text/character"
```javascript
engine.block.setTextOpenTypeFeatures(text, [{ tag: 'tnum', value: 1 }]); // digits of equal width
engine.block.setTextOpenTypeFeatures(text, [{ tag: 'liga', value: 0 }], 0, 5); // no ligatures in the first 5
engine.block.setTextOpenTypeFeatures(text, []); // remove all features
```

```typescript
setTextOpenTypeFeatures(id: DesignBlockId,
    features: OpenTypeFeature[],
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `features` - The features. Each tag has four ASCII characters. A value of 0 turns the feature off, 1 turns
it on, and a larger value selects an alternate by its index.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextOpenTypeFeatures()

Returns the unique OpenType feature lists across a text range.
Each list holds one entry per tag, sorted by tag. A range without features returns one empty list.
```javascript
const features = engine.block.getTextOpenTypeFeatures(text); // e.g. [[]] or [[{ tag: 'tnum', value: 1 }], []]
```

```typescript
getTextOpenTypeFeatures(id: DesignBlockId,
    from?: number,
    to?: number): OpenTypeFeature[][]
```

**Parameters:**
- `id` - The text block to query.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The unique feature lists in the range.

### setTextVariationAxes()

Sets the variation axis values of a text range, such as `wdth` for the width of a variable font.
The list replaces the axis values that the range had, and an empty list removes them. When a tag repeats, the
last entry wins. An axis without a value keeps the value that the font file and the font weight and style
select. A `wght` entry overrides the font weight with any value, such as 450, and `setTextFontWeight` does not
remove it. An `ital` or `slnt` entry overrides the font style in the same way, and `setTextFontStyle` does not
remove it either. The font clamps a value to the range of its axis, and an axis that the font does not have changes
nothing. Values keep three decimals. `editor.getFontInfo` lists the axes of a font.
Required scope: "text/character"
```javascript
engine.block.setTextVariationAxes(text, [{ tag: 'wdth', value: 75 }]); // a narrower width
engine.block.setTextVariationAxes(text, [{ tag: 'wght', value: 450 }], 0, 5); // a weight between two named ones
engine.block.setTextVariationAxes(text, []); // remove all axis values
```

```typescript
setTextVariationAxes(id: DesignBlockId,
    axes: VariationAxisValue[],
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `axes` - The axis values. Each tag has four ASCII characters.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextVariationAxes()

Returns the unique variation axis value lists across a text range.
Each list holds one entry per tag, sorted by tag. A range without axis values returns one empty list.
```javascript
const axes = engine.block.getTextVariationAxes(text); // e.g. [[]] or [[{ tag: 'wdth', value: 75 }]]
```

```typescript
getTextVariationAxes(id: DesignBlockId,
    from?: number,
    to?: number): VariationAxisValue[][]
```

**Parameters:**
- `id` - The text block to query.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The unique axis value lists in the range.

### setTextBaselineShift()

Sets the baseline shift for a grapheme range.
Moves the glyphs of the range up from the baseline, or down for a negative value.
The value is in design units. The line height does not change.
```javascript
engine.block.setTextBaselineShift(text, 4); // raise the whole text by 4 design units
engine.block.setTextBaselineShift(text, -2, 0, 5); // lower the first 5 graphemes
engine.block.setTextBaselineShift(text, 0); // back on the baseline
```

```typescript
setTextBaselineShift(id: DesignBlockId,
    baselineShift: number,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `baselineShift` - The vertical offset in design units. Positive values move the glyphs up.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextBaselineShifts()

Returns the unique baseline shift values across the grapheme range, in design units.
```javascript
const shifts = engine.block.getTextBaselineShifts(text); // e.g. [0] or [4, 0]
```

```typescript
getTextBaselineShifts(id: DesignBlockId,
    from?: number,
    to?: number): number[]
```

**Parameters:**
- `id` - The text block to query.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The unique baseline shift values in text order.

### toggleTextDecorationUnderline()

Toggles the underline decoration for a text range.
If any part of the range does not have underline, the entire range gets underline.
If the entire range already has underline, it is removed.
Other decoration lines (strikethrough, overline) on each text run are preserved.
```javascript
engine.block.toggleTextDecorationUnderline(text);
```

```typescript
toggleTextDecorationUnderline(id: DesignBlockId,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### toggleTextDecorationStrikethrough()

Toggles the strikethrough decoration for a text range.
If any part of the range does not have strikethrough, the entire range gets strikethrough.
If the entire range already has strikethrough, it is removed.
Other decoration lines (underline, overline) on each text run are preserved.
```javascript
engine.block.toggleTextDecorationStrikethrough(text);
```

```typescript
toggleTextDecorationStrikethrough(id: DesignBlockId,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### toggleTextDecorationOverline()

Toggles the overline decoration for a text range.
If any part of the range does not have overline, the entire range gets overline.
If the entire range already has overline, it is removed.
Other decoration lines (underline, strikethrough) on each text run are preserved.
```javascript
engine.block.toggleTextDecorationOverline(text);
```

```typescript
toggleTextDecorationOverline(id: DesignBlockId,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTextHorizontalAlignment()

Gets the paragraph-level horizontal alignment override for a specific paragraph,
or the block-level alignment.
```javascript
const alignment = engine.block.getTextHorizontalAlignment(text, 0);
const blockAlignment = engine.block.getTextHorizontalAlignment(text); // paragraphIndex defaults to -1
// e.g. 'Left' | 'Right' | 'Center' | 'Justify' | 'Auto' | undefined
```

```typescript
getTextHorizontalAlignment(id: DesignBlockId,
    paragraphIndex?: number): TextHorizontalAlignment | undefined
```

**Parameters:**
- `id` - The text block to query.
- `paragraphIndex` - The 0-based index of the paragraph to query.
Negative values return the block-level `text/horizontalAlignment` setting.

**Returns:** The paragraph override, `undefined` if no override is set,
or the block-level alignment when `paragraphIndex < 0`.

### setTextHorizontalAlignment()

Sets the paragraph-level horizontal alignment override for one or all paragraphs.
```javascript
engine.block.setTextHorizontalAlignment(text, 'Center', 0);
engine.block.setTextHorizontalAlignment(text, undefined, 0); // clear override
engine.block.setTextHorizontalAlignment(text, 'Right'); // apply to all
engine.block.setTextHorizontalAlignment(text, 'Justify'); // stretch every line but each paragraph's last
```

```typescript
setTextHorizontalAlignment(id: DesignBlockId,
    alignment: TextHorizontalAlignment | undefined,
    paragraphIndex?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `alignment` - The alignment to apply, or `undefined` to clear the paragraph override.
`'Justify'` stretches every line of a paragraph except the last.
The last line keeps its natural width and follows the text direction, like `'Auto'`.
- `paragraphIndex` - The 0-based index of the paragraph.
Negative values clear all paragraph-level alignment overrides and, when `alignment` is provided,
apply that alignment to the whole text block.

### getTextListStyle()

Gets the list style for a specific paragraph of a text block.
```javascript
const listStyle = engine.block.getTextListStyle(text, 0);
```

```typescript
getTextListStyle(id: DesignBlockId, paragraphIndex: number): ListStyle
```

**Parameters:**
- `id` - The text block whose list style should be returned.
- `paragraphIndex` - The 0-based index of the paragraph. Must be non-negative:
unlike the setter, a negative index throws.

**Returns:** The list style of the paragraph.

### setTextListStyle()

Sets the list style for a specific paragraph or all paragraphs of a text block.
```javascript
engine.block.setTextListStyle(text, 'Unordered');
engine.block.setTextListStyle(text, 'Ordered', 0, 2);
```

```typescript
setTextListStyle(id: DesignBlockId,
    listStyle: ListStyle,
    paragraphIndex?: number,
    listLevel?: number): void
```

**Parameters:**
- `id` - The text block whose list style should be changed.
- `listStyle` - The list style to apply.
- `paragraphIndex` - The 0-based index of the paragraph to modify. Negative values apply to all paragraphs.
- `listLevel` - Optional list nesting level to set atomically with the list style (0 = outermost).
                   When omitted the existing list level of each paragraph is preserved.
                   Has no visual effect when listStyle is 'None'.

### getTextListLevel()

Gets the list nesting level for a specific paragraph of a text block.
```javascript
const listLevel = engine.block.getTextListLevel(text, 0);
```

```typescript
getTextListLevel(id: DesignBlockId, paragraphIndex: number): number
```

**Parameters:**
- `id` - The text block whose list level should be returned.
- `paragraphIndex` - The 0-based index of the paragraph. Must be non-negative:
unlike the setter, a negative index throws.

**Returns:** The list nesting level of the paragraph.

### setTextListLevel()

Sets the list nesting level for a specific paragraph or all paragraphs of a text block.
```javascript
engine.block.setTextListLevel(text, 1);
engine.block.setTextListLevel(text, 2, 0);
```

```typescript
setTextListLevel(id: DesignBlockId,
    listLevel: number,
    paragraphIndex?: number): void
```

**Parameters:**
- `id` - The text block whose list level should be changed.
- `listLevel` - The list nesting level (0 = outermost).
- `paragraphIndex` - The 0-based index of the paragraph to modify. Negative values apply to all paragraphs.

### getTextParagraphIndices()

Returns the 0-based paragraph indices that overlap the given UTF-16 range.
The range is half-open (exclusive): `from` is inclusive, `to` is exclusive (one past the last
code unit of interest). When `from === to` the range is a cursor position and the paragraph
containing `from` is returned. This convention matches `getTextCursorRange`, so the values
it returns can be passed directly without adjustment.
Negative values for either parameter cause all paragraph indices to be returned.
```javascript
const indices = engine.block.getTextParagraphIndices(text);
const { from, to } = engine.block.getTextCursorRange();
const indices = engine.block.getTextParagraphIndices(text, from, to);
```

```typescript
getTextParagraphIndices(id: DesignBlockId,
    from?: number,
    to?: number): number[]
```

**Parameters:**
- `id` - The text block to query.
- `from` - The inclusive start UTF-16 index. Negative values reference the entire text.
- `to` - The exclusive end UTF-16 index. Negative values reference the entire text.

**Returns:** The paragraph indices overlapping the range.

### setTextLineHeight()

Sets the line height multiplier for a specific paragraph or all paragraphs of a text block.
```javascript
engine.block.setTextLineHeight(text, 1.5);
engine.block.setTextLineHeight(text, 1.5, 0);
engine.block.setTextLineHeight(text, null); // reset all paragraphs to block default
```
The call fails with `BLOCK.PROPERTY_BOUND` while the line height of the block is bound to a
variable.

```typescript
setTextLineHeight(id: DesignBlockId,
    lineHeight: number | null,
    paragraphIndex?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `lineHeight` - The line height multiplier, a finite value above 0, or `null` to reset to
the block-level default.
- `paragraphIndex` - The 0-based index of the paragraph to modify. Negative values apply to all paragraphs.

### getTextLineHeight()

Returns the line height multiplier for a specific paragraph of a text block.
Returns the per-paragraph override if one is set, otherwise returns the block-level `lineHeight`.
```javascript
const lineHeight = engine.block.getTextLineHeight(text, 0);
```

```typescript
getTextLineHeight(id: DesignBlockId, paragraphIndex: number): number
```

**Parameters:**
- `id` - The text block to query.
- `paragraphIndex` - The 0-based index of the paragraph. Must be non-negative:
unlike the setter, a negative index throws.

**Returns:** The line height multiplier for the paragraph.

### canToggleBoldFont()

Checks if the bold font weight can be toggled for a range of text.
Returns true if any part of the range is not bold and the bold font is available.
```javascript
const canToggleBold = engine.block.canToggleBoldFont(text);
```

```typescript
canToggleBoldFont(id: DesignBlockId, from?: number, to?: number): boolean
```

**Parameters:**
- `id` - The text block to check.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** Whether the font weight can be toggled.

### canToggleItalicFont()

Checks if the italic font style can be toggled for a range of text.
Returns true if any part of the range is not italic and the italic font is available.
```javascript
const canToggleItalic = engine.block.canToggleItalicFont(text);
```

```typescript
canToggleItalicFont(id: DesignBlockId, from?: number, to?: number): boolean
```

**Parameters:**
- `id` - The text block to check.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** Whether the font style can be toggled.

### toggleBoldFont()

Toggles the font weight of a text range between bold and normal.
If any part of the range is not bold, the entire range becomes bold. If the entire range is already bold, it becomes normal.
```javascript
engine.block.toggleBoldFont(text);
```

```typescript
toggleBoldFont(id: DesignBlockId, from?: number, to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### toggleItalicFont()

Toggles the font style of a text range between italic and normal.
If any part of the range is not italic, the entire range becomes italic. If the entire range is already italic, it becomes normal.
```javascript
engine.block.toggleItalicFont(text);
```

```typescript
toggleItalicFont(id: DesignBlockId, from?: number, to?: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### setFont()

Sets the font and typeface for an entire text block.
Existing formatting is reset.
```javascript
engine.block.setFont(text, font.uri, typeface);
```

```typescript
setFont(id: DesignBlockId, fontFileUri: string, typeface: Typeface): void
```

**Parameters:**
- `id` - The text block whose font should be changed.
- `fontFileUri` - The URI of the new font file.
- `typeface` - The typeface of the new font.

### setFontRequest()

Calls `setFontRequest` for every block of a list, all or nothing. Checks every block before the first change, so
a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list
changes nothing and succeeds. Changes the whole text of each block.

```typescript
setFontRequest(ids: DesignBlockId[], request: FontRequest): void
```

**Parameters:**
- `ids` - The blocks to change.

### getFontRequests()

Returns unique authored font requests in a UTF-16 source-text range.
Omitted bounds use the current selection, or the whole text without a selection.

```typescript
getFontRequests(id: DesignBlockId, from?: number, to?: number): FontRequest[]
```

### setTypeface()

Sets the typeface for a range of text.
The current formatting is retained as much as possible.
```javascript
engine.block.setTypeface(text, typeface, 2, 5);
```

```typescript
setTypeface(id: DesignBlockId,
    typeface: Typeface,
    from?: number,
    to?: number): void
```

**Parameters:**
- `id` - The text block whose font should be changed.
- `typeface` - The new typeface.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

### getTypeface()

Gets the base typeface of a text block.
This does not return the typefaces of individual text runs.
```javascript
const defaultTypeface = engine.block.getTypeface(text);
```

```typescript
getTypeface(id: DesignBlockId): Typeface
```

**Parameters:**
- `id` - The text block whose typeface should be queried.

**Returns:** the typeface property of the text block.

### setTextAllowedTypefaces()

Sets the typefaces that a font change may give a text block.
`setFont`, `setTypeface` and a bound typeface variable then throw for any other typeface. The current font stays
as it is. An empty list allows every typeface. Required scope: 'text/character'.
```javascript
engine.block.setTextAllowedTypefaces(text, ['Roboto', 'Inter']);
```

```typescript
setTextAllowedTypefaces(id: DesignBlockId, typefaceNames: string[]): void
```

**Parameters:**
- `id` - The text block.
- `typefaceNames` - The names of the allowed typefaces, as `Typeface.name` holds them.

### getTextAllowedTypefaces()

Gets the typefaces that a font change may give a text block. Font pickers offer only these.
```javascript
const allowed = engine.block.getTextAllowedTypefaces(text);
```

```typescript
getTextAllowedTypefaces(id: DesignBlockId): string[]
```

**Parameters:**
- `id` - The text block.

**Returns:** The names of the allowed typefaces. An empty list allows every typeface.

### getTypefaces()

Gets the unique typefaces within a range of text.
```javascript
const currentTypefaces = engine.block.getTypefaces(text);
```

```typescript
getTypefaces(id: DesignBlockId, from?: number, to?: number): Typeface[]
```

**Parameters:**
- `id` - The text block whose typefaces should be queried.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The unique typefaces in the range.

### getTextRuns()

Gets all text runs within a range of text.

```typescript
getTextRuns(id: DesignBlockId, from?: number, to?: number): TextRunInfo[]
```

**Parameters:**
- `id` - The text block to query.
- `from` - The start index of the UTF-16 range. Defaults to the start of the current selection or text.
- `to` - The end index of the UTF-16 range. Defaults to the end of the current selection or text.

**Returns:** The ordered list of text runs covering the requested range.

### getTextCursorRange()

Gets the current text cursor or selection range.
Returns the UTF-16 indices of the selected range of the text block that is currently being
edited. The range is half-open (exclusive): `from` is the index of the first selected code
unit, `to` is one past the last selected code unit. When `from === to` the cursor is
positioned between characters with no text selected.
On a linked text block, the call can run an internal update first when the layout has pending changes.
```javascript
const selectedRange = engine.block.getTextCursorRange();
```

```typescript
getTextCursorRange(): Range
```

**Returns:** The selected UTF-16 range or `{ from: -1, to: -1 }` if no text block is being edited.

### setTextCursorRange()

Sets the text cursor range (selection) within the text block that is currently being edited.

```typescript
setTextCursorRange(range: Range): void
```

**Parameters:**
- `range` - The UTF-16 range to set as the selection. If `from` equals `to`, the cursor is positioned at that index. If `from` and `to` are set to -1, the whole text is selected.

### setTextCursorAtScreenPoint()

Places the text cursor at a point on the screen, as a press there does in the Text edit mode.
The screen space is the one of `findBlocksAtScreenPoint`.

```typescript
setTextCursorAtScreenPoint(x: number, y: number): void
```

**Parameters:**
- `x` - The x coordinate in screen space.
- `y` - The y coordinate in screen space.

### selectTextWordAtScreenPoint()

Selects the word at a point on the screen, as a double click there does in the Text edit mode.
The screen space is the one of `findBlocksAtScreenPoint`.

```typescript
selectTextWordAtScreenPoint(x: number, y: number): void
```

**Parameters:**
- `x` - The x coordinate in screen space.
- `y` - The y coordinate in screen space.

### selectTextLineAtScreenPoint()

Selects the visual line at a point on the screen, as a triple click there does in the Text edit mode.
The screen space is the one of `findBlocksAtScreenPoint`. A line break at the end of the line stays
out of the selection.

```typescript
selectTextLineAtScreenPoint(x: number, y: number): void
```

**Parameters:**
- `x` - The x coordinate in screen space.
- `y` - The y coordinate in screen space.

### insertTextAtCursor()

Inserts text at the cursor of the edited text block, as typing does, and replaces the selection.
The edits form one undo step with the typing of the same edit session, when the Text edit mode ends. Unlike a
typed space, the text starts no numbered list.

```typescript
insertTextAtCursor(text: string): void
```

**Parameters:**
- `text` - The text to insert.

### getTextRenderDiagnostics()

Gets the current fonts, missing glyphs and planar layout of a text block.
Run and missing-glyph ranges are half-open UTF-16 offsets in `fontUsage.text`,
after case transformations and template resolution. Effective font sizes use
the scene's font-size unit. Layout includes hidden lines; its overshoot and
required height use local design units before strokes, effects and animations.
Layout is absent while resources are pending, without a current shape, or for
text on a path. `resolved` font usage does not guarantee glyph coverage.
This updates pending layout synchronously without changing serialized block
properties. It does not wait for downloads; use `forceLoadResources` first
when the snapshot must include loaded fonts.

```typescript
getTextRenderDiagnostics(id: DesignBlockId): TextRenderDiagnostics
```

**Parameters:**
- `id` - The text block to query.

**Returns:** The current rendering diagnostics.

### getTextVisibleLineCount()

Gets the number of visible lines in a text block.
```javascript
const lineCount = engine.block.getTextVisibleLineCount(text);
```

```typescript
getTextVisibleLineCount(id: DesignBlockId): number
```

**Parameters:**
- `id` - The text block whose line count should be returned.

**Returns:** The number of lines in the text block.

### getTextVisibleLineGlobalBoundingBoxXYWH()

Gets the global bounding box of a visible line of text.
The values are in the scene's global coordinate space.
```javascript
const lineBoundingBox = engine.block.getTextVisibleLineGlobalBoundingBoxXYWH(text, 0);
```

```typescript
getTextVisibleLineGlobalBoundingBoxXYWH(id: DesignBlockId,
    lineIndex: number): XYWH
```

**Parameters:**
- `id` - The text block whose line bounding box should be returned.
- `lineIndex` - The index of the line whose bounding box should be returned.

**Returns:** The bounding box of the line.

### getTextVisibleLineContent()

Gets the text content of a visible line.

```typescript
getTextVisibleLineContent(id: DesignBlockId, lineIndex: number): string
```

**Parameters:**
- `id` - The text block whose line content should be returned.
- `lineIndex` - The index of the line whose content should be returned.

**Returns:** The text content of the line. When `text/ellipsizeOverflow` ends the line with an ellipsis, this is the
text before the ellipsis, without it. The bounds of the line include the ellipsis.

### getTextCharacterInkBoxes()

Returns the tight ink-paint bounding box for each grapheme in the range.
One entry per grapheme in [from, to). Non-printable graphemes get a zero-rect.
Coordinates are in global scene space.

```typescript
getTextCharacterInkBoxes(id: DesignBlockId,
    from?: number,
    to?: number): CharacterInkBox[]
```

**Parameters:**
- `id` - The text block to query.
- `from` - Start grapheme index (-1 = start of cursor selection or 0).
- `to` - End grapheme index (-1 = end of cursor selection or text length).

**Returns:** Array of CharacterInkBox, one per grapheme in range, in text order.

### getTextEffectiveHorizontalAlignment()

Gets the effective horizontal alignment of a text block.
If the alignment is set to Auto, this returns the resolved alignment (Left or Right)
based on the text direction of the first logical run. This never returns 'Auto'.

```typescript
getTextEffectiveHorizontalAlignment(id: DesignBlockId): 'Left' | 'Right' | 'Center' | 'Justify'
```

**Parameters:**
- `id` - The text block whose effective alignment should be returned.

**Returns:** The effective alignment ('Left', 'Right', 'Center', or 'Justify').
Only `'Auto'` is resolved — `'Justify'` is itself an effective alignment and is
returned verbatim.

### setTextArtwork()

Sets graphics and text baselines on a regular text block.
Rows follow hard line breaks and use the block's font sizes, alignment, and text animations.
Pass `null` to remove the artwork and restore the block's original path or normal text layout.
Artwork on a linked text block fails with `BLOCK.LINKED_TEXT_TEXT_ON_PATH`.

```typescript
setTextArtwork(id: DesignBlockId, artwork: TextArtwork | null): void
```

**Parameters:**
- `id` - The text block to modify.
- `artwork` - The graphics and their associated text areas, or `null` to clear.

### getTextArtwork()

Gets the graphics and text baselines set on a text block.

```typescript
getTextArtwork(id: DesignBlockId): TextArtwork | null
```

**Parameters:**
- `id` - The text block to query.

**Returns:** The artwork definition, or `null` if no artwork is set.

### setTextOnPath()

Sets the SVG path that the text baseline follows.
Pass `null` to restore normal straight-line text layout.
A path on a linked text block fails with `BLOCK.LINKED_TEXT_TEXT_ON_PATH`.
A path sets the width and the height of the block, which keep the aspect ratio of the path. The block spans 7 font
heights, and its letters get 1 font height of room on each side. This room turns and scales with the block. Turned
in the same way, the font height counts as at most a quarter of the page width and of the page height. So very
large letters can reach past the page. The block then shrinks to fit the page with that room. A block that would
leave the page moves onto it, with its position keyframes. Only a block directly on the page, or in a track on the
page that is not a caption track, moves. A block that follows a transform parent keeps its position. So does a
block that `setPositionX` or `setPositionY` cannot move, or whose `layer/move` scope is off, also with
`debug/enforceScopesInAPIs` off. The block keeps its position on an axis that its right or bottom edge places, or
whose layout constraint is `Center`.
Letters that do not fit on the path are not drawn. They show again with a smaller font size, a shorter text, a
larger block, or no path.
On a path, the automatic font size is at most a seventh of the longer side of the block. So the block of text with
automatic font size spans 7 times the size that the text shows. The fit on the page can make it smaller. The path
does not grow the text. Text that already follows a path keeps the longer side of its block. Long text still
shrinks to fit the path, and `text/minAutomaticFontSize` still applies. A call with a path runs an internal update
while a layout change is pending. It does so when the text has automatic font size, or a Percent position places
the block.

```typescript
setTextOnPath(id: DesignBlockId, svgPath: string | null): void
```

**Parameters:**
- `id` - The text block to modify.
- `svgPath` - An SVG path string in the block's local coordinate space, or `null` to clear.

### getTextOnPath()

Gets the SVG path currently used as the text baseline.

```typescript
getTextOnPath(id: DesignBlockId): string | null
```

**Parameters:**
- `id` - The text block to query.

**Returns:** The SVG path string, or `null` if no path is set.

### setTextOnPathOffset()

Sets the start offset along the baseline path as a proportion of the path length.
Values are clamped to `[-1, 1]`; `1` and `-1` wrap back to the path start.

```typescript
setTextOnPathOffset(id: DesignBlockId, offset: number): void
```

**Parameters:**
- `id` - The text block to modify.
- `offset` - The proportional offset. Positive values move the text forward along the path.

### getTextOnPathOffset()

Gets the start offset along the baseline path as a proportion of the path length.

```typescript
getTextOnPathOffset(id: DesignBlockId): number
```

**Parameters:**
- `id` - The text block to query.

**Returns:** The proportional offset in `[-1, 1]`.

### setTextOnPathFlipped()

Sets whether text is placed on the opposite side of the baseline path.

```typescript
setTextOnPathFlipped(id: DesignBlockId, flipped: boolean): void
```

**Parameters:**
- `id` - The text block to modify.
- `flipped` - When `true`, text sits on the underside of the curve and reads in the reverse direction.

### getTextOnPathFlipped()

Gets whether the text-on-path rendering is flipped.

```typescript
getTextOnPathFlipped(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The text block to query.

**Returns:** `true` when text is on the underside of the curve.

### linkTextBlocks()

Links an empty text block after another text block. The linked blocks show one text.
The first linked block holds the text and its style. Text that does not fit into a block continues in the next
linked block, also on another page. `block` must be empty. It is a text block with no links, or the empty first
block of other linked blocks. In the second case, all of its linked blocks join, in their order. When `previous`
already has a next block, `block` goes between `previous` and that block. The text flows into the changed blocks
during the next update. The call adds no undo step.
All linked blocks have the same stroke, drop shadow, background color, opacity and blend mode. A block that joins
takes them from the first block, and a block that leaves keeps them. A change of one of them on any linked block
changes every linked block, and needs its scope on every linked block. A joining block that binds one of them to a
variable cannot join. The effect blocks and the blur block of the first block replace the own effects and blur of a
joining block.
Every linked block except the last clips its lines and gets a fixed width and height. Later, such a block takes
no automatic width or height. So `setWidthMode`, `setHeightMode` and `setSize` with `'Auto'` fail with
`BLOCK.LINKED_TEXT_BLOCK_NOT_LAST` on it.
Automatic font size turns off on every linked block, at the font size that the block shows. The call runs an
update when a block has automatic font size, or a block before the last has an auto size.
Required scope: "text/link" on `previous`, on the old next block of `previous`, on `block`, and on the last block
that joins with `block`.
Each joining block also needs "stroke/change", "appearance/shadow", "fill/change", "layer/opacity" and
"layer/blendMode".
It also needs "appearance/effect", "appearance/adjustments", "appearance/filter" and "appearance/blur".
The "text/link" check also runs with "debug/enforceScopesInAPIs" off when the role is "Adopter".
The call throws `BLOCK.NOT_VALID`, `BLOCK.NOT_A_TEXT_BLOCK`, `BLOCK.SCOPE_PERMISSION_DENIED`,
`BLOCK.PROPERTY_BOUND`, `BLOCK.LINKED_TEXT_SELF_LINK`, `BLOCK.LINKED_TEXT_TEXT_ON_PATH`,
`BLOCK.LINKED_TEXT_TEXT_WARP`, `BLOCK.LINKED_TEXT_ANIMATED_TEXT`, `BLOCK.NOT_ATTACHED_TO_SCENE`,
`BLOCK.LINKED_TEXT_BLOCK_NOT_EMPTY` and `BLOCK.LINKED_TEXT_ALREADY_LINKED`, in this order. `block` takes the
writing mode of the first linked block.
```javascript
engine.block.linkTextBlocks(firstText, secondText);
```

```typescript
linkTextBlocks(previous: DesignBlockId, block: DesignBlockId): void
```

**Parameters:**
- `previous` - The text block that `block` continues. It can have links already.
- `block` - An empty text block with no links, or the empty first block of other linked blocks.

### unlinkTextBlockAfter()

Removes the link after a text block.
The text stays with the first block. The blocks after `id` stay linked as their own set, without text. A single
block that remains is no longer linked. The text flows into the changed blocks during the next update. The call
adds no undo step.
The blocks after `id` get new effect and blur blocks, copies of the blocks that the linked blocks share.
Required scope: "text/link" on the block and on every later linked block.
The "text/link" check also runs with "debug/enforceScopesInAPIs" off when the role is "Adopter".
The call throws `BLOCK.NOT_VALID`, `BLOCK.NOT_A_TEXT_BLOCK`, `BLOCK.SCOPE_PERMISSION_DENIED` and
`BLOCK.LINKED_TEXT_NO_NEXT_BLOCK`, in this order.
```javascript
engine.block.unlinkTextBlockAfter(firstText);
```

```typescript
unlinkTextBlockAfter(id: DesignBlockId): void
```

**Parameters:**
- `id` - A text block that has a next linked block.

### getLinkedTextBlocks()

Gets the linked text blocks of a block, in reading order.
Entry 0 holds the text and its style. The call throws `BLOCK.NOT_VALID` and `BLOCK.NOT_A_TEXT_BLOCK`.
```javascript
const linked = engine.block.getLinkedTextBlocks(text);
```

```typescript
getLinkedTextBlocks(id: DesignBlockId): DesignBlockId[]
```

**Parameters:**
- `id` - A text block.

**Returns:** The linked blocks, or `[id]` for a text block with no links.

### getTextOversetLength()

Gets the length of the text that does not fit into a text block or its linked blocks.
The length counts graphemes, the characters as a reader counts them: an emoji counts 1, also an emoji with a skin
tone or a ZWJ sequence. It can differ from the `length` of a JavaScript string. For a linked block, this is the
text after the last linked block, and every linked block returns the same number. After the first layout of the
block, the length is 0 while a font of the text loads. It is also 0 for a block that does not clip its lines
(`text/clipLinesOutsideOfFrame` false), because the block draws every line. Of linked blocks, only the last linked
block can turn clipping off. The call can run an internal update when the layout has pending changes.
The call throws `BLOCK.NOT_VALID` and `BLOCK.NOT_A_TEXT_BLOCK`. It throws `BLOCK.TEXT_NOT_LAID_OUT` for a block
that is not in the scene, because the engine lays out no such block. With implicit updates off, it also throws
before the first update. It also throws for a later linked block before its first layout, which waits for the fonts
of the text.

```typescript
getTextOversetLength(id: DesignBlockId): number
```

**Parameters:**
- `id` - A text block.

**Returns:** The number of graphemes that do not fit, or 0 when all text fits.

## Block Colors

### getUsedColors()

Gets the distinct colors that a block and all its descendants use.
The colors come from the text runs and their background colors, the solid fill, each gradient fill color stop,
the stroke or each color of its stroke fill, the stroke color of each text run, the drop shadow and the
background color. These are the colors that the Document Colors asset source lists, except that it leaves out
the text run background colors.
A disabled fill, stroke, drop shadow or background color contributes no color, and a disabled fill also hides the
text runs. The fill of a text block whose runs all have their own color paints nothing, so it contributes no
color.
A later linked block draws the fill of the first linked block, so its own fill
contributes no color.
The block comes before its children, and the children keep their order.
Note that two colors are equal only in the same color space with equal values. An sRGB color never matches a
CMYK color, and a spot color matches by name, tint and external reference.
```javascript
const colors = engine.block.getUsedColors(page);
```

```typescript
getUsedColors(id: DesignBlockId): Array<Color>
```

**Parameters:**
- `id` - The block whose subtree is searched.

**Returns:** The colors in the order of their first use.

### replaceColor()

Replaces a color everywhere `getUsedColors` finds it in a block and all its descendants.
A property whose scope the block does not allow keeps its color, and the call throws no error. The scopes are
"fill/change" for the fill, the text runs and the background color, "text/character" for the text run background
colors, "stroke/change" for the stroke, its stroke fill and the text run strokes, and "appearance/shadow". A
property that a variable binds also keeps its color.
Note that all writes form one undo step. A color that no block uses changes nothing and adds no undo step.
```javascript
engine.block.replaceColor(page, { r: 1, g: 0, b: 0, a: 1 }, { r: 0, g: 0, b: 1, a: 1 });
```

```typescript
replaceColor(id: DesignBlockId, from: Color, to: Color): void
```

**Parameters:**
- `id` - The block whose subtree is changed.
- `from` - The color to replace, compared as `getUsedColors` compares colors.
- `to` - The new color.

### findBlocksByColor()

Finds the blocks in the subtree of a block that use a color.
The search reads the same properties as `getUsedColors` and compares colors the same way.
```javascript
const redBlocks = engine.block.findBlocksByColor(page, { r: 1, g: 0, b: 0, a: 1 });
```

```typescript
findBlocksByColor(id: DesignBlockId, color: Color): DesignBlockId[]
```

**Parameters:**
- `id` - The block whose subtree is searched. The result can contain this block.
- `color` - The color to find.

**Returns:** The blocks in subtree order, parent before children.

## Block Placeholder

Manage placeholder functionality, controls, and behavior.

### setPlaceholderEnabled()

Enables or disables the placeholder function for a block.
When set to `true`, the given block becomes selectable by users and its placeholder capabilities are enabled in Adopter mode.
```javascript
engine.block.setPlaceholderEnabled(block, true);
```

```typescript
setPlaceholderEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose placeholder function should be enabled or disabled.
- `enabled` - Whether the function should be enabled or disabled.

### isPlaceholderEnabled()

Checks if the placeholder function for a block is enabled and can be selected by users in Adopter mode.
```javascript
const placeholderIsEnabled = engine.block.isPlaceholderEnabled(block);
```

```typescript
isPlaceholderEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose placeholder function state should be queried.

**Returns:** The enabled state of the placeholder function.

### supportsPlaceholderBehavior()

Checks if a block supports placeholder behavior.
```javascript
const placeholderBehaviorSupported = engine.block.supportsPlaceholderBehavior(block);
```

```typescript
supportsPlaceholderBehavior(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the block supports placeholder behavior.

### setPlaceholderBehaviorEnabled()

Enables or disables the placeholder behavior for a block.
When its fill block is set to `true`, an image block will act as a placeholder, showing a control overlay and a replacement button.
```javascript
engine.block.setPlaceholderBehaviorEnabled(block, true);
```

```typescript
setPlaceholderBehaviorEnabled(id: DesignBlockId, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose placeholder behavior should be enabled or disabled.
- `enabled` - Whether the placeholder behavior should be enabled or disabled.

### isPlaceholderBehaviorEnabled()

Checks if the placeholder behavior for a block is enabled.
```javascript
engine.block.setPlaceholderBehaviorEnabled(block, true);
```

```typescript
isPlaceholderBehaviorEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose placeholder behavior state should be queried.

**Returns:** The enabled state of the placeholder behavior.

### supportsPlaceholderControls()

Checks if a block supports placeholder controls, e.g. a control overlay and a replacement button.

```typescript
supportsPlaceholderControls(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block to query.

**Returns:** True, if the block supports placeholder controls.

### setPlaceholderControlsOverlayEnabled()

Enables or disables the placeholder overlay pattern.
```javascript
engine.block.setPlaceholderControlsOverlayEnabled(block, true);
```

```typescript
setPlaceholderControlsOverlayEnabled(id: DesignBlockId,
    enabled: boolean): void
```

**Parameters:**
- `id` - The block whose placeholder overlay should be enabled or disabled.
- `enabled` - Whether the placeholder overlay should be shown or not.

### isPlaceholderControlsOverlayEnabled()

Checks if the placeholder overlay pattern is enabled.
```javascript
const overlayEnabled = engine.block.isPlaceholderControlsOverlayEnabled(block);
```

```typescript
isPlaceholderControlsOverlayEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose placeholder overlay visibility state should be queried.

**Returns:** The visibility state of the block's placeholder overlay pattern.

### setPlaceholderControlsButtonEnabled()

Enables or disables the placeholder button.
```javascript
engine.block.setPlaceholderControlsButtonEnabled(block, true);
```

```typescript
setPlaceholderControlsButtonEnabled(id: DesignBlockId,
    enabled: boolean): void
```

**Parameters:**
- `id` - The block whose placeholder button should be shown or not.
- `enabled` - Whether the placeholder button should be shown or not.

### isPlaceholderControlsButtonEnabled()

Checks if the placeholder button is enabled.
```javascript
const buttonEnabled = engine.block.isPlaceholderControlsButtonEnabled(block);
```

```typescript
isPlaceholderControlsButtonEnabled(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The block whose placeholder button visibility state should be queried.

**Returns:** The visibility state of the block's placeholder button.

## Block Metadata

### setMetadata()

Sets a metadata value for a given key on a block.
If the key does not exist, it will be added.

```typescript
setMetadata(id: DesignBlockId, key: string, value: string): void
```

**Parameters:**
- `id` - The block whose metadata will be accessed.
- `key` - The key used to identify the desired piece of metadata.
- `value` - The value to set.

### getMetadata()

Gets a metadata value for a given key from a block.

```typescript
getMetadata(id: DesignBlockId, key: string): string
```

**Parameters:**
- `id` - The block whose metadata will be accessed.
- `key` - The key used to identify the desired piece of metadata.

**Returns:** The value associated with the key.

### hasMetadata()

Checks if a block has metadata for a given key.

```typescript
hasMetadata(id: DesignBlockId, key: string): boolean
```

**Parameters:**
- `id` - The block whose metadata will be accessed.
- `key` - The key used to identify the desired piece of metadata.

**Returns:** Whether the key exists.

### findAllMetadata()

Finds all metadata keys on a block.

```typescript
findAllMetadata(id: DesignBlockId): string[]
```

**Parameters:**
- `id` - The block whose metadata will be accessed.

**Returns:** A list of all metadata keys on this block.

### removeMetadata()

Removes metadata for a given key from a block.

```typescript
removeMetadata(id: DesignBlockId, key: string): void
```

**Parameters:**
- `id` - The block whose metadata will be accessed.
- `key` - The key used to identify the desired piece of metadata.

## Block Scopes

Manage permissions and capabilities per block.

### setScopeEnabled()

Enables or disables a scope for a block.
```javascript
// Allow the user to move the image block.
engine.block.setScopeEnabled(image, 'layer/move', true);
```
The `spread/pageCount` scope belongs to a spread. A block that a Creator makes has it disabled. A scene from an
older engine sets it to the block's `editor/managePages` value. `layer/move` on a page or page slice keeps its
place in the reading order of the book. No move takes another page past it. The reading order lists the pages of
the book, with the page slices of a spread at the place of the spread. Adding, duplicating or deleting a page
passes no page. A page that moves into or out of another page passes that page. A page that leaves the book passes
every page of it. `layer/resize` on a spread also sets its row or column layout. A global `Allow` of either scope
also unlocks these.

```typescript
setScopeEnabled(id: DesignBlockId, key: Scope, enabled: boolean): void
```

**Parameters:**
- `id` - The block whose scope should be enabled or disabled.
- `key` - The scope to enable or disable.
- `enabled` - Whether the scope should be enabled or disabled.

### isScopeEnabled()

Checks if a scope is enabled for a block.
```javascript
engine.block.isScopeEnabled(image, 'layer/move');
```

```typescript
isScopeEnabled(id: DesignBlockId, key: Scope): boolean
```

**Parameters:**
- `id` - The block whose scope state should be queried.
- `key` - The scope to query.

**Returns:** The enabled state of the scope for the given block.

### isAllowedByScope()

Checks if an operation is allowed by a block's scopes.
```javascript
// This will return true when the global scope is set to 'Defer'.
engine.block.isAllowedByScope(image, 'layer/move');
```
On a linked text block, "stroke/change", "appearance/shadow", "fill/change", "layer/opacity" and
"layer/blendMode" are allowed only when all its linked text blocks allow them. "fill/change" also guards the
text color, so a linked block that denies it locks the text color of every linked block. The same holds for
"appearance/effect", "appearance/adjustments", "appearance/filter" and "appearance/blur", because all linked
text blocks share the effects and the blur.
For attached page slices, lifecycle queries use the containing spread's `spread/pageCount` permission.
The query reports effective permissions even when API scope enforcement is disabled.
A global lifecycle `Deny` still blocks a slice. `Allow` does not bypass its spread's `spread/pageCount`
permission.
`layer/resize` on a spread also requires it on each page slice of the spread.

```typescript
isAllowedByScope(id: DesignBlockId, key: Scope): boolean
```

**Parameters:**
- `id` - The block to check.
- `key` - The scope to check.

**Returns:** Whether the scope is allowed for the given block.

## Block

### split()

Splits a block at the specified time.
The original block will be trimmed to end at the split time, and the returned duplicate
will start at the split time and continue to the original end time.
The second half of a group holds every child and continues where the first half ends. It plays the children from
the time of the cut. The split sets its `playback/contentStart` and changes no child. On a group with
`group/composition` set, the time of the cut is on the group's clock. A block with a negative time offset starts at
0 after the split, where it plays.
The split cuts the keyframe tracks of the block and of its fill, shape and effects, so each half plays its part of
them. Their keyframe times can then lie before 0 or after 1. Tracks on the `'Media'` clock keep their times,
because they follow the trim of each half. A group's children are copied with their tracks unchanged.
```javascript
const duplicate = engine.block.split(video, 10.0);
```

```typescript
split(id: DesignBlockId,
    atTime: number,
    options?: SplitOptions): DesignBlockId
```

**Parameters:**
- `id` - The block to split.
- `atTime` - The time (in seconds) relative to the block's time offset where the split should occur.
- `options` - The options for configuring the split operation.

**Returns:** The newly created second half of the split block.

## Block Transitions

### createTransition()

Creates a new transition block.
Its saved `transition/overlap` boolean starts at the current value of
`clip/defaultTransitionOverlapEnabled` (engine default: true). Its saved
`transition/maxDurationRatio` starts at `clip/defaultTransitionMaxDurationRatio`
(engine default: 0.5).
The created block is standalone until assigned to a clip or a page with
`setTransition`. Once assigned, it is owned by that block and destroyed
together with it. The engine also destroys it when the two clips stop being
timeline-adjacent on the track, such as after a manual gap. A page keeps its
transition.

```typescript
createTransition(type: TransitionType): DesignBlockId
```

**Parameters:**
- `type` - The type of transition to create.

**Returns:** The handle of the new transition instance.

### supportsTransition()

Checks whether a clip can own an outgoing clip-to-clip transition, or a
page an outgoing page transition.
Clips inside a video track qualify, group clips included, and so does
every page of a scene, in every scene mode. Audio, caption and cutout
blocks report `false`, and so do other blocks outside a video track. A
group that holds only audio blocks reports `false` too.

```typescript
supportsTransition(id: DesignBlockId): boolean
```

**Parameters:**
- `id` - The clip or page to check.

**Returns:** Whether the block can own an outgoing transition.

### setTransition()

Assigns the outgoing transition of a clip or a page.
A previously assigned transition block is detached but not destroyed
automatically. Throws an error if the given transition block is invalid or
already assigned to another block. Both the clip and its following clip on
the track must support transitions, see `supportsTransition`. To clear a
transition, use `removeTransition` instead.
With `transition/overlap=false` on the transition block, transitions preserve
clip timing and hold endpoint frames across the cut. This property is saved
in scenes; older scenes without it use true. New transitions initialize it
from `clip/defaultTransitionOverlapEnabled`. A group clip on either side
ignores `transition/overlap`: the clips meet at the cut, and the saved value
stays.
A page transition plays only in the video export of the scene, see
`exportVideo`. It blends the page into the next page that the video shows.
With `transition/overlap`, the next page starts that many seconds before the
page ends, at most `transition/maxDurationRatio` of either page, half by default. Without it, the scene
keeps its length: the blend is centred on the cut and holds the last frame of the page
and the first frame of the next. On the last page it plays nothing.
A page refuses a custom-shader transition, which joins two clips on a track.
```javascript
const [first] = engine.scene.getPages();
const fade = engine.block.createTransition('cross-fade');
engine.block.setDuration(fade, 0.5);
engine.block.setTransition(first, fade);
const video = await engine.block.exportVideo(engine.scene.get(), { mimeType: 'video/mp4' });
```

```typescript
setTransition(id: DesignBlockId, transition: DesignBlockId): void
```

**Parameters:**
- `id` - The outgoing clip or page that owns the transition relation.
- `transition` - The transition block to assign.

### removeTransition()

Removes the outgoing transition of a clip or a page.
The removed transition block is detached but not destroyed automatically.
Removing from a block without an assigned transition is a no-op.

```typescript
removeTransition(id: DesignBlockId): void
```

**Parameters:**
- `id` - The outgoing clip or page whose transition relation should be cleared.

### getTransition()

Gets the outgoing transition assigned to a clip or a page.

```typescript
getTransition(id: DesignBlockId): DesignBlockId
```

**Parameters:**
- `id` - The outgoing clip or page whose transition relation should be queried.

**Returns:** The assigned transition block, or an invalid block if unset.
Check the result with `isValid`.

---

For complete type definitions, see the [CE.SDK TypeScript API Reference](https://img.ly/docs/cesdk/engine/api/).