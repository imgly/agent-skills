# EditorApi

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
interface EditorApi
```


## Members

### addUndoStep

```kotlin
abstract fun addUndoStep(options: UndoStepOptions)
```

```kotlin
abstract fun addUndoStep()
```

Adds a new undo step to the stack. A call adds a step also when nothing changed since the last step. Undoing such an empty step changes nothing, so call it only after an undoable change. On a history with no steps yet, such as a new one, the first call records the starting point, not a step. The step is taken at the engine's next update (its next frame). Edits made after the call until then join it, and calls before that update share one step. To give two edits their own steps, let a frame pass between them. undo, redo and setActiveHistory take a pending step at once. A pending first step of a history is the exception: undo changes nothing until the next update.

### addVectorNode

```kotlin
abstract fun addVectorNode()
```

Add a new vertex by splitting the segment after the currently selected vector node.

### beginInteraction

```kotlin
abstract fun beginInteraction(kind: InteractionKind, handleX: Float, handleY: Float, x: Float, y: Float)
```

Start an interaction on the selected blocks, as a press on one of their handles would. Snapping, constraints, reparenting and the undo history behave as for a pointer drag. Points are in the screen space of BlockApi.findBlocksAtScreenPoint. Commits pending edits as an undo step first, so that cancelInteraction reverts only this interaction.

### beginUndoTransaction

```kotlin
abstract fun beginUndoTransaction()
```

Opens an undo transaction, so the edits of many calls and engine updates become one undo step. Undo steps that addUndoStep or an engine action requests wait until the outermost transaction ends. Transactions nest: only the outermost endUndoTransaction commits the step. undo, redo, removeUndoStep and setActiveHistory throw while a transaction is open. canUndo and canRedo return false while a transaction is open. Close each transaction in a finally block, or the history takes no further steps.

### canRedo

```kotlin
abstract fun canRedo(): Boolean
```

If a redo step is available.

### canUndo

```kotlin
abstract fun canUndo(): Boolean
```

If an undo step is available.

### cancelBrushSession

```kotlin
abstract fun cancelBrushSession()
```

Reverts every change since the Brush edit mode was entered, in one step, and drops the redo steps. Strokes, brush targets, property edits and undos of the session are all taken back, and a drag in progress is dropped. The mode stays on. Leaving the mode with setEditMode keeps the changes instead. Throws when the Brush edit mode is not on, or while an undo transaction is open.

### cancelInteraction

```kotlin
abstract fun cancelInteraction()
```

End the running interaction and revert its edit, with no undo step.

### checkFileSupport

```kotlin
abstract suspend fun checkFileSupport(uri: Uri): FileSupport
```

Inspects a resource header/container and reports image, audio, and video support separately. Downloads the resource if needed. This does not guarantee a complete decode or profile support. Container results cover retained tracks; the demuxer can drop unsupported source tracks. This call starts no codec probes. Unmeasured families remain unchecked. Cancelling the coroutine stops the download and the inspection. Engine updates drive pending work, so a call that waits when the engine stops ends only when its coroutine is cancelled.

### checkP3Support

```kotlin
abstract fun checkP3Support()
```

Throws an exception if the device does not support displaying and working in the P3 color space on the current device. If no exception is thrown, the engine can be switched to a P3 color space using the "features/p3WorkingColorSpace" setting.

### commitInteraction

```kotlin
abstract fun commitInteraction()
```

End the running interaction, as a pointer release would, and add its edit as one undo step.

### convertColorToColorSpace

```kotlin
abstract fun convertColorToColorSpace(color: Color, colorSpace: ColorSpace): Color
```

Converts a color to the given color space. In Managed scenes, converting sRGB colors or RGB-only spot approximations to CMYK uses the document or fallback CMYK profile. While the required profile loads from a URI, this conversion throws COLOR.PROFILE_NOT_LOADED. Await loadColorProfiles first. RGB-to-CMYK conversion uses a simple formula if the profile only converts CMYK to RGB or cannot load. A GrayColor converts its tinted gray through the Default Gray profile in Managed scenes. Without that profile, the gray has the sRGB curve. A conversion to ColorSpace.GRAY drops the alpha and sets the tint to 1. Pure black sRGB keeps its alpha as the tint instead, as in a conversion to CMYK. A GrayColo…

### createBuffer

```kotlin
abstract fun createBuffer(): Uri
```

Create a resizable buffer that can hold arbitrary data.

### createHistory

```kotlin
abstract fun createHistory(): History
```

### createImageThumbnail

```kotlin
abstract suspend fun createImageThumbnail(uri: Uri, maxEdge: Int): ByteBuffer
```

Renders a PNG thumbnail of the image at a URI. A codec image is decoded at the small size, with its orientation and color management applied.

### defaultUriResolver

```kotlin
abstract fun defaultUriResolver(uri: Uri): Uri
```

This is the default implementation for the Uri resolver. If uri is absolute no adjustments are made. If it is relative, it resolves the given Uri relative to the basePath setting, which is "file:///android_asset" by default (assets base uri).

### deleteSelectedVectorControlPoints

```kotlin
abstract fun deleteSelectedVectorControlPoints()
```

Delete the selected vector control points.

### deleteSelectedVectorSegment

```kotlin
abstract fun deleteSelectedVectorSegment()
```

Delete the currently selected path segment, as one undo step. Nothing is selected afterwards. A closed contour opens at the segment, and no point is removed. An open contour splits into two contours of the same block. At the end of an open contour, the end point that is left alone is removed too. A contour with fewer than two points left is removed. In the same undo step, the call removes the animation track shape/vector_path/path of the path, because it cannot keep the deleted segment. The other animation tracks of the block stay.

### deleteVectorNode

```kotlin
abstract fun deleteVectorNode()
```

Delete the currently selected vector node from the path. A path that the delete leaves with fewer than two nodes goes. The last path of the edited shape keeps its two nodes. A text baseline has one path, so it keeps its two nodes too.

### destroyBuffer

```kotlin
abstract fun destroyBuffer(uri: Uri)
```

Destroy a buffer and free its resources.

### destroyHistory

```kotlin
abstract fun destroyHistory(history: History)
```

Destroy the given history, returns an error if the handle doesn't refer to a history.

### detectImageCodecFromBytes

```kotlin
abstract fun detectImageCodecFromBytes(bytes: ByteBuffer, mimeType: String = "", extension: String = ""): ImageCodecDetection?
```

Detects which decoder the engine would use for bytes, with the same routing as decoding. Calls no codec.

### detectImageCodec

```kotlin
abstract suspend fun detectImageCodec(uri: Uri): ImageCodecDetection?
```

Detects which decoder the engine uses for the image at a URI, with the same routing as decoding: magic bytes, the declared MIME type, then the extension. Calls no codec. After a codec declined and the image moved to the next one, it answers the codec that decodes the image now.

### endUndoTransaction

```kotlin
abstract fun endUndoTransaction()
```

Closes the innermost undo transaction. Closing the outermost one commits the requested undo step at once, so edits after this call start a new step. Throws without an open transaction.

### findAllMediaURIs

```kotlin
abstract fun findAllMediaURIs(): List<Uri>
```

Returns all media URIs referenced by blocks in the scene. Note: This function retrieves URIs from image fills, video fills, and audio blocks, including their source sets. Only returns valid media URIs (http://, https://, file://), excluding transient resources like buffer URIs. Useful for determining which media files are referenced by a scene (e.g., for cleanup operations, CDN management).

### findAllResourceURIs

```kotlin
abstract fun findAllResourceURIs(): List<Uri>
```

Returns the URIs of all resources that the scene references, fonts included. Unlike findAllMediaURIs, this covers every block type and every URI scheme: images, videos, audio, the font files of the typefaces that text blocks use, and the color profiles. Buffer and bundle URIs are included, so filter by scheme where only remote files matter. Every listed URI can be moved with relocateResource, for example to move a scene from a staging to a production server. The fonts of the engine settings are not listed, because relocateResource does not move them.

### findAllScopes

```kotlin
abstract fun findAllScopes(): List<String>
```

Gets all available global scopes that can be set.

### findAllSettings

```kotlin
abstract fun findAllSettings(): List<String>
```

Returns a list of all the settings available.

### findAllSpotColors

```kotlin
abstract fun findAllSpotColors(): List<String>
```

Queries the names of currently set spot colors previously set with setSpotColor.

### findAllTransientResources

```kotlin
abstract fun findAllTransientResources(): List<Pair<Uri, Int>>
```

Returns the Uris and sizes of all resources whose data would be lost if the scene was exported. Note: This function is useful for determining which resources need to be relocated (e.g., to a CDN) before exporting a scene since the resources are not included in the exported scene.

### findInteractionAtScreenPoint

```kotlin
abstract fun findInteractionAtScreenPoint(x: Float, y: Float): InteractionTarget
```

Find what a press at a screen point starts, as a pointer press of the current pointer type there would. A handle of the selection comes first, then the selected block (InteractionKind.MOVE, or InteractionKind.TEXT_SELECT in the Text edit mode), then InteractionKind.SELECT_RECT on the empty canvas for PointerType.MOUSE. Every other press is a InteractionKind.GESTURE. Points are in the screen space of BlockApi.findBlocksAtScreenPoint.

### finishVectorDrawPath

```kotlin
abstract fun finishVectorDrawPath()
```

Finish the in-progress draw path, keeping it open. A path of two or more anchors stays, and only the drawing ends. Ending a drawing drops a path of one anchor. A block that the pen created is destroyed when it is left without a path. Another block is destroyed too, unless the lifecycle/destroy scope keeps it.

### getAbsoluteUri

```kotlin
abstract suspend fun getAbsoluteUri(uri: Uri): Uri
```

Resolves the given uri asynchronously. If a custom resolver has been set with setUriResolver, it uses the custom resolver. Else, it resolves using defaultUriResolver.

### getActiveHistory

```kotlin
abstract fun getActiveHistory(): History
```

Get the handle to the currently active history. If there's none it will be created.

### getActiveLicense

```kotlin
abstract fun getActiveLicense(): String
```

Get the active license of the engine.

### getAvailableMemory

```kotlin
abstract fun getAvailableMemory(): Long
```

Get the currently available memory in bytes.

### getBufferData

```kotlin
abstract fun getBufferData(uri: Uri, offset: Int, length: Int): ByteBuffer
```

Get the data of a buffer.

### getBufferLength

```kotlin
abstract fun getBufferLength(uri: Uri): Int
```

Get the length of a buffer.

### getCapabilityState

```kotlin
abstract fun getCapabilityState(capability: String): String
```

Get where a capability of the platform stands: "unchecked" until something asks for it to be measured, "pending" while it is measured, then "supported" or "unsupported". The engine knows its codecs, such as "h264Encode" or "vp9Encode", when it starts.

### getEditHandleTarget

```kotlin
abstract fun getEditHandleTarget(): DesignBlock?
```

Get the gradient fill or blur that the "Handles" edit mode edits.

### getEditMode

```kotlin
abstract fun getEditMode(): String
```

Get the current edit mode of the editor. An edit mode defines what type of content can currently be edited by the user.

### getFileFormats

```kotlin
abstract fun getFileFormats(): List<FileSupport>
```

Returns the engine media catalog for this runtime. Support describes known decoder families, not a complete decode or external design importer. Results reflect current feature settings and codec measurements. This call starts no probes. Unmeasured codec families remain unchecked.

### getFontInfo

```kotlin
abstract suspend fun getFontInfo(fontFileUri: String): FontInfo
```

Returns the names, weight, style, variation axes and OpenType features of a font file. The call loads the font when it is not loaded yet. The result describes the default instance of a variable font, and the call ignores a fragment that names axis values, such as #wght=700. Use the result to register an uploaded font on a typeface asset source. Cancelling the coroutine stops the download of the font.

### getFontMetrics

```kotlin
abstract suspend fun getFontMetrics(fontFileUri: String): FontMetrics
```

Returns the font metrics for a given font file URI. If the font is not yet loaded, it will be fetched asynchronously. The returned metrics are in the font's design units coordinate space. Missing or zero underline metrics use the defaults documented in FontMetrics. Cancelling the coroutine stops the download of the font.

### getGlobalScope

```kotlin
abstract fun getGlobalScope(key: String): GlobalScope
```

Query the state of a global scope.

### getHyphenationLanguages

```kotlin
abstract fun getHyphenationLanguages(): List<String>
```

Queries the languages that text hyphenation has a dictionary for. A text block whose text/hyphens is Auto hyphenates by the dictionary of its text/languageTag.

### getImageInfo

```kotlin
abstract suspend fun getImageInfo(uri: Uri): ImageSourceInfo
```

Reads the size, orientation and page count of the image at a URI without decoding its pixels.

### getLicenseInfo

```kotlin
abstract fun getLicenseInfo(): LicenseInfo
```

Describes the license that the engine runs with: its state, kind, expiry, platforms and features. Note that a license that the engine rejected reports its state and error code, but no expiry or features. Call inspectLicense with the license file to read them.

### getMaxExportSize

```kotlin
abstract fun getMaxExportSize(): Int
```

Get the export size limit in pixels on the current device. It bounds each image, gradient and effect that a PDF export draws as pixels at the scene DPI, not the page. Both sides must be below or equal to it. An export might still fail for other reasons, such as memory. The limit is at most 23170 px, the side of the largest square export whose pixels fit in 2 GiB. A PNG, JPEG, WebP, TGA or raw export, with or without a color mask, renders in strips, so this limit does not bound it. Only the side limit of its format does: JPEG 65500, WebP 16383 and TGA 65535 px. A buffered export must also give a file under 4 GiB. A PNG or JPEG export with outputProfileMode or embedProfiles renders in one sur…

### getMimeType

```kotlin
abstract suspend fun getMimeType(uri: Uri): String
```

Returns the mimetype of the resources at the given Uri. If the resource is not already downloaded, this function will download it. Cancelling the coroutine stops the download.

### getMovementConstraint

```kotlin
abstract fun getMovementConstraint(block: DesignBlock): ResolvedMovementConstraint?
```

Get the effective movement constraint for a block, picking the most specific matching rule: block page slice parent page blockType scene-wide. The returned ResolvedMovementConstraint.overshoot is a fraction of the block's own size.

### getPointerType

```kotlin
abstract fun getPointerType(): PointerType
```

Query the pointer type that the semantic input calls act as.

### getRegisteredImageCodecs

```kotlin
abstract fun getRegisteredImageCodecs(): List<ImageCodecDescriptor>
```

Lists the descriptors of all registered image codecs, in registration order.

### getRegisteredImageEncoders

```kotlin
abstract fun getRegisteredImageEncoders(): List<ImageEncoderDescriptor>
```

Lists the descriptors of all registered image encoders, in registration order. The encoder traits the app packages are registered when the engine starts.

### getResourceData

```kotlin
abstract fun getResourceData(uri: Uri, chunkSize: Int, onData: (ByteBuffer) -> Boolean)
```

Provides the data of a resource at the given Uri. Note that it is a synchronous function and all the chunks are provided immediately before the function returns.

### getRole

```kotlin
abstract fun getRole(): String
```

Get the current role of the user

### getSafeAreaInsets

```kotlin
abstract fun getSafeAreaInsets(): SafeAreaInsets
```

Get the global safe area insets.

### getSelectedGradientStop

```kotlin
abstract fun getSelectedGradientStop(): Int
```

Get the selected color stop of the edit handle target.

### getSelectedVectorNodeMirrorMode

```kotlin
abstract fun getSelectedVectorNodeMirrorMode(): Int
```

Get the bezier handle mirror mode of the currently selected vector node.

### getSettingBoolean

```kotlin
abstract fun getSettingBoolean(keypath: String): Boolean
```

Get a boolean setting.

### getSettingColor

```kotlin
abstract fun getSettingColor(keypath: String): RGBAColor
```

Get a color setting.

### getSettingDouble

```kotlin
abstract fun getSettingDouble(keypath: String): Double
```

Get a double setting.

### getSettingEnumOptions

```kotlin
abstract fun getSettingEnumOptions(keypath: String): List<String>
```

Get all the available options of an enum setting.

### getSettingEnum

```kotlin
abstract fun getSettingEnum(keypath: String): String
```

Get an enum setting.

### getSettingFloat

```kotlin
abstract fun getSettingFloat(keypath: String): Float
```

Get a float setting.

### getSettingInt

```kotlin
abstract fun getSettingInt(keypath: String): Int
```

Get an integer setting.

### getSettingString

```kotlin
abstract fun getSettingString(keypath: String): String
```

Get a string setting.

### getSettingType

```kotlin
abstract fun getSettingType(keypath: String): PropertyType
```

Get the type of a setting.

### getSizeConstraint

```kotlin
abstract fun getSizeConstraint(block: DesignBlock): SizeConstraint?
```

Get the size constraint of a block.

### getSoftProofColorSpace

```kotlin
abstract fun getSoftProofColorSpace(): ProfileColorSpace
```

Get the color space that soft proofing simulates.

### getSpotColorCMYK

```kotlin
abstract fun getSpotColorCMYK(name: String): CMYKColor
```

Queries the CMYK representation set for a spot color. If the value of the queried spot color has not been set yet, returns the default RGB representation (of magenta).

### getSpotColorRGB

```kotlin
abstract fun getSpotColorRGB(name: String): RGBAColor
```

Queries the RGB representation set for a spot color. If the value of the queried spot color has not been set yet, returns the default RGB representation (of magenta). The alpha value is always 1.0.

### getSpotColor

```kotlin
abstract fun getSpotColor(name: String): RGBAColor
```
> **Deprecated:** Use getSpotColorRGB instead. Replace with `this.getSpotColorRGB(name)`.

Queries the RGB representation set for a spot color. If the value of the queried spot color has not been set yet, returns the default RGB representation (of magenta). The alpha value is always 1.0.

### getTextCursorPositionInScreenSpaceX

```kotlin
abstract fun getTextCursorPositionInScreenSpaceX(): Float
```

Get the current text cursor's x position in screen space.

### getTextCursorPositionInScreenSpaceY

```kotlin
abstract fun getTextCursorPositionInScreenSpaceY(): Float
```

Get the current text cursor's y position in screen space.

### getUpscaleConstraint

```kotlin
abstract fun getUpscaleConstraint(block: DesignBlock): ResolvedUpscaleConstraint?
```

Get the upscale constraint that holds for a block: its own rule, else the scene-wide default.

### getUsedMemory

```kotlin
abstract fun getUsedMemory(): Long
```

Get the current memory usage of the editor in bytes.

### getVectorEditAddMode

```kotlin
abstract fun getVectorEditAddMode(): Boolean
```

Check whether vector edit add mode is currently active.

### getVectorEditBendMode

```kotlin
abstract fun getVectorEditBendMode(): Boolean
```

Check whether vector edit bend mode is currently active.

### getVectorEditDeleteMode

```kotlin
abstract fun getVectorEditDeleteMode(): Boolean
```

Check whether vector edit delete mode is currently active.

### getVectorEditDrawMode

```kotlin
abstract fun getVectorEditDrawMode(): Boolean
```

Check whether vector edit draw mode is currently active.

### hasSelectedVectorControlPoint

```kotlin
abstract fun hasSelectedVectorControlPoint(): Boolean
```

Check if there is a selected vector control point.

### hasSelectedVectorNode

```kotlin
abstract fun hasSelectedVectorNode(): Boolean
```

Check whether a vector anchor node is currently selected in vector edit mode.

### hasSelectedVectorSegment

```kotlin
abstract fun hasSelectedVectorSegment(): Boolean
```

Check whether a path segment is currently selected in vector edit mode. A click on a segment selects it. Also true on a text baseline, whose segments deleteSelectedVectorSegment refuses.

### hasVectorDrawPathInProgress

```kotlin
abstract fun hasVectorDrawPathInProgress(): Boolean
```

Check whether a vector path is currently being drawn in draw mode.

### inspectLicense

```kotlin
abstract fun inspectLicense(license: String): LicenseInfo
```

Reads and checks a license file for this engine, without unlocking the engine. Note that the check runs offline. An API key needs the license server, so it gives the LicenseState.INVALID state; unlock the engine with it and call getLicenseInfo instead.

### isHighlightingEnabled

```kotlin
abstract fun isHighlightingEnabled(block: DesignBlock): Boolean
```

Checks wether the block has selection and hover highlighting enabled or disabled.

### isInteractionActive

```kotlin
abstract fun isInteractionActive(): Boolean
```

Query whether an interaction started by beginInteraction runs.

### isInteractionHappening

```kotlin
abstract fun isInteractionHappening(): Boolean
```

If an user interaction is happening, e.g., a resize edit with a drag handle or a touch gesture.

### isSelectionEnabled

```kotlin
abstract fun isSelectionEnabled(block: DesignBlock): Boolean
```

Checks whether the block can currently be selected.

### isSoftProofEnabled

```kotlin
abstract fun isSoftProofEnabled(): Boolean
```

Check whether soft proofing of the live canvas is on.

### loadCMYKProfile

```kotlin
abstract suspend fun loadCMYKProfile()
```
> **Deprecated:** Use loadColorProfiles instead. Replace with `loadColorProfiles()`.

Loads the CMYK profile used for managed color conversion and preview. The profile is a resource, and a resource takes several update cycles to arrive, so a conversion that needs it can fail right after the engine starts. Await this once and every later convertColorToColorSpace answers without handling COLOR.PROFILE_NOT_LOADED.

### loadColorProfiles

```kotlin
abstract suspend fun loadColorProfiles()
```

Loads the color profiles used for managed color conversion and preview. Waits for every profile the document names, and for the effective Default/CMYK profile, including the configured or bundled fallback. Only the Default/CMYK result decides the outcome: a profile of another slot that fails to load is logged and does not fail the call. Configuration changes during loading are resolved before completion. Call again after later changes. Returns immediately when every profile the document names is already loaded. Coroutine cancellation ends this wait; the profile keeps loading for color conversion.

### onCarouselPageChanged

```kotlin
abstract fun onCarouselPageChanged(): Flow<DesignBlock>
```

Subscribe to current page changes when page carousel mode is enabled. Note: This is only triggered when page carousel mode is enabled (features/pageCarouselEnabled).

### onHistoryChanged

```kotlin
abstract fun onHistoryChanged(): Flow<HistoryEvent>
```

Subscribe to what changes in the undo/redo history. The flow emits once for each event, in the order the events happened, at the end of the engine update. An undo and a redo in one update give two emissions. See HistoryEventType for the types. Read canUndo and canRedo for the state of the history. More types can come, so handle a type that you do not know with the else branch of a when.

### onHistoryUpdatedWithKind

```kotlin
abstract fun onHistoryUpdatedWithKind(): Flow<HistoryUpdate>
```
> **Deprecated:** Use onHistoryChanged instead. Replace with `onHistoryChanged()`.

Subscribe to changes to the undo/redo history. Each emitted HistoryUpdate describes what kind of update happened so consumers can distinguish a real change to the active history's snapshots (e.g. an edit, undo, or redo) from a pure activation via setActiveHistory.

### onRoleChanged

```kotlin
abstract fun onRoleChanged(): Flow<String>
```

Subscribe to changes to the editor role.

### onSettingsChanged

```kotlin
abstract fun onSettingsChanged(): Flow<Unit>
```

Subscribe to changes to the editor settings.

### onStateChanged

```kotlin
abstract fun onStateChanged(): Flow<Unit>
```

Subscribe to changes to the editor state.

### redo

```kotlin
abstract fun redo()
```

Redo one step in the history if a redo step is available. Scene edits made since the last undo step are discarded. Call addUndoStep first to keep them, which clears the redo steps. In the Text edit mode, redo reapplies only the text edits of the session that undo reverted.

### registerImageCodec

```kotlin
abstract fun registerImageCodec(descriptor: ImageCodecDescriptor, codec: ImageCodec): ImageCodecHandle
```

Registers an image codec implemented in Kotlin. The engine routes an image to the codec when no built-in format matches and one of the codec's magic patterns, MIME types or extensions does. A codec you register comes before the codecs of the image format traits, so it takes over a format that a trait also decodes. If it rejects an image as unsupported, the next codec that matches tries it. Built-in formats (JPEG, PNG, WebP, GIF, BMP, APNG, SVG) always stay with the engine: a descriptor that lists the MIME type or extension of one other than BMP is rejected with IMAGE_CODEC.BUILT_IN_FORMAT. Registering a codec id again replaces the earlier codec.

### registerImageEncoder

```kotlin
abstract fun registerImageEncoder(descriptor: ImageEncoderDescriptor, encoder: ImageEncoder): ImageEncoderHandle
```

Registers an image encoder implemented in Kotlin. An export to one of the encoder's MIME types reaches it when the engine does not encode the type itself. PNG, JPEG, WebP, TGA, raw pixels, PDF and SVG always stay with the engine. Thumbnails and source sets never use a registered encoder. When several encoders list a MIME type, the latest registration wins. Registering an encoder id again replaces the earlier encoder.

### registerNativeImageCodecLibrary

```kotlin
abstract fun registerNativeImageCodecLibrary(path: String, symbol: String): ImageCodecHandle
```

Loads a native image codec from a shared library and registers it.

### releaseMemory

```kotlin
abstract fun releaseMemory()
```

Free the memory that the engine can build again without a download. The engine frees the decoded images that the canvas did not draw last, and the video thumbnails. It also frees the files that no block uses, and the unused GPU textures. The files that blocks use stay, so no file downloads again. The next frames decode the freed images again when they need them. The engine calls it on its own when the system reports low memory or moves the app to the background. From Android 14 the system reports no low memory to an app in the foreground, so call it there yourself.

### relocateResource

```kotlin
abstract fun relocateResource(currentUri: Uri, relocatedUri: Uri, rewriteHistory: Boolean = false)
```

Changes the uri associated with a resource. Note: This function can be used change the Uri of a resource that has been relocated (e.g., to a CDN). Relocating the Uri of a document color profile also repoints the profile. A setDocumentColorProfile request for that Uri that is still loading commits the new Uri once it loads. With rewriteHistory, the undo and redo steps of every history also name the new Uri, so an undo no longer brings back the old one. The relocation adds no undo step, and uncommitted edits stay uncommitted. Without it, each undo and redo step keeps the Uri it recorded.

### removeLastVectorDrawNode

```kotlin
abstract fun removeLastVectorDrawNode()
```

Remove the most recently placed anchor of the in-progress draw path. Removing the only anchor of a new path ends the drawing. A path that the drawing continues keeps the anchors that it had before. Ending a drawing drops a path of one anchor. A block that the pen created is destroyed when it is left without a path. Another block is destroyed too, unless the lifecycle/destroy scope keeps it.

### removeMovementConstraint

```kotlin
abstract fun removeMovementConstraint()
```

```kotlin
abstract fun removeMovementConstraint(scope: MovementConstraintScope)
```

```kotlin
abstract fun removeMovementConstraint(scopes: List<MovementConstraintScope>)
```

Remove the scene-wide default movement constraint. Removing a scope falls through to the next tier on subsequent resolution. Remove the movement constraint for a specific scope. Removing a scope falls through to the next tier on subsequent resolution.

### removeSelectedGradientStop

```kotlin
abstract fun removeSelectedGradientStop()
```

Remove the selected color stop of the edit handle target, as one undo step.

### removeSizeConstraint

```kotlin
abstract fun removeSizeConstraint(block: DesignBlock)
```

```kotlin
abstract fun removeSizeConstraint(blocks: List<DesignBlock>)
```

Remove the size constraint of a block.

### removeSpotColor

```kotlin
abstract fun removeSpotColor(name: String)
```

Removes a spot color from the list of set spot colors.

### removeUndoStep

```kotlin
abstract fun removeUndoStep()
```

Removes the last history state from the stack, if available.

### removeUpscaleConstraint

```kotlin
abstract fun removeUpscaleConstraint()
```

```kotlin
abstract fun removeUpscaleConstraint(scope: UpscaleConstraintScope)
```

```kotlin
abstract fun removeUpscaleConstraint(scopes: List<UpscaleConstraintScope>)
```

Remove the scene-wide default upscale constraint. Remove the upscale constraint of a scope. A block then falls back to the scene-wide default.

### reverseVectorPathDirection

```kotlin
abstract fun reverseVectorPathDirection()
```

Reverse the direction of the path in vector edit mode, as one undo step. The points of the path stay. Only the overlaps that the fill rule NonZero fills, the dashes, the caps of the line and the modifiers trim and zigzag change. The call reverses each contour with a selected anchor, control point or segment. Without a selection, it reverses every contour. A closed contour keeps its start point. The selection stays on the same points, and a path that is being drawn goes on at the same point. The keyframes of the animation track shape/vector_path/path hold the first contour. So when the call reverses that contour, it reverses the track too, in the same undo step. On a text baseline, the call…

### selectAllVectorNodes

```kotlin
abstract fun selectAllVectorNodes()
```

Select every anchor node of the path in vector edit mode, and deselect its control points. When the pen waits for its first click on a selection, the call starts the path edit, as turning bend mode on does. It edits the path of the one selected block, or the picked part of a combination. It then turns draw mode off, and the next update selects every anchor of that path. When a path is edited already, draw mode stays as it is.

### setActiveHistory

```kotlin
abstract fun setActiveHistory(history: History)
```

Mark the given history as active, returns an error if the handle doesn't refer to a history. All other histories get cleared from the active state. Undo/redo operations only apply to the active history. A new history starts from the current scene, including edits without an undo step and the selection; returning to a history restores its last undo step. Setting a history that is not new as active, also the active one, discards edits without an undo step. Edits with an undo step stay in the history they were made in.

### setAppIsPaused

```kotlin
abstract fun setAppIsPaused(paused: Boolean)
```

Inform the engine that the app went to the background when paused. A pause frees the audio and video decoders, and the memory that releaseMemory frees. So after a resume, the first frames upload their textures again and make the video thumbnails again. The audio output device will be suspended on pause. It starts again automatically as soon as a block is playing or can be started manually with startAudioOutputDevice.

### setBufferData

```kotlin
abstract fun setBufferData(uri: Uri, offset: Int, data: ByteBuffer)
```

Set the data of a buffer.

### setBufferLength

```kotlin
abstract fun setBufferLength(uri: Uri, length: Int)
```

Set the length of a buffer.

### setEditHandleTarget

```kotlin
abstract fun setEditHandleTarget(target: DesignBlock)
```

Edit a gradient of the selected block with handles on the canvas, and enter the "Handles" edit mode. The handles move the start and end points of a linear gradient, and the center and radius of a radial gradient. They also move the color stops of both. A click on another block edits the same part of that block. A block without that part, or a selection of several blocks or none, sets the edit mode to "Transform". On the enabled radial, linear or mirrored blur of the block, they move its center and radius, its two control points, or its band center, direction and band size. A uniform blur is no target, because it covers the whole fill. A blur of a solid color fill is no target either, becaus…

### setEditMode

```kotlin
abstract fun setEditMode(editMode: String)
```

```kotlin
abstract fun setEditMode(editMode: String, baseMode: String)
```

Set the edit mode of the editor. An edit mode defines what type of content can currently be edited by the user. Note: The initial edit mode is "Transform". In "Brush", a pointer drag paints one brush stroke on the selected block, and the brush/preset setting picks what the stroke does. Leaving "Brush" during a drag keeps a stroke of 2 or more points and drops a shorter one. Note: On a block with a compound shape, "Vector" edits the path of the active subshape. Without one, it makes the first subshape that it can edit active. A subshape that is not a vector path becomes one in its place. A nested compound shape and a vector path with keyframes of its path are not edited. Neither is another s…

### setGlobalScope

```kotlin
abstract fun setGlobalScope(key: String, globalScope: GlobalScope)
```

Set a scope to be globally allowed, denied, or deferred to the block-level.

### setHighlightingEnabled

```kotlin
abstract fun setHighlightingEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setHighlightingEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable selection and hover highlighting for a block.

