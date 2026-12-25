# SceneAPI

## Color Management

### setDocumentColorProfile()

Assigns an ICC profile to one document role and component space.
Profiles save with the scene and are bundled into archives. Default/CMYK drives managed
conversion. Output/RGB, Output/CMYK and Output/Gray are the profiles that a PDF export converts to
and embeds with `outputProfileMode` and `embedProfiles`. A PNG, JPEG or WebP export
uses Output/RGB, and a Gray PNG or JPEG export uses Output/Gray. In a `Managed` scene, Default/Gray
converts Gray colors and gray JPEG and PNG images without a profile of their own. It also converts
the gray images of an imported PDF. An empty Default/Gray slot leaves them as sRGB. Default/RGB
takes effect only in an RGB soft proof.
Failure keeps the previous profile. Another assignment or removal in this slot, or scene
replacement, supersedes pending loading. Other slots are independent. Undo and redo do not
change profiles.

```typescript
setDocumentColorProfile(slot: ProfileSlot,
    uri: string,
    options?: AbortOptions): Promise<void>
```

**Parameters:**
- `slot` - The role and component space to assign.
- `uri` - The URI of an ICC profile matching the slot's space.
- `options` - Abort options. Aborting keeps the previous profile unchanged.

**Returns:** Resolves after assignment; rejects on loading, validation, a space mismatch,
supersession or an invalid slot (`COLOR.PROFILE_SLOT_INVALID`).

### setDocumentColorProfileFromData()

Assigns ICC bytes synchronously, with the same slots and persistence as setDocumentColorProfile.
The engine copies the bytes and keeps one buffer per distinct profile for its lifetime.
saveToString stores a buffer URI readable only by this engine; use an archive to retain the bytes.
To save a URL instead, upload the bytes that findAllTransientResources lists and call relocateResource
before saving.

```typescript
setDocumentColorProfileFromData(slot: ProfileSlot, data: Uint8Array): void
```

**Parameters:**
- `slot` - The role and component space to assign.
- `data` - ICC bytes matching the slot's space.

### getDocumentColorProfileInfo()

Returns the reference stored in a slot without loading it. Fallback profiles are not reported.
The name is empty while unloaded or when absent from the profile.

```typescript
getDocumentColorProfileInfo(slot: ProfileSlot): DocumentColorProfileInfo
```

**Parameters:**
- `slot` - The role and component space to inspect.

**Returns:** The stored hash, URI and loaded name.

### removeDocumentColorProfile()

Removes one profile and supersedes its pending assignment. Other slots stay unchanged.
Removing Default/CMYK restores fallback resolution. Removing an empty slot succeeds.

```typescript
removeDocumentColorProfile(slot: ProfileSlot): void
```

**Parameters:**
- `slot` - The role and component space to remove.

### setCMYKProfile() *(deprecated)*

Loads the ICC profile at a URI and makes it the CMYK profile of the document.
Assigns to the slot with role `Default` and color space `CMYK`.
The profile is document state: it is saved with the scene and bundled into an archive. It
converts CMYK colors, the CMYK approximations of spot colors, and CMYK images without an
embedded profile, while `scene/colorConversionMode` is `'Managed'`. An image with its own
profile keeps using that profile.
The assignment is atomic. The previous profile stays in effect while the new one loads, and a
failure leaves it unchanged. A later assignment, {@link removeCMYKProfile} or a scene load
replaces a request that is still loading. Undo and redo do not change the profile.
```javascript
await engine.scene.setDocumentColorProfile(
  { role: 'Default', space: 'CMYK' },
  'https://example.com/profiles/PSOcoated_v3.icc'
);
```

```typescript
setCMYKProfile(uri: string, options?: AbortOptions): Promise<void>
```

**Parameters:**
- `uri` - The URI of a CMYK ICC profile.
- `options` - An `abortSignal` that stops the download of the profile. The previous profile
stays then.

**Returns:** A promise that resolves once the profile is in effect. It rejects with
`COLOR.PROFILE_MISSING` when the URI cannot be loaded, `COLOR.PROFILE_INVALID` or
`COLOR.PROFILE_UNSUPPORTED_SPACE` when the bytes are not a usable profile,
`COLOR.PROFILE_SPACE_MISMATCH` when the profile is not CMYK, and
`COLOR.PROFILE_ASSIGNMENT_SUPERSEDED` when a later change replaced the request.

### setCMYKProfileFromData() *(deprecated)*

Makes the ICC profile in the given bytes the CMYK profile of the document.
Assigns to the slot with role `Default` and color space `CMYK`.
Works like {@link setCMYKProfile}, but the change is in effect when the call returns. The
engine keeps one buffer per distinct profile for its lifetime.
{@link saveToString} stores this profile as a `buffer://` URI that only this engine can read.
Save to an archive to keep the profile bytes with the scene.
```javascript
const response = await fetch('https://example.com/profiles/PSOcoated_v3.icc');
engine.scene.setDocumentColorProfileFromData(
  { role: 'Default', space: 'CMYK' },
  new Uint8Array(await response.arrayBuffer())
);
```

```typescript
setCMYKProfileFromData(data: Uint8Array): void
```

**Parameters:**
- `data` - The bytes of a CMYK ICC profile.

### getCMYKProfileInfo() *(deprecated)*

What the document stores about its CMYK profile.
Reports the profile that the document names, whether it is loaded, still loading, or failed
to load. The fallback profile is not reported. Await `engine.editor.loadColorProfiles()` to learn
whether the profile that renders is usable.

```typescript
getCMYKProfileInfo(): CMYKProfileInfo
```

**Returns:** The info for the document's CMYK profile.

### removeCMYKProfile() *(deprecated)*

Removes the CMYK profile from the document.
CMYK conversion then uses the `fallbackCMYKProfileUri` setting, or the bundled profile when
that setting is unset. Color management stays on. A {@link setCMYKProfile} request that is
still loading is cancelled.
```javascript
engine.scene.removeDocumentColorProfile({ role: 'Default', space: 'CMYK' });
```

```typescript
removeCMYKProfile(): void
```

### getColorRenderingIntent()

How a color that the destination cannot reproduce is mapped into it.
```javascript
const intent = engine.scene.getColorRenderingIntent();
```

```typescript
getColorRenderingIntent(): ColorRenderingIntent
```

**Returns:** The rendering intent of the document. `RelativeColorimetric` unless it was changed.

### setColorRenderingIntent()

Sets how a color that the destination cannot reproduce is mapped into it.
The intent is document state and applies to every conversion from the document CMYK profile.
Undo and redo do not change it.
```javascript
engine.scene.setColorRenderingIntent(ColorRenderingIntent.Perceptual);
```

```typescript
setColorRenderingIntent(intent: ColorRenderingIntent): void
```

**Parameters:**
- `intent` - The rendering intent.

### isBlackPointCompensationEnabled()

Whether conversion maps the black point of the source onto the destination.
```javascript
const enabled = engine.scene.isBlackPointCompensationEnabled();
```

```typescript
isBlackPointCompensationEnabled(): boolean
```

**Returns:** True when black point compensation is on, which is the default.

