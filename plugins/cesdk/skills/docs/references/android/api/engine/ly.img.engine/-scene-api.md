# SceneApi

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
interface SceneApi
```


## Members

### addMarker

```kotlin
abstract fun addMarker(name: String, time: Double, duration: Double = 0.0)
```

Add a marker to the end of the current scene's marker list. Markers name points or spans on the scene timeline. Several markers may share a name.

### applyPageTemplate

```kotlin
abstract suspend fun applyPageTemplate(page: DesignBlock, template: String)
```

```kotlin
abstract suspend fun applyPageTemplate(page: DesignBlock, templateUri: Uri)
```

Replaces the content of a page with the page of a page template. The page keeps its id, its parent, its position among its siblings and its size. It also keeps its name, its stroke, margins, bleed, title, duration and other properties. Its children are destroyed. The children of the template replace them, adjusted to the size of the page. Its fill becomes a copy of the template's fill, with the template's fill enabled state. No other property of the template page is used. Sources, units, text sizes, typefaces and variables follow insertPageTemplate. Children whose "lifecycle/destroy" scope is off are destroyed too, as when a template replaces the whole scene. Adds one undo step. Always perf…

### applyTemplate

```kotlin
abstract suspend fun applyTemplate(template: String)
```

```kotlin
abstract suspend fun applyTemplate(templateUri: Uri)
```

Applies the contents of the given template scene to the currently loaded scene. This loads the template scene while keeping the design unit and page dimensions of the current scene. The content of the pages is automatically adjusted to fit the new dimensions. The current scene keeps its variables and value sets, and gains those of the template that it lacks.

### createFromImage

```kotlin
abstract suspend fun createFromImage(imageUri: Uri, dpi: Float = 300.0f, pixelScaleFactor: Float = 1.0f, sceneLayout: SceneLayout = SceneLayout.FREE): DesignBlock
```

Loads the given image and creates a scene with a single page showing the image. Fetching the image may take an arbitrary amount of time, so the scene isn't immediately available. Cancelling the coroutine stops the download, and the current scene stays.

### createFromVideo

```kotlin
abstract suspend fun createFromVideo(videoUri: Uri): DesignBlock
```

Loads the given video and creates a scene with a single page showing the video. Fetching the video may take an arbitrary amount of time, so the scene isn't immediately available. Cancelling the coroutine stops the download, and the current scene stays.

### create

```kotlin
abstract fun create(sceneLayout: SceneLayout = SceneLayout.FREE): DesignBlock
```

```kotlin
abstract fun create(designUnit: DesignUnit, fontSizeUnit: FontUnit? = null, sceneLayout: SceneLayout = SceneLayout.FREE, angleUnit: AngleUnit = AngleUnit.RADIAN): DesignBlock
```

Create a new scene, along with its own camera.

### disableCameraPositionClamping

```kotlin
abstract fun disableCameraPositionClamping()
```

Disables any previously set position clamping for the current scene. Deprecated: use setCameraPositionClamp with null instead.

### disableCameraZoomClamping

```kotlin
abstract fun disableCameraZoomClamping()
```

Disables previously set zoom clamping for the current scene. Deprecated: use setCameraZoomClamp with null instead.

### disableZoomAutoFit

```kotlin
abstract fun disableZoomAutoFit(block: DesignBlock)
```

Disables any previously set zoom auto-fit.

### enableCameraPositionClamping

```kotlin
abstract fun enableCameraPositionClamping(blocks: List<DesignBlock>, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f, scaledPaddingLeft: Float = 0.0f, scaledPaddingTop: Float = 0.0f, scaledPaddingRight: Float = 0.0f, scaledPaddingBottom: Float = 0.0f)
```

Continually ensures the camera position to be within the width and height of the blocks axis-aligned bounding box. Without padding, this results in a tight clamp on the blocks. Disables any previously set camera position clamping in the scene and also takes priority over clamp camera commands.

### enableCameraZoomClamping

```kotlin
abstract fun enableCameraZoomClamping(blocks: List<DesignBlock>, minZoomLimit: Float = -1.0F, maxZoomLimit: Float = -1.0F, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f)
```

Continually ensures the zoom level of the camera in the active scene to be in the given range.

### enableZoomAutoFit

```kotlin
abstract fun enableZoomAutoFit(block: DesignBlock, axis: ZoomAutoFitAxis, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f)
```

```kotlin
abstract fun enableZoomAutoFit(block: DesignBlock, axis: ZoomAutoFitAxis, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f, animation: ZoomAutoFitAnimation)
```

```kotlin
abstract fun enableZoomAutoFit(blocks: List<DesignBlock>, axis: ZoomAutoFitAxis, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f)
```

```kotlin
abstract fun enableZoomAutoFit(blocks: List<DesignBlock>, axis: ZoomAutoFitAxis, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f, animation: ZoomAutoFitAnimation)
```

Continually adjusts the zoom level to fit the width or height of a block's axis-aligned bounding box. The camera stays centred on the block on the fitted axis. This only shows an effect if the zoom level is not handled/overwritten by the UI. Without padding, this results in a tight view on the block. A scene stands for its visible content. A scene has one zoom auto-fit, so this call replaces the previous one. Calling setZoomLevel or zoomToBlock disables the continuous adjustment. The camera moves to the centre when the fit starts, and again when the block or the viewport changes. A pan in between stays.

### findNearestToViewPortCenterByKind

```kotlin
abstract fun findNearestToViewPortCenterByKind(blockKind: String): List<DesignBlock>
```

Finds all blocks with the given kind sorted by distance to viewport center.

### findNearestToViewPortCenterByType

```kotlin
abstract fun findNearestToViewPortCenterByType(blockType: DesignBlockType): List<DesignBlock>
```

```kotlin
abstract fun findNearestToViewPortCenterByType(blockType: String): List<DesignBlock>
```
> **Deprecated:** Use type safe overload instead. Replace with `this.findNearestToViewPortCenterByType(DesignBlockType.)`.

Finds all blocks with the given type sorted by distance to viewport center.

### getAngleUnit

```kotlin
abstract fun getAngleUnit(): AngleUnit
```

Returns the angle unit of the current scene.

### getAutoLayout

```kotlin
abstract fun getAutoLayout(scene: DesignBlock): SceneAutoLayoutDirection?
```

```kotlin
abstract fun getAutoLayout(): SceneAutoLayoutDirection?
```

Get the direction along which the scene arranges its pages one after another. Throws for an invalid block or a block that is not a scene.

### getCMYKProfileInfo

```kotlin
abstract fun getCMYKProfileInfo(): CMYKProfileInfo
```
> **Deprecated:** Use getDocumentColorProfileInfo with Default/CMYK instead. Replace with `import ly.img.engine.ProfileSlot import ly.img.engine.ProfileRole import ly.img.engine.ProfileColorSpace; getDocumentColorProfileInfo(ProfileSlot(ProfileRole.DEFAULT, ProfileColorSpace.CMYK))`.

What the document stores about its CMYK profile. Reports the profile that the document names, whether it is loaded, still loading, or failed to load. The fallback profile is not reported. Await EditorApi.loadColorProfiles to learn whether the profile that renders is usable.

### getCameraPositionClamp

```kotlin
abstract fun getCameraPositionClamp(scene: DesignBlock): CameraPositionClamp?
```

Gets the camera position clamp of a scene.

### getCameraPosition

```kotlin
abstract fun getCameraPosition(scene: DesignBlock): PointF
```

Gets the camera position of a scene: the scene point at the centre of the safe area. Note that the call runs an update when the layout is pending.

### getCameraResizeAnchor

```kotlin
abstract fun getCameraResizeAnchor(scene: DesignBlock): CameraResizeAnchor
```

Gets the resize anchor of the camera of a scene.

### getCameraState

```kotlin
abstract fun getCameraState(scene: DesignBlock): CameraState
```

Gets the camera of a scene: its position, zoom, the transform from scene to viewport, the visible area, the viewport size and the scrollable area. Lengths are in dp, without the device pixel ratio. Note that the call runs an update when the layout is pending.

### getCameraZoomClamp

```kotlin
abstract fun getCameraZoomClamp(scene: DesignBlock): CameraZoomClamp?
```

Gets the camera zoom clamp of a scene.

### getColorRenderingIntent

```kotlin
abstract fun getColorRenderingIntent(): ColorRenderingIntent
```

How a color that the destination cannot reproduce is mapped into it.

### getCurrentPage

```kotlin
abstract fun getCurrentPage(): DesignBlock?
```

Get the current page, i.e., the page of the first selected element if this page is at least 25% visible or, otherwise, the page nearest to the viewport center.

### getCurrentPages

```kotlin
abstract fun getCurrentPages(): List<DesignBlock>
```

Get the pages that single page mode shows.

### getDesignUnit

```kotlin
abstract fun getDesignUnit(): DesignUnit
```

Returns the design unit of the current scene.

### getDocumentColorProfileInfo

```kotlin
abstract fun getDocumentColorProfileInfo(slot: ProfileSlot): DocumentColorProfileInfo
```

Returns a slot's reference without loading it. Fallback profiles are not reported.

### getEmbeddedFonts

```kotlin
abstract suspend fun getEmbeddedFonts(scene: DesignBlock): List<EmbeddedFont>
```

Lists the font files that saveToArchive bundles for the scene, with the names and license data of each font. The names come from the name table of each font: FontInfo.copyright (name ID 0), FontInfo.license (ID 13) and FontInfo.licenseUrl (ID 14). The list follows the setting archival/bundleOnlyUsedFontVariants as saveToArchive does, and is sorted by URI. It holds the fonts of the text blocks and of the settings that the archive bundles. The call loads each font file that has not loaded yet. A file that does not load is left out, as the archive leaves it out. A file that loads but is not a font is listed with empty names. The call throws when scene is not a valid scene.

### getFontSizeUnit

```kotlin
abstract fun getFontSizeUnit(): FontUnit
```

Returns the font-size unit of the current scene.

### getLayout

```kotlin
abstract fun getLayout(): SceneLayout
```
> **Deprecated:** Use getAutoLayout instead. Replace with `getAutoLayout()`.

Get the current scene layout.

### getMarkers

```kotlin
abstract fun getMarkers(): List<SceneMarker>
```

Get the markers of the current scene in the order they were added.

### getPages

```kotlin
abstract fun getPages(): List<DesignBlock>
```

Get the sorted list of pages in the scene.

### getScrollableRect

```kotlin
abstract fun getScrollableRect(scene: DesignBlock): RectF?
```

Gets the area that the visible rectangle can move in under the camera position clamp of a scene, at the current zoom. It is in design units, in the space of getVisibleRect. Note that the call runs an update when the layout is pending.

### getVisibleRect

```kotlin
abstract fun getVisibleRect(scene: DesignBlock): RectF
```

Gets the part of a scene that the safe area of the viewport shows. Note that the call runs an update when the layout is pending.

### getZoomLevel

```kotlin
abstract fun getZoomLevel(): Float
```

Get the zoom level of the scene or for a camera in the scene. Returns the current zoom level of the scene in unit dpx/dot. A zoom level of 2F results in one dot in the design to be two pixels on the screen. A dot is a pixel of the design at the scene's DPI. For the zoom percentage that the editor shows, divide the zoom level by the screen density.

### get

```kotlin
abstract fun get(): DesignBlock?
```

Return the currently active scene.

### immediateZoomToBlock

```kotlin
abstract fun immediateZoomToBlock(block: DesignBlock, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f, forceUpdate: Boolean = false)
```

Sets the zoom and focus to show a block. This only shows an effect if the zoom level is not handled/overwritten by the UI. Without padding, this results in a tight view on the block. It is set immediately and assumes that the block dimensions are known. The block should not be in pending state and it's layout should be up to date.

### insertPageTemplate

```kotlin
abstract suspend fun insertPageTemplate(template: String, index: Int? = null): DesignBlock
```

```kotlin
abstract suspend fun insertPageTemplate(templateUri: Uri, index: Int? = null): DesignBlock
```

Inserts the page of a page template into the current scene. A page template is a blocks string or a scene file. A blocks string holds one page as its only root block, as BlockApi.saveToString writes it. Of a scene file, the first page is used. The new page takes the page dimensions of the scene, and its content adjusts to them. A scene without page dimensions keeps the size of the template. The design unit and the text sizes of the template convert to those of the scene. Its typefaces join the scene. In a free layout, the new page is placed next to the page before it. A scene file also brings its variables. The scene gains only those that a block of the new page binds or a text of it names.…

### isBlackPointCompensationEnabled

```kotlin
abstract fun isBlackPointCompensationEnabled(): Boolean
```

Whether conversion maps the black point of the source onto the destination.

### isCameraPositionClampingEnabled

```kotlin
abstract fun isCameraPositionClampingEnabled(blockOrScene: DesignBlock): Boolean
```

Queries whether position clamping is enabled for blockOrScene.

### isCameraZoomClampingEnabled

```kotlin
abstract fun isCameraZoomClampingEnabled(blockOrScene: DesignBlock): Boolean
```

Queries whether zoom clamping is enabled.

### isZoomAutoFitEnabled

```kotlin
abstract fun isZoomAutoFitEnabled(block: DesignBlock): Boolean
```

Queries whether zoom auto-fit is enabled for block.

### loadArchive

```kotlin
abstract suspend fun loadArchive(archiveUri: Uri, overrideEditorConfig: Boolean = false, waitForResources: Boolean = false, onProgress: ((Int) -> Unit)? = null): DesignBlock
```

Load the contents of a scene previously saved as an archive. Cancelling the coroutine stops the download, and the current scene stays.

### load

```kotlin
abstract suspend fun load(scene: String, overrideEditorConfig: Boolean = false, waitForResources: Boolean = false, onProgress: ((Int) -> Unit)? = null): DesignBlock
```

```kotlin
abstract suspend fun load(sceneUri: Uri, overrideEditorConfig: Boolean = false, waitForResources: Boolean = false, onProgress: ((Int) -> Unit)? = null): DesignBlock
```

Load the contents of a scene file. A damaged scene, such as one with a missing key or a value of the wrong type, throws. A damaged block throws after the open scene is cleared, so load another scene after that error.

### mergeScene

```kotlin
abstract suspend fun mergeScene(scene: String, time: Double? = null, pageIndex: Int? = null): List<DesignBlock>
```

```kotlin
abstract suspend fun mergeScene(sceneUri: Uri, time: Double? = null, pageIndex: Int? = null): List<DesignBlock>
```

Adds the content of another scene to the current scene: at the start, at the end, or at a time. With time, the first page of the other scene goes into the timeline of the current page at that time. A clip that plays across the time splits there. Every block at or after the time moves later by the duration of the other page. The clips of the other page's background track join the background track. Its captions join the first caption track. Its other tracks and blocks become children of the page. With pageIndex, every page of the other scene is inserted at that index, in its order.

### onActiveChanged

```kotlin
abstract fun onActiveChanged(): Flow<Unit>
```

Subscribe to changes to be called whenever the active scene changes. This may happen upon scene load or creation of a new scene.

### onCameraChanged

```kotlin
abstract fun onCameraChanged(): Flow<CameraState>
```

Subscribe to changes to the camera: a pan, a zoom, a resize of the viewport or a change of the safe area insets. A change of the scrollable area emits too. The flow emits once per engine update in which the camera changed, with the camera as getCameraState returns it.

### onCurrentPageChanged

```kotlin
abstract fun onCurrentPageChanged(): Flow<Unit>
```

Subscribe to changes of the current page or the shown pages. An event arrives at the end of an engine update in which the result of getCurrentPage or getCurrentPages changed, or a new scene became active. Scrolling, zooming, selecting a block on another page, setCurrentPages and removing the current page can each send one. It works with and without single page mode. Subscribing performs an internal update, so the event compares against the settled current page.

### onNewerFormat

```kotlin
abstract fun onNewerFormat(): Flow<NewerFormat>
```

Subscribe to loads of a scene or block string that names a newer format than this engine reads without loss. The load still succeeds, but the engine drops each property it does not know, and a later save keeps none of them. An event arrives at the end of the engine update that follows the load. Undo and redo never send one.

### onZoomLevelChanged

```kotlin
abstract fun onZoomLevelChanged(): Flow<Unit>
```
> **Deprecated:** Use onCameraChanged instead. Replace with `onCameraChanged()`.

Subscribe to changes to the zoom level.

### removeCMYKProfile

```kotlin
abstract fun removeCMYKProfile()
```
> **Deprecated:** Use removeDocumentColorProfile with Default/CMYK instead. Replace with `import ly.img.engine.ProfileSlot import ly.img.engine.ProfileRole import ly.img.engine.ProfileColorSpace; removeDocumentColorProfile(ProfileSlot(ProfileRole.DEFAULT, ProfileColorSpace.CMYK))`.

Removes the CMYK profile from the document. CMYK conversion then uses the fallbackCMYKProfileUri setting, or the bundled profile when that setting is unset. Color management stays on. A setCMYKProfile request that is still loading is cancelled.

### removeDocumentColorProfile

```kotlin
abstract fun removeDocumentColorProfile(slot: ProfileSlot)
```

Removes one profile and supersedes its pending assignment. Other slots stay unchanged. Removing Default/CMYK restores fallback resolution. Removing an empty slot succeeds.

### removeMarker

```kotlin
abstract fun removeMarker(index: Int)
```

Remove a marker from the current scene.

### saveToArchive

```kotlin
abstract suspend fun saveToArchive(scene: DesignBlock, options: SaveToArchiveOptions = SaveToArchiveOptions()): ByteBuffer
```

Saves the current scene and all of its referenced assets into an archive. The archive contains all assets, that were accessible when this function was called. Blocks in the archived scene reference assets relative from to the location of the scene file. These references are resolved when loading such a scene via load. While a font loads, its text is laid out with another font. When the text's size follows its content, a scene archived before the font arrives can differ from one archived after it. To compare two archives, first call engine.block.forceLoadResources(listOf(scene)), then compare the scene.scene files inside them. Each archive entry stores the time of the save. forceLoadResource…

### saveToString

```kotlin
abstract suspend fun saveToString(scene: DesignBlock, allowedResourceSchemes: List<String> = listOf("blob", "bundle", "file", "http", "https")): String
```

```kotlin
abstract suspend fun saveToString(scene: DesignBlock, allowedResourceSchemes: List<String> = listOf("blob", "bundle", "file", "http", "https"), onDisallowedResourceScheme: suspend (uri: Uri, dataHash: String) -> Uri): String
```

```kotlin
abstract suspend fun saveToString(scene: DesignBlock, options: SaveToStringOptions): String
```

Serializes the current scene into a string. Selection is discarded. If a resource uri has a scheme that is not in allowedResourceSchemes, an exception will be thrown. The source set entries that the engine makes are buffer:// resources that only this engine holds. The save leaves them out, even when the allowed resource schemes hold "buffer", and each fill keeps them.

### sceneToViewport

```kotlin
abstract fun sceneToViewport(scene: DesignBlock, x: Float, y: Float): PointF
```

Converts a scene point to a viewport point. The inverse of viewportToScene. Note that the call runs an update when the layout is pending.

### setAngleUnit

```kotlin
abstract fun setAngleUnit(angleUnit: AngleUnit)
```

Sets the unit in which angles are interpreted on the current scene: the values of every angle property for BlockApi.setFloat / BlockApi.getFloat (rotation, transform/skew, effect/linear_wipe/angle, ...), their keyframe values, and BlockApi.setRotation / BlockApi.getRotation. The engine stores angles in radians and scene files keep their format; this only affects how values are interpreted at the API boundary. AngleUnit.RADIAN is the default. CE.SDK uses radians for every angle property in memory and in the API. The AngleUnit.DEGREE unit is a compatibility option for older integrations, and the CE.SDK editor UI expects radians. motionBlur/shutterAngle, motionBlur/shutterPhase and the rotate…

### setAutoLayout

```kotlin
abstract fun setAutoLayout(scene: DesignBlock, direction: SceneAutoLayoutDirection?)
```

```kotlin
abstract fun setAutoLayout(direction: SceneAutoLayoutDirection?)
```

Arranges the pages of the scene one after another along the direction, or leaves them at free positions when direction is null. Switching to free placement keeps each page at its position on the canvas. Note that a switch to free placement performs an internal update when a layout change is pending. Throws for an invalid block or a block that is not a scene.

### setBlackPointCompensationEnabled

```kotlin
abstract fun setBlackPointCompensationEnabled(enabled: Boolean)
```

Turns black point compensation of the document on or off. The setting is document state and applies to every conversion from the document CMYK profile. Undo and redo do not change it.

### setCMYKProfileFromData

```kotlin
abstract fun setCMYKProfileFromData(data: ByteBuffer)
```
> **Deprecated:** Use setDocumentColorProfileFromData with Default/CMYK instead. Replace with `import ly.img.engine.ProfileSlot import ly.img.engine.ProfileRole import ly.img.engine.ProfileColorSpace; setDocumentColorProfileFromData(ProfileSlot(ProfileRole.DEFAULT, ProfileColorSpace.CMYK), data)`.

Makes the ICC profile in data the CMYK profile of the document. Assigns to the slot with role Default and color space CMYK. Works like setCMYKProfile, but the change is in effect when the call returns. The engine keeps one buffer per distinct profile for its lifetime. SceneApi.saveToString stores this profile as a buffer:// URI that only this engine can read. Save to an archive to keep the profile bytes with the scene.

### setCMYKProfile

```kotlin
abstract suspend fun setCMYKProfile(uri: Uri)
```
> **Deprecated:** Use setDocumentColorProfile with Default/CMYK instead. Replace with `import ly.img.engine.ProfileSlot import ly.img.engine.ProfileRole import ly.img.engine.ProfileColorSpace; setDocumentColorProfile(ProfileSlot(ProfileRole.DEFAULT, ProfileColorSpace.CMYK), uri)`.

Loads the ICC profile at uri and makes it the CMYK profile of the document. Assigns to the slot with role Default and color space CMYK. The profile is document state: it is saved with the scene and bundled into an archive. It converts CMYK colors, the CMYK approximations of spot colors, and CMYK images without an embedded profile, while scene/colorConversionMode is Managed. An image with its own profile keeps using that profile.

### setCameraPositionClamp

```kotlin
abstract fun setCameraPositionClamp(scene: DesignBlock, clamp: CameraPositionClamp?)
```

Sets or removes the camera position clamp of a scene. The clamp replaces any earlier one in the scene and takes priority over clamp camera commands.

### setCameraPosition

```kotlin
abstract fun setCameraPosition(scene: DesignBlock, x: Float, y: Float)
```

Moves the camera of a scene so that the centre of the safe area shows a scene point. The zoom stays. The camera position clamp of the scene applies at the next update, so the position can change again. The call disables the zoom auto-fit of the scene. To centre on a block, use setCameraView(scene, CameraTarget(centerOn = block)).

### setCameraResizeAnchor

```kotlin
abstract fun setCameraResizeAnchor(scene: DesignBlock, anchor: CameraResizeAnchor)
```

Sets the point of the viewport that keeps showing the same scene point when the viewport resizes. The camera moves in the update of the resize, before the camera position clamp applies. The zoom stays. A zoom auto-fit moves the camera after the anchor. The anchor is not saved with the scene.

### setCameraView

```kotlin
abstract suspend fun setCameraView(scene: DesignBlock, target: CameraTarget, animation: CameraAnimation? = null): CameraMoveResult
```

Moves the camera to a position or onto a block, and to a zoom level, at once or with an animation. The camera position and zoom clamps of the scene limit the target before the animation starts. A position or a block disables the zoom auto-fit, as setCameraPosition does. A zoom level disables it too. A zoom without a position keeps the content at the centre of the view in place, as setZoomLevel does. Any other change of the camera position or zoom ends a running animation. The calls setZoomLevel, setCameraPosition, zoomAtViewportPoint, zoomToBlock, another setCameraView and stopCameraAnimation end it. A touch, a pinch, a wheel that moves the camera and an undo that restores the camera end it…

### setCameraZoomClamp

```kotlin
abstract fun setCameraZoomClamp(scene: DesignBlock, clamp: CameraZoomClamp?)
```

Sets or removes the camera zoom clamp of a scene. The clamp replaces any earlier one in the scene.

### setColorRenderingIntent

```kotlin
abstract fun setColorRenderingIntent(intent: ColorRenderingIntent)
```

Sets how a color that the destination cannot reproduce is mapped into it. The intent is document state and applies to every conversion from the document CMYK profile. Undo and redo do not change it.

### setCurrentPages

```kotlin
abstract fun setCurrentPages(pages: List<DesignBlock>)
```

Set the pages that single page mode shows. All other pages leave the view but stay in the document and in the saved file. Takes visible effect while the setting features/singlePageModeEnabled is enabled. Exporting a page holds that page, even while it is out of view. Exporting a scene holds every page, except pages hidden with setVisible. A page slice shows its page, but only inside the clip rectangle of the page slice. The camera does not move to a shown block. Call zoomToBlock to bring it into view. A block that a move puts on a page slice out of view is not drawn and loses its selection. Set a movement constraint on the shown page slice to keep its blocks inside it.

### setDesignUnit

```kotlin
abstract fun setDesignUnit(designUnit: DesignUnit)
```

Converts all values of the current scene into the given design unit.

### setDocumentColorProfileFromData

```kotlin
abstract fun setDocumentColorProfileFromData(slot: ProfileSlot, data: ByteBuffer)
```

Assigns ICC bytes synchronously, with the same slots and persistence as setDocumentColorProfile. The engine copies the bytes and keeps one buffer per distinct profile for its lifetime. saveToString stores a buffer URI readable only by this engine; use an archive to retain bytes. To save a URL instead, upload the bytes that findAllTransientResources lists and call relocateResource before saving.

### setDocumentColorProfile

```kotlin
abstract suspend fun setDocumentColorProfile(slot: ProfileSlot, uri: Uri)
```

Assigns an ICC profile to one document role and component space. Profiles save with the scene and are bundled into archives. Default/CMYK drives managed conversion. Output/RGB, Output/CMYK and Output/Gray are the profiles that a PDF export converts to and embeds with outputProfileMode and embedProfiles. A PNG or JPEG export uses Output/RGB, and a Gray PNG or JPEG export uses Output/Gray. In a Managed scene, Default/Gray converts Gray colors and gray JPEG and PNG images without a profile of their own. It also converts the gray images of an imported PDF. An empty Default/Gray slot leaves them as sRGB. Default/RGB takes effect only in an RGB soft proof. Failure or coroutine cancellation keeps…

### setFontSizeUnit

```kotlin
abstract fun setFontSizeUnit(fontSizeUnit: FontUnit)
```

Sets the unit in which font sizes for BlockApi.setTextFontSize / BlockApi.getTextFontSizes are interpreted. The engine continues to store font sizes in points internally; this only affects API-boundary interpretation.

### setLayout

```kotlin
abstract fun setLayout(layout: SceneLayout)
```
> **Deprecated:** Use setAutoLayout instead. Replace with `setAutoLayout(direction)`.

Set the scene layout. This will handle all necessary conversions including creating or destroying stack blocks and reparenting pages as needed. When transitioning from stack layouts (VerticalStack, HorizontalStack, DepthStack) to Free layout, the global positions of pages are preserved to maintain their visual appearance in the scene.

### setZoomLevel

```kotlin
abstract fun setZoomLevel(level: Float)
```

Set the zoom level of the scene, e.g., for headless versions. This only shows an effect if the zoom level is not handled/overwritten by the UI. Setting a zoom level of 2F results in one dot in the design to be two pixels on the screen.

### stopCameraAnimation

```kotlin
abstract fun stopCameraAnimation(scene: DesignBlock)
```

Ends a running camera animation where the camera is now. Its setCameraView call returns CameraMoveResult.INTERRUPTED. Does nothing when no animation runs. An animated zoom auto-fit ends with its animation, as after a touch.

### viewportToScene

```kotlin
abstract fun viewportToScene(scene: DesignBlock, x: Float, y: Float): PointF
```

Converts a viewport point to a scene point. The viewport space is the space of BlockApi.getScreenSpaceBoundingBoxRect. Note that the call runs an update when the layout is pending.

### zoomAtViewportPoint

```kotlin
abstract fun zoomAtViewportPoint(scene: DesignBlock, zoomLevel: Float, x: Float, y: Float)
```

Sets the zoom level of a scene and keeps the scene point under a viewport point in place, as a pinch does. The camera position clamp of the scene applies at the next update. The call disables the zoom auto-fit.

### zoomToBlock

```kotlin
abstract suspend fun zoomToBlock(block: DesignBlock, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f, animation: CameraAnimation? = null)
```

Sets the zoom and focus to show a block. Without padding, this results in a tight view on the block. It is set asynchronous to ensure that the block dimensions are known. To centre on a block and keep the zoom, use setCameraView(scene, CameraTarget(centerOn = block)).

### zoomToBlocks

```kotlin
abstract suspend fun zoomToBlocks(blocks: List<DesignBlock>, paddingLeft: Float = 0.0f, paddingTop: Float = 0.0f, paddingRight: Float = 0.0f, paddingBottom: Float = 0.0f)
```

Sets the zoom and position of the camera to show several blocks of one scene, as zoomToBlock does for one block. It is set asynchronously to ensure that the block dimensions are known.