### setMovementConstraint

```kotlin
abstract fun setMovementConstraint(rule: MovementConstraintRule)
```

```kotlin
abstract fun setMovementConstraint(rules: List<MovementConstraintRule>)
```

Set a rule that limits how far blocks can be positioned outside their parent page during user interactions (drag, resize, touch gestures, crop, nudge). Programmatic API calls are not affected. MovementConstraintRule.overshoot is a non-negative fraction of the moved block's own size: 0f pins blocks fully inside the page, 0.3f allows 30% to extend past the page bounds. The rule's MovementConstraintRule.scope determines which blocks it applies to.

### setPointerType

```kotlin
abstract fun setPointerType(type: PointerType)
```

Set the pointer type that the semantic input calls act as. PointerType.TOUCH makes hit areas larger, uses the touch drag and tap thresholds, shows no hover highlight, and lets a press stop camera animations. PointerType.MOUSE by default. It applies to BlockApi.findBlocksAtScreenPoint, findInteractionAtScreenPoint, tapAtScreenPoint and the interactions. A touch event of the platform input sets the pointer type of its own device until this is called again.

### setRole

```kotlin
abstract fun setRole(role: String)
```

Set the role of the user and apply role-dependent defaults for scopes and settings

### setSafeAreaInsets

```kotlin
abstract fun setSafeAreaInsets(left: Float? = null, top: Float? = null, right: Float? = null, bottom: Float? = null)
```