### setBlackPointCompensationEnabled()

Turns black point compensation of the document on or off.
The setting is document state and applies to every conversion from the document CMYK
profile. Undo and redo do not change it.
```javascript
engine.scene.setBlackPointCompensationEnabled(false);
```

```typescript
setBlackPointCompensationEnabled(enabled: boolean): void
```

**Parameters:**
- `enabled` - Whether conversion maps the black point.

## Scene Loading

### load()

Load a scene from a scene string or from a URL to a scene or archive file.

```typescript
load(source: string | URL,
    overrideEditorConfig?: boolean,
    waitForResources?: boolean): Promise<DesignBlockId>
```

**Parameters:**
- `source` - A scene string previously created by `saveToString`, or the URL of a scene or archive file.
- `overrideEditorConfig` - Whether to override editor configuration with settings and data from the scene file. The scene's variables load either way, and a key that is not valid is repaired, such as `ubq.name` to `ubq_name`. A variable set while no scene existed replaces the loaded value of its key. Defaults to false.
- `waitForResources` - Whether to wait for all resources to finish loading before resolving. Defaults to false.

**Returns:** A handle to the loaded scene.

### loadFromString()

Load the contents of a scene file.
A damaged scene, such as one with a missing key or a value of the wrong type, fails the load. A damaged block fails it after the open scene is cleared, so load another scene after that error.

```typescript
loadFromString(sceneContent: string,
    overrideEditorConfig?: boolean,
    waitForResources?: boolean): Promise<DesignBlockId>
```

**Parameters:**
- `sceneContent` - The scene file contents, a base64 string.
- `overrideEditorConfig` - Whether to override editor configuration with settings and data from the scene file. The scene's variables load either way, and a key that is not valid is repaired, such as `ubq.name` to `ubq_name`. A variable set while no scene existed replaces the loaded value of its key. Defaults to false.
- `waitForResources` - Whether to wait for all resources to finish loading before resolving. Defaults to false.

**Returns:** A handle to the loaded scene.

### loadFromURL()

Load a scene from the URL to the scene file.

```typescript
loadFromURL(url: string,
    overrideEditorConfig?: boolean,
    waitForResources?: boolean): Promise<DesignBlockId>
```

**Parameters:**
- `url` - The URL of the scene file.
- `overrideEditorConfig` - Whether to override editor configuration with settings and data from the scene file. The scene's variables load either way, and a key that is not valid is repaired, such as `ubq.name` to `ubq_name`. A variable set while no scene existed replaces the loaded value of its key. Defaults to false.
- `waitForResources` - Whether to wait for all resources to finish loading before resolving. Defaults to false.

**Returns:** scene A promise that resolves once the scene was loaded or rejects with an error otherwise.

### loadFromArchiveURL()

Load a previously archived scene from the URL to the scene file.

```typescript
loadFromArchiveURL(url: string,
    overrideEditorConfig?: boolean,
    waitForResources?: boolean): Promise<DesignBlockId>
```

**Parameters:**
- `url` - The URL of the scene archive file.
- `overrideEditorConfig` - Whether to override editor configuration with settings and data from the scene file. The scene's variables load either way, and a key that is not valid is repaired, such as `ubq.name` to `ubq_name`. A variable set while no scene existed replaces the loaded value of its key. Defaults to false.
- `waitForResources` - Whether to wait for all resources to finish loading before resolving. Defaults to false.

**Returns:** scene A promise that resolves once the scene was loaded or rejects with an error otherwise.

## Scene Saving

### saveToString()

Serializes the current scene into a string. Selection is discarded.
When persisting the result as a file, use the `.imgly` extension.
While a font loads, its text is laid out with another font. When the text's size follows its
content, a scene saved before the font arrives can differ from one saved after it. To compare two
saved scenes, first await `engine.block.forceLoadResources([engine.scene.get()!])`. It rejects when a
resource fails to load, and you can still save the scene then.
The source set entries that the engine makes are `buffer://` resources that only this engine
holds. `onDisallowedResourceScheme` gets each of them, whatever `allowedResourceSchemes` holds.
The save leaves out each entry that the callback did not move to another address, and each
fill keeps them.
The string is a container, not JSON: a four-character format prefix followed by a base64
payload. With the default Zstd compression the prefix is `UBQ2` and the payload is a Zstd
frame. With `compression: { format: 'None' }` the prefix is `UBQ1` and the payload is the
scene JSON. `loadFromString` accepts both. Tooling that inspects or rewrites the decoded
payload, for example resource URLs, must decompress the Zstd frame or save with
compression `None`.

```typescript
saveToString(options?: {
    allowedResourceSchemes?: string[];
    onDisallowedResourceScheme?: (
      url: string,
      dataHash: string
    ) => Promise<string>;
    compression?: {
      format?: CompressionFormat;
      level?: CompressionLevel;
    };
    abortSignal?: AbortSignal;
  }): Promise<string>
```

**Parameters:**
- `options` - Save options containing:
  - allowedResourceSchemes: The resource schemes to allow in the saved string. Defaults to ['blob', 'bundle', 'file', 'http', 'https', 'opfs']. Add 'data' to keep `data:` URIs.
  - onDisallowedResourceScheme: An optional callback that is called for each resource URL that has a scheme absent from
    `resourceSchemesAllowed`. The `url` parameter is the resource URL and the `dataHash` parameter is the hash of the
    resource's data. The callback should return a new URL for the resource, which will be used in the serialized
    scene. The callback is expected to return the original URL if no persistence is needed. If the callback
    throws, rejects, or returns no string, the returned promise rejects and the scene keeps its URLs.
  - compression: Optional compression settings containing:
    - format: Compression format (None or Zstd). Defaults to Zstd.
    - level: Compression level (Fastest, Default, or Best). Defaults to Default.
  - abortSignal: Stops a save that waits for `onDisallowedResourceScheme`. Later answers of the
    callback change nothing then.

**Returns:** A promise that resolves with a string on success or an error on failure.

### saveToArchive()

Saves the current scene and all of its referenced assets into an archive.
The archive contains all assets, that were accessible when this function was called.
Blocks in the archived scene reference assets relative from to the location of the scene
file. These references are resolved when loading such a scene via `load`.
When persisting the result as a file, use the `.imgly` extension.
While a font loads, its text is laid out with another font. When the text's size follows its
content, a scene archived before the font arrives can differ from one archived after it. To compare
two archives, first await `engine.block.forceLoadResources([engine.scene.get()!])`, then compare the
`scene.scene` files inside them. Each archive entry stores the time of the save.
`forceLoadResources` rejects when a resource fails to load, and you can still save the scene then.

```typescript
saveToArchive(options?: SaveToArchiveOptions): Promise<Blob>
```

**Parameters:**
- `options` - Optional settings:
  - compression: Compression applied to the scene inside the archive, containing:
    - format: Compression format (None or Zstd). Defaults to Zstd.
    - level: Compression level (Fastest, Default, or Best). Defaults to Default.
    Bundled media is always stored uncompressed, because it already is in compressed formats.
  - additionalFiles: Files to add, each a `{ path, data }` with a `Uint8Array`, such as a cover image.
    Each path starts with `previews/`, and each file is stored uncompressed. A load skips these files.

