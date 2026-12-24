# EditorAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/EditorAPI`

```swift
final class EditorAPI
```

## Members

### addUndoStep(_:)

```swift
func addUndoStep(_ options: UndoStepOptions) throws
```

Adds a new undo step to the stack. `options`

### addUndoStep()

```swift
func addUndoStep() throws
```

Adds an undo step with no name. Undo and redo of it leave the camera where it is.

### addVectorNode()

```swift
func addVectorNode() throws
```

Add a new vertex by splitting the segment after the currently selected vector node.

### beginInteraction(_:handle:at:)

```swift
func beginInteraction(_ kind: InteractionKind, handle: CGPoint = .zero, at point: CGPoint) throws
```

Start an interaction on the selected blocks, as a press on one of their handles would. Snapping, constraints, reparenting and the undo history behave as for a pointer drag. Points are in the screen space of [`findBlocksAtScreenPoint(_:)`](../blockapi/findblocksatscreenpoint(_:).md). Commits pending edits as an undo step first, so that [`cancelInteraction()`](cancelinteraction().md) reverts only this interaction. `kind`

### beginUndoTransaction()

```swift
func beginUndoTransaction() throws
```

Opens an undo transaction, so the edits of many calls and engine updates become one undo step. Undo steps that `addUndoStep` or an engine action requests wait until the outermost transaction ends. Transactions nest: only the outermost `endUndoTransaction` commits the step. `undo`, `redo` and `removeUndoStep` throw while a transaction is open, and `setActiveHistory(_:)` has no effect. `canUndo` and `canRedo` return false while a transaction is open. Close each transaction in a `defer` block, or the history takes no further steps.

### cancelBrushSession()

```swift
func cancelBrushSession() throws
```

Reverts every change since the Brush edit mode was entered, in one step, and drops the redo steps. Strokes, brush targets, property edits and undos of the session are all taken back, and a drag in progress is dropped. The mode stays on. Leaving the mode with [`setEditMode(_:)`](./seteditmode(_:).md) keeps the changes instead.

### cancelInteraction()

```swift
func cancelInteraction() throws
```

End the running interaction and revert its edit, with no undo step.

### canRedo()

```swift
func canRedo() throws -> Bool
```

If a redo step is available. `true` if a redo step is available.

### canUndo()

```swift
func canUndo() throws -> Bool
```

If an undo step is available. `true` if an undo step is available.

### checkFileSupport(url:isolation:)

```swift
func checkFileSupport(url: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> FileSupport
```

Inspects a resource header/container and reports image, audio, and video support separately. Downloads the resource if needed. This does not guarantee a complete decode or profile support. Container results cover retained tracks; the demuxer can drop unsupported source tracks. This call starts no codec probes. Unmeasured families remain unchecked. `url`

### checkP3Support()

```swift
func checkP3Support() throws
```

If the engine does not support working in the P3 color space, this function throws an error.

### commitInteraction()

```swift
func commitInteraction() throws
```

End the running interaction, as a pointer release would, and add its edit as one undo step.

### convertColorToColorSpace(color:colorSpace:)

```swift
func convertColorToColorSpace(color: Color, colorSpace: ColorSpace) throws -> Color
```

Converts a color to the given color space. In Managed scenes, converting sRGB colors or RGB-only spot approximations to CMYK uses the document or fallback CMYK profile. While the required profile loads from a URI, this conversion throws `COLOR.PROFILE_NOT_LOADED`. Await [`loadColorProfiles(isolation:)`](./loadcolorprofiles(isolation:).md) first. RGB-to-CMYK conversion uses a simple formula if the profile only converts CMYK to RGB or cannot load. A Gray color converts its tinted gray through the Default Gray profile in Managed scenes. Without that profile, the gray has the sRGB curve. A conversion to Gray drops the alpha and sets the tint to 1. Pure black sRGB keeps its alpha as the tint ins…

### createBuffer()

```swift
func createBuffer() -> URL
```

Create a resizable buffer that can hold arbitrary data. A URL to identify the buffer.

### createHistory()

```swift
func createHistory() -> History
```

Create a history which consists of an undo/redo stack for editing operations. There can be multiple. But only one can be active at a time. The handle to the created history.

### defaultURIResolver(relativePath:)

```swift
func defaultURIResolver(relativePath: String) -> String
```

This is the default implementation for the URI resolver. It resolves the given path relative to the `basePath` setting. `relativePath`

### deleteSelectedVectorControlPoints()

```swift
func deleteSelectedVectorControlPoints() throws
```

Delete (reset) the currently selected vector control point handles. Removes the bezier handle from the node, converting that side to a straight line. If the node has two handles, only the selected one is removed.

### deleteSelectedVectorSegment()

```swift
func deleteSelectedVectorSegment() throws
```

Delete the currently selected path segment, as one undo step. Nothing is selected afterwards. A closed contour opens at the segment, and no point is removed. An open contour splits into two contours of the same block. At the end of an open contour, the end point that is left alone is removed too. A contour with fewer than two points left is removed. In the same undo step, the call removes the animation track `shape/vector_path/path` of the path, because it cannot keep the deleted segment. The other animation tracks of the block stay.

### deleteVectorNode()

```swift
func deleteVectorNode() throws
```

Delete the currently selected vector node from the path. A path that the delete leaves with fewer than two nodes goes. The last path of the edited shape keeps its two nodes. A text baseline has one path, so it keeps its two nodes too.

### destroyBuffer(url:)

```swift
func destroyBuffer(url: URL) throws
```

Destroy a buffer and free its resources. `url`

### destroyHistory(_:)

```swift
func destroyHistory(_ history: History)
```

Destroy the given history, returns an error if the handle doesn’t refer to a history. `history`

### endUndoTransaction()

```swift
func endUndoTransaction() throws
```

Closes the innermost undo transaction. Closing the outermost one commits the requested undo step at once, so edits after this call start a new step. Throws without an open transaction.