Set the global safe area insets: the canvas edges that your UI covers. Zoom, auto-fit and clamping keep content inside the insets. Panning and pinching do not, and nothing is clipped. Set all to 0 to disable them, the default. The prebuilt editor does not use them.

### setSelectedGradientStop

```kotlin
abstract fun setSelectedGradientStop(index: Int)
```

Select the color stop that the canvas handles and the color controls edit. Note: A write of another number of stops to the gradient, such as BlockApi.setGradientColorStops, selects the first stop.

### setSelectedVectorNodeMirrorMode

```kotlin
abstract fun setSelectedVectorNodeMirrorMode(mode: Int)
```

Set the bezier handle mirror mode for the currently selected vector node. Mirror modes control how the opposite handle behaves when one handle is dragged:

### setSelectionEnabled

```kotlin
abstract fun setSelectionEnabled(block: DesignBlock, enabled: Boolean)
```

```kotlin
abstract fun setSelectionEnabled(blocks: List<DesignBlock>, enabled: Boolean)
```

Enable or disable selection for a block.

### setSettingBoolean

```kotlin
abstract fun setSettingBoolean(keypath: String, value: Boolean)
```

Set a boolean setting.

### setSettingColor

```kotlin
abstract fun setSettingColor(keypath: String, value: RGBAColor)
```