**Returns:** A promise that resolves with a Blob on success or an error on failure.

### getEmbeddedFonts()

Lists the font files that `saveToArchive` bundles for the current scene, with the names and license data of each
font.
The names come from the name table of each font: `copyright` (name ID 0), `license` (ID 13) and `licenseUrl`
(ID 14). The list follows the setting `archival/bundleOnlyUsedFontVariants` as `saveToArchive` does, and is
sorted by URI. It holds the fonts of the text blocks and of the settings that the archive bundles. The call loads
each font file that has not loaded yet. A file that does not load is left out, as the archive leaves it out. A
file that loads but is not a font is listed with empty names. The call rejects when there is no current scene.
```javascript
const fonts = await engine.scene.getEmbeddedFonts();
for (const { uri, info } of fonts) {
  console.log(uri, info.family, info.license, info.licenseUrl);
}
```

```typescript
getEmbeddedFonts(options?: AbortOptions): Promise<EmbeddedFont[]>
```

**Parameters:**
- `options` - An `abortSignal` that stops the load of the fonts.

**Returns:** A promise resolving to the fonts of the scene.

## Scene Creation

### create()

Create a new design scene, along with its own camera.
```javascript
const scene = engine.scene.create(layout);
// With a specific design unit and auto-paired font-size unit:
const pxScene = engine.scene.create('Free', { designUnit: 'Pixel' });
```

```typescript
create(sceneLayout?: SceneLayout,
    options?: CreateSceneOptions): DesignBlockId
```

**Parameters:**
- `sceneLayout` - The layout of the scene. The stack values are deprecated: create the scene
with `'Free'` and call `setAutoLayout` on it instead.
- `options` - Optional parameters for the scene. Properties:
  - `page` - Page options. Properties:
    - `size` - The size of the page.
    - `color` - Optional background color of the page.
  - `designUnit` - The design unit of the new scene. Defaults to `Pixel`.
  - `fontSizeUnit` - The font-size unit. If omitted, paired with `designUnit`
    (`Pixel` design unit → `Pixel` font unit, others → `Point`).
  - `angleUnit` - The angle unit, see `setAngleUnit`. Defaults to `Radian`.

**Returns:** The scene's handle.

### createFromImage()

Loads the given image and creates a scene with a single page showing the image.
Fetching the image may take an arbitrary amount of time, so the scene isn't immediately available.
```javascript
const scene = await engine.scene.createFromImage('https://img.ly/static/ubq_samples/sample_4.jpg');
```

```typescript
createFromImage(url: string,
    dpi?: number,
    pixelScaleFactor?: number,
    sceneLayout?: SceneLayout,
    spacing?: number,
    spacingInScreenSpace?: boolean,
    options?: AbortOptions): Promise<DesignBlockId>
```

**Parameters:**
- `url` - The image URL.
- `dpi` - The scene's DPI.
- `pixelScaleFactor` - The display's pixel scale factor.
- `sceneLayout` - The layout of the scene. The stack values are deprecated: create the scene
with `'Free'` and call `setAutoLayout` on it instead.
- `spacing` - The spacing between the pages of a stack layout.
- `spacingInScreenSpace` - Whether the spacing is in screen space.
- `options` - An `abortSignal` that stops the download of the image. The current scene stays
then.

**Returns:** A promise that resolves with the scene ID on success or rejected with an error otherwise.

### createFromVideo()

Loads the given video and creates a scene with a single page showing the video.
Fetching the video may take an arbitrary amount of time, so the scene isn't immediately
available.
```javascript
const scene = await engine.scene.createFromVideo('https://img.ly/static/ubq_video_samples/bbb.mp4');
```

```typescript
createFromVideo(url: string, options?: AbortOptions): Promise<DesignBlockId>
```

**Parameters:**
- `url` - The video URL.
- `options` - An `abortSignal` that stops the download of the video. The current scene stays
then.

**Returns:** A promise that resolves with the scene ID on success or rejected with an error otherwise.

## Scene Properties

### get()

Return the currently active scene.
```javascript
const scene = engine.scene.get();
```

```typescript
get(): DesignBlockId | null
```

**Returns:** The scene or null, if none was created yet.

### setDesignUnit()

Converts all values of the current scene into the given design unit.
```javascript
engine.scene.setDesignUnit('Pixel');
```

```typescript
setDesignUnit(designUnit: DesignUnit): void
```

**Parameters:**
- `designUnit` - The new design unit of the scene

### getDesignUnit()

Returns the design unit of the current scene.
```javascript
engine.scene.getDesignUnit();
```

```typescript
getDesignUnit(): DesignUnit
```

**Returns:** The current design unit.

### setFontSizeUnit()

Sets the unit in which font sizes for `setTextFontSize` and `getTextFontSizes` are interpreted.
The engine continues to store font sizes in points internally; this only affects how values
are interpreted at the API boundary when callers don't specify a `unit` in `TextFontSizeOptions`.
```javascript
engine.scene.setFontSizeUnit('Pixel');
```

```typescript
setFontSizeUnit(fontSizeUnit: FontSizeUnit): void
```

**Parameters:**
- `fontSizeUnit` - The new font-size unit of the scene.

### getFontSizeUnit()

Returns the font-size unit of the current scene.
```javascript
engine.scene.getFontSizeUnit();
```

```typescript
getFontSizeUnit(): FontSizeUnit
```

**Returns:** The current font-size unit.

### setAngleUnit()

Sets the unit in which angles are interpreted on the current scene: the values of every angle
property for `setFloat` and `getFloat` (`rotation`, `transform/skew`, `effect/linear_wipe/angle`,
...), their keyframe values, and `setRotation` and `getRotation`. The engine stores angles in
radians and scene files keep their format; this only affects how values are interpreted at the
API boundary. `Radian` is the default.
CE.SDK uses radians for every angle property in memory and in the API. The `Degree` unit is a
compatibility option for older integrations, and the CE.SDK editor UI expects radians.
`motionBlur/shutterAngle`, `motionBlur/shutterPhase` and the `rotate` action take degrees in
either unit. Changing the unit also converts a number variable bound only to angle properties.
```javascript
engine.scene.setAngleUnit('Degree');
```

```typescript
setAngleUnit(angleUnit: AngleUnit): void
```

**Parameters:**
- `angleUnit` - The new angle unit of the scene.

### getAngleUnit()

Returns the angle unit of the current scene.
```javascript
engine.scene.getAngleUnit();
```

```typescript
getAngleUnit(): AngleUnit
```

**Returns:** The current angle unit.

### addMarker()

Adds a marker to the end of the current scene's marker list.
Markers name points or spans on the scene timeline. Several markers may share a name.
```javascript
engine.scene.addMarker('intro', 0, 2.5);
engine.scene.addMarker('beat', 4);
```

```typescript
addMarker(name: string, time: number, duration?: number): void
```

**Parameters:**
- `name` - The name of the marker.
- `time` - The start of the marker in seconds. Must not be negative.
- `duration` - The length of the marker in seconds. Must not be negative. Defaults to 0, a single point.

