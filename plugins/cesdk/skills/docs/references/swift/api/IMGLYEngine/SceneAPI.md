# SceneAPI

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/SceneAPI`

```swift
final class SceneAPI
```

## Members

### addMarker(name:time:duration:)

```swift
func addMarker(name: String, time: Double, duration: Double = 0) throws
```

Add a marker to the end of the current scene’s marker list. Markers name points or spans on the scene timeline. Several markers may share a name. `name`

### applyPageTemplate(to:from:isolation:)-eaxs

```swift
func applyPageTemplate(to page: DesignBlockID, from url: URL, isolation _: isolated (any Actor)? = #isolation) async throws
```

Replaces the content of a page with the page of the page template at `url`, as `applyPageTemplate(to:from:)` with a string does. `page`

### applyPageTemplate(to:from:isolation:)-ezi2

```swift
func applyPageTemplate(to page: DesignBlockID, from string: String, isolation _: isolated (any Actor)? = #isolation) async throws
```

Replaces the content of a page with the page of a page template. The page keeps its id, its parent, its position among its siblings and its size. It also keeps its name, its stroke, margins, bleed, title, duration and other properties. Its children are destroyed. The children of the template replace them, adjusted to the size of the page. Its fill becomes a copy of the template’s fill, with the template’s fill enabled state. No other property of the template page is used. Sources, units, text sizes, typefaces and variables follow `insertPageTemplate(from:index:)`. Children whose “lifecycle/destroy” scope is off are destroyed too, as when a template replaces the whole scene. `page`

### applyTemplate(from:isolation:)-2havk

```swift
func applyTemplate(from string: String, isolation _: isolated (any Actor)? = #isolation) async throws
```

Applies the contents of the given template scene to the currently loaded scene. This loads the template scene while keeping the design unit and page dimensions of the current scene. The content of the pages is automatically adjusted to fit the new dimensions. The current scene keeps its variables and value sets, and gains those of the template that it lacks. `string`

### applyTemplate(from:isolation:)-2qlzs

```swift
func applyTemplate(from url: URL, isolation _: isolated (any Actor)? = #isolation) async throws
```

Applies the contents of the given template scene to the currently loaded scene. This loads the template scene while keeping the design unit and page dimensions of the current scene. The content of the pages is automatically adjusted to fit the new dimensions. The current scene keeps its variables and value sets, and gains those of the template that it lacks. `url`

### applyTemplate(fromString:isolation:)

> **Deprecated:** Use 'applyTemplate(from:)' instead. Renamed to `applyTemplate(from:)`.

```swift
func applyTemplate(fromString string: String, isolation _: isolated (any Actor)? = #isolation) async throws
```

Applies the contents of the given template scene to the currently loaded scene. This loads the template scene while keeping the design unit and page dimensions of the current scene. The content of the pages is automatically adjusted to fit the new dimensions. The current scene keeps its variables and value sets, and gains those of the template that it lacks. `string`

### applyTemplate(fromURL:isolation:)

> **Deprecated:** Use 'applyTemplate(from:)' instead. Renamed to `applyTemplate(from:)`.

```swift
func applyTemplate(fromURL url: URL, isolation _: isolated (any Actor)? = #isolation) async throws
```

Applies the contents of the given template scene to the currently loaded scene. This loads the template scene while keeping the design unit and page dimensions of the current scene. The content of the pages is automatically adjusted to fit the new dimensions. The current scene keeps its variables and value sets, and gains those of the template that it lacks. `url`

### create(designUnit:fontSizeUnit:sceneLayout:angleUnit:)

```swift
@discardableResult func create(designUnit: DesignUnit, fontSizeUnit: FontUnit? = nil, sceneLayout: SceneLayout = .free, angleUnit: AngleUnit = .rad) throws -> DesignBlockID
```

Create a new scene with explicit design, font-size and angle units. `designUnit`

### create(fromImage:dpi:pixelScaleFactor:sceneLayout:isolation:)

```swift
@discardableResult func create(fromImage url: URL, dpi: Float = 300, pixelScaleFactor: Float = 1, sceneLayout: SceneLayout = .free, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Loads the given image and creates a scene with a single page showing the image. Fetching the image may take an arbitrary amount of time, so the scene isn’t immediately available. `url`

### create(fromVideo:isolation:)

```swift
@discardableResult func create(fromVideo url: URL, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Loads the given video and creates a scene with a single page showing the video. Fetching the video may take an arbitrary amount of time, so the scene isn’t immediately available. `url`

### create(sceneLayout:)

```swift
@discardableResult func create(sceneLayout: SceneLayout = .free) throws -> DesignBlockID
```

Create a new scene, along with its own camera. `sceneLayout`

### disableZoomAutoFit(_:)

```swift
func disableZoomAutoFit(_ id: DesignBlockID) throws
```

Disables any previously set zoom auto-fit. `id`

### enableZoomAutoFit(_:axis:paddingLeft:paddingTop:paddingRight:paddingBottom:animation:)-79g5q

```swift
func enableZoomAutoFit(_ ids: [DesignBlockID], axis: ZoomAutoFitAxis, paddingLeft: Float = 0, paddingTop: Float = 0, paddingRight: Float = 0, paddingBottom: Float = 0, animation: ZoomAutoFitAnimation? = nil) throws
```

Continually adjusts the zoom level to fit the width or height of the bounding box around several blocks. An example is all pages of a scene in free layout. The camera stays centred on the blocks on the fitted axis. The fit follows the blocks as they move or change size. A destroyed block leaves the fit, and the fit ends with the last block. A scene in the list stands for its visible content. A scene has one zoom auto-fit, so this call replaces the previous one. `ids`

### enableZoomAutoFit(_:axis:paddingLeft:paddingTop:paddingRight:paddingBottom:animation:)-79u4f

```swift
func enableZoomAutoFit(_ id: DesignBlockID, axis: ZoomAutoFitAxis, paddingLeft: Float = 0, paddingTop: Float = 0, paddingRight: Float = 0, paddingBottom: Float = 0, animation: ZoomAutoFitAnimation? = nil) throws
```

Continually adjusts the zoom level to fit the width or height of a block’s axis-aligned bounding box. The camera stays centred on the block on the fitted axis. This only shows an effect if the zoom level is not handled/overwritten by the UI. Without padding, this results in a tight view on the block. A scene stands for its visible content. A scene has one zoom auto-fit, so this call replaces the previous one. `id`

### findNearestToViewPortCenter(byKind:)

```swift
func findNearestToViewPortCenter(byKind kind: String) throws -> [DesignBlockID]
```

Finds all blocks with the given kind sorted by distance to viewport center. `kind`

### findNearestToViewPortCenter(byType:)-3czi7

> **Deprecated:** 
  Use 'findNearestToViewPortCenter(byType type: DesignBlockType)' instead.
  

```swift
func findNearestToViewPortCenter(byType type: String) throws -> [DesignBlockID]
```

Finds all blocks with the given type sorted by distance to viewport center. `type`

### findNearestToViewPortCenter(byType:)-4mbbd

```swift
func findNearestToViewPortCenter(byType type: DesignBlockType) throws -> [DesignBlockID]
```

Finds all blocks with the given type sorted by distance to viewport center. `type`

### get()

```swift
func get() throws -> DesignBlockID?
```

Return the currently active scene. The scene or nil, if none was created yet.

### getAngleUnit()

```swift
func getAngleUnit() throws -> AngleUnit
```

Returns the angle unit of the current scene. The current angle unit.

### getAutoLayout()

```swift
func getAutoLayout() throws -> SceneAutoLayoutDirection?
```

Get the direction along which the current scene arranges its pages. Throws when there is no current scene. The direction, or `nil` when the pages stay at free positions.

### getCameraPosition(_:)

```swift
func getCameraPosition(_ scene: DesignBlockID) throws -> CGPoint
```

Gets the camera position of a scene: the scene point at the centre of the safe area. `scene`

### getCameraPositionClamp(_:)

```swift
func getCameraPositionClamp(_ scene: DesignBlockID) throws -> CameraPositionClamp?
```

Gets the camera position clamp of a scene. `scene`

### getCameraResizeAnchor(_:)

```swift
func getCameraResizeAnchor(_ scene: DesignBlockID) throws -> CameraResizeAnchor
```

Gets the resize anchor of the camera of a scene. `scene`

### getCameraState(_:)

```swift
func getCameraState(_ scene: DesignBlockID) throws -> CameraState
```

Gets the camera of a scene: its position, zoom, the transform from scene to viewport, the visible area, the viewport size and the scrollable area. `scene`

### getCameraZoomClamp(_:)

```swift
func getCameraZoomClamp(_ scene: DesignBlockID) throws -> CameraZoomClamp?
```

Gets the camera zoom clamp of a scene. `scene`

### getCMYKProfileInfo()

> **Deprecated:** Use 'getDocumentColorProfileInfo' with ProfileSlot(role: .default, space: .cmyk) instead.

```swift
func getCMYKProfileInfo() throws -> CMYKProfileInfo
```

What the document stores about its CMYK profile. The info for the document’s CMYK profile.

### getColorRenderingIntent()

```swift
func getColorRenderingIntent() -> ColorRenderingIntent
```

How a color that the destination cannot reproduce is mapped into it. The rendering intent of the document. `.relativeColorimetric` unless it was changed.

### getCurrentPage()

```swift
func getCurrentPage() throws -> DesignBlockID?
```

Get the current page, i.e., the page of the first selected element if this page is at least 25% visible, otherwise, the page nearest to the viewport center. The current page in the scene or an error.

### getCurrentPages()

```swift
func getCurrentPages() throws -> [DesignBlockID]
```

Get the pages that single page mode shows. The shown pages and page slices, or an empty list when the setting `features/singlePageModeEnabled` is disabled.

### getDesignUnit()

```swift
func getDesignUnit() throws -> DesignUnit
```

Returns the design unit of the current scene. The current design unit.

### getDocumentColorProfileInfo(_:)

```swift
func getDocumentColorProfileInfo(_ slot: ProfileSlot) throws -> DocumentColorProfileInfo
```

Returns a slot’s reference without loading it. Fallback profiles are not reported. `slot`

### getEmbeddedFonts(isolation:)

```swift
func getEmbeddedFonts(isolation _: isolated (any Actor)? = #isolation) async throws -> [EmbeddedFont]
```

Lists the font files that [`saveToArchive(options:isolation:)`](./savetoarchive(options:isolation:).md) bundles for the current scene, with the names and license data of each font. The fonts of the scene.

### getFontSizeUnit()

```swift
func getFontSizeUnit() throws -> FontUnit
```

Returns the font-size unit of the current scene. The current font-size unit.

### getLayout()

> **Deprecated:** Use 'getAutoLayout()' instead. Renamed to `getAutoLayout()`.

```swift
func getLayout() throws -> SceneLayout
```

Get the current scene layout. The current layout of the scene.

### getMarkers()

```swift
func getMarkers() throws -> [SceneMarker]
```

Get the markers of the current scene in the order they were added. The markers of the scene.

### getPages()

```swift
func getPages() throws -> [DesignBlockID]
```

Get the sorted list of pages in the scene. The sorted list of pages in the scene.

### getScrollableRect(_:)

```swift
func getScrollableRect(_ scene: DesignBlockID) throws -> CGRect?
```

Gets the area that the visible rectangle can move in under the camera position clamp of a scene, at the current zoom. It is in design units, in the space of `getVisibleRect(_:)`. `scene`

### getVisibleRect(_:)

```swift
func getVisibleRect(_ scene: DesignBlockID) throws -> CGRect
```

Gets the part of a scene that the safe area of the viewport shows. `scene`

### getZoom()

```swift
func getZoom() throws -> Float
```

Query a camera zoom level of the active scene. Returns the current zoom level of the scene in device pixels per dot, a pixel of the design at the scene’s DPI. A zoom level of 2.0f shows one dot as two device pixels. For the zoom percentage that the editor shows, divide the zoom level by the screen scale.

### immediateZoom(to:paddingLeft:paddingTop:paddingRight:paddingBottom:forceUpdate:)

```swift
func immediateZoom(to id: DesignBlockID, paddingLeft: Float = 0, paddingTop: Float = 0, paddingRight: Float = 0, paddingBottom: Float = 0, forceUpdate: Bool = false) throws
```

Sets the zoom and focus to show a block. Without padding, this results in a tight view on the block. Assums layout has been done. You can force the layout with explicit update call that will update the layout. `id`

### insertPageTemplate(from:index:isolation:)-1peyy

```swift
@discardableResult func insertPageTemplate(from string: String, index: Int? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Inserts the page of a page template into the current scene. A page template is a blocks string or a scene file. A blocks string holds one page as its only root block, as `BlockAPI.saveToString(blocks:)` writes it. Of a scene file, the first page is used. The new page takes the page dimensions of the scene, and its content adjusts to them. A scene without page dimensions keeps the size of the template. The design unit and the text sizes of the template convert to those of the scene. Its typefaces join the scene. In a free layout, the new page is placed next to the page before it. A scene file also brings its variables. The scene gains only those that a block of the new page binds or a text o…

### insertPageTemplate(from:index:isolation:)-7sahj

```swift
@discardableResult func insertPageTemplate(from url: URL, index: Int? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Inserts the page of the page template at `url` into the current scene, as `insertPageTemplate(from:index:)` with a string does. `url`

### isBlackPointCompensationEnabled()

```swift
func isBlackPointCompensationEnabled() -> Bool
```

Whether conversion maps the black point of the source onto the destination. `true` when black point compensation is on, which is the default.

### isZoomAutoFitEnabled(_:)

```swift
func isZoomAutoFitEnabled(_ id: DesignBlockID) throws -> Bool
```

Queries whether zoom auto-fit is enabled. `id`

### load(from:overrideEditorConfig:waitForResources:isolation:)

```swift
@discardableResult func load(from string: String, overrideEditorConfig: Bool = false, waitForResources: Bool = false, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Load the contents of a scene file. A damaged scene, such as one with a missing key or a value of the wrong type, throws. A damaged block throws after the open scene is cleared, so load another scene after that error. `string`

### load(from:overrideEditorConfig:waitForResources:onProgress:isolation:)

```swift
@discardableResult func load(from url: URL, overrideEditorConfig: Bool = false, waitForResources: Bool = false, onProgress: (@MainActor @Sendable (Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Load a scene from the URL of a scene or archive file. The file will be fetched asynchronously by the engine and loaded as an archive or as a scene file depending on its content. This loads `.imgly` files as well as the legacy `.scene` and `.zip` formats. `url`

### load(fromString:overrideEditorConfig:isolation:)

> **Deprecated:** Use 'load(from:)' instead. Renamed to `load(from:)`.

```swift
@discardableResult func load(fromString string: String, overrideEditorConfig: Bool = false, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Load the contents of a scene file. A damaged scene, such as one with a missing key or a value of the wrong type, throws. A damaged block throws after the open scene is cleared, so load another scene after that error. `string`

### load(fromURL:overrideEditorConfig:isolation:)

> **Deprecated:** Use 'load(from:)' instead. Renamed to `load(from:)`.

```swift
@discardableResult func load(fromURL url: URL, overrideEditorConfig: Bool = false, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Load a scene from the URL to the scene file. The scene file will be fetched asynchronously by the engine. `url`

### loadArchive(from:overrideEditorConfig:waitForResources:onProgress:isolation:)

```swift
@discardableResult func loadArchive(from url: URL, overrideEditorConfig: Bool = false, waitForResources: Bool = false, onProgress: (@MainActor @Sendable (Int) -> Void)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> DesignBlockID
```

Load the contents of a scene previously saved as an archive. The archive file will be fetched asynchronously by the engine. `url`

### merge(from:time:pageIndex:isolation:)-61tn

```swift
@discardableResult func merge(from url: URL, time: Double? = nil, pageIndex: Int? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> [DesignBlockID]
```

Adds the content of the scene file at `url` to the current scene, as `merge(from:time:pageIndex:)` with a string does. `url`

### merge(from:time:pageIndex:isolation:)-6cbf

```swift
@discardableResult func merge(from string: String, time: Double? = nil, pageIndex: Int? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> [DesignBlockID]
```

Adds the content of another scene to the current scene: at the start, at the end, or at a time. With `time`, the first page of the other scene goes into the timeline of the current page at that time. A clip that plays across the time splits there. Every block at or after the time moves later by the duration of the other page. The clips of the other page’s background track join the background track. Its captions join the first caption track. Its other tracks and blocks become children of the page. With `pageIndex`, every page of the other scene is inserted at that index, in its order. Without both, the scene decides. A scene in the `Video` mode adds the other page after the end of its timeli…

### onActiveChanged

```swift
var onActiveChanged: AsyncStream<Void> { get }
```

Subscribe to changes to the active scene rendered by the engine.

### onActiveChangedPublisher

```swift
var onActiveChangedPublisher: AnyPublisher<Void, Never> { get }
```

Subscribe to changes to the active scene rendered by the engine.

### onCameraChanged

```swift
var onCameraChanged: AsyncStream<CameraState> { get }
```

Subscribe to changes of the camera of the active scene. The event fires once per engine update in which the camera changed, in the update that draws the frame. A pan, a zoom, a viewport resize and a change of the safe area insets change the camera. A change of the scrollable area fires it too.

### onCameraChangedPublisher

```swift
var onCameraChangedPublisher: AnyPublisher<CameraState, Never> { get }
```

Subscribe to changes of the camera of the active scene. The event fires once per engine update in which the camera changed, in the update that draws the frame. A pan, a zoom, a viewport resize and a change of the safe area insets change the camera. A change of the scrollable area fires it too.

### onCarouselPageChanged

```swift
var onCarouselPageChanged: AsyncStream<DesignBlockID> { get }
```

Subscribe to current page change. > Note: Off the owner of its engine, or after its release, the call reports a runtime issue and returns a stream > that ends at once.

### onCarouselPageChangedPublisher

```swift
var onCarouselPageChangedPublisher: AnyPublisher<DesignBlockID, Never> { get }
```

Subscribe to current page change. > Note: Off the owner of its engine, or after its release, the call reports a runtime issue and returns a > publisher that completes at once.

### onCurrentPageChanged

```swift
var onCurrentPageChanged: AsyncStream<Void> { get }
```

Subscribe to changes of the current page or the shown pages. An event arrives at the end of an engine update in which the result of [`getCurrentPage()`](getcurrentpage().md) or [`getCurrentPages()`](getcurrentpages().md) changed, or a new scene became active. Scrolling, zooming, selecting a block on another page, [`setCurrentPages(_:)`](./setcurrentpages(_:).md) and removing the current page can each send one. It works with and without single page mode. Subscribing performs an internal update, so the event compares against the settled current page.

### onCurrentPageChangedPublisher

```swift
var onCurrentPageChangedPublisher: AnyPublisher<Void, Never> { get }
```

Subscribe to changes of the current page or the shown pages. An event arrives at the end of an engine update in which the result of [`getCurrentPage()`](getcurrentpage().md) or [`getCurrentPages()`](getcurrentpages().md) changed, or a new scene became active. Scrolling, zooming, selecting a block on another page, [`setCurrentPages(_:)`](./setcurrentpages(_:).md) and removing the current page can each send one. It works with and without single page mode. Subscribing performs an internal update, so the event compares against the settled current page.

### onNewerFormat

```swift
var onNewerFormat: AsyncStream<NewerFormat> { get }
```

Subscribe to loads of a scene or blocks string that a newer engine saved in a format this engine cannot fully read. The event fires at the end of the engine update after such a load. The load still succeeds, but this engine drops the properties it does not know, and a later save keeps none of them. Undo and redo never fire the event.

### onNewerFormatPublisher

```swift
var onNewerFormatPublisher: AnyPublisher<NewerFormat, Never> { get }
```

Subscribe to loads of a scene or blocks string that a newer engine saved in a format this engine cannot fully read. The event fires at the end of the engine update after such a load. The load still succeeds, but this engine drops the properties it does not know, and a later save keeps none of them. Undo and redo never fire the event.

### onZoomLevelChanged

> **Deprecated:** Use 'onCameraChanged' instead. It also reports pans.

```swift
var onZoomLevelChanged: AsyncStream<Void> { get }
```

Subscribe to changes to the zoom level.

### onZoomLevelChangedPublisher

> **Deprecated:** Use 'onCameraChangedPublisher' instead. It also reports pans.

```swift
var onZoomLevelChangedPublisher: AnyPublisher<Void, Never> { get }
```

Subscribe to changes to the zoom level.

### removeCMYKProfile()

> **Deprecated:** Use 'removeDocumentColorProfile' with ProfileSlot(role: .default, space: .cmyk) instead.

```swift
func removeCMYKProfile()
```

Removes the CMYK profile from the document. CMYK conversion then uses the `fallbackCMYKProfileUri` setting, or the bundled profile when that setting is unset. Color management stays on. A [`setCMYKProfile(from:isolation:)`](./setcmykprofile(from:isolation:).md) request that is still loading is cancelled.

### removeDocumentColorProfile(_:)

```swift
func removeDocumentColorProfile(_ slot: ProfileSlot) throws
```

Removes one profile and supersedes its pending assignment. Other slots stay unchanged. Removing Default/CMYK restores fallback resolution. Removing an empty slot succeeds. `slot`

### removeMarker(at:)

> **Deprecated:** Use 'removeMarker(index:)' instead. Renamed to `removeMarker(index:)`.

```swift
func removeMarker(at index: Int) throws
```

Remove a marker from the current scene. `index`

### removeMarker(index:)

```swift
func removeMarker(index: Int) throws
```

Remove a marker from the current scene. `index`

### saveToArchive(options:isolation:)

```swift
func saveToArchive(options: SaveToArchiveOptions = .init(), isolation _: isolated (any Actor)? = #isolation) async throws -> Blob
```

Saves the current scene and all of its referenced assets into an archive. The archive contains all assets, that were accessible when this function was called. Blocks in the archived scene reference assets relative from to the location of the scene file. These references are resolved when loading such a scene via `load(from url:)`. When persisting the result as a file, use the `.imgly` extension. `options`

### saveToString(allowedResourceSchemes:onDisallowedResourceScheme:isolation:)

```swift
func saveToString(allowedResourceSchemes: [String] = ["blob", "bundle", "file", "http", "https"], onDisallowedResourceScheme: (@MainActor @Sendable (URL, String) async -> URL)? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> String
```

Serializes the current scene into a string. Selection is discarded. `allowedResourceSchemes`

### saveToString(options:isolation:)

```swift
func saveToString(options: SaveToStringOptions = SaveToStringOptions(), isolation _: isolated (any Actor)? = #isolation) async throws -> String
```

Serializes the current scene into a string with optional compression. Selection is discarded. `options`

### sceneToViewport(_:point:)

```swift
func sceneToViewport(_ scene: DesignBlockID, point: CGPoint) throws -> CGPoint
```

Converts a scene point to a viewport point. The inverse of [`viewportToScene(_:point:)`](./viewporttoscene(_:point:).md). `scene`

### setAngleUnit(_:)

```swift
func setAngleUnit(_ angleUnit: AngleUnit) throws
```

Sets the unit in which angles are interpreted on the current scene: the values of every angle property for `setFloat` and `getFloat` (`rotation`, `transform/skew`, `effect/linear_wipe/angle`, …), their keyframe values, and `setRotation` and `getRotation`. The engine stores angles in radians and scene files keep their format; this only affects how values are interpreted at the API boundary. `.rad` is the default. `angleUnit`

### setAutoLayout(_:)

```swift
func setAutoLayout(_ direction: SceneAutoLayoutDirection?) throws
```

Arranges the pages of the current scene one after another along the direction, or leaves them at free positions when `nil`. Switching to free placement keeps each page at its position on the canvas. Throws when there is no current scene. `direction`

### setBlackPointCompensationEnabled(_:)

```swift
func setBlackPointCompensationEnabled(_ enabled: Bool)
```

Turns black point compensation of the document on or off. `enabled`

### setCameraPosition(_:position:)

```swift
func setCameraPosition(_ scene: DesignBlockID, position: CGPoint) throws
```

Moves the camera of a scene so that the centre of the safe area shows a scene point. The zoom stays. The camera position clamp of the scene applies at the next update, so the position can change again. The call disables the zoom auto-fit of the scene. `scene`

### setCameraPositionClamp(_:clamp:)

```swift
func setCameraPositionClamp(_ scene: DesignBlockID, clamp: CameraPositionClamp?) throws
```

Sets or removes the camera position clamp of a scene. The clamp replaces any earlier one in the scene and takes priority over clamp camera commands. `scene`

### setCameraResizeAnchor(_:anchor:)

```swift
func setCameraResizeAnchor(_ scene: DesignBlockID, anchor: CameraResizeAnchor) throws
```

Sets the point of the viewport that keeps showing the same scene point when the viewport resizes. The camera moves in the update of the resize, before the camera position clamp applies. The zoom stays. A zoom auto-fit moves the camera after the anchor. The anchor is not saved with the scene. `scene`

### setCameraView(_:target:animation:isolation:)

```swift
@discardableResult func setCameraView(_ scene: DesignBlockID, target: CameraTarget, animation: CameraAnimation? = nil, isolation _: isolated (any Actor)? = #isolation) async throws -> CameraMoveResult
```

Moves the camera of a scene to a position or onto a block, and to a zoom level, at once or with an animation. `scene`

### setCameraZoomClamp(_:clamp:)

```swift
func setCameraZoomClamp(_ scene: DesignBlockID, clamp: CameraZoomClamp?) throws
```

Sets or removes the camera zoom clamp of a scene. The clamp replaces any earlier one in the scene. `scene`

### setCMYKProfile(from:)

> **Deprecated:** Use 'setDocumentColorProfile' with ProfileSlot(role: .default, space: .cmyk) instead.

```swift
func setCMYKProfile(from data: Data) throws
```

Makes the ICC profile in the given bytes the CMYK profile of the document. Assigns to the slot with role `Default` and color space `CMYK`. `data`

### setCMYKProfile(from:isolation:)

> **Deprecated:** Use 'setDocumentColorProfile' with ProfileSlot(role: .default, space: .cmyk) instead.

```swift
func setCMYKProfile(from url: URL, isolation _: isolated (any Actor)? = #isolation) async throws
```

Loads the ICC profile at a URL and makes it the CMYK profile of the document. Assigns to the slot with role `Default` and color space `CMYK`. `url`

### setColorRenderingIntent(_:)

```swift
func setColorRenderingIntent(_ intent: ColorRenderingIntent) throws
```

Sets how a color that the destination cannot reproduce is mapped into it. `intent`

### setCurrentPages(_:)

```swift
func setCurrentPages(_ pages: [DesignBlockID]) throws
```

Set the pages that single page mode shows. All other pages leave the view but stay in the document and in the saved file. `pages`

### setDesignUnit(_:)

```swift
func setDesignUnit(_ designUnit: DesignUnit) throws
```

Converts all values of the current scene into the given design unit. `designUnit`

### setDocumentColorProfile(_:from:)

```swift
func setDocumentColorProfile(_ slot: ProfileSlot, from data: Data) throws
```

Assigns ICC bytes synchronously, with the same slots and persistence as the URL overload. The engine copies the bytes and keeps one buffer per distinct profile for its lifetime. `saveToString` stores a buffer URI readable only by this engine; use an archive to retain bytes. To save a URL instead, upload the bytes that `findAllTransientResources` lists and call `relocateResource` before saving. `slot`

### setDocumentColorProfile(_:from:isolation:)

```swift
func setDocumentColorProfile(_ slot: ProfileSlot, from url: URL, isolation _: isolated (any Actor)? = #isolation) async throws
```

Assigns an ICC profile to one document role and component space. Profiles save with the scene and are bundled into archives. Default/CMYK drives managed conversion. Output/RGB, Output/CMYK and Output/Gray are the profiles that a PDF export converts to and embeds with `outputProfileMode` and `embedProfiles`. A PNG, JPEG or WebP export uses Output/RGB, and a Gray PNG or JPEG export uses Output/Gray. In a `Managed` scene, Default/Gray converts Gray colors and gray JPEG and PNG images without a profile of their own. It also converts the gray images of an imported PDF. An empty Default/Gray slot leaves them as sRGB. Default/RGB takes effect only in an RGB soft proof. Failure or task cancellation…

### setFontSizeUnit(_:)

```swift
func setFontSizeUnit(_ fontSizeUnit: FontUnit) throws
```

Sets the unit in which font sizes for `setTextFontSize` and `getTextFontSizes` are interpreted. The engine continues to store font sizes in points internally; this only affects API-boundary interpretation. `fontSizeUnit`

### setLayout(_:)

> **Deprecated:** Use 'setAutoLayout(_:)' instead. Renamed to `setAutoLayout(_:)`.

```swift
func setLayout(_ layout: SceneLayout) throws
```

Set the scene layout. This will handle all necessary conversions including creating or destroying stack blocks and reparenting pages as needed. When transitioning from stack layouts (VerticalStack, HorizontalStack, DepthStack) to Free layout, the global positions of pages are preserved to maintain their visual appearance in the scene. `layout`

### setZoom(_:)

```swift
func setZoom(_ level: Float) throws
```

Sets the zoom level of the active scene. A zoom level of 2.0f results in one pixel in the design to be two pixels on the screen. `level`

### stopCameraAnimation(_:)

```swift
func stopCameraAnimation(_ scene: DesignBlockID) throws
```

Ends a running camera animation of a scene where the camera is now. The pending `setCameraView` call returns `.interrupted`. Does nothing when no animation runs. An animated zoom auto-fit ends with its animation, as after a touch. `scene`

### unstable_disableCameraPositionClamping()

```swift
func unstable_disableCameraPositionClamping() throws
```

Disables any previously set position clamping.

### unstable_disableCameraZoomClamping()

```swift
func unstable_disableCameraZoomClamping() throws
```

Disables previously set zoom clamping for the block, scene, or camera.

### unstable_enableCameraPositionClamping(_:paddingLeft:paddingTop:paddingRight:paddingBottom:scaledPaddingLeft:scaledPaddingTop:scaledPaddingRight:scaledPaddingBottom:)

```swift
func unstable_enableCameraPositionClamping(_ ids: [DesignBlockID], paddingLeft: Float = 0, paddingTop: Float = 0, paddingRight: Float = 0, paddingBottom: Float = 0, scaledPaddingLeft: Float = 0, scaledPaddingTop: Float = 0, scaledPaddingRight: Float = 0, scaledPaddingBottom: Float = 0) throws
```

Continually ensures the camera position to be within the width and height of the blocks axis-aligned bounding box. Without padding, this results in a tight clamp on the blocks. Disables any previously set camera position clamping in the scene and also takes priority over clamp camera commands. `ids`

### unstable_enableCameraZoomClamping(_:minZoomLimit:maxZoomLimit:paddingLeft:paddingTop:paddingRight:paddingBottom:)

```swift
func unstable_enableCameraZoomClamping(_ ids: [DesignBlockID], minZoomLimit: Float = -1, maxZoomLimit: Float = -1, paddingLeft: Float = 0, paddingTop: Float = 0, paddingRight: Float = 0, paddingBottom: Float = 0) throws
```

Continually ensures the zoom level of the camera in the active scene to be in the given range. `ids`

### unstable_isCameraPositionClampingEnabled(_:)

```swift
func unstable_isCameraPositionClampingEnabled(_ id: DesignBlockID) throws -> Bool
```

Queries whether position clamping is enabled. `id`

### unstable_isCameraZoomClampingEnabled(_:)

```swift
func unstable_isCameraZoomClampingEnabled(_ id: DesignBlockID) throws -> Bool
```

Queries whether zoom clamping is enabled. `id`

### viewportToScene(_:point:)

```swift
func viewportToScene(_ scene: DesignBlockID, point: CGPoint) throws -> CGPoint
```

Converts a viewport point to a scene point. The viewport space is the space of [`getScreenSpaceBoundingBox(containing:)`](../blockapi/getscreenspaceboundingbox(containing:).md). `scene`

### zoom(_:level:at:)

```swift
func zoom(_ scene: DesignBlockID, level zoomLevel: Float, at point: CGPoint) throws
```

Sets the zoom level of a scene and keeps the scene point under a viewport point in place, as a pinch does. The camera position clamp of the scene applies at the next update. The call disables the zoom auto-fit. `scene`

### zoom(to:paddingLeft:paddingTop:paddingRight:paddingBottom:animation:isolation:)

```swift
func zoom(to id: DesignBlockID, paddingLeft: Float = 0, paddingTop: Float = 0, paddingRight: Float = 0, paddingBottom: Float = 0, animation: CameraAnimation? = nil, isolation _: isolated (any Actor)? = #isolation) async throws
```

Sets the zoom and focus to show a block, at once or with an animation. Without padding, this results in a tight view on the block. `id`

### zoom(to:paddingLeft:paddingTop:paddingRight:paddingBottom:isolation:)

```swift
func zoom(to ids: [DesignBlockID], paddingLeft: Float = 0, paddingTop: Float = 0, paddingRight: Float = 0, paddingBottom: Float = 0, isolation _: isolated (any Actor)? = #isolation) async throws
```

Sets the zoom and position of the camera to show several blocks of one scene, as `zoom(to:)` does for one block. It is set asynchronously to ensure that the block dimensions are known. `ids`