Set a color setting.

### setSettingDouble

```kotlin
abstract fun setSettingDouble(keypath: String, value: Double)
```

Set a double setting.

### setSettingEnum

```kotlin
abstract fun setSettingEnum(keypath: String, value: String)
```

Set an enum setting.

### setSettingFloat

```kotlin
abstract fun setSettingFloat(keypath: String, value: Float)
```

Set a float setting.

### setSettingInt

```kotlin
abstract fun setSettingInt(keypath: String, value: Int)
```

Set an integer setting.

### setSettingString

```kotlin
abstract fun setSettingString(keypath: String, value: String)
```

Set a string setting.

### setSizeConstraint

```kotlin
abstract fun setSizeConstraint(block: DesignBlock, constraint: SizeConstraint)
```

```kotlin
abstract fun setSizeConstraint(blocks: List<DesignBlock>, constraint: SizeConstraint)
```

Set the smallest and the largest frame size that user interactions can give a block, in design units. Resizing, scaling, pinching and the crop handles stop at it. The edge opposite the dragged handle stays in place, and a proportional resize stops both axes. Programmatic API calls are not affected. A block that is outside its range can move toward it, but not further out. A group, a track or a multi-selection scales by one factor, so the range of each scaled block holds it. The ranges of the children of a group do not. The constraint is saved with the scene. Use removeSizeConstraint to clear it.