### getMarkers()

Returns the markers of the current scene in the order they were added.
```javascript
const markers = engine.scene.getMarkers();
```

```typescript
getMarkers(): SceneMarker[]
```

**Returns:** The markers of the scene.

### removeMarker()

Removes a marker from the current scene.
```javascript
engine.scene.removeMarker(0);
```

```typescript
removeMarker(index: number): void
```

**Parameters:**
- `index` - The index of the marker in the list that `getMarkers` returns.

### getLayout() *(deprecated)*

Get the layout of the current scene.
```javascript
const layout = engine.scene.getLayout();
```

```typescript
getLayout(): SceneLayout
```

**Returns:** The current layout of the scene.

### setLayout() *(deprecated)*

Set the layout of the current scene.
This will handle all necessary conversions including creating or destroying stack blocks
and reparenting pages as needed.
When transitioning from stack layouts (VerticalStack, HorizontalStack, DepthStack) to Free layout,
the global positions of pages are preserved to maintain their visual appearance in the scene.
```javascript
engine.scene.setLayout('VerticalStack');
```

```typescript
setLayout(layout: SceneLayout): void
```

**Parameters:**
- `layout` - The new layout for the scene.

### getAutoLayout()

Get the direction in which a scene arranges its pages.
```javascript
const direction = engine.scene.getAutoLayout(); // 'Vertical', 'Horizontal', 'Depth' or null
```

```typescript
getAutoLayout(id?: DesignBlockId): SceneAutoLayoutDirection | null
```

**Parameters:**
- `id` - The scene. Defaults to the current scene.

**Returns:** The direction, or `null` when the pages stay at free positions.

### setAutoLayout()

Arranges the pages of the scene one after another along the direction, or leaves them at free
positions when `null`. Switching to free placement keeps each page at its position on the canvas.
Note that a switch to free placement performs an internal update when a layout change is pending.
```javascript
engine.scene.setAutoLayout('Vertical');
engine.scene.setAutoLayout(null); // free placement
```

```typescript
setAutoLayout(direction: SceneAutoLayoutDirection | null,
    id?: DesignBlockId): void
```

**Parameters:**
- `direction` - The direction, or `null` for free placement.
- `id` - The scene. Defaults to the current scene.

## Template Operations

### applyTemplateFromString()

Applies the contents of the given template scene to the currently loaded scene.
This loads the template scene while keeping the design unit and page dimensions
of the current scene. The content of the pages is automatically adjusted to fit
the new dimensions.
The current scene keeps its variables and value sets, and gains those of the template that it
lacks.
```javascript
engine.scene.applyTemplateFromString(await engine.scene.saveToString());
```

```typescript
applyTemplateFromString(content: string): Promise<void>
```

**Parameters:**
- `content` - The template scene file contents, a base64 string.

**Returns:** A Promise that resolves once the template was applied or rejects if there was an error.

### applyTemplateFromURL()

Applies the contents of the given template scene to the currently loaded scene.
This loads the template scene while keeping the design unit and page dimensions
of the current scene. The content of the pages is automatically adjusted to fit
the new dimensions.
The current scene keeps its variables and value sets, and gains those of the template that it
lacks.
```javascript
engine.scene.applyTemplateFromURL('https://cdn.img.ly/assets/demo/v4/ly.img.template/templates/cesdk_postcard_1.scene');
```

```typescript
applyTemplateFromURL(url: string, options?: AbortOptions): Promise<void>
```

**Parameters:**
- `url` - The url to the template scene file.
- `options` - An `abortSignal` that stops the download of the template. The current scene
stays then.

**Returns:** A Promise that resolves once the template was applied or rejects if there was an error.

### insertPageTemplateFromString()

Inserts the page of a page template into the current scene.
A page template is a blocks string or a scene file. A blocks string holds one page as its only
root block, as `engine.block.saveToString` writes it. Of a scene file, the first page is used.
The new page takes the page dimensions of the scene, and its content adjusts to them. A scene
without page dimensions keeps the size of the template. The design unit and the text sizes of
the template convert to those of the scene. Its typefaces join the scene. In a free layout, the
new page is placed next to the page before it.
A scene file also brings its variables. The scene gains only those that a block of the new page
binds or a text of it names. The scene keeps its own variables, value sets and active set. When
the scene holds a variable of the same name with another type, the new page loses its bindings
to it. The other pages, the settings, the spot colors and the color profiles of a scene file are
not used.
Adds one undo step. Always performs an internal update that lays out pending changes.
```javascript
const page = await engine.scene.insertPageTemplateFromString(
  await engine.block.saveToString([templatePage])
);
```

```typescript
insertPageTemplateFromString(content: string,
    options?: PageTemplatePlacement | null): Promise<DesignBlockId>
```

**Parameters:**
- `content` - The blocks string or the scene file of the page template.
- `options` - `index` is the position of the new page among the pages of the scene, as
`getPages` lists them, from 0 to the number of pages. Blocks that are no page, such as the
camera, do not count. Without it, the new page follows the last page.

**Returns:** A Promise that resolves with the new page, or rejects with an error. On an error the
scene keeps no block of the template.

### insertPageTemplateFromURL()

Inserts the page of the page template at `url` into the current scene, as
`insertPageTemplateFromString` does.
Adds one undo step. Always performs an internal update that lays out pending changes.
```javascript
const page = await engine.scene.insertPageTemplateFromURL(
  'https://example.com/page.blocks',
  { index: 0 }
);
```

```typescript
insertPageTemplateFromURL(url: string,
    options?: (PageTemplatePlacement & AbortOptions) | null): Promise<DesignBlockId>
```

**Parameters:**
- `url` - The URL of the blocks file or the scene file of the page template.
- `options` - `index` as for `insertPageTemplateFromString`. The index is
checked again when the fetch ends. An `abortSignal` stops the fetch, and the scene stays
unchanged then.

**Returns:** A Promise that resolves with the new page, or rejects with an error.

### mergeSceneFromString()

Adds the content of another scene to the current scene: at the start, at the end, or at a time.
With `options.time`, the first page of the other scene goes into the timeline of the current
page at that time. A clip that plays across the time splits there. Every block at or after the
time moves later by the duration of the other page. The clips of the other page's background
track join the background track. Its captions join the first caption track. Its other tracks
and blocks become children of the page.
With `options.pageIndex`, every page of the other scene is inserted at that index, in its
order.
Without both, the scene decides. A scene in the `'Video'` mode adds the other page after the
end of its timeline. So does a scene without a mode whose current page holds a background track. Any other
scene adds the pages after the last page. A scene in the `'Design'` mode refuses the time, and
one in the `'Video'` mode refuses the page index.
Units, page dimensions, typefaces and variables follow `insertPageTemplateFromString`. A file
that the other scene holds only in the memory of another engine, a `buffer://` URI, fails the
merge. Save that scene with a persistence callback first.
Commits pending edits as an undo step first, so that an error reverts only the edits of the
merge. Adds one undo step. Always performs an internal update that lays out pending changes.
```javascript
// Put an intro before the video.
await engine.scene.mergeSceneFromString(intro, { time: 0 });
// Add an outro after the end.
await engine.scene.mergeSceneFromString(outro);
```