### findAllMediaURIs()

```swift
func findAllMediaURIs() throws -> [URL]
```

Returns all media URIs referenced by blocks in the scene. An array of deduplicated media URIs.

### findAllResourceURIs()

```swift
func findAllResourceURIs() throws -> [URL]
```

Returns the URIs of all resources that the scene references, fonts included. An array of the deduplicated URIs, sorted.

### findAllScopes()

```swift
func findAllScopes() -> [String]
```

Gets all available global scopes that can be set. A list of all available global scopes.

### findAllSettings()

```swift
func findAllSettings() -> [String]
```

Get a list of all available settings. A list of all available settings.

### findAllSpotColors()

```swift
func findAllSpotColors() -> [String]
```

Queries the names of currently set spot colors previously set with `setSpotColor`. The names of set spot colors.

### findAllTransientResources()

```swift
func findAllTransientResources() throws -> [(url: URL, size: UInt)]
```

Returns the URLs and sizes of all resources whose data would be lost if the scene was exported. A list containing the URLs and sizes of transient resources.

### findInteractionAtScreenPoint(_:)

```swift
func findInteractionAtScreenPoint(_ point: CGPoint) throws -> InteractionTarget
```

Find what a press at a screen point starts, as a pointer press of the current pointer type there would. A handle of the selection comes first, then the selected block ([`InteractionKind.move`](../interactionkind/move.md), or [`InteractionKind.textSelect`](../interactionkind/textselect.md) in the text edit mode), then [`InteractionKind.selectRect`](../interactionkind/selectrect.md) on the empty canvas for the [`PointerType.mouse`](../pointertype/mouse.md) pointer type. Every other press is a [`InteractionKind.gesture`](../interactionkind/gesture.md). `point`

### finishVectorDrawPath()

```swift
func finishVectorDrawPath() throws
```

Finish the in-progress draw path, keeping it open. A path of two or more anchors stays, and only the drawing ends. Ending a drawing drops a path of one anchor. A block that the pen created is destroyed when it is left without a path. Another block is destroyed too, unless the `lifecycle/destroy` scope keeps it.

### getAbsoluteURI(relativePath:isolation:)

```swift
func getAbsoluteURI(relativePath: String, isolation _: isolated (any Actor)? = #isolation) async throws -> String
```

Resolves the given path. If a custom resolver has been set with `setURIResolver`, it invokes it with the given path. Else, it resolves it as relative to the `basePath` setting. `relativePath`

### getActiveHistory()

```swift
func getActiveHistory() -> History
```

Get the handle to the currently active history. If there’s none it will be created. The handle to the active history.

### getAvailableMemory()

```swift
func getAvailableMemory() throws -> Int64
```

Get the currently available memory in bytes The available memory in bytes.

### getBufferData(url:offset:length:)

```swift
func getBufferData(url: URL, offset: UInt, length: UInt) throws -> Data
```

Get the data of a buffer. `url`

### getBufferLength(url:)

```swift
func getBufferLength(url: URL) throws -> NSNumber
```

Get the length of a buffer. `url`

### getCapabilityState(_:)

```swift
func getCapabilityState(_ capability: String) throws -> String
```

Get where a capability of the platform stands: `"unchecked"` until something asks for it to be measured, `"pending"` while it is measured, then `"supported"` or `"unsupported"`. The engine knows its codecs, such as `"h264Encode"` or `"vp9Encode"`, when it starts. `capability`

### getCursorRotation()

```swift
func getCursorRotation() -> Float
```

Get the rotation with which to render the mouse cursor. The angle in radians.

### getCursorType()

```swift
func getCursorType() -> CursorType
```

Get the type of cursor that should be displayed by the application. The cursor type.

### getEditHandleTarget()

```swift
func getEditHandleTarget() -> DesignBlockID?
```

Get the gradient fill or blur that the [`EditMode.handles`](../editmode/handles.md) edit mode edits. The fill, stroke fill or blur, or `nil` outside the mode.

### getEditMode()

```swift
func getEditMode() -> EditMode
```

Get the current edit mode of the editor. An edit mode defines what type of content can currently be edited by the user. The current edit mode.

### getFileFormats()

```swift
func getFileFormats() -> [FileSupport]
```

Returns the engine media catalog for this runtime. Support describes known decoder families, not a complete decode or external design importer. Results reflect current feature settings and codec measurements. This call starts no probes. Unmeasured codec families remain unchecked.

### getFontInfo(fontFileURI:isolation:)

```swift
func getFontInfo(fontFileURI: String, isolation _: isolated (any Actor)? = #isolation) async throws -> FontInfo
```

Get the names, weight, style, variation axes and OpenType features of a font file. The call loads the font when it is not loaded yet. The result describes the default instance of a variable font, and the call ignores a fragment that names axis values, such as `#wght=700`. Use the result to register an uploaded font on a typeface asset source. `fontFileURI`

### getFontMetrics(fontFileURI:isolation:)

```swift
func getFontMetrics(fontFileURI: String, isolation _: isolated (any Actor)? = #isolation) async throws -> FontMetrics
```

Get font metrics for a given font file URI. If the font is not yet loaded, it will be fetched asynchronously. `fontFileURI`

### getGlobalScope(key:)

```swift
func getGlobalScope(key: String) throws -> GlobalScope
```

Query the state of a global scope. `key`

### getHyphenationLanguages()

```swift
func getHyphenationLanguages() -> [String]
```

Queries the languages that text hyphenation has a dictionary for. A text block whose `text/hyphens` is `Auto` hyphenates by the dictionary of its `text/languageTag`. The BCP 47 language tags, lowercase and sorted, such as `de` and `en-us`.

### getLicenseInfo()

```swift
func getLicenseInfo() -> LicenseInfo
```