### setSoftProofColorSpace

```kotlin
abstract fun setSoftProofColorSpace(colorSpace: ProfileColorSpace)
```

Set the color space that soft proofing simulates. The proof uses the Output profile of that space, then its Default profile, then the fallback profile. The fallback of ProfileColorSpace.GRAY is a built-in gamma 2.2 gray profile, which no export uses. Creating or loading a scene, or applying a template, sets the color space to ProfileColorSpace.CMYK. A setActiveHistory call that switches to another scene does the same by the next update. A change emits on onStateChanged.

### setSoftProofEnabled

```kotlin
abstract fun setSoftProofEnabled(enabled: Boolean)
```

Turn soft proofing of the live canvas on or off. With proofing on, the artwork inside the visible page trims shows the colors of the output profile of getSoftProofColorSpace. Exports, thumbnails, bleed and editor decorations stay unproofed. The state is not saved with the scene, and undo does not change it. Creating or loading a scene, or applying a template, turns proofing off and sets the color space to ProfileColorSpace.CMYK. A setActiveHistory call that switches to another scene does the same by the next update. A change emits on onStateChanged.

### setSpotColor

```kotlin
abstract fun setSpotColor(name: String, color: RGBAColor)
```

```kotlin
abstract fun setSpotColor(name: String, color: CMYKColor)
```

