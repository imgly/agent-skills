# BatchBlockOperations

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/BatchBlockOperations`

The [`block`](engine/block.md) operations a batch accepts. Each one queues the single call of the same name.

```swift
@frozen struct BatchBlockOperations
```

## Members

### appendChild(to:child:)

```swift
@discardableResult func appendChild(to parent: some BatchBlock, child: some BatchBlock) -> BatchResult<Void>
```

Queues `engine.block.appendChild`. The batch runs it as that single call.

### create(_:)

```swift
func create(_ type: DesignBlockType) -> BatchResult<DesignBlockID>
```

Queues `engine.block.create`. The batch runs it as that single call.

### createFill(_:)

```swift
func createFill(_ type: FillType) -> BatchResult<DesignBlockID>
```

Queues `engine.block.createFill`. The batch runs it as that single call.

### createShape(_:)

```swift
func createShape(_ type: ShapeType) -> BatchResult<DesignBlockID>
```

Queues `engine.block.createShape`. The batch runs it as that single call.

### destroy(_:)-1kdw6

```swift
@discardableResult func destroy(_ id: some BatchBlock) -> BatchResult<Void>
```

Queues `engine.block.destroy`. The batch runs it as that single call.

### destroy(_:)-5j6f3

```swift
@discardableResult func destroy(_ ids: [DesignBlockID]) -> BatchResult<Void>
```

Queues `engine.block.destroy`. The batch runs it as that single call.

### duplicate(_:attachToParent:)-2h25z

```swift
func duplicate(_ id: some BatchBlock, attachToParent: Bool = true) -> BatchResult<DesignBlockID>
```

Queues `engine.block.duplicate`. The batch runs it as that single call.

### duplicate(_:attachToParent:)-q2b2

```swift
func duplicate(_ ids: [DesignBlockID], attachToParent: Bool = true) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.duplicate`. The batch runs it as that single call.

### find(byName:)

```swift
func find(byName name: String) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-3abul