Describes the license that the engine runs with: its state, kind, expiry, platforms and features. The license description. While the engine waits for the license server, the state is [`LicenseState.pending`](../licensestate/pending.md).

### getMaxExportSize()

```swift
func getMaxExportSize() throws -> Int
```

Get the export size limit in pixels on the current device. It bounds each image, gradient and effect that a PDF export draws as pixels at the scene DPI, not the page. Both sides must be below or equal to it. An export might still fail for other reasons, such as memory. The limit is at most 23170 px, the side of the largest square export whose pixels fit in 2 GiB. A PNG, JPEG, WebP, TGA or raw export, with or without a color mask, renders in strips, so this limit does not bound it. Only the side limit of its format does: JPEG 65500, WebP 16383 and TGA 65535 px. A buffered export must also give a file under 4 GiB. A PNG, JPEG or WebP export with `outputProfileMode` or `embedProfiles` renders…

### getMimeType(uri:isolation:)

> **Deprecated:** Use 'getMIMEType(url:)' instead. Renamed to `getMIMEType(url:)`.

```swift
func getMimeType(uri: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> String
```

Returns the mimetype of the resources at the given URL. `uri`

### getMIMEType(url:isolation:)

```swift
func getMIMEType(url: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> String
```

Returns the mimetype of the resources at the given URL. `url`

### getMoveHandleVisibility()

```swift
func getMoveHandleVisibility() throws -> HandleVisibility
```

Get when the standalone move handle is shown for the selected block.

### getMovementConstraint(_:)

```swift
func getMovementConstraint(_ id: DesignBlockID) throws -> ResolvedMovementConstraint?
```

Get the effective movement constraint for a block, picking the most specific matching rule: block > page slice > parent page > blockType > scene-wide. `id`

### getPointerType()

```swift
func getPointerType() throws -> PointerType
```

Query the pointer type that the semantic input calls act as. The pointer type.

### getResizeHandlesVisibility()

```swift
func getResizeHandlesVisibility() throws -> HandleVisibility
```

Get when the edge (resize) handles are shown for the selected block.

### getResourceData(url:chunkSize:onData:)

```swift
func getResourceData(url: URL, chunkSize: UInt, onData: (Blob) -> Bool) throws
```

Provides the data of a resource at the given URL. `url`

### getRole()

```swift
func getRole() throws -> String
```

Get the current role of the user. The current role of the user.

### getRotateHandlesVisibility()

```swift
func getRotateHandlesVisibility() throws -> HandleVisibility
```

Get when the rotation handle is shown for the selected block.

### getSafeAreaInsets()

```swift
func getSafeAreaInsets() -> SafeAreaInsets
```

Get the global safe area insets. The current safe area insets in points.

### getScaleHandlesVisibility()

```swift
func getScaleHandlesVisibility() throws -> HandleVisibility
```

Get when the corner (scale) handles are shown for the selected block.

### getSelectedGradientStop()

```swift
func getSelectedGradientStop() -> Int
```

Get the selected color stop of the edit handle target. The index of the stop, or `-1` outside the “Handles” edit mode. In the mode one stop is always selected.

### getSelectedVectorNodeMirrorMode()

```swift
func getSelectedVectorNodeMirrorMode() throws -> Int
```

Get the bezier handle mirror mode of the currently selected vector node. The mirror mode as an integer (`0` = None, `1` = AngleAndLength, `2` = AngleOnly).

### getSettingBool(_:)

```swift
func getSettingBool(_ keypath: String) throws -> Bool
```

Get a boolean setting. `keypath`

### getSettingColor(_:)

```swift
func getSettingColor(_ keypath: String) throws -> Color
```

Get a color setting. `keypath`

### getSettingDouble(_:)

```swift
func getSettingDouble(_ keypath: String) throws -> Double
```

Get a double setting. `keypath`

### getSettingEnum(_:)

```swift
func getSettingEnum(_ keypath: String) throws -> String
```

Get an enum setting. `keypath`

### getSettingEnumOptions(_:)

```swift
func getSettingEnumOptions(_ keypath: String) throws -> [String]
```

Get the available options for an enum setting. `keypath`

### getSettingFloat(_:)

```swift
func getSettingFloat(_ keypath: String) throws -> Float
```

Get a float setting. `keypath`

### getSettingInt(_:)

```swift
func getSettingInt(_ keypath: String) throws -> Int
```

Get an integer setting. `keypath`

### getSettingString(_:)

```swift
func getSettingString(_ keypath: String) throws -> String
```

Get a string setting. `keypath`

### getSettingType(_:)

```swift
func getSettingType(_ keypath: String) throws -> PropertyType
```

Get the type of a setting. `keypath`

### getSizeConstraint(_:)

```swift
func getSizeConstraint(_ id: DesignBlockID) throws -> SizeConstraint?
```

Get the size constraint of a block. `id`

### getSoftProofColorSpace()

```swift
func getSoftProofColorSpace() -> ProfileColorSpace
```

Get the color space that soft proofing simulates. [`ProfileColorSpace.rgb`](../profilecolorspace/rgb.md), [`ProfileColorSpace.cmyk`](../profilecolorspace/cmyk.md) or [`ProfileColorSpace.gray`](../profilecolorspace/gray.md).

### getSpotColor(name:)-7h32o

```swift
func getSpotColor(name: String) -> CMYK
```

Queries the CMYK representation set for a spot color. If the value of the queried spot color has not been set yet, returns the default CMYK representation (of magenta). `name`

### getSpotColor(name:)-8043o

```swift
func getSpotColor(name: String) -> RGBA
```

Queries the RGB representation set for a spot color. If the value of the queried spot color has not been set yet, returns the default RGB representation (of magenta). The alpha value is always 1.0. `name`

### getSpotColorForCutoutType(cutoutType:)

```swift
func getSpotColorForCutoutType(cutoutType: CutoutType) throws -> String
```

Get the name of the spot color assigned to a cutout type. `cutoutType`