Sets the RGB representation of a spot color. Use this function to both create a new spot color or update an existing spot color. Note: The alpha value is ignored.

### setTypefaceResolver

```kotlin
abstract fun setTypefaceResolver(resolver: (suspend (FontRequest) -> FontResolverResult?)?)
```

Sets the resolver for opt-in runtime font requests. Pass null to restore asset-source resolution. Returning null or throwing makes the engine use the default font, and the request reports substituted. The engine retains the original request through scene load/save and waits for resolution in resource readiness. Without a resolver, the engine searches registered local asset sources. Identical requests share pending lookups. Each source is limited to 100 pages. Set assetSourceId to query an external source explicitly. Call setTypefaceResolver again to retry unresolved requests after registering a source.

### setUpscaleConstraint

```kotlin
abstract fun setUpscaleConstraint(rule: UpscaleConstraintRule)
```

```kotlin
abstract fun setUpscaleConstraint(rules: List<UpscaleConstraintRule>)
```

Set a rule that limits how far user interactions can enlarge a raster image fill beyond its source resolution. Resizing, scaling, pinching and the crop handles stop at the limit. Programmatic API calls are not affected. UpscaleConstraintRule.maxUpscale is the largest ratio of the output pixels that the image covers to the pixels of its largest source. Output pixels count at the scene DPI in a millimeter or inch scene, and one per design unit in a pixel scene. 1f stops an image at its source resolution. The frame size and the zoom of the image inside its crop both count. An image above its constraint can shrink, but not grow. SVG images and other fill types have no limit.