```typescript
mergeSceneFromString(content: string,
    options?: SceneMergePlacement | null): Promise<DesignBlockId[]>
```

**Parameters:**
- `content` - The scene file of the other scene, as `saveToString` writes it.
- `options` - `time` for a video scene, `pageIndex` for a design scene. Without both, the
content goes after the end.

**Returns:** A Promise that resolves with the new top-level blocks: the new pages in a design
scene, or the blocks that the video page gained. On an error, the scene is unchanged.

### mergeSceneFromURL()

Adds the content of the scene file at `url` to the current scene, as `mergeSceneFromString`
does.
Adds one undo step. Always performs an internal update that lays out pending changes.
```javascript
await engine.scene.mergeSceneFromURL('https://example.com/outro.scene');
```

```typescript
mergeSceneFromURL(url: string,
    options?: (SceneMergePlacement & AbortOptions) | null): Promise<DesignBlockId[]>
```

**Parameters:**
- `url` - The URL of the scene file. An archive URL is not supported.
- `options` - `time` or `pageIndex` as for `mergeSceneFromString`, checked again when the
fetch ends. An `abortSignal` stops the fetch, and the scene stays unchanged then.

**Returns:** A Promise that resolves with the new top-level blocks, or rejects with an error.

### applyPageTemplateFromString()

Replaces the content of a page with the page of a page template.
The page keeps its id, its parent, its position among its siblings and its size. It also keeps
its name, its stroke, margins, bleed, title, duration and other properties. Its children are
destroyed. The children of the template replace them, adjusted to the size of the page. Its
fill becomes a copy of the template's fill, with the template's fill enabled state. No other
property of the template page is used. Sources, units, text sizes, typefaces and variables
follow `insertPageTemplateFromString`.
Adds one undo step. Always performs an internal update that lays out pending changes.
```javascript
await engine.scene.applyPageTemplateFromString(page, template);
```

```typescript
applyPageTemplateFromString(page: DesignBlockId,
    content: string): Promise<void>
```

**Parameters:**
- `page` - The page to replace the content of.
- `content` - The blocks string or the scene file of the page template.

**Returns:** A Promise that resolves once the template was applied, or rejects with an error. On an
error the page is unchanged.

### applyPageTemplateFromURL()

Replaces the content of a page with the page of the page template at `url`, as
`applyPageTemplateFromString` does.
Adds one undo step. Always performs an internal update that lays out pending changes.
```javascript
await engine.scene.applyPageTemplateFromURL(page, 'https://example.com/page.blocks');
```

```typescript
applyPageTemplateFromURL(page: DesignBlockId,
    url: string,
    options?: AbortOptions): Promise<void>
```

**Parameters:**
- `page` - The page to replace the content of. It is checked again when the fetch ends.
- `url` - The URL of the blocks file or the scene file of the page template.
- `options` - An `abortSignal` that stops the fetch. The page stays unchanged then.

**Returns:** A Promise that resolves once the template was applied, or rejects with an error.

## Page Management

### getPages()

Get the sorted list of pages in the scene.
```javascript
const pages = engine.scene.getPages();
```

```typescript
getPages(): DesignBlockId[]
```

**Returns:** The sorted list of pages in the scene.

### getCurrentPage()

Get the current page, i.e., the page of the first selected element if this page
is at least 25% visible or, otherwise, the page nearest to the viewport center.
```javascript
const currentPage = engine.scene.getCurrentPage();
```

```typescript
getCurrentPage(): DesignBlockId | null
```

**Returns:** The current page in the scene or null.

### setCurrentPages()

Set the pages that single page mode shows. All other pages leave the view but
stay in the document and in the saved file.
Takes visible effect while the setting `features/singlePageModeEnabled` is enabled.
Exporting a page holds that page, even while it is out of view. Exporting a scene holds
every page, except pages hidden with `block.setVisible`.
A page slice shows its page, but only inside the clip rectangle of the page slice.
The camera does not move to a shown block. Call `scene.zoomToBlock` to bring it into view.
A block that a move puts on a page slice out of view is not drawn and loses its selection.
Set a movement constraint on the shown page slice to keep its blocks inside it.
```javascript
engine.scene.setCurrentPages([page]);
```

```typescript
setCurrentPages(pages: DesignBlockId[]): void
```

**Parameters:**
- `pages` - The pages to show. Two pages form a facing-page view. Each page must be distinct.

### getCurrentPages()

Get the pages that single page mode shows.
```javascript
const currentPages = engine.scene.getCurrentPages();
```

```typescript
getCurrentPages(): DesignBlockId[]
```

**Returns:** The shown pages and page slices, or an empty list when the setting
`features/singlePageModeEnabled` is disabled.

### findNearestToViewPortCenterByType()

Find all blocks with the given type sorted by the distance to viewport center.
```javascript
// Use longhand block type ID to find nearest pages.
let nearestPageByType = engine.scene.findNearestToViewPortCenterByType('//ly.img.ubq/page')[0];
// Or use shorthand block type ID.
nearestPageByType = engine.scene.findNearestToViewPortCenterByType('page')[0];
```

```typescript
findNearestToViewPortCenterByType(type: DesignBlockType): DesignBlockId[]
```

**Parameters:**
- `type` - The type to search for.

**Returns:** A list of block ids sorted by distance to viewport center.

### findNearestToViewPortCenterByKind()

Find all blocks with the given kind sorted by the distance to viewport center.
```javascript
let nearestImageByKind = engine.scene.findNearestToViewPortCenterByKind('image')[0];
```

```typescript
findNearestToViewPortCenterByKind(kind: string): DesignBlockId[]
```

**Parameters:**
- `kind` - The kind to search for.

**Returns:** A list of block ids sorted by distance to viewport center.

## Camera & Zoom

### setZoomLevel()

Set the zoom level of the scene, e.g., for headless versions.
This only shows an effect if the zoom level is not handled/overwritten by the UI.
Setting a zoom level of 2.0f results in one dot in the design to be two pixels on the screen.
```javascript
// Zoom to 100%
engine.scene.setZoomLevel(1.0);
// Zoom to 50%
engine.scene.setZoomLevel(0.5 * engine.scene.getZoomLevel());
```

```typescript
setZoomLevel(zoomLevel?: number): void
```

**Parameters:**
- `zoomLevel` - The new zoom level.

### getZoomLevel()

Get the zoom level of the scene or for a camera in the scene in unit `dpx/dot`: device pixels per dot, a pixel of
the design at the scene's DPI. At a zoom level of 2.0, one dot is two device pixels. For the zoom percentage that
the editor shows, divide the zoom level by `window.devicePixelRatio`.
```javascript
const zoomLevel = engine.scene.getZoomLevel();
```

```typescript
getZoomLevel(): number
```

**Returns:** The zoom level of the block's camera.

### zoomToBlock() *(deprecated)*