### getTextCursorPositionInScreenSpaceX()

```swift
func getTextCursorPositionInScreenSpaceX() -> Float
```

Get the current text cursor’s x position in screen space. The text cursor’s x position in screen space.

### getTextCursorPositionInScreenSpaceY()

```swift
func getTextCursorPositionInScreenSpaceY() -> Float
```

Get the current text cursor’s y position in screen space. The text cursor’s y position in screen space.

### getUpscaleConstraint(_:)

```swift
func getUpscaleConstraint(_ id: DesignBlockID) throws -> ResolvedUpscaleConstraint?
```

Get the upscale constraint that holds for a block: its own rule, else the scene-wide default. `id`

### getUsedMemory()

```swift
func getUsedMemory() throws -> Int64
```

Get the current memory usage of the editor in bytes The current memory usage in bytes.

### getVectorEditAddMode()

```swift
func getVectorEditAddMode() -> Bool
```

Check whether vector edit add mode is currently active. `true` if add mode is active.

### getVectorEditBendMode()

```swift
func getVectorEditBendMode() -> Bool
```

Check whether vector edit bend mode is currently active. `true` if bend mode is active.

### getVectorEditDeleteMode()

```swift
func getVectorEditDeleteMode() -> Bool
```

Check whether vector edit delete mode is currently active. `true` if delete mode is active.

### getVectorEditDrawMode()

```swift
func getVectorEditDrawMode() -> Bool
```

Check whether vector edit draw mode is currently active. `true` if draw mode is active.

### hasSelectedVectorControlPoint()

```swift
func hasSelectedVectorControlPoint() -> Bool
```

Check whether a vector control point handle is currently selected in vector edit mode. `true` if a vector control point handle is selected.

### hasSelectedVectorNode()

```swift
func hasSelectedVectorNode() -> Bool
```

Check whether a vector anchor node is currently selected in vector edit mode. `true` if a vector anchor node is selected.

### hasSelectedVectorSegment()

```swift
func hasSelectedVectorSegment() -> Bool
```

Check whether a path segment is currently selected in vector edit mode. A click on a segment selects it. Also true on a text baseline, whose segments [`deleteSelectedVectorSegment()`](deleteselectedvectorsegment().md) refuses. `true` if a path segment is selected.

### hasVectorDrawPathInProgress()

```swift
func hasVectorDrawPathInProgress() -> Bool
```

Check whether a vector path is currently being drawn in draw mode. `true` if an in-progress draw path exists.

### inspectLicense(_:)

```swift
func inspectLicense(_ license: String) -> LicenseInfo
```

Reads and checks a license file for this engine, without unlocking the engine. `license`

### isHighlightingEnabled(_:)

```swift
func isHighlightingEnabled(_ id: DesignBlockID) throws -> Bool
```

Checks wether the block has selection and hover highlighting enabled or disabled. `id`

### isInteractionActive()

```swift
func isInteractionActive() throws -> Bool
```

Query whether an interaction started by [`beginInteraction(_:handle:at:)`](./begininteraction(_:handle:at:).md) runs. True if an interaction runs.

### isSelectionEnabled(_:)

```swift
func isSelectionEnabled(_ id: DesignBlockID) throws -> Bool
```

Checks whether the block can currently be selected. `id`

### isSoftProofEnabled()

```swift
func isSoftProofEnabled() -> Bool
```

Check whether soft proofing of the live canvas is on. `true` when the live canvas is proofed.

### loadCMYKProfile(isolation:)

> **Deprecated:** Use 'loadColorProfiles()' instead. Renamed to `loadColorProfiles()`.

```swift
func loadCMYKProfile(isolation _: isolated (any Actor)? = #isolation) async throws
```

Loads the CMYK profile used for managed color conversion and preview. The profile is a resource, and a resource takes several update cycles to arrive, so a conversion that needs it can fail right after the engine starts. Await this once and every later [`convertColorToColorSpace(color:colorSpace:)`](./convertcolortocolorspace(color:colorspace:).md) answers without handling `COLOR.PROFILE_NOT_LOADED`.

### loadColorProfiles(isolation:)

```swift
func loadColorProfiles(isolation _: isolated (any Actor)? = #isolation) async throws
```

Loads the color profiles used for managed color conversion and preview. Waits for every profile the document names, and for the effective Default/CMYK profile, including the configured or bundled fallback. Only the Default/CMYK result decides the outcome: a profile of another slot that fails to load is logged and does not fail the call. Configuration changes during loading are resolved before completion. Call again after later changes. Returns immediately when every profile the document names is already loaded. Task cancellation ends this wait; the profile keeps loading for color conversion.

### onHistoryChanged

```swift
var onHistoryChanged: AsyncStream<HistoryEvent> { get }
```

Subscribe to what changes in the undo/redo history. The stream emits once for each event, in the order the events happened, at the end of the engine update. An undo and a redo in one update give two values. See `HistoryEventType` for the types. Read `canUndo()` and `canRedo()` for the state of the history. More types can come, so switch over `type` with `@unknown default`.

### onHistoryChangedPublisher

```swift
var onHistoryChangedPublisher: AnyPublisher<HistoryEvent, Never> { get }
```

Subscribe to what changes in the undo/redo history. The publisher emits once for each event, in the order the events happened, at the end of the engine update. An undo and a redo in one update give two values. See `HistoryEventType` for the types. Read `canUndo()` and `canRedo()` for the state of the history. More types can come, so switch over `type` with `@unknown default`.

### onHistoryUpdatedWithKind

> **Deprecated:** Use 'onHistoryChanged' instead.

```swift
var onHistoryUpdatedWithKind: AsyncStream<HistoryUpdate> { get }
```

Subscribe to changes to the undo/redo history. Each emitted [`HistoryUpdate`](../historyupdate.md) describes the kind of update so consumers can distinguish a change to the active history’s snapshots (e.g. an edit, undo, or redo) from a pure activation via [`setActiveHistory(_:)`](./setactivehistory(_:).md).