### setUriResolverAsync

```kotlin
abstract fun setUriResolverAsync(resolver: suspend (Uri) -> Uri?)
```

Sets a custom async Uri resolver. This method can be called more than once. Subsequent calls will overwrite previous calls. To remove a previously set resolver, pass the value null. The resolver is invoked on the Engine thread. Avoid blocking; for I/O, switch contexts (e.g. withContext(Dispatchers.IO)).

### setUriResolver

```kotlin
abstract fun setUriResolver(resolver: (Uri) -> Uri?)
```

Sets a custom Uri resolver. This method can be called more than once. Subsequent calls will overwrite previous calls. To remove a previously set resolver, pass the value null. Note: The given function must return an absolute path with a scheme.

### setVectorEditAddMode

```kotlin
abstract fun setVectorEditAddMode(active: Boolean)
```

Enable or disable add mode for vector editing. When add mode is active, clicking on a path segment inserts a new anchor point at the click position. Mutually exclusive with bend, delete and draw modes.

### setVectorEditBendMode

```kotlin
abstract fun setVectorEditBendMode(active: Boolean)
```

Enable or disable bend mode for vector editing. When bend mode is active, clicking an anchor node automatically toggles it between smooth (bezier handles) and corner (no handles).

### setVectorEditDeleteMode