Sets the zoom and focus to show a block.
This only shows an effect if the zoom level is not handled/overwritten by the UI.
Without padding, this results in a tight view on the block.
```javascript
// Bring entire scene in view with padding of 20px in all directions
engine.scene.zoomToBlock(scene, 20.0, 20.0, 20.0, 20.0);
```

```typescript
zoomToBlock(id: DesignBlockId,
    paddingLeft?: number,
    paddingTop?: number,
    paddingRight?: number,
    paddingBottom?: number): Promise<void>
```

**Parameters:**
- `id` - The block that should be focused on.
- `paddingLeft` - Optional padding in screen pixels to the left of the block.
- `paddingTop` - Optional padding in screen pixels to the top of the block.
- `paddingRight` - Optional padding in screen pixels to the right of the block.
- `paddingBottom` - Optional padding in screen pixels to the bottom of the block.

**Returns:** A promise that resolves once the zoom was set or rejects with an error otherwise.

### setCameraView()

Moves the camera to a position or onto a block, and to a zoom level, at once or with an animation.
The camera position and zoom clamps of the scene limit the target before the camera moves. A position or a zoom
level disables the zoom auto-fit, as `setCameraPosition` and `setZoomLevel` do. A zoom without a position keeps
the content at the centre of the view in place.
Any other change of the camera position or zoom ends a running animation. The calls `setZoomLevel`,
`setCameraPosition`, `zoomAtViewportPoint`, `zoomToBlock`, another `setCameraView` and `stopCameraAnimation` end
it. A touch, a pinch, a wheel that moves the camera and an undo that restores the camera end it too. So do a write of a
camera property, a new design unit and a scene load. A change of the safe area insets, of a clamp or of the
viewport size does not end it. The zoom auto-fit waits until the animation ends.
The call runs an update when the layout is pending, and after a move without animation.
```javascript
// Centre a block in the view, keeping the zoom level.
await engine.scene.setCameraView(scene, { centerOn: block }, { animate: true });
// Zoom to zoom level 2 around the centre of the view.
await engine.scene.setCameraView(scene, { zoomLevel: 2 }, { animate: true });
// Show a point of the page at once.
await engine.scene.setCameraView(scene, { position: { x: 540, y: 540 } });
```

```typescript
setCameraView(scene: DesignBlockId,
    target: CameraTarget,
    options?: SetCameraViewOptions): Promise<CameraMoveResult>
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `target` - The position or block and the zoom level to move to.
- `options` - Whether and how to animate.

**Returns:** A promise that resolves with `'Finished'` when the camera arrives, or with `'Interrupted'` when the
animation ends early. It rejects when the engine is disposed first.

### stopCameraAnimation()

Ends a running camera animation of the scene where the camera is now. Its `setCameraView` promise resolves with
`'Interrupted'`. Does nothing when no animation runs.
An animated zoom auto-fit ends with its animation, as after a touch.

```typescript
stopCameraAnimation(scene: DesignBlockId): void
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

### getCameraState()

Gets the camera of the scene: its position, zoom level, scale, translation, visible area, viewport size and
scrollable area.
An overlay that draws on top of the canvas maps a scene point to the viewport with `scale` and `translation`.
```javascript
const { scale, translation } = engine.scene.getCameraState(scene);
const viewportX = sceneX * scale + translation.x;
```
The call runs an update when the layout is pending.

```typescript
getCameraState(scene: DesignBlockId): CameraState
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

**Returns:** The camera. Every length is in CSS pixels.

### getScrollableRect()

Gets the area that the visible area can move in under the camera position clamp of the scene, at the current
zoom level. A scrollbar uses it: the visible area is the thumb, and this area is the track.
```javascript
const area = engine.scene.getScrollableRect(scene);
if (area != null) {
  const [x, , width] = area;
  const [visibleX, , visibleWidth] = engine.scene.getVisibleRect(scene);
  const thumbStart = (visibleX - x) / width;
  const thumbLength = visibleWidth / width;
}
```
The call runs an update when the layout is pending.

```typescript
getScrollableRect(scene: DesignBlockId): XYWH | null
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

**Returns:** The x, y, width and height of the area in design units, or `null` without a camera position clamp or
  when the clamp has an infinite padding.

### enableZoomAutoFit()

Continually adjusts the zoom level to fit the width and height of the axis-aligned bounding box of one block or
of several blocks, and keeps the camera centred on them.
This only shows an effect if the zoom level is not handled/overwritten by the UI.
Without padding, this results in a tight view on the blocks. A scene stands for its visible content, so passing
the scene fits all its pages, also in free layout. The fit follows the blocks as they move or change size. A
destroyed block leaves the fit, and the fit ends with the last block.
A scene has one zoom auto-fit, so this call replaces the previous one.
Calling `setZoomLevel` or `zoomToBlock` disables the continuous adjustment.
The camera moves to the centre when the fit starts, and again when a block or the viewport changes. A pan in
between stays.
```javascript
// Follow page with padding of 20px in both directions
engine.scene.enableZoomAutoFit(page, 'Both', 20.0, 20.0, 20.0, 20.0);
// Fit all pages of the scene
engine.scene.enableZoomAutoFit(scene, 'Both', 20.0, 20.0, 20.0, 20.0);
```

```typescript
enableZoomAutoFit(id: DesignBlockId | DesignBlockId[],
    axis: 'Both',
    paddingLeft?: number,
    paddingTop?: number,
    paddingRight?: number,
    paddingBottom?: number): void
```

**Parameters:**
- `id` - The block, the scene, or a non-empty list of blocks for which the zoom is adjusted.
- `axis` - The axes of the bounding box for which the zoom is adjusted.
- `paddingLeft` - Optional padding in screen pixels to the left of the blocks.
- `paddingTop` - Optional padding in screen pixels to the top of the blocks.
- `paddingRight` - Optional padding in screen pixels to the right of the blocks.
- `paddingBottom` - Optional padding in screen pixels to the bottom of the blocks.

### disableZoomAutoFit()

Disables any previously set zoom auto-fit.
```javascript
engine.scene.disableZoomAutoFit(scene);
```

```typescript
disableZoomAutoFit(blockOrScene: DesignBlockId): void
```

**Parameters:**
- `blockOrScene` - The scene or a block of the zoom auto-fit. Either one disables the whole fit.

### isZoomAutoFitEnabled()

Queries whether zoom auto-fit is enabled for the given block.
```javascript
engine.scene.isZoomAutoFitEnabled(scene);
```

```typescript
isZoomAutoFitEnabled(blockOrScene: DesignBlockId): boolean
```

**Parameters:**
- `blockOrScene` - The scene or a block in the scene for which to query the zoom auto-fit.

**Returns:** True if the given block has auto-fit set or the scene contains a block for which auto-fit is set, false
otherwise.

### setCameraPositionClamp()

Sets or removes the camera position clamp of a scene. The clamp replaces
any earlier one in the scene and takes priority over clamp camera
commands.
```javascript
engine.scene.setCameraPositionClamp(scene, {
  blocks: [page],
  padding: { left: 10, top: 10, right: 10, bottom: 10 }
});
```
Note that the call runs an update when a block is on a page that you
created and that no update laid out yet.
Note that in page carousel mode the engine owns the position clamp, so the
call changes nothing.