### onHistoryUpdatedWithKindPublisher

> **Deprecated:** Use 'onHistoryChangedPublisher' instead.

```swift
var onHistoryUpdatedWithKindPublisher: AnyPublisher<HistoryUpdate, Never> { get }
```

Subscribe to changes to the undo/redo history. Each emitted [`HistoryUpdate`](../historyupdate.md) describes the kind of update so consumers can distinguish a change to the active history’s snapshots (e.g. an edit, undo, or redo) from a pure activation via [`setActiveHistory(_:)`](./setactivehistory(_:).md).

### onRoleChanged

```swift
var onRoleChanged: AsyncStream<String> { get }
```

Subscribe to changes to the editor role.

### onRoleChangedPublisher

```swift
var onRoleChangedPublisher: AnyPublisher<String, Never> { get }
```

Subscribe to changes to the editor role.

### onSettingsChanged

```swift
var onSettingsChanged: AsyncStream<Void> { get }
```

Subscribe to changes to the editor settings.

### onSettingsChangedPublisher

```swift
var onSettingsChangedPublisher: AnyPublisher<Void, Never> { get }
```

Subscribe to changes to the editor settings.

### onStateChanged

```swift
var onStateChanged: AsyncStream<Void> { get }
```

Subscribe to changes to the editor state.

### onStateChangedPublisher

```swift
var onStateChangedPublisher: AnyPublisher<Void, Never> { get }
```

Subscribe to changes to the editor state.

### redo()

```swift
func redo() throws
```

Redo one step in the history if a redo step is available. Scene edits made since the last undo step are discarded. Call addUndoStep first to keep them, which clears the redo steps. In the Text edit mode, redo reapplies only the text edits of the session that undo reverted.

### releaseMemory()

```swift
func releaseMemory()
```

Free the memory that the engine can build again without a download. The engine frees the decoded images that the canvas did not draw last, and the video thumbnails. It also frees the files that no block uses, and the unused GPU textures. The files that blocks use stay, so no file downloads again. The next frames decode the freed images again when they need them. On iOS the engine calls it on its own when the system sends a memory warning.

### relocateResource(currentURL:relocatedURL:rewriteHistory:)

```swift
func relocateResource(currentURL: URL, relocatedURL: URL, rewriteHistory: Bool = false) throws
```

Changes the URL associated with a resource. `currentURL`

### removeLastVectorDrawNode()

```swift
func removeLastVectorDrawNode() throws
```

Remove the most recently placed anchor of the in-progress draw path. Removing the only anchor of a new path ends the drawing. A path that the drawing continues keeps the anchors that it had before. Ending a drawing drops a path of one anchor. A block that the pen created is destroyed when it is left without a path. Another block is destroyed too, unless the `lifecycle/destroy` scope keeps it.

### removeMovementConstraint(_:)-5h2ya

```swift
func removeMovementConstraint(_ scope: MovementConstraintScope) throws
```

Remove the movement constraint for a specific scope. `scope`

### removeMovementConstraint(_:)-950o2

```swift
func removeMovementConstraint(_ scopes: [MovementConstraintScope]) throws
```

Remove multiple movement constraint scopes at once. `scopes`

### removeMovementConstraint()

```swift
func removeMovementConstraint() throws
```

Remove the scene-wide default movement constraint. Removing a scope falls through to the next tier on subsequent resolution.

### removeSelectedGradientStop()

```swift
func removeSelectedGradientStop() throws
```

Remove the selected color stop of the edit handle target, as one undo step.

### removeSizeConstraint(_:)-7swgf

```swift
func removeSizeConstraint(_ id: DesignBlockID) throws
```

Remove the size constraint of a block. `id`

### removeSizeConstraint(_:)-aa6l

```swift
func removeSizeConstraint(_ ids: [DesignBlockID]) throws
```

Remove the size constraint of a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### removeSpotColor(name:)

```swift
func removeSpotColor(name: String) throws
```

Removes a spot color from the list of set spot colors. `name`

### removeUndoStep()

```swift
func removeUndoStep() throws
```

Removes the last history state from the stack, if available.

### removeUpscaleConstraint(_:)-4pznu

```swift
func removeUpscaleConstraint(_ scope: UpscaleConstraintScope) throws
```

Remove the upscale constraint of a scope. A block then falls back to the scene-wide default. `scope`

### removeUpscaleConstraint(_:)-583v4

```swift
func removeUpscaleConstraint(_ scopes: [UpscaleConstraintScope]) throws
```

Remove multiple upscale constraint scopes at once. `scopes`

### removeUpscaleConstraint()

```swift
func removeUpscaleConstraint() throws
```

Remove the scene-wide default upscale constraint.

### resolveFontRequest(_:isolation:)

```swift
func resolveFontRequest(_ request: FontRequest, isolation _: isolated (any Actor)? = #isolation) async throws -> String
```

Loads the font that a text block would use for this request, without creating a block. Pass the returned URI to [`getFontMetrics(fontFileURI:isolation:)`](./getfontmetrics(fontfileuri:isolation:).md) to measure the selected face. `request`

### reverseVectorPathDirection()

```swift
func reverseVectorPathDirection() throws
```

Reverse the direction of the path in vector edit mode, as one undo step. The points of the path stay. Only the overlaps that the fill rule `NonZero` fills, the dashes, the caps of the line and the modifiers `trim` and `zigzag` change. The call reverses each contour with a selected anchor, control point or segment. Without a selection, it reverses every contour. A closed contour keeps its start point. The selection stays on the same points, and a path that is being drawn goes on at the same point. The keyframes of the animation track `shape/vector_path/path` hold the first contour. So when the call reverses that contour, it reverses the track too, in the same undo step. On a text baseline, t…

### selectAllVectorNodes()