```swift
func find(byType type: EffectType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-3ffw8

```swift
func find(byType type: BlurType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-3yfmv

```swift
func find(byType type: TextAnimatorType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-4niuz

```swift
func find(byType type: DesignBlockType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-614bu

```swift
func find(byType type: ModifierType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-6qnxw

```swift
func find(byType type: FillType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-7aa0c

```swift
func find(byType type: MaskType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### find(byType:)-7cuib

```swift
func find(byType type: ShapeType) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.find`. The batch runs it as that single call.

### findAllProperties(_:)

```swift
func findAllProperties(_ id: some BatchBlock) -> BatchResult<[String]>
```

Queues `engine.block.findAllProperties`. The batch runs it as that single call.

### findAllSelected()

```swift
func findAllSelected() -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.findAllSelected`. The batch runs it as that single call.

### getAVResourceTotalDuration(_:)

```swift
func getAVResourceTotalDuration(_ id: some BatchBlock) -> BatchResult<Double>
```

Queues `engine.block.getAVResourceTotalDuration`. The batch runs it as that single call.

### getBool(_:property:)

```swift
func getBool(_ id: some BatchBlock, property: String) -> BatchResult<Bool>
```

Queues `engine.block.getBool`. The batch runs it as that single call.

### getChildren(_:)

```swift
func getChildren(_ id: some BatchBlock) -> BatchResult<[DesignBlockID]>
```

Queues `engine.block.getChildren`. The batch runs it as that single call.

### getColor(_:property:)

```swift
func getColor(_ id: some BatchBlock, property: String) -> BatchResult<Color>
```

Queues `engine.block.getColor`. The batch runs it as that single call.

### getDouble(_:property:)

```swift
func getDouble(_ id: some BatchBlock, property: String) -> BatchResult<Double>
```

Queues `engine.block.getDouble`. The batch runs it as that single call.

### getDuration(_:)

```swift
func getDuration(_ id: some BatchBlock) -> BatchResult<Double>
```

Queues `engine.block.getDuration`. The batch runs it as that single call.

### getEnum(_:property:)

```swift
func getEnum(_ id: some BatchBlock, property: String) -> BatchResult<String>
```

Queues `engine.block.getEnum`. The batch runs it as that single call.

### getFill(_:)

```swift
func getFill(_ id: some BatchBlock) -> BatchResult<DesignBlockID?>
```

Queues `engine.block.getFill`. The batch runs it as that single call.

### getFloat(_:property:)

```swift
func getFloat(_ id: some BatchBlock, property: String) -> BatchResult<Float>
```

Queues `engine.block.getFloat`. The batch runs it as that single call.

### getFrameHeight(_:)

```swift
func getFrameHeight(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getFrameHeight`. The batch runs it as that single call.

### getFrameWidth(_:)

```swift
func getFrameWidth(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getFrameWidth`. The batch runs it as that single call.

### getFrameX(_:)

```swift
func getFrameX(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getFrameX`. The batch runs it as that single call.

### getFrameY(_:)

```swift
func getFrameY(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getFrameY`. The batch runs it as that single call.

### getGlobalBoundingBoxHeight(_:)

```swift
func getGlobalBoundingBoxHeight(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getGlobalBoundingBoxHeight`. The batch runs it as that single call.

### getGlobalBoundingBoxWidth(_:)

```swift
func getGlobalBoundingBoxWidth(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getGlobalBoundingBoxWidth`. The batch runs it as that single call.

### getGlobalBoundingBoxX(_:)

```swift
func getGlobalBoundingBoxX(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getGlobalBoundingBoxX`. The batch runs it as that single call.

### getGlobalBoundingBoxY(_:)

```swift
func getGlobalBoundingBoxY(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getGlobalBoundingBoxY`. The batch runs it as that single call.

### getHeight(_:)

```swift
func getHeight(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getHeight`. The batch runs it as that single call.

### getInt(_:property:)

```swift
func getInt(_ id: some BatchBlock, property: String) -> BatchResult<Int>
```

Queues `engine.block.getInt`. The batch runs it as that single call.

### getKind(_:)

```swift
func getKind(_ id: some BatchBlock) -> BatchResult<String>
```

Queues `engine.block.getKind`. The batch runs it as that single call.

### getName(_:)

```swift
func getName(_ id: some BatchBlock) -> BatchResult<String>
```

Queues `engine.block.getName`. The batch runs it as that single call.

### getOpacity(_:)

```swift
func getOpacity(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getOpacity`. The batch runs it as that single call.

### getParent(_:)

```swift
func getParent(_ id: some BatchBlock) -> BatchResult<DesignBlockID?>
```

Queues `engine.block.getParent`. The batch runs it as that single call.

### getPlaybackSpeed(_:)

```swift
func getPlaybackSpeed(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getPlaybackSpeed`. The batch runs it as that single call.

### getPlaybackTime(_:)

```swift
func getPlaybackTime(_ id: some BatchBlock) -> BatchResult<Double>
```

Queues `engine.block.getPlaybackTime`. The batch runs it as that single call.

### getPositionX(_:)

```swift
func getPositionX(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getPositionX`. The batch runs it as that single call.

### getPositionY(_:)

```swift
func getPositionY(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getPositionY`. The batch runs it as that single call.

### getRotation(_:)

```swift
func getRotation(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getRotation`. The batch runs it as that single call.

### getShape(_:)

```swift
func getShape(_ id: some BatchBlock) -> BatchResult<DesignBlockID?>
```

Queues `engine.block.getShape`. The batch runs it as that single call.

### getString(_:property:)

```swift
func getString(_ id: some BatchBlock, property: String) -> BatchResult<String>
```

Queues `engine.block.getString`. The batch runs it as that single call.

### getStrokeColor(_:)

```swift
func getStrokeColor(_ id: some BatchBlock) -> BatchResult<Color>
```

Queues `engine.block.getStrokeColor`. The batch runs it as that single call.

### getStrokeWidth(_:)

```swift
func getStrokeWidth(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getStrokeWidth`. The batch runs it as that single call.

### getTimeOffset(_:)

```swift
func getTimeOffset(_ id: some BatchBlock) -> BatchResult<Double>
```

Queues `engine.block.getTimeOffset`. The batch runs it as that single call.

### getTrimLength(_:)

```swift
func getTrimLength(_ id: some BatchBlock) -> BatchResult<Double>
```

Queues `engine.block.getTrimLength`. The batch runs it as that single call.

### getTrimOffset(_:)

```swift
func getTrimOffset(_ id: some BatchBlock) -> BatchResult<Double>
```

Queues `engine.block.getTrimOffset`. The batch runs it as that single call.

### getType(_:)

```swift
func getType(_ id: some BatchBlock) -> BatchResult<String>
```

Queues `engine.block.getType`. The batch runs it as that single call.

### getUUID(_:)

```swift
func getUUID(_ id: some BatchBlock) -> BatchResult<String>
```

Queues `engine.block.getUUID`. The batch runs it as that single call.

### getWidth(_:)

```swift
func getWidth(_ id: some BatchBlock) -> BatchResult<Float>
```

Queues `engine.block.getWidth`. The batch runs it as that single call.

### insertChild(into:child:at:)-1ooga

```swift
@discardableResult func insertChild(into parent: some BatchBlock, child: some BatchBlock, at index: some BatchArgument<Int>) -> BatchResult<Void>
```

Queues `engine.block.insertChild`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### insertChild(into:child:at:)-373bn

```swift
@discardableResult func insertChild(into parent: some BatchBlock, child: some BatchBlock, at index: Int) -> BatchResult<Void>
```

Queues `engine.block.insertChild`. The batch runs it as that single call.

### isAllowedByScope(_:key:)

```swift
func isAllowedByScope(_ id: some BatchBlock, key: String) -> BatchResult<Bool>
```

Queues `engine.block.isAllowedByScope`. The batch runs it as that single call.

### isClipped(_:)

```swift
func isClipped(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isClipped`. The batch runs it as that single call.

### isFillEnabled(_:)

```swift
func isFillEnabled(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isFillEnabled`. The batch runs it as that single call.

### isIncludedInExport(_:)

```swift
func isIncludedInExport(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isIncludedInExport`. The batch runs it as that single call.

### isLooping(_:)

```swift
func isLooping(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isLooping`. The batch runs it as that single call.

### isPageDurationSource(_:)

```swift
func isPageDurationSource(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isPageDurationSource`. The batch runs it as that single call.

### isScopeEnabled(_:key:)

```swift
func isScopeEnabled(_ id: some BatchBlock, key: String) -> BatchResult<Bool>
```

Queues `engine.block.isScopeEnabled`. The batch runs it as that single call.

### isSelected(_:)

```swift
func isSelected(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isSelected`. The batch runs it as that single call.

### isStrokeEnabled(_:)

```swift
func isStrokeEnabled(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isStrokeEnabled`. The batch runs it as that single call.

### isTransformLocked(_:)

```swift
func isTransformLocked(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isTransformLocked`. The batch runs it as that single call.

### isValid(_:)

```swift
func isValid(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isValid`. The batch runs it as that single call.

### isVisible(_:)

```swift
func isVisible(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.isVisible`. The batch runs it as that single call.

### select(_:)

```swift
@discardableResult func select(_ id: some BatchBlock) -> BatchResult<Void>
```

Queues `engine.block.select`. The batch runs it as that single call.

### setAlwaysOnTop(_:enabled:)-5fjhq

```swift
@discardableResult func setAlwaysOnTop(_ ids: [DesignBlockID], enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setAlwaysOnTop`. The batch runs it as that single call.

### setAlwaysOnTop(_:enabled:)-6q675

```swift
@discardableResult func setAlwaysOnTop(_ id: some BatchBlock, enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setAlwaysOnTop`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setAlwaysOnTop(_:enabled:)-8o6hj

```swift
@discardableResult func setAlwaysOnTop(_ ids: [DesignBlockID], enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setAlwaysOnTop`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setAlwaysOnTop(_:enabled:)-h29k

```swift
@discardableResult func setAlwaysOnTop(_ id: some BatchBlock, enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setAlwaysOnTop`. The batch runs it as that single call.

### setBool(_:property:value:)-25j7j

```swift
@discardableResult func setBool(_ ids: [DesignBlockID], property: String, value: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setBool`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setBool(_:property:value:)-2nr4k

```swift
@discardableResult func setBool(_ id: some BatchBlock, property: String, value: Bool) -> BatchResult<Void>
```

Queues `engine.block.setBool`. The batch runs it as that single call.

### setBool(_:property:value:)-6w0vz

```swift
@discardableResult func setBool(_ ids: [DesignBlockID], property: String, value: Bool) -> BatchResult<Void>
```

Queues `engine.block.setBool`. The batch runs it as that single call.

### setBool(_:property:value:)-6w4qi

```swift
@discardableResult func setBool(_ id: some BatchBlock, property: String, value: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setBool`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setClipped(_:clipped:)-2hcll

```swift
@discardableResult func setClipped(_ ids: [DesignBlockID], clipped: Bool) -> BatchResult<Void>
```

Queues `engine.block.setClipped`. The batch runs it as that single call.

### setClipped(_:clipped:)-92az0

```swift
@discardableResult func setClipped(_ ids: [DesignBlockID], clipped: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setClipped`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setClipped(_:clipped:)-9egre

```swift
@discardableResult func setClipped(_ id: some BatchBlock, clipped: Bool) -> BatchResult<Void>
```

Queues `engine.block.setClipped`. The batch runs it as that single call.

### setClipped(_:clipped:)-9ejbz

```swift
@discardableResult func setClipped(_ id: some BatchBlock, clipped: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setClipped`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setColor(_:property:color:)-211it

```swift
@discardableResult func setColor(_ ids: [DesignBlockID], property: String, color value: Color) -> BatchResult<Void>
```

Queues `engine.block.setColor`. The batch runs it as that single call.

### setColor(_:property:color:)-9qys1

```swift
@discardableResult func setColor(_ id: some BatchBlock, property: String, color value: Color) -> BatchResult<Void>
```

Queues `engine.block.setColor`. The batch runs it as that single call.

### setDouble(_:property:value:)-100nu

```swift
@discardableResult func setDouble(_ id: some BatchBlock, property: String, value: Double) -> BatchResult<Void>
```

Queues `engine.block.setDouble`. The batch runs it as that single call.

### setDouble(_:property:value:)-16q2n

```swift
@discardableResult func setDouble(_ ids: [DesignBlockID], property: String, value: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setDouble`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setDouble(_:property:value:)-3vttq

```swift
@discardableResult func setDouble(_ id: some BatchBlock, property: String, value: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setDouble`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setDouble(_:property:value:)-6hcac

```swift
@discardableResult func setDouble(_ ids: [DesignBlockID], property: String, value: Double) -> BatchResult<Void>
```

Queues `engine.block.setDouble`. The batch runs it as that single call.

### setDuration(_:duration:)-13s9i

```swift
@discardableResult func setDuration(_ id: some BatchBlock, duration: Double) -> BatchResult<Void>
```

Queues `engine.block.setDuration`. The batch runs it as that single call.

### setDuration(_:duration:)-14nz9

```swift
@discardableResult func setDuration(_ ids: [DesignBlockID], duration: Double) -> BatchResult<Void>
```

Queues `engine.block.setDuration`. The batch runs it as that single call.

### setDuration(_:duration:)-33wan

```swift
@discardableResult func setDuration(_ ids: [DesignBlockID], duration: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setDuration`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setDuration(_:duration:)-4aqw2

```swift
@discardableResult func setDuration(_ id: some BatchBlock, duration: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setDuration`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setEnum(_:property:value:)-84zb4

```swift
@discardableResult func setEnum(_ ids: [DesignBlockID], property: String, value: String) -> BatchResult<Void>
```

Queues `engine.block.setEnum`. The batch runs it as that single call.

### setEnum(_:property:value:)-cncl

```swift
@discardableResult func setEnum(_ id: some BatchBlock, property: String, value: String) -> BatchResult<Void>
```

Queues `engine.block.setEnum`. The batch runs it as that single call.

### setFill(_:fill:)

```swift
@discardableResult func setFill(_ id: some BatchBlock, fill: some BatchBlock) -> BatchResult<Void>
```

Queues `engine.block.setFill`. The batch runs it as that single call.

### setFillEnabled(_:enabled:)-1g8uo

```swift
@discardableResult func setFillEnabled(_ ids: [DesignBlockID], enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setFillEnabled`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setFillEnabled(_:enabled:)-3ufqt

```swift
@discardableResult func setFillEnabled(_ ids: [DesignBlockID], enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setFillEnabled`. The batch runs it as that single call.

### setFillEnabled(_:enabled:)-8vuf0

```swift
@discardableResult func setFillEnabled(_ id: some BatchBlock, enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setFillEnabled`. The batch runs it as that single call.

### setFillEnabled(_:enabled:)-vb1d

```swift
@discardableResult func setFillEnabled(_ id: some BatchBlock, enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setFillEnabled`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setFloat(_:property:value:)-12jib

```swift
@discardableResult func setFloat(_ id: some BatchBlock, property: String, value: Float) -> BatchResult<Void>
```

Queues `engine.block.setFloat`. The batch runs it as that single call.

### setFloat(_:property:value:)-68p6

```swift
@discardableResult func setFloat(_ id: some BatchBlock, property: String, value: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setFloat`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setFloat(_:property:value:)-6gfej

```swift
@discardableResult func setFloat(_ ids: [DesignBlockID], property: String, value: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setFloat`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setFloat(_:property:value:)-7p8o3

```swift
@discardableResult func setFloat(_ ids: [DesignBlockID], property: String, value: Float) -> BatchResult<Void>
```

Queues `engine.block.setFloat`. The batch runs it as that single call.

### setHeight(_:value:maintainCrop:)-17kfh

```swift
@discardableResult func setHeight(_ id: some BatchBlock, value: Float, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setHeight`. The batch runs it as that single call.

### setHeight(_:value:maintainCrop:)-3887k

```swift
@discardableResult func setHeight(_ ids: [DesignBlockID], value: Float, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setHeight`. The batch runs it as that single call.

### setHeight(_:value:maintainCrop:)-5zbm2

```swift
@discardableResult func setHeight(_ ids: [DesignBlockID], value: some BatchArgument<Float>, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setHeight`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setHeight(_:value:maintainCrop:)-76gra

```swift
@discardableResult func setHeight(_ id: some BatchBlock, value: some BatchArgument<Float>, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setHeight`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setInt(_:property:value:)-26t1c

```swift
@discardableResult func setInt(_ ids: [DesignBlockID], property: String, value: some BatchArgument<Int>) -> BatchResult<Void>
```

Queues `engine.block.setInt`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setInt(_:property:value:)-8ryn7

```swift
@discardableResult func setInt(_ id: some BatchBlock, property: String, value: Int) -> BatchResult<Void>
```

Queues `engine.block.setInt`. The batch runs it as that single call.

### setInt(_:property:value:)-9bbof

```swift
@discardableResult func setInt(_ id: some BatchBlock, property: String, value: some BatchArgument<Int>) -> BatchResult<Void>
```

Queues `engine.block.setInt`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setInt(_:property:value:)-9sx02

```swift
@discardableResult func setInt(_ ids: [DesignBlockID], property: String, value: Int) -> BatchResult<Void>
```

Queues `engine.block.setInt`. The batch runs it as that single call.

### setKind(_:kind:)-1qwo9

```swift
@discardableResult func setKind(_ id: some BatchBlock, kind: String) -> BatchResult<Void>
```

Queues `engine.block.setKind`. The batch runs it as that single call.

### setKind(_:kind:)-4f008

```swift
@discardableResult func setKind(_ ids: [DesignBlockID], kind: String) -> BatchResult<Void>
```

Queues `engine.block.setKind`. The batch runs it as that single call.

### setName(_:name:)-38ry7

```swift
@discardableResult func setName(_ ids: [DesignBlockID], name: String) -> BatchResult<Void>
```

Queues `engine.block.setName`. The batch runs it as that single call.

### setName(_:name:)-ewtr

```swift
@discardableResult func setName(_ id: some BatchBlock, name: String) -> BatchResult<Void>
```

Queues `engine.block.setName`. The batch runs it as that single call.

### setOpacity(_:value:)-10lio

```swift
@discardableResult func setOpacity(_ ids: [DesignBlockID], value opacity: Float) -> BatchResult<Void>
```

Queues `engine.block.setOpacity`. The batch runs it as that single call.

### setOpacity(_:value:)-3f8un

```swift
@discardableResult func setOpacity(_ id: some BatchBlock, value opacity: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setOpacity`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setOpacity(_:value:)-7i6oj

```swift
@discardableResult func setOpacity(_ ids: [DesignBlockID], value opacity: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setOpacity`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setOpacity(_:value:)-awyf

```swift
@discardableResult func setOpacity(_ id: some BatchBlock, value opacity: Float) -> BatchResult<Void>
```

Queues `engine.block.setOpacity`. The batch runs it as that single call.

### setPlaybackTime(_:time:)-3hnf4

```swift
@discardableResult func setPlaybackTime(_ ids: [DesignBlockID], time: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setPlaybackTime`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setPlaybackTime(_:time:)-4uh59

```swift
@discardableResult func setPlaybackTime(_ id: some BatchBlock, time: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setPlaybackTime`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setPlaybackTime(_:time:)-o7ff

```swift
@discardableResult func setPlaybackTime(_ id: some BatchBlock, time: Double) -> BatchResult<Void>
```

Queues `engine.block.setPlaybackTime`. The batch runs it as that single call.

### setPlaybackTime(_:time:)-zus9

```swift
@discardableResult func setPlaybackTime(_ ids: [DesignBlockID], time: Double) -> BatchResult<Void>
```

Queues `engine.block.setPlaybackTime`. The batch runs it as that single call.

### setPositionX(_:value:)-1o3uf

```swift
@discardableResult func setPositionX(_ ids: [DesignBlockID], value: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setPositionX`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setPositionX(_:value:)-72ass

```swift
@discardableResult func setPositionX(_ id: some BatchBlock, value: Float) -> BatchResult<Void>
```

Queues `engine.block.setPositionX`. The batch runs it as that single call.

### setPositionX(_:value:)-7ok4m

```swift
@discardableResult func setPositionX(_ ids: [DesignBlockID], value: Float) -> BatchResult<Void>
```

Queues `engine.block.setPositionX`. The batch runs it as that single call.

### setPositionX(_:value:)-8k6q0

```swift
@discardableResult func setPositionX(_ id: some BatchBlock, value: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setPositionX`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setPositionY(_:value:)-2ql1f

```swift
@discardableResult func setPositionY(_ ids: [DesignBlockID], value: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setPositionY`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setPositionY(_:value:)-60ps

```swift
@discardableResult func setPositionY(_ ids: [DesignBlockID], value: Float) -> BatchResult<Void>
```

Queues `engine.block.setPositionY`. The batch runs it as that single call.

### setPositionY(_:value:)-7srh2

```swift
@discardableResult func setPositionY(_ id: some BatchBlock, value: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setPositionY`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setPositionY(_:value:)-cwcq

```swift
@discardableResult func setPositionY(_ id: some BatchBlock, value: Float) -> BatchResult<Void>
```

Queues `engine.block.setPositionY`. The batch runs it as that single call.

### setRotation(_:radians:)-1wv0k

```swift
@discardableResult func setRotation(_ ids: [DesignBlockID], radians: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setRotation`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setRotation(_:radians:)-205g0

```swift
@discardableResult func setRotation(_ id: some BatchBlock, radians: Float) -> BatchResult<Void>
```

Queues `engine.block.setRotation`. The batch runs it as that single call.

### setRotation(_:radians:)-4n3no

```swift
@discardableResult func setRotation(_ id: some BatchBlock, radians: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setRotation`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setRotation(_:radians:)-933v8

```swift
@discardableResult func setRotation(_ ids: [DesignBlockID], radians: Float) -> BatchResult<Void>
```

Queues `engine.block.setRotation`. The batch runs it as that single call.

### setScopeEnabled(_:key:enabled:)-3uqjr

```swift
@discardableResult func setScopeEnabled(_ ids: [DesignBlockID], key: String, enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setScopeEnabled`. The batch runs it as that single call.

### setScopeEnabled(_:key:enabled:)-6xw6r

```swift
@discardableResult func setScopeEnabled(_ ids: [DesignBlockID], key: String, enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setScopeEnabled`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setScopeEnabled(_:key:enabled:)-7ho2z

```swift
@discardableResult func setScopeEnabled(_ id: some BatchBlock, key: String, enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setScopeEnabled`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setScopeEnabled(_:key:enabled:)-87rc

```swift
@discardableResult func setScopeEnabled(_ id: some BatchBlock, key: String, enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setScopeEnabled`. The batch runs it as that single call.

### setSelected(_:selected:)-61re2

```swift
@discardableResult func setSelected(_ id: some BatchBlock, selected: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setSelected`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setSelected(_:selected:)-7ko7m

```swift
@discardableResult func setSelected(_ id: some BatchBlock, selected: Bool) -> BatchResult<Void>
```

Queues `engine.block.setSelected`. The batch runs it as that single call.

### setSelected(_:selected:)-851yl

```swift
@discardableResult func setSelected(_ ids: [DesignBlockID], selected: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setSelected`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setSelected(_:selected:)-89zfz

```swift
@discardableResult func setSelected(_ ids: [DesignBlockID], selected: Bool) -> BatchResult<Void>
```

Queues `engine.block.setSelected`. The batch runs it as that single call.

### setShape(_:shape:)

```swift
@discardableResult func setShape(_ id: some BatchBlock, shape: some BatchBlock) -> BatchResult<Void>
```

Queues `engine.block.setShape`. The batch runs it as that single call.

### setString(_:property:value:)-36czg

```swift
@discardableResult func setString(_ ids: [DesignBlockID], property: String, value: String) -> BatchResult<Void>
```

Queues `engine.block.setString`. The batch runs it as that single call.

### setString(_:property:value:)-8cshw

```swift
@discardableResult func setString(_ id: some BatchBlock, property: String, value: String) -> BatchResult<Void>
```

Queues `engine.block.setString`. The batch runs it as that single call.

### setStrokeColor(_:color:)-20tvv

```swift
@discardableResult func setStrokeColor(_ ids: [DesignBlockID], color: Color) -> BatchResult<Void>
```

Queues `engine.block.setStrokeColor`. The batch runs it as that single call.

### setStrokeColor(_:color:)-9uhsg

```swift
@discardableResult func setStrokeColor(_ id: some BatchBlock, color: Color) -> BatchResult<Void>
```

Queues `engine.block.setStrokeColor`. The batch runs it as that single call.

### setStrokeEnabled(_:enabled:)-1tkl7

```swift
@discardableResult func setStrokeEnabled(_ id: some BatchBlock, enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setStrokeEnabled`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setStrokeEnabled(_:enabled:)-2ycpn

```swift
@discardableResult func setStrokeEnabled(_ id: some BatchBlock, enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setStrokeEnabled`. The batch runs it as that single call.

### setStrokeEnabled(_:enabled:)-35sdn

```swift
@discardableResult func setStrokeEnabled(_ ids: [DesignBlockID], enabled: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setStrokeEnabled`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setStrokeEnabled(_:enabled:)-5wsny

```swift
@discardableResult func setStrokeEnabled(_ ids: [DesignBlockID], enabled: Bool) -> BatchResult<Void>
```

Queues `engine.block.setStrokeEnabled`. The batch runs it as that single call.

### setStrokeWidth(_:width:)-1hnay

```swift
@discardableResult func setStrokeWidth(_ ids: [DesignBlockID], width: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setStrokeWidth`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setStrokeWidth(_:width:)-1u8f2

```swift
@discardableResult func setStrokeWidth(_ id: some BatchBlock, width: Float) -> BatchResult<Void>
```

Queues `engine.block.setStrokeWidth`. The batch runs it as that single call.

### setStrokeWidth(_:width:)-42irl

```swift
@discardableResult func setStrokeWidth(_ ids: [DesignBlockID], width: Float) -> BatchResult<Void>
```

Queues `engine.block.setStrokeWidth`. The batch runs it as that single call.

### setStrokeWidth(_:width:)-468xm

```swift
@discardableResult func setStrokeWidth(_ id: some BatchBlock, width: some BatchArgument<Float>) -> BatchResult<Void>
```

Queues `engine.block.setStrokeWidth`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTimeOffset(_:offset:)-4jxgz

```swift
@discardableResult func setTimeOffset(_ id: some BatchBlock, offset: Double) -> BatchResult<Void>
```

Queues `engine.block.setTimeOffset`. The batch runs it as that single call.

### setTimeOffset(_:offset:)-4x3on

```swift
@discardableResult func setTimeOffset(_ ids: [DesignBlockID], offset: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setTimeOffset`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTimeOffset(_:offset:)-cs39

```swift
@discardableResult func setTimeOffset(_ id: some BatchBlock, offset: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setTimeOffset`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTimeOffset(_:offset:)-r02e

```swift
@discardableResult func setTimeOffset(_ ids: [DesignBlockID], offset: Double) -> BatchResult<Void>
```

Queues `engine.block.setTimeOffset`. The batch runs it as that single call.

### setTransformLocked(_:locked:)-2ydeh

```swift
@discardableResult func setTransformLocked(_ id: some BatchBlock, locked: Bool) -> BatchResult<Void>
```

Queues `engine.block.setTransformLocked`. The batch runs it as that single call.

### setTransformLocked(_:locked:)-32pam

```swift
@discardableResult func setTransformLocked(_ ids: [DesignBlockID], locked: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setTransformLocked`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTransformLocked(_:locked:)-45knu

```swift
@discardableResult func setTransformLocked(_ ids: [DesignBlockID], locked: Bool) -> BatchResult<Void>
```

Queues `engine.block.setTransformLocked`. The batch runs it as that single call.

### setTransformLocked(_:locked:)-4f53c

```swift
@discardableResult func setTransformLocked(_ id: some BatchBlock, locked: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setTransformLocked`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTrimLength(_:length:)-22r5x

```swift
@discardableResult func setTrimLength(_ ids: [DesignBlockID], length: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setTrimLength`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTrimLength(_:length:)-2yuj3

```swift
@discardableResult func setTrimLength(_ id: some BatchBlock, length: Double) -> BatchResult<Void>
```

Queues `engine.block.setTrimLength`. The batch runs it as that single call.

### setTrimLength(_:length:)-3cz5y

```swift
@discardableResult func setTrimLength(_ ids: [DesignBlockID], length: Double) -> BatchResult<Void>
```

Queues `engine.block.setTrimLength`. The batch runs it as that single call.

### setTrimLength(_:length:)-75qdl

```swift
@discardableResult func setTrimLength(_ id: some BatchBlock, length: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setTrimLength`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTrimOffset(_:offset:)-10mv0

```swift
@discardableResult func setTrimOffset(_ id: some BatchBlock, offset: Double) -> BatchResult<Void>
```

Queues `engine.block.setTrimOffset`. The batch runs it as that single call.

### setTrimOffset(_:offset:)-1yk63

```swift
@discardableResult func setTrimOffset(_ id: some BatchBlock, offset: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setTrimOffset`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTrimOffset(_:offset:)-3idlq

```swift
@discardableResult func setTrimOffset(_ ids: [DesignBlockID], offset: some BatchArgument<Double>) -> BatchResult<Void>
```

Queues `engine.block.setTrimOffset`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setTrimOffset(_:offset:)-9lg58

```swift
@discardableResult func setTrimOffset(_ ids: [DesignBlockID], offset: Double) -> BatchResult<Void>
```

Queues `engine.block.setTrimOffset`. The batch runs it as that single call.

### setVisible(_:visible:)-1qp6e

```swift
@discardableResult func setVisible(_ ids: [DesignBlockID], visible: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setVisible`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setVisible(_:visible:)-47dmt

```swift
@discardableResult func setVisible(_ id: some BatchBlock, visible: some BatchArgument<Bool>) -> BatchResult<Void>
```

Queues `engine.block.setVisible`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setVisible(_:visible:)-6781s

```swift
@discardableResult func setVisible(_ ids: [DesignBlockID], visible: Bool) -> BatchResult<Void>
```

Queues `engine.block.setVisible`. The batch runs it as that single call.

### setVisible(_:visible:)-9caw3

```swift
@discardableResult func setVisible(_ id: some BatchBlock, visible: Bool) -> BatchResult<Void>
```

Queues `engine.block.setVisible`. The batch runs it as that single call.

### setWidth(_:value:maintainCrop:)-3yovo

```swift
@discardableResult func setWidth(_ ids: [DesignBlockID], value: Float, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setWidth`. The batch runs it as that single call.

### setWidth(_:value:maintainCrop:)-5pcmh

```swift
@discardableResult func setWidth(_ id: some BatchBlock, value: some BatchArgument<Float>, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setWidth`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### setWidth(_:value:maintainCrop:)-739sp

```swift
@discardableResult func setWidth(_ id: some BatchBlock, value: Float, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setWidth`. The batch runs it as that single call.

### setWidth(_:value:maintainCrop:)-8j6wa

```swift
@discardableResult func setWidth(_ ids: [DesignBlockID], value: some BatchArgument<Float>, maintainCrop: Bool = false) -> BatchResult<Void>
```

Queues `engine.block.setWidth`, with values or placeholders of a prepared batch. The batch runs it as that single call.

### supportsFill(_:)

```swift
func supportsFill(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.supportsFill`. The batch runs it as that single call.

### supportsStroke(_:)

```swift
func supportsStroke(_ id: some BatchBlock) -> BatchResult<Bool>
```

Queues `engine.block.supportsStroke`. The batch runs it as that single call.