```kotlin
abstract fun setVectorEditDeleteMode(active: Boolean)
```

Enable or disable delete mode for vector editing. When delete mode is active, clicking an anchor node instantly deletes it from the path. Mutually exclusive with bend, add and draw modes.

### setVectorEditDrawMode

```kotlin
abstract fun setVectorEditDrawMode(active: Boolean)
```

Enable or disable draw (pen tool) mode for vector editing. When draw mode is active, a click on the canvas places a corner anchor, and a click-drag pulls out symmetric bezier handles. A click on the other end of the drawn path closes it, also where an anchor of another path is on the same spot. A click on an end of an open path continues that path, or joins it to the drawn path. Unlike the other vector edit sub-modes, draw mode can be on without an edited element. With an empty selection in vector edit mode, the first click creates a new vector path block. A global editor/add scope of Deny refuses that block. A text baseline can grow at either end, but it never gets another path. Draw mode…

### startAudioOutputDevice

```kotlin
abstract fun startAudioOutputDevice()
```

Start the audio output device. Usually not needed as the device will automatically start when a block is set to playing. Useful to call when the app is resumed and you want to ensure audio playback is resumed as well. Can also be used to manually start the audio output device, e.g., before a recording.

### supportsP3

```kotlin
abstract fun supportsP3(): Boolean
```

Returns whether the engine supports displaying and working in the P3 color space on the current device. If supported, the engine can be switched to a P3 color space using the "features/p3WorkingColorSpace" setting.

### tapAtScreenPoint

```kotlin
abstract fun tapAtScreenPoint(x: Float, y: Float): List<DesignBlock>
```

Tap or click at a screen point, as a press and a release of the current pointer type there would. The selection rules apply as for a pointer: scopes, pages, groups, and entering a group on the second tap. A tap on the empty canvas deselects. Taps count for BlockApi.onClickedWithCount, and a second tap enters the Text or Crop edit mode or places the text cursor, as a double tap does. Two taps count as a double tap when they are less than 500 ms apart on the system clock. Points are in the screen space of BlockApi.findBlocksAtScreenPoint.

### toggleSelectedVectorNodeSmooth

```kotlin
abstract fun toggleSelectedVectorNodeSmooth()
```

Toggle the currently selected vector node between smooth (bezier handles) and corner (no handles).

### undo

```kotlin
abstract fun undo()
```

Undo one step in the history if an undo step is available. Scene edits made since the last undo step are discarded. Call addUndoStep first, so that redo can restore them. In the Text edit mode, undo steps through the text edits of the session. At the session start, it ends the Text edit mode.

### unregisterImageCodec

```kotlin
abstract fun unregisterImageCodec(handle: ImageCodecHandle)
```

Unregisters an image codec. Images it decoded stay loaded.

### unregisterImageEncoder

```kotlin
abstract fun unregisterImageEncoder(handle: ImageEncoderHandle)
```

Unregisters an image encoder. An export that it runs already still completes.

### updateGestureInteraction

```kotlin
abstract fun updateGestureInteraction(x: Float, y: Float, scale: Float, rotation: Float)
```

Update the running InteractionKind.GESTURE interaction with the state of two fingers. The first call starts the two-finger part and cancels the one-finger press, as a second finger does. A later updateInteraction ends the two-finger part, as lifting one finger does. The remaining finger then moves nothing until the next press. The update runs no engine update: the next engine update applies it, as it does for a pointer event.

### updateInteraction

```kotlin
abstract fun updateInteraction(x: Float, y: Float, modifiers: InteractionModifiers = InteractionModifiers())
```

Move the pointer of the running interaction, as a pointer drag would, and apply the edit. A selection change, a deleted block or an edit mode change cancels the interaction.