```swift
func selectAllVectorNodes() throws
```

Select every anchor node of the path in vector edit mode, and deselect its control points. When the pen waits for its first click on a selection, the call starts the path edit, as turning bend mode on does. It edits the path of the one selected block, or the picked part of a combination. It then turns draw mode off, and the next update selects every anchor of that path. When a path is edited already, draw mode stays as it is.

### setActiveHistory(_:)

```swift
func setActiveHistory(_ history: History)
```

Mark the given history as active, returns an error if the handle doesn’t refer to a history. All other histories get cleared from the active state. Undo/redo operations only apply to the active history. A new history starts from the current scene, including edits without an undo step and the selection; returning to a history restores its last undo step. Setting a history that is not new as active, also the active one, discards edits without an undo step. Edits with an undo step stay in the history they were made in. `history`

### setBufferData(url:offset:data:)

```swift
func setBufferData(url: URL, offset: UInt, data: Data) throws
```

Set the data of a buffer. `url`

### setBufferLength(url:length:)

```swift
func setBufferLength(url: URL, length: UInt) throws
```

Set the length of a buffer. `url`

### setEditHandleTarget(_:)

```swift
func setEditHandleTarget(_ target: DesignBlockID) throws
```

Edit a gradient of the selected block with handles on the canvas, and enter the [`EditMode.handles`](../editmode/handles.md) edit mode. `target`

### setEditMode(_:)

```swift
func setEditMode(_ mode: EditMode)
```

Set the edit mode of the editor. An edit mode defines what type of content can currently be edited by the user. In [`EditMode.brush`](../editmode/brush.md), a pointer drag paints one brush stroke on the selected block, and the `brush/preset` setting picks what the stroke does. Leaving [`EditMode.brush`](../editmode/brush.md) during a drag keeps a stroke of 2 or more points and drops a shorter one. `mode`

### setGlobalScope(key:value:)

```swift
func setGlobalScope(key: String, value: GlobalScope) throws
```

Set a scope to be globally allowed, denied, or deferred to the block-level. `key`

### setHighlightingEnabled(_:enabled:)-1dd89

```swift
func setHighlightingEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable selection and hover highlighting for a block. `id`

### setHighlightingEnabled(_:enabled:)-7q2zc

```swift
func setHighlightingEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable selection and hover highlighting for a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setMoveHandleVisibility(_:)

```swift
func setMoveHandleVisibility(_ value: HandleVisibility) throws
```

Set when the standalone move handle is shown for the selected block.

### setMovementConstraint(_:)-3zshf

```swift
func setMovementConstraint(_ rules: [MovementConstraintRule]) throws
```

Set multiple movement constraint rules at once. See [`setMovementConstraint(_:)`](./setmovementconstraint(_:)-9rhj7.md) for details. `rules`

### setMovementConstraint(_:)-9rhj7

```swift
func setMovementConstraint(_ rule: MovementConstraintRule) throws
```

Set one or more rules that limit how far blocks can be positioned outside their parent page during user interactions (drag, resize, touch gestures, crop, nudge). Programmatic API calls are not affected. `rule`

### setPointerType(_:)

```swift
func setPointerType(_ type: PointerType) throws
```

Set the pointer type that the semantic input calls act as. [`PointerType.mouse`](../pointertype/mouse.md) by default. The touch type makes hit areas larger, uses the touch drag and tap thresholds, shows no hover highlight, and lets a press stop camera animations. It applies to [`findBlocksAtScreenPoint(_:)`](../blockapi/findblocksatscreenpoint(_:).md), [`findInteractionAtScreenPoint(_:)`](./findinteractionatscreenpoint(_:).md), [`tapAtScreenPoint(_:)`](./tapatscreenpoint(_:).md) and the interactions. `type`

### setResizeHandlesVisibility(_:)

```swift
func setResizeHandlesVisibility(_ value: HandleVisibility) throws
```

Set when the edge (resize) handles are shown for the selected block.

### setRole(_:)

```swift
func setRole(_ role: String) throws
```

Set the role of the user and apply role-dependent defaults for scopes and settings. `role`

### setRotateHandlesVisibility(_:)

```swift
func setRotateHandlesVisibility(_ value: HandleVisibility) throws
```

Set when the rotation handle is shown for the selected block.

### setSafeAreaInsets(left:top:right:bottom:)

```swift
func setSafeAreaInsets(left: Float? = nil, top: Float? = nil, right: Float? = nil, bottom: Float? = nil) throws
```

Set the global safe area insets that every camera operation respects: zoom, pan and clamping. `left`

### setScaleHandlesVisibility(_:)

```swift
func setScaleHandlesVisibility(_ value: HandleVisibility) throws
```

Set when the corner (scale) handles are shown for the selected block.

### setSelectedGradientStop(_:)

```swift
func setSelectedGradientStop(_ index: Int) throws
```

Select the color stop that the canvas handles and the color controls edit. `index`

### setSelectedVectorNodeMirrorMode(_:)

```swift
func setSelectedVectorNodeMirrorMode(_ mode: Int) throws
```

Set the bezier handle mirror mode for the currently selected vector node. `mode`

### setSelectionEnabled(_:enabled:)-5a4af

```swift
func setSelectionEnabled(_ id: DesignBlockID, enabled: Bool) throws
```

Enable or disable selection for a block. `id`

### setSelectionEnabled(_:enabled:)-5bxgs

```swift
func setSelectionEnabled(_ ids: [DesignBlockID], enabled: Bool) throws
```

Enable or disable selection for a block. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. `ids`

### setSettingBool(_:value:)

```swift
func setSettingBool(_ keypath: String, value: Bool) throws
```

Set a boolean setting. `keypath`

### setSettingColor(_:color:)

```swift
func setSettingColor(_ keypath: String, color: Color) throws
```

Set a color setting. `keypath`

### setSettingDouble(_:value:)