```typescript
setCameraPositionClamp(scene: DesignBlockId,
    clamp: CameraPositionClamp | null): void
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `clamp` - The clamp, or null to remove the clamp.

### getCameraPositionClamp()

Gets the camera position clamp of a scene.

```typescript
getCameraPositionClamp(scene: DesignBlockId): CameraPositionClamp | null
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

**Returns:** The clamp, or null when the scene has no position clamp.

### setCameraZoomClamp()

Sets or removes the camera zoom clamp of a scene. The clamp replaces any
earlier one in the scene.
```javascript
engine.scene.setCameraZoomClamp(scene, {
  blocks: [page],
  minZoomLimit: 0.125,
  maxZoomLimit: 8
});
```

```typescript
setCameraZoomClamp(scene: DesignBlockId, clamp: CameraZoomClamp | null): void
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `clamp` - The clamp, or null to remove the clamp. At least one limit
is not negative, and the minimum is not larger than the maximum.

### getCameraZoomClamp()

Gets the camera zoom clamp of a scene.

```typescript
getCameraZoomClamp(scene: DesignBlockId): CameraZoomClamp | null
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

**Returns:** The clamp, or null when the scene has no zoom clamp.

### getCameraPosition()

Gets the camera position of a scene: the scene point at the centre of the
safe area.
Note that the call runs an update when the layout is pending.
```javascript
const { x, y } = engine.scene.getCameraPosition(scene);
```

```typescript
getCameraPosition(scene: DesignBlockId): Vec2
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

**Returns:** The x and y coordinates in design units.

### setCameraPosition()

Moves the camera of a scene so that the centre of the safe area shows a
scene point. The zoom stays. The camera position clamp of the scene
applies at the next update, so the position can change again. The call
disables the zoom auto-fit of the scene.
```javascript
engine.scene.setCameraPosition(scene, 100, 200);
// To centre a block, or to animate the move, use `setCameraView`.
await engine.scene.setCameraView(scene, { centerOn: block }, { animate: true });
```

```typescript
setCameraPosition(scene: DesignBlockId, x: number, y: number): void
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `x` - The x coordinate in design units.
- `y` - The y coordinate in design units.

### setCameraResizeAnchor()

Sets the point of the viewport that keeps showing the same scene point
when the viewport resizes. The camera moves in the update of the resize,
before the camera position clamp applies. The zoom stays. A zoom auto-fit
moves the camera after the anchor. The anchor is not saved with the scene.
```javascript
engine.scene.setCameraResizeAnchor(scene, 'TopLeft');
```

```typescript
setCameraResizeAnchor(scene: DesignBlockId, anchor: CameraResizeAnchor): void
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `anchor` - The anchor. `Center` is the default.

### getCameraResizeAnchor()

Gets the resize anchor of the camera of a scene.
```javascript
const anchor = engine.scene.getCameraResizeAnchor(scene);
```

```typescript
getCameraResizeAnchor(scene: DesignBlockId): CameraResizeAnchor
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

**Returns:** The anchor.

### getVisibleRect()

Gets the part of a scene that the safe area of the viewport shows.
Note that the call runs an update when the layout is pending.
```javascript
const [x, y, width, height] = engine.scene.getVisibleRect(scene);
```

```typescript
getVisibleRect(scene: DesignBlockId): XYWH
```

**Parameters:**
- `scene` - The scene, or a block in the scene.

**Returns:** The x, y, width and height of the rectangle in design units.

### viewportToScene()

Converts a viewport point to a scene point. The viewport space is the
space of `block.getScreenSpaceBoundingBoxXYWH`.
Note that the call runs an update when the layout is pending.
```javascript
const scenePoint = engine.scene.viewportToScene(scene, 10, 20);
```

```typescript
viewportToScene(scene: DesignBlockId, x: number, y: number): Vec2
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `x` - The x coordinate in viewport points.
- `y` - The y coordinate in viewport points.

**Returns:** The x and y coordinates in design units.

### sceneToViewport()

Converts a scene point to a viewport point. The inverse of
`viewportToScene`.
Note that the call runs an update when the layout is pending.
```javascript
const viewportPoint = engine.scene.sceneToViewport(scene, 100, 200);
```

```typescript
sceneToViewport(scene: DesignBlockId, x: number, y: number): Vec2
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `x` - The x coordinate in design units.
- `y` - The y coordinate in design units.

**Returns:** The x and y coordinates in viewport points.

### zoomAtViewportPoint()

Sets the zoom level of a scene and keeps the scene point under a viewport
point in place, as a pinch does. The camera position clamp of the scene
applies at the next update. The call disables the zoom auto-fit of the
scene.
```javascript
engine.scene.zoomAtViewportPoint(scene, 2, 100, 50);
```

```typescript
zoomAtViewportPoint(scene: DesignBlockId,
    zoomLevel: number,
    x: number,
    y: number): void
```

**Parameters:**
- `scene` - The scene, or a block in the scene.
- `zoomLevel` - The zoom level, as `setZoomLevel` takes it.
- `x` - The x coordinate in viewport points.
- `y` - The y coordinate in viewport points.

### zoomToBlocks()

Sets the zoom and position of the camera to show several blocks of one
scene, as `zoomToBlock` does for one block. It is set asynchronously to
ensure that the block dimensions are known.
```javascript
await engine.scene.zoomToBlocks([block1, block2], { padding: 20 });
```

```typescript
zoomToBlocks(ids: DesignBlockId[],
    options?: Pick<ZoomOptions, 'padding'>): Promise<void>
```

**Parameters:**
- `ids` - The blocks to show. All are in the same scene.
- `options` - The padding in screen pixels around the blocks.

**Returns:** A promise that resolves once the zoom was set or rejects with an
error otherwise.

## Experimental Features

Experimental features that may change or be removed in future versions.

### unstable_enableCameraPositionClamping() *(deprecated)*

Continually ensures the camera position to be within the width and height of the blocks axis-aligned bounding box.
Disables any previously set camera position clamping in the scene and also takes priority over clamp camera commands.
```javascript
// Keep the scene with padding of 10px within the camera
engine.scene.unstable_enableCameraPositionClamping([scene], 10.0, 10.0, 10.0, 10.0, 0.0, 0.0, 0.0, 0.0);
```
Without padding, this results in a tight clamp on the block. With padding, the padded part of the
blocks is ensured to be visible.

```typescript
unstable_enableCameraPositionClamping(ids: DesignBlockId[],
    paddingLeft?: number,
    paddingTop?: number,
    paddingRight?: number,
    paddingBottom?: number,
    scaledPaddingLeft?: number,
    scaledPaddingTop?: number,
    scaledPaddingRight?: number,
    scaledPaddingBottom?: number): void
```