```swift
func setSettingDouble(_ keypath: String, value: Double) throws
```

Sets a double setting. The default clip duration is in seconds.

### setSettingEnum(_:value:)

```swift
func setSettingEnum(_ keypath: String, value: String) throws
```

Set an enum setting. `keypath`

### setSettingFloat(_:value:)

```swift
func setSettingFloat(_ keypath: String, value: Float) throws
```

Set a float setting. `keypath`

### setSettingInt(_:value:)

```swift
func setSettingInt(_ keypath: String, value: Int) throws
```

Set an integer setting. `keypath`

### setSettingString(_:value:)

```swift
func setSettingString(_ keypath: String, value: String) throws
```

Set a string setting. `keypath`

### setSizeConstraint(_:constraint:)-1gy7r

```swift
func setSizeConstraint(_ id: DesignBlockID, constraint: SizeConstraint) throws
```

Set the smallest and the largest frame size that user interactions can give a block, in design units. Resizing, scaling, pinching and the crop handles stop at it. The edge opposite the dragged handle stays in place, and a proportional resize stops both axes. Programmatic API calls are not affected. `id`

### setSizeConstraint(_:constraint:)-68na2

```swift
func setSizeConstraint(_ ids: [DesignBlockID], constraint: SizeConstraint) throws
```

Set the smallest and the largest frame size that user interactions can give a block, in design units. Applies to every block of a list, all or nothing. Checks every block before the first change, so a block that fails leaves every block unchanged. A block that the list repeats is changed once. An empty list changes nothing. Resizing, scaling, pinching and the crop handles stop at it. The edge opposite the dragged handle stays in place, and a proportional resize stops both axes. Programmatic API calls are not affected. `ids`

### setSoftProofColorSpace(_:)

```swift
func setSoftProofColorSpace(_ colorSpace: ProfileColorSpace) throws
```

Set the color space that soft proofing simulates. `colorSpace`

### setSoftProofEnabled(_:)

```swift
func setSoftProofEnabled(_ enabled: Bool)
```

Turn soft proofing of the live canvas on or off. `enabled`

### setSpotColor(name:c:m:y:k:)

```swift
func setSpotColor(name: String, c: Float, m: Float, y: Float, k: Float)
```

Sets the CMYK representation of a spot color. Use this function to both create a new spot color or update an existing spot color. `name`

### setSpotColor(name:r:g:b:)

```swift
func setSpotColor(name: String, r: Float, g: Float, b: Float)
```

Sets the RGB representation of a spot color. Use this function to both create a new spot color or update an existing spot color. `name`

### setSpotColorForCutoutType(cutoutType:name:)

```swift
func setSpotColorForCutoutType(cutoutType: CutoutType, name: String) throws
```

Set the spot color assign to a cutout type. If no spot color is set, type `.solid` is assigned “CutContour” and type `.dashed` is assigned “PerfCutContour”. All cutout blocks of the given type will be immediately assigned that spot color. `cutoutType`

### setTypefaceResolver(_:)

```swift
func setTypefaceResolver(_ resolver: (@Sendable (FontRequest) async throws -> FontResolverResult?)?) throws
```

Sets the resolver for opt-in runtime font requests. Pass `nil` to restore asset-source resolution. Returning `nil` or throwing makes the engine use the default font, and the request reports `substituted`. The engine retains the original request through scene load/save and waits for resolution in resource readiness. `resolver`

### setUpscaleConstraint(_:)-1d92y

```swift
func setUpscaleConstraint(_ rules: [UpscaleConstraintRule]) throws
```

Set multiple upscale constraint rules at once. See [`setUpscaleConstraint(_:)`](./setupscaleconstraint(_:)-h3g.md) for details. `rules`

### setUpscaleConstraint(_:)-h3g

```swift
func setUpscaleConstraint(_ rule: UpscaleConstraintRule) throws
```

Set a rule that limits how far user interactions can enlarge a raster image fill beyond its source resolution. Resizing, scaling, pinching and the crop handles stop at the limit. Programmatic API calls are not affected. `rule`

### setURIResolver(_:)-1k50a

```swift
func setURIResolver(_ resolver: @escaping @isolated(any) @Sendable (String) -> URL) throws
```

Sets a custom URI resolver that runs on an actor, such as a resolver marked `@MainActor`. The engine waits for each answer as for [`setURIResolverAsync(_:)`](./seturiresolverasync(_:).md), so an engine off the main thread can use a resolver that reads state of the main actor. A plain closure takes the other overload and runs synchronously on the engine’s owner. `resolver`

### setURIResolver(_:)-3aimf

```swift
func setURIResolver(_ resolver: ((String) -> URL)?) throws
```

Sets a custom URI resolver. This method can be called more than once. Subsequent calls will overwrite previous calls. To remove a previously set resolver, pass the value `nil`. Note: The given function must return an absolute path with a scheme. The input is allowed to be invalid URI, e.g., due to placeholders. `resolver`

### setURIResolverAsync(_:)

```swift
func setURIResolverAsync(_ resolver: (@Sendable (String) async throws -> URL)?) throws
```

Sets a custom async URI resolver. This method can be called more than once. Subsequent calls will overwrite previous calls. To remove a previously set resolver, pass the value `nil`. Note: The given function must return an absolute path with a scheme. The input is allowed to be invalid URI, e.g., due to placeholders. `resolver`

### setVectorEditAddMode(_:)

```swift
func setVectorEditAddMode(_ active: Bool) throws
```

Enable or disable add mode for vector editing. `active`

### setVectorEditBendMode(_:)

```swift
func setVectorEditBendMode(_ active: Bool) throws
```

Enable or disable bend mode for vector editing. `active`

### setVectorEditDeleteMode(_:)

```swift
func setVectorEditDeleteMode(_ active: Bool) throws
```

Enable or disable delete mode for vector editing. `active`

### setVectorEditDrawMode(_:)

```swift
func setVectorEditDrawMode(_ active: Bool) throws
```

Enable or disable draw (pen tool) mode for vector editing. `active`

### startAudioOutputDevice()

```swift
func startAudioOutputDevice() throws
```

Start the audio output device. Usually not needed as the device will automatically start when a block is set to playing. Can be used to manually start the audio output device, e.g., before a recording.

### supportsP3()

```swift
func supportsP3() throws -> Bool
```

Returns whether the engine supports displaying and working in the P3 color space on the current device. Otherwise, this function throws an error with a description of why the P3 color space is not supported. If supported, the engine can be switched to a P3 color space using the “features/p3WorkingColorSpace” setting.

### tapAtScreenPoint(_:)

```swift
@discardableResult func tapAtScreenPoint(_ point: CGPoint) throws -> [DesignBlockID]
```

Tap or click at a screen point, as a press and a release of the current pointer type there would. The selection rules apply as for a pointer: scopes, pages, groups, and entering a group on the second tap. A tap on the empty canvas deselects. A second tap enters the text or crop edit mode or places the text cursor, as a double tap does. `point`

### toggleSelectedVectorNodeSmooth()

```swift
func toggleSelectedVectorNodeSmooth() throws
```

Toggle the currently selected vector node between smooth (bezier handles) and corner (no handles).

### undo()

```swift
func undo() throws
```

Undo one step in the history if an undo step is available. Scene edits made since the last undo step are discarded. Call addUndoStep first, so that redo can restore them. In the Text edit mode, undo steps through the text edits of the session. At the session start, it ends the Text edit mode.

### unstable_createImageThumbnail(url:maxEdge:isolation:)

```swift
func unstable_createImageThumbnail(url: URL, maxEdge: Int, isolation _: isolated (any Actor)? = #isolation) async throws -> Data
```

Renders a PNG thumbnail of the image at a URL. A codec image is decoded at the small size, with its orientation and color management applied. `url`

### unstable_detectImageCodec(data:mimeType:fileExtension:)

```swift
func unstable_detectImageCodec(data: Data, mimeType: String? = nil, fileExtension: String? = nil) throws -> ImageCodecDetection?
```

Detects which decoder the engine would use for bytes, with the same routing as decoding. Calls no codec. `data`

### unstable_detectImageCodec(url:isolation:)

```swift
func unstable_detectImageCodec(url: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> ImageCodecDetection?
```

Detects which decoder the engine uses for the image at a URL, with the same routing as decoding: magic bytes, the declared MIME type, then the extension. Calls no codec. `url`

### unstable_getImageInfo(url:isolation:)

```swift
func unstable_getImageInfo(url: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> ImageSourceInfo
```

Reads the size, orientation and page count of the image at a URL without decoding its pixels. Works for the built-in formats and for registered image codecs. `url`

### unstable_getRegisteredImageCodecs()

```swift
func unstable_getRegisteredImageCodecs() throws -> [ImageCodecDescriptor]
```

Lists the descriptors of all registered image codecs. The descriptors, in registration order.

### unstable_getRegisteredImageEncoders()

```swift
func unstable_getRegisteredImageEncoders() throws -> [ImageEncoderDescriptor]
```

Lists the descriptors of all registered image encoders, including the default traits’. The descriptors, in registration order.

### unstable_isInteractionHappening()

```swift
func unstable_isInteractionHappening() throws -> Bool
```

If an user interaction is happening, e.g., a resize edit with a drag handle or a touch gesture. true if an interaction is happening.

### unstable_registerImageCodec(_:codec:)

```swift
func unstable_registerImageCodec(_ descriptor: ImageCodecDescriptor, codec: any ImageCodec) throws -> ImageCodecHandle
```

Registers an image codec, so the engine can load an image format it does not decode itself. `descriptor`

### unstable_registerImageEncoder(_:encoder:)

```swift
func unstable_registerImageEncoder(_ descriptor: ImageEncoderDescriptor, encoder: any ImageEncoder) throws -> ImageEncoderHandle
```

Registers an image encoder, so `block.export(_:mimeType:)` with a MIME type string can write a format the engine does not encode itself. `descriptor`

### unstable_registerNativeImageCodec(_:)

```swift
func unstable_registerNativeImageCodec(_ vtable: UnsafeRawPointer) throws -> ImageCodecHandle
```

Registers a native image codec through its C ABI vtable. `vtable`

### unstable_registerNativeImageEncoder(_:)

```swift
func unstable_registerNativeImageEncoder(_ vtable: UnsafeRawPointer) throws -> ImageEncoderHandle
```

Registers a native image encoder through its C ABI vtable. `vtable`

### unstable_unregisterImageCodec(_:)

```swift
func unstable_unregisterImageCodec(_ handle: ImageCodecHandle) throws
```

Unregisters an image codec. Images it decoded stay loaded. `handle`

### unstable_unregisterImageEncoder(_:)

```swift
func unstable_unregisterImageEncoder(_ handle: ImageEncoderHandle) throws
```

Unregisters an image encoder. An export that it runs already still completes. `handle`

### updateGestureInteraction(at:scale:rotation:)

```swift
func updateGestureInteraction(at point: CGPoint, scale: Float, rotation: Float) throws
```

Update the running [`InteractionKind.gesture`](../interactionkind/gesture.md) interaction with the state of two fingers. The first call starts the two-finger part and cancels the one-finger press, as a second finger does. A later [`updateInteraction(to:modifiers:)`](./updateinteraction(to:modifiers:).md) ends the two-finger part, as lifting one finger does. The remaining finger then moves nothing until the next press. `point`

### updateInteraction(to:modifiers:)

```swift
func updateInteraction(to point: CGPoint, modifiers: InteractionModifiers = .init()) throws
```

Move the pointer of the running interaction, as a pointer drag would, and apply the edit. A selection change, a deleted block or an edit mode change cancels the interaction. `point`