**Parameters:**
- `ids` - The blocks to which the camera position is adjusted to, usually, the scene or a page.
- `paddingLeft` - Optional padding in screen pixels to the left of the block.
- `paddingTop` - Optional padding in screen pixels to the top of the block.
- `paddingRight` - Optional padding in screen pixels to the right of the block.
- `paddingBottom` - Optional padding in screen pixels to the bottom of the block.
- `scaledPaddingLeft` - Optional padding in screen pixels to the left of the block that scales with the zoom level until five times the initial value.
- `scaledPaddingTop` - Optional padding in screen pixels to the top of the block that scales with the zoom level until five times the initial value.
- `scaledPaddingRight` - Optional padding in screen pixels to the right of the block that scales with the zoom level until five times the initial value.
- `scaledPaddingBottom` - Optional padding in screen pixels to the bottom of the block that scales with the zoom level until five times the initial value.

### unstable_disableCameraPositionClamping() *(deprecated)*

Disables any previously set position clamping for the current scene.
```javascript
engine.scene.unstable_disableCameraPositionClamping();
```

```typescript
unstable_disableCameraPositionClamping(blockOrScene?: number | null): void
```

**Parameters:**
- `blockOrScene` - Optionally, the scene or a block in the scene for which to query the position clamping.

### unstable_isCameraPositionClampingEnabled() *(deprecated)*

Queries whether position clamping is enabled.
```javascript
engine.scene.unstable_isCameraPositionClampingEnabled();
```

```typescript
unstable_isCameraPositionClampingEnabled(blockOrScene?: number | null): boolean
```

**Parameters:**
- `blockOrScene` - Optionally, the scene or a block in the scene for which to query the position clamping.

**Returns:** True if the given block has position clamping set or the scene contains a block for which position clamping is set, false
otherwise.

### unstable_enableCameraZoomClamping() *(deprecated)*

Continually ensures the zoom level of the camera in the active scene to be in the given range.
```javascript
// Allow zooming from 12.5% to 800% relative to the size of a page
engine.scene.unstable_enableCameraZoomClamping([page], 0.125, 8.0, 0.0, 0.0, 0.0, 0.0);
```

```typescript
unstable_enableCameraZoomClamping(ids: DesignBlockId[],
    minZoomLimit?: number,
    maxZoomLimit?: number,
    paddingLeft?: number,
    paddingTop?: number,
    paddingRight?: number,
    paddingBottom?: number): void
```

**Parameters:**
- `ids` - The blocks to which the camera zoom limits are adjusted to, usually, the scene or a page.
- `minZoomLimit` - The minimum zoom level limit when zooming out, unlimited when negative.
- `maxZoomLimit` - The maximum zoom level limit when zooming in, unlimited when negative.
- `paddingLeft` - Optional padding in screen pixels to the left of the block. Only applied when the block is not a camera.
- `paddingTop` - Optional padding in screen pixels to the top of the block. Only applied when the block is not a camera.
- `paddingRight` - Optional padding in screen pixels to the right of the block. Only applied when the block is not a camera.
- `paddingBottom` - Optional padding in screen pixels to the bottom of the block. Only applied when the block is not a camera.

### unstable_disableCameraZoomClamping() *(deprecated)*

Disables any previously set zoom clamping for the current scene.
```javascript
engine.scene.unstable_disableCameraZoomClamping();
```

```typescript
unstable_disableCameraZoomClamping(blockOrScene?: number | null): void
```

**Parameters:**
- `blockOrScene` - Optionally, the scene or a block for which to query the zoom clamping.

### unstable_isCameraZoomClampingEnabled() *(deprecated)*

Queries whether zoom clamping is enabled.
```javascript
engine.scene.unstable_isCameraZoomClampingEnabled();
```

```typescript
unstable_isCameraZoomClampingEnabled(blockOrScene?: number | null): boolean
```

**Parameters:**
- `blockOrScene` - Optionally, the scene or a block for which to query the zoom clamping.

**Returns:** True if the given block has zoom clamping set or the scene contains a block for which zoom clamping is set, false otherwise.

## Event Subscriptions

### onCameraChanged()

Subscribe to changes of the camera of the active scene: a pan, a zoom, a viewport resize or a change of the safe
area insets. A change of the scrollable area counts too.
The callback runs once per engine update in which the camera changed, after the camera moved and before the
frame draws. It gets the same state as `getCameraState`.
```javascript
// The overlay has `transform-origin: 0 0`.
const unsubscribe = engine.scene.onCameraChanged((camera) => {
  overlay.style.transform = `translate(${camera.translation.x}px, ${camera.translation.y}px) scale(${camera.scale})`;
});
```

```typescript
onCameraChanged(callback: (camera: CameraState) => void): () => void
```

**Parameters:**
- `callback` - Runs with the new camera.

**Returns:** A method to unsubscribe.

### onZoomLevelChanged() *(deprecated)*

Subscribe to changes to the zoom level.
```javascript
const unsubscribeZoomLevelChanged = engine.scene.onZoomLevelChanged(() => {
  const zoomLevel = engine.scene.getZoomLevel();
  console.log('Zoom level is now: ', zoomLevel);
});
```

```typescript
onZoomLevelChanged(callback: () => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update, if the zoom level has changed.

**Returns:** A method to unsubscribe.

### onActiveChanged()

Subscribe to changes to the active scene rendered by the engine.
```javascript
const unsubscribe = engine.scene.onActiveChanged(() => {
  const newActiveScene = engine.scene.get();
});
```

```typescript
onActiveChanged(callback: () => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update, if the active scene has changed.

**Returns:** A method to unsubscribe.

### onCurrentPageChanged()

Subscribe to changes of the current page or the shown pages.
The callback runs at the end of an engine update in which the result of `getCurrentPage` or
`getCurrentPages` changed, or a new scene became active. Scrolling, zooming, selecting a block on
another page, `setCurrentPages` and removing the current page can each trigger it. It works with and
without single page mode. Subscribing performs an internal update, so the event compares against the
settled current page.
```javascript
const unsubscribe = engine.scene.onCurrentPageChanged(() => {
  const page = engine.scene.getCurrentPages()[0] ?? engine.scene.getCurrentPage();
  console.log('The page in view is now', page);
});
```

```typescript
onCurrentPageChanged(callback: () => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update, if the current page or the shown pages
have changed.

**Returns:** A method to unsubscribe.

### onNewerFormat()

Subscribe to loads of content saved in a newer format.
The engine still loads such content, but drops each property it does not know, and a later save keeps none of
them. Undo and redo never fire this event.
```javascript
const unsubscribe = engine.scene.onNewerFormat(({ kind, minReaderVersion, engineVersion }) => {
  console.warn(`This ${kind} needs format ${minReaderVersion}; this engine reads ${engineVersion}.`);
});
```

```typescript
onNewerFormat(callback: (event: {
      kind: string;
      minReaderVersion: string;
      engineVersion: string;
    }) => void): () => void
```

**Parameters:**
- `callback` - This function is called at the end of the engine update, if a scene or block string that was
loaded since the last update names a format newer than this engine reads without loss. `kind` is `"scene"` or
`"blocks"`, `minReaderVersion` is the oldest format version that reads the content without loss, and
`engineVersion` is the newest format version of the same kind that this engine reads.

**Returns:** A method to unsubscribe.

---

For complete type definitions, see the [CE.SDK TypeScript API Reference](https://img.ly/docs/cesdk/engine/api/).