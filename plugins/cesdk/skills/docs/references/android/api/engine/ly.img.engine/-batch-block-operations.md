# BatchBlockOperations

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

The BlockApi calls that a batch queues. Each one has the name and the parameters of its single call. A block parameter also takes the BatchResult of an earlier call of the same batch that returns a block. In a prepared batch, a block or fixed-width parameter also takes a BatchParam.

```kotlin
class BatchBlockOperations
```


## Members

### appendChild

```kotlin
fun appendChild(parent: DesignBlock, child: DesignBlock): BatchResult<Unit>
```

```kotlin
fun appendChild(parent: DesignBlock, child: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

```kotlin
fun appendChild(parent: BatchValue<out DesignBlock?>, child: DesignBlock): BatchResult<Unit>
```

```kotlin
fun appendChild(parent: BatchValue<out DesignBlock?>, child: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

Queues BlockApi.appendChild, which the batch runs as the single call.

### createFill

```kotlin
fun createFill(fillType: FillType): BatchResult<DesignBlock>
```

Queues BlockApi.createFill, which the batch runs as the single call.

### createShape

```kotlin
fun createShape(type: ShapeType): BatchResult<DesignBlock>
```

Queues BlockApi.createShape, which the batch runs as the single call.

### create

```kotlin
fun create(blockType: DesignBlockType): BatchResult<DesignBlock>
```

Queues BlockApi.create, which the batch runs as the single call.

### destroy

```kotlin
fun destroy(block: DesignBlock): BatchResult<Unit>
```

```kotlin
fun destroy(block: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

```kotlin
fun destroy(blocks: List<DesignBlock>): BatchResult<Unit>
```

Queues BlockApi.destroy, which the batch runs as the single call.

### duplicate

```kotlin
fun duplicate(block: DesignBlock, attachToParent: Boolean = true): BatchResult<DesignBlock>
```

```kotlin
fun duplicate(block: DesignBlock, attachToParent: BatchParam<Boolean>): BatchResult<DesignBlock>
```

```kotlin
fun duplicate(block: BatchValue<out DesignBlock?>, attachToParent: Boolean = true): BatchResult<DesignBlock>
```

```kotlin
fun duplicate(block: BatchValue<out DesignBlock?>, attachToParent: BatchParam<Boolean>): BatchResult<DesignBlock>
```

```kotlin
fun duplicate(blocks: List<DesignBlock>, attachToParent: Boolean = true): BatchResult<List<DesignBlock>>
```

```kotlin
fun duplicate(blocks: List<DesignBlock>, attachToParent: BatchParam<Boolean>): BatchResult<List<DesignBlock>>
```

Queues BlockApi.duplicate, which the batch runs as the single call.

### findAllProperties

```kotlin
fun findAllProperties(block: DesignBlock): BatchResult<List<String>>
```

```kotlin
fun findAllProperties(block: BatchValue<out DesignBlock?>): BatchResult<List<String>>
```

Queues BlockApi.findAllProperties, which the batch runs as the single call.

### findAllSelected

```kotlin
fun findAllSelected(): BatchResult<List<DesignBlock>>
```

Queues BlockApi.findAllSelected, which the batch runs as the single call.

### findByName

```kotlin
fun findByName(name: String): BatchResult<List<DesignBlock>>
```

Queues BlockApi.findByName, which the batch runs as the single call.

### findByType

```kotlin
fun findByType(type: DesignBlockType): BatchResult<List<DesignBlock>>
```

```kotlin
fun findByType(type: ShapeType): BatchResult<List<DesignBlock>>
```

```kotlin
fun findByType(type: EffectType): BatchResult<List<DesignBlock>>
```

```kotlin
fun findByType(type: BlurType): BatchResult<List<DesignBlock>>
```

```kotlin
fun findByType(type: TextAnimatorType): BatchResult<List<DesignBlock>>
```

```kotlin
fun findByType(type: MaskType): BatchResult<List<DesignBlock>>
```

```kotlin
fun findByType(type: ModifierType): BatchResult<List<DesignBlock>>
```

Queues BlockApi.findByType, which the batch runs as the single call.

### getAVResourceTotalDuration

```kotlin
fun getAVResourceTotalDuration(block: DesignBlock): BatchResult<Double>
```

```kotlin
fun getAVResourceTotalDuration(block: BatchValue<out DesignBlock?>): BatchResult<Double>
```

Queues BlockApi.getAVResourceTotalDuration, which the batch runs as the single call.

### getBoolean

```kotlin
fun getBoolean(block: DesignBlock, property: String): BatchResult<Boolean>
```

```kotlin
fun getBoolean(block: BatchValue<out DesignBlock?>, property: String): BatchResult<Boolean>
```

Queues BlockApi.getBoolean, which the batch runs as the single call.

### getChildren

```kotlin
fun getChildren(block: DesignBlock): BatchResult<List<DesignBlock>>
```

```kotlin
fun getChildren(block: BatchValue<out DesignBlock?>): BatchResult<List<DesignBlock>>
```

Queues BlockApi.getChildren, which the batch runs as the single call.

### getColor

```kotlin
fun getColor(block: DesignBlock, property: String): BatchResult<Color>
```

```kotlin
fun getColor(block: BatchValue<out DesignBlock?>, property: String): BatchResult<Color>
```

Queues BlockApi.getColor, which the batch runs as the single call.

### getDouble

```kotlin
fun getDouble(block: DesignBlock, property: String): BatchResult<Double>
```

```kotlin
fun getDouble(block: BatchValue<out DesignBlock?>, property: String): BatchResult<Double>
```

Queues BlockApi.getDouble, which the batch runs as the single call.

### getDuration

```kotlin
fun getDuration(block: DesignBlock): BatchResult<Double>
```

```kotlin
fun getDuration(block: BatchValue<out DesignBlock?>): BatchResult<Double>
```

Queues BlockApi.getDuration, which the batch runs as the single call.

### getEnum

```kotlin
fun getEnum(block: DesignBlock, property: String): BatchResult<String>
```

```kotlin
fun getEnum(block: BatchValue<out DesignBlock?>, property: String): BatchResult<String>
```

Queues BlockApi.getEnum, which the batch runs as the single call.

### getFill

```kotlin
fun getFill(block: DesignBlock): BatchResult<DesignBlock?>
```

```kotlin
fun getFill(block: BatchValue<out DesignBlock?>): BatchResult<DesignBlock?>
```

Queues BlockApi.getFill, which the batch runs as the single call.

### getFloat

```kotlin
fun getFloat(block: DesignBlock, property: String): BatchResult<Float>
```

```kotlin
fun getFloat(block: BatchValue<out DesignBlock?>, property: String): BatchResult<Float>
```

Queues BlockApi.getFloat, which the batch runs as the single call.

### getFrameHeight

```kotlin
fun getFrameHeight(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getFrameHeight(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getFrameHeight, which the batch runs as the single call.

### getFrameWidth

```kotlin
fun getFrameWidth(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getFrameWidth(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getFrameWidth, which the batch runs as the single call.

### getFrameX

```kotlin
fun getFrameX(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getFrameX(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getFrameX, which the batch runs as the single call.

### getFrameY

```kotlin
fun getFrameY(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getFrameY(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getFrameY, which the batch runs as the single call.

### getGlobalBoundingBoxHeight

```kotlin
fun getGlobalBoundingBoxHeight(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getGlobalBoundingBoxHeight(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getGlobalBoundingBoxHeight, which the batch runs as the single call.

### getGlobalBoundingBoxWidth

```kotlin
fun getGlobalBoundingBoxWidth(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getGlobalBoundingBoxWidth(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getGlobalBoundingBoxWidth, which the batch runs as the single call.

### getGlobalBoundingBoxX

```kotlin
fun getGlobalBoundingBoxX(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getGlobalBoundingBoxX(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getGlobalBoundingBoxX, which the batch runs as the single call.

### getGlobalBoundingBoxY

```kotlin
fun getGlobalBoundingBoxY(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getGlobalBoundingBoxY(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getGlobalBoundingBoxY, which the batch runs as the single call.

### getHeight

```kotlin
fun getHeight(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getHeight(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getHeight, which the batch runs as the single call.

### getInt

```kotlin
fun getInt(block: DesignBlock, property: String): BatchResult<Int>
```

```kotlin
fun getInt(block: BatchValue<out DesignBlock?>, property: String): BatchResult<Int>
```

Queues BlockApi.getInt, which the batch runs as the single call.

### getKind

```kotlin
fun getKind(block: DesignBlock): BatchResult<String>
```

```kotlin
fun getKind(block: BatchValue<out DesignBlock?>): BatchResult<String>
```

Queues BlockApi.getKind, which the batch runs as the single call.

### getName

```kotlin
fun getName(block: DesignBlock): BatchResult<String>
```

```kotlin
fun getName(block: BatchValue<out DesignBlock?>): BatchResult<String>
```

Queues BlockApi.getName, which the batch runs as the single call.

### getOpacity

```kotlin
fun getOpacity(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getOpacity(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getOpacity, which the batch runs as the single call.

### getParent

```kotlin
fun getParent(block: DesignBlock): BatchResult<DesignBlock?>
```

```kotlin
fun getParent(block: BatchValue<out DesignBlock?>): BatchResult<DesignBlock?>
```

Queues BlockApi.getParent, which the batch runs as the single call.

### getPlaybackSpeed

```kotlin
fun getPlaybackSpeed(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getPlaybackSpeed(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getPlaybackSpeed, which the batch runs as the single call.

### getPlaybackTime

```kotlin
fun getPlaybackTime(block: DesignBlock): BatchResult<Double>
```

```kotlin
fun getPlaybackTime(block: BatchValue<out DesignBlock?>): BatchResult<Double>
```

Queues BlockApi.getPlaybackTime, which the batch runs as the single call.

### getPositionX

```kotlin
fun getPositionX(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getPositionX(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getPositionX, which the batch runs as the single call.

### getPositionY

```kotlin
fun getPositionY(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getPositionY(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getPositionY, which the batch runs as the single call.

### getRotation

```kotlin
fun getRotation(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getRotation(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getRotation, which the batch runs as the single call.

### getShape

```kotlin
fun getShape(block: DesignBlock): BatchResult<DesignBlock?>
```

```kotlin
fun getShape(block: BatchValue<out DesignBlock?>): BatchResult<DesignBlock?>
```

Queues BlockApi.getShape, which the batch runs as the single call.

### getString

```kotlin
fun getString(block: DesignBlock, property: String): BatchResult<String>
```

```kotlin
fun getString(block: BatchValue<out DesignBlock?>, property: String): BatchResult<String>
```

Queues BlockApi.getString, which the batch runs as the single call.

### getStrokeColor

```kotlin
fun getStrokeColor(block: DesignBlock): BatchResult<Color>
```

```kotlin
fun getStrokeColor(block: BatchValue<out DesignBlock?>): BatchResult<Color>
```

Queues BlockApi.getStrokeColor, which the batch runs as the single call.

### getStrokeWidth

```kotlin
fun getStrokeWidth(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getStrokeWidth(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getStrokeWidth, which the batch runs as the single call.

### getTimeOffset

```kotlin
fun getTimeOffset(block: DesignBlock): BatchResult<Double>
```

```kotlin
fun getTimeOffset(block: BatchValue<out DesignBlock?>): BatchResult<Double>
```

Queues BlockApi.getTimeOffset, which the batch runs as the single call.

### getTrimLength

```kotlin
fun getTrimLength(block: DesignBlock): BatchResult<Double>
```

```kotlin
fun getTrimLength(block: BatchValue<out DesignBlock?>): BatchResult<Double>
```

Queues BlockApi.getTrimLength, which the batch runs as the single call.

### getTrimOffset

```kotlin
fun getTrimOffset(block: DesignBlock): BatchResult<Double>
```

```kotlin
fun getTrimOffset(block: BatchValue<out DesignBlock?>): BatchResult<Double>
```

Queues BlockApi.getTrimOffset, which the batch runs as the single call.

### getType

```kotlin
fun getType(block: DesignBlock): BatchResult<String>
```

```kotlin
fun getType(block: BatchValue<out DesignBlock?>): BatchResult<String>
```

Queues BlockApi.getType, which the batch runs as the single call.

### getUUID

```kotlin
fun getUUID(block: DesignBlock): BatchResult<String>
```

```kotlin
fun getUUID(block: BatchValue<out DesignBlock?>): BatchResult<String>
```

Queues BlockApi.getUUID, which the batch runs as the single call.

### getWidth

```kotlin
fun getWidth(block: DesignBlock): BatchResult<Float>
```

```kotlin
fun getWidth(block: BatchValue<out DesignBlock?>): BatchResult<Float>
```

Queues BlockApi.getWidth, which the batch runs as the single call.

### insertChild

```kotlin
fun insertChild(parent: DesignBlock, child: DesignBlock, index: Int): BatchResult<Unit>
```

```kotlin
fun insertChild(parent: DesignBlock, child: DesignBlock, index: BatchParam<Int>): BatchResult<Unit>
```

```kotlin
fun insertChild(parent: DesignBlock, child: BatchValue<out DesignBlock?>, index: Int): BatchResult<Unit>
```

```kotlin
fun insertChild(parent: DesignBlock, child: BatchValue<out DesignBlock?>, index: BatchParam<Int>): BatchResult<Unit>
```

```kotlin
fun insertChild(parent: BatchValue<out DesignBlock?>, child: DesignBlock, index: Int): BatchResult<Unit>
```

```kotlin
fun insertChild(parent: BatchValue<out DesignBlock?>, child: DesignBlock, index: BatchParam<Int>): BatchResult<Unit>
```

```kotlin
fun insertChild(parent: BatchValue<out DesignBlock?>, child: BatchValue<out DesignBlock?>, index: Int): BatchResult<Unit>
```

```kotlin
fun insertChild(parent: BatchValue<out DesignBlock?>, child: BatchValue<out DesignBlock?>, index: BatchParam<Int>): BatchResult<Unit>
```

Queues BlockApi.insertChild, which the batch runs as the single call.

### isAllowedByScope

```kotlin
fun isAllowedByScope(block: DesignBlock, key: String): BatchResult<Boolean>
```

```kotlin
fun isAllowedByScope(block: BatchValue<out DesignBlock?>, key: String): BatchResult<Boolean>
```

Queues BlockApi.isAllowedByScope, which the batch runs as the single call.

### isClipped

```kotlin
fun isClipped(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isClipped(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isClipped, which the batch runs as the single call.

### isFillEnabled

```kotlin
fun isFillEnabled(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isFillEnabled(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isFillEnabled, which the batch runs as the single call.

### isIncludedInExport

```kotlin
fun isIncludedInExport(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isIncludedInExport(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isIncludedInExport, which the batch runs as the single call.

### isLooping

```kotlin
fun isLooping(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isLooping(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isLooping, which the batch runs as the single call.

### isPageDurationSource

```kotlin
fun isPageDurationSource(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isPageDurationSource(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isPageDurationSource, which the batch runs as the single call.

### isScopeEnabled

```kotlin
fun isScopeEnabled(block: DesignBlock, key: String): BatchResult<Boolean>
```

```kotlin
fun isScopeEnabled(block: BatchValue<out DesignBlock?>, key: String): BatchResult<Boolean>
```

Queues BlockApi.isScopeEnabled, which the batch runs as the single call.

### isSelected

```kotlin
fun isSelected(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isSelected(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isSelected, which the batch runs as the single call.

### isStrokeEnabled

```kotlin
fun isStrokeEnabled(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isStrokeEnabled(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isStrokeEnabled, which the batch runs as the single call.

### isTransformLocked

```kotlin
fun isTransformLocked(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isTransformLocked(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isTransformLocked, which the batch runs as the single call.

### isValid

```kotlin
fun isValid(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isValid(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isValid, which the batch runs as the single call.

### isVisible

```kotlin
fun isVisible(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun isVisible(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.isVisible, which the batch runs as the single call.

### select

```kotlin
fun select(block: DesignBlock): BatchResult<Unit>
```

```kotlin
fun select(block: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

Queues BlockApi.select, which the batch runs as the single call.

### setAlwaysOnTop

```kotlin
fun setAlwaysOnTop(block: DesignBlock, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setAlwaysOnTop(block: DesignBlock, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setAlwaysOnTop(block: BatchValue<out DesignBlock?>, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setAlwaysOnTop(block: BatchValue<out DesignBlock?>, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setAlwaysOnTop(blocks: List<DesignBlock>, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setAlwaysOnTop(blocks: List<DesignBlock>, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setAlwaysOnTop, which the batch runs as the single call.

### setBoolean

```kotlin
fun setBoolean(block: DesignBlock, property: String, value: Boolean): BatchResult<Unit>
```

```kotlin
fun setBoolean(block: DesignBlock, property: String, value: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setBoolean(block: BatchValue<out DesignBlock?>, property: String, value: Boolean): BatchResult<Unit>
```

```kotlin
fun setBoolean(block: BatchValue<out DesignBlock?>, property: String, value: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setBoolean(blocks: List<DesignBlock>, property: String, value: Boolean): BatchResult<Unit>
```

```kotlin
fun setBoolean(blocks: List<DesignBlock>, property: String, value: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setBoolean, which the batch runs as the single call.

### setClipped

```kotlin
fun setClipped(block: DesignBlock, clipped: Boolean): BatchResult<Unit>
```

```kotlin
fun setClipped(block: DesignBlock, clipped: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setClipped(block: BatchValue<out DesignBlock?>, clipped: Boolean): BatchResult<Unit>
```

```kotlin
fun setClipped(block: BatchValue<out DesignBlock?>, clipped: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setClipped(blocks: List<DesignBlock>, clipped: Boolean): BatchResult<Unit>
```

```kotlin
fun setClipped(blocks: List<DesignBlock>, clipped: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setClipped, which the batch runs as the single call.

### setColor

```kotlin
fun setColor(block: DesignBlock, property: String, value: Color): BatchResult<Unit>
```

```kotlin
fun setColor(block: BatchValue<out DesignBlock?>, property: String, value: Color): BatchResult<Unit>
```

```kotlin
fun setColor(blocks: List<DesignBlock>, property: String, value: Color): BatchResult<Unit>
```

Queues BlockApi.setColor, which the batch runs as the single call.

### setDouble

```kotlin
fun setDouble(block: DesignBlock, property: String, value: Double): BatchResult<Unit>
```

```kotlin
fun setDouble(block: DesignBlock, property: String, value: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setDouble(block: BatchValue<out DesignBlock?>, property: String, value: Double): BatchResult<Unit>
```

```kotlin
fun setDouble(block: BatchValue<out DesignBlock?>, property: String, value: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setDouble(blocks: List<DesignBlock>, property: String, value: Double): BatchResult<Unit>
```

```kotlin
fun setDouble(blocks: List<DesignBlock>, property: String, value: BatchParam<Double>): BatchResult<Unit>
```

Queues BlockApi.setDouble, which the batch runs as the single call.

### setDuration

```kotlin
fun setDuration(block: DesignBlock, duration: Double): BatchResult<Unit>
```

```kotlin
fun setDuration(block: DesignBlock, duration: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setDuration(block: BatchValue<out DesignBlock?>, duration: Double): BatchResult<Unit>
```

```kotlin
fun setDuration(block: BatchValue<out DesignBlock?>, duration: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setDuration(blocks: List<DesignBlock>, duration: Double): BatchResult<Unit>
```

```kotlin
fun setDuration(blocks: List<DesignBlock>, duration: BatchParam<Double>): BatchResult<Unit>
```

Queues BlockApi.setDuration, which the batch runs as the single call.

### setEnum

```kotlin
fun setEnum(block: DesignBlock, property: String, value: String): BatchResult<Unit>
```

```kotlin
fun setEnum(block: BatchValue<out DesignBlock?>, property: String, value: String): BatchResult<Unit>
```

```kotlin
fun setEnum(blocks: List<DesignBlock>, property: String, value: String): BatchResult<Unit>
```

Queues BlockApi.setEnum, which the batch runs as the single call.

### setFillEnabled

```kotlin
fun setFillEnabled(block: DesignBlock, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setFillEnabled(block: DesignBlock, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setFillEnabled(block: BatchValue<out DesignBlock?>, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setFillEnabled(block: BatchValue<out DesignBlock?>, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setFillEnabled(blocks: List<DesignBlock>, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setFillEnabled(blocks: List<DesignBlock>, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setFillEnabled, which the batch runs as the single call.

### setFill

```kotlin
fun setFill(block: DesignBlock, fill: DesignBlock): BatchResult<Unit>
```

```kotlin
fun setFill(block: DesignBlock, fill: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

```kotlin
fun setFill(block: BatchValue<out DesignBlock?>, fill: DesignBlock): BatchResult<Unit>
```

```kotlin
fun setFill(block: BatchValue<out DesignBlock?>, fill: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

Queues BlockApi.setFill, which the batch runs as the single call.

### setFloat

```kotlin
fun setFloat(block: DesignBlock, property: String, value: Float): BatchResult<Unit>
```

```kotlin
fun setFloat(block: DesignBlock, property: String, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setFloat(block: BatchValue<out DesignBlock?>, property: String, value: Float): BatchResult<Unit>
```

```kotlin
fun setFloat(block: BatchValue<out DesignBlock?>, property: String, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setFloat(blocks: List<DesignBlock>, property: String, value: Float): BatchResult<Unit>
```

```kotlin
fun setFloat(blocks: List<DesignBlock>, property: String, value: BatchParam<Float>): BatchResult<Unit>
```

Queues BlockApi.setFloat, which the batch runs as the single call.

### setHeight

```kotlin
fun setHeight(block: DesignBlock, value: Float, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setHeight(block: DesignBlock, value: Float, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setHeight(block: DesignBlock, value: BatchParam<Float>, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setHeight(block: DesignBlock, value: BatchParam<Float>, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setHeight(block: BatchValue<out DesignBlock?>, value: Float, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setHeight(block: BatchValue<out DesignBlock?>, value: Float, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setHeight(block: BatchValue<out DesignBlock?>, value: BatchParam<Float>, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setHeight(block: BatchValue<out DesignBlock?>, value: BatchParam<Float>, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setHeight(blocks: List<DesignBlock>, value: Float, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setHeight(blocks: List<DesignBlock>, value: Float, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setHeight(blocks: List<DesignBlock>, value: BatchParam<Float>, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setHeight(blocks: List<DesignBlock>, value: BatchParam<Float>, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setHeight, which the batch runs as the single call.

### setInt

```kotlin
fun setInt(block: DesignBlock, property: String, value: Int): BatchResult<Unit>
```

```kotlin
fun setInt(block: DesignBlock, property: String, value: BatchParam<Int>): BatchResult<Unit>
```

```kotlin
fun setInt(block: BatchValue<out DesignBlock?>, property: String, value: Int): BatchResult<Unit>
```

```kotlin
fun setInt(block: BatchValue<out DesignBlock?>, property: String, value: BatchParam<Int>): BatchResult<Unit>
```

```kotlin
fun setInt(blocks: List<DesignBlock>, property: String, value: Int): BatchResult<Unit>
```

```kotlin
fun setInt(blocks: List<DesignBlock>, property: String, value: BatchParam<Int>): BatchResult<Unit>
```

Queues BlockApi.setInt, which the batch runs as the single call.

### setKind

```kotlin
fun setKind(block: DesignBlock, kind: String): BatchResult<Unit>
```

```kotlin
fun setKind(block: BatchValue<out DesignBlock?>, kind: String): BatchResult<Unit>
```

```kotlin
fun setKind(blocks: List<DesignBlock>, kind: String): BatchResult<Unit>
```

Queues BlockApi.setKind, which the batch runs as the single call.

### setName

```kotlin
fun setName(block: DesignBlock, name: String): BatchResult<Unit>
```

```kotlin
fun setName(block: BatchValue<out DesignBlock?>, name: String): BatchResult<Unit>
```

```kotlin
fun setName(blocks: List<DesignBlock>, name: String): BatchResult<Unit>
```

Queues BlockApi.setName, which the batch runs as the single call.

### setOpacity

```kotlin
fun setOpacity(block: DesignBlock, @FloatRange(from = 0.0, to = 1.0)value: Float): BatchResult<Unit>
```

```kotlin
fun setOpacity(block: DesignBlock, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setOpacity(block: BatchValue<out DesignBlock?>, @FloatRange(from = 0.0, to = 1.0)value: Float): BatchResult<Unit>
```

```kotlin
fun setOpacity(block: BatchValue<out DesignBlock?>, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setOpacity(blocks: List<DesignBlock>, @FloatRange(from = 0.0, to = 1.0)value: Float): BatchResult<Unit>
```

```kotlin
fun setOpacity(blocks: List<DesignBlock>, value: BatchParam<Float>): BatchResult<Unit>
```

Queues BlockApi.setOpacity, which the batch runs as the single call.

### setPlaybackTime

```kotlin
fun setPlaybackTime(block: DesignBlock, time: Double): BatchResult<Unit>
```

```kotlin
fun setPlaybackTime(block: DesignBlock, time: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setPlaybackTime(block: BatchValue<out DesignBlock?>, time: Double): BatchResult<Unit>
```

```kotlin
fun setPlaybackTime(block: BatchValue<out DesignBlock?>, time: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setPlaybackTime(blocks: List<DesignBlock>, time: Double): BatchResult<Unit>
```

```kotlin
fun setPlaybackTime(blocks: List<DesignBlock>, time: BatchParam<Double>): BatchResult<Unit>
```

Queues BlockApi.setPlaybackTime, which the batch runs as the single call.

### setPositionX

```kotlin
fun setPositionX(block: DesignBlock, value: Float): BatchResult<Unit>
```

```kotlin
fun setPositionX(block: DesignBlock, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setPositionX(block: BatchValue<out DesignBlock?>, value: Float): BatchResult<Unit>
```

```kotlin
fun setPositionX(block: BatchValue<out DesignBlock?>, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setPositionX(blocks: List<DesignBlock>, value: Float): BatchResult<Unit>
```

```kotlin
fun setPositionX(blocks: List<DesignBlock>, value: BatchParam<Float>): BatchResult<Unit>
```

Queues BlockApi.setPositionX, which the batch runs as the single call.

### setPositionY

```kotlin
fun setPositionY(block: DesignBlock, value: Float): BatchResult<Unit>
```

```kotlin
fun setPositionY(block: DesignBlock, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setPositionY(block: BatchValue<out DesignBlock?>, value: Float): BatchResult<Unit>
```

```kotlin
fun setPositionY(block: BatchValue<out DesignBlock?>, value: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setPositionY(blocks: List<DesignBlock>, value: Float): BatchResult<Unit>
```

```kotlin
fun setPositionY(blocks: List<DesignBlock>, value: BatchParam<Float>): BatchResult<Unit>
```

Queues BlockApi.setPositionY, which the batch runs as the single call.

### setRotation

```kotlin
fun setRotation(block: DesignBlock, radians: Float): BatchResult<Unit>
```

```kotlin
fun setRotation(block: DesignBlock, radians: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setRotation(block: BatchValue<out DesignBlock?>, radians: Float): BatchResult<Unit>
```

```kotlin
fun setRotation(block: BatchValue<out DesignBlock?>, radians: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setRotation(blocks: List<DesignBlock>, radians: Float): BatchResult<Unit>
```

```kotlin
fun setRotation(blocks: List<DesignBlock>, radians: BatchParam<Float>): BatchResult<Unit>
```

Queues BlockApi.setRotation, which the batch runs as the single call.

### setScopeEnabled

```kotlin
fun setScopeEnabled(block: DesignBlock, key: String, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setScopeEnabled(block: DesignBlock, key: String, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setScopeEnabled(block: BatchValue<out DesignBlock?>, key: String, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setScopeEnabled(block: BatchValue<out DesignBlock?>, key: String, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setScopeEnabled(blocks: List<DesignBlock>, key: String, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setScopeEnabled(blocks: List<DesignBlock>, key: String, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setScopeEnabled, which the batch runs as the single call.

### setSelected

```kotlin
fun setSelected(block: DesignBlock, selected: Boolean): BatchResult<Unit>
```

```kotlin
fun setSelected(block: DesignBlock, selected: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setSelected(block: BatchValue<out DesignBlock?>, selected: Boolean): BatchResult<Unit>
```

```kotlin
fun setSelected(block: BatchValue<out DesignBlock?>, selected: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setSelected(blocks: List<DesignBlock>, selected: Boolean): BatchResult<Unit>
```

```kotlin
fun setSelected(blocks: List<DesignBlock>, selected: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setSelected, which the batch runs as the single call.

### setShape

```kotlin
fun setShape(block: DesignBlock, shape: DesignBlock): BatchResult<Unit>
```

```kotlin
fun setShape(block: DesignBlock, shape: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

```kotlin
fun setShape(block: BatchValue<out DesignBlock?>, shape: DesignBlock): BatchResult<Unit>
```

```kotlin
fun setShape(block: BatchValue<out DesignBlock?>, shape: BatchValue<out DesignBlock?>): BatchResult<Unit>
```

Queues BlockApi.setShape, which the batch runs as the single call.

### setString

```kotlin
fun setString(block: DesignBlock, property: String, value: String): BatchResult<Unit>
```

```kotlin
fun setString(block: BatchValue<out DesignBlock?>, property: String, value: String): BatchResult<Unit>
```

```kotlin
fun setString(blocks: List<DesignBlock>, property: String, value: String): BatchResult<Unit>
```

Queues BlockApi.setString, which the batch runs as the single call.

### setStrokeColor

```kotlin
fun setStrokeColor(block: DesignBlock, color: Color): BatchResult<Unit>
```

```kotlin
fun setStrokeColor(block: BatchValue<out DesignBlock?>, color: Color): BatchResult<Unit>
```

```kotlin
fun setStrokeColor(blocks: List<DesignBlock>, color: Color): BatchResult<Unit>
```

Queues BlockApi.setStrokeColor, which the batch runs as the single call.

### setStrokeEnabled

```kotlin
fun setStrokeEnabled(block: DesignBlock, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setStrokeEnabled(block: DesignBlock, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setStrokeEnabled(block: BatchValue<out DesignBlock?>, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setStrokeEnabled(block: BatchValue<out DesignBlock?>, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setStrokeEnabled(blocks: List<DesignBlock>, enabled: Boolean): BatchResult<Unit>
```

```kotlin
fun setStrokeEnabled(blocks: List<DesignBlock>, enabled: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setStrokeEnabled, which the batch runs as the single call.

### setStrokeWidth

```kotlin
fun setStrokeWidth(block: DesignBlock, width: Float): BatchResult<Unit>
```

```kotlin
fun setStrokeWidth(block: DesignBlock, width: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setStrokeWidth(block: BatchValue<out DesignBlock?>, width: Float): BatchResult<Unit>
```

```kotlin
fun setStrokeWidth(block: BatchValue<out DesignBlock?>, width: BatchParam<Float>): BatchResult<Unit>
```

```kotlin
fun setStrokeWidth(blocks: List<DesignBlock>, width: Float): BatchResult<Unit>
```

```kotlin
fun setStrokeWidth(blocks: List<DesignBlock>, width: BatchParam<Float>): BatchResult<Unit>
```

Queues BlockApi.setStrokeWidth, which the batch runs as the single call.

### setTimeOffset

```kotlin
fun setTimeOffset(block: DesignBlock, offset: Double): BatchResult<Unit>
```

```kotlin
fun setTimeOffset(block: DesignBlock, offset: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setTimeOffset(block: BatchValue<out DesignBlock?>, offset: Double): BatchResult<Unit>
```

```kotlin
fun setTimeOffset(block: BatchValue<out DesignBlock?>, offset: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setTimeOffset(blocks: List<DesignBlock>, offset: Double): BatchResult<Unit>
```

```kotlin
fun setTimeOffset(blocks: List<DesignBlock>, offset: BatchParam<Double>): BatchResult<Unit>
```

Queues BlockApi.setTimeOffset, which the batch runs as the single call.

### setTransformLocked

```kotlin
fun setTransformLocked(block: DesignBlock, locked: Boolean): BatchResult<Unit>
```

```kotlin
fun setTransformLocked(block: DesignBlock, locked: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setTransformLocked(block: BatchValue<out DesignBlock?>, locked: Boolean): BatchResult<Unit>
```

```kotlin
fun setTransformLocked(block: BatchValue<out DesignBlock?>, locked: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setTransformLocked(blocks: List<DesignBlock>, locked: Boolean): BatchResult<Unit>
```

```kotlin
fun setTransformLocked(blocks: List<DesignBlock>, locked: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setTransformLocked, which the batch runs as the single call.

### setTrimLength

```kotlin
fun setTrimLength(block: DesignBlock, length: Double): BatchResult<Unit>
```

```kotlin
fun setTrimLength(block: DesignBlock, length: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setTrimLength(block: BatchValue<out DesignBlock?>, length: Double): BatchResult<Unit>
```

```kotlin
fun setTrimLength(block: BatchValue<out DesignBlock?>, length: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setTrimLength(blocks: List<DesignBlock>, length: Double): BatchResult<Unit>
```

```kotlin
fun setTrimLength(blocks: List<DesignBlock>, length: BatchParam<Double>): BatchResult<Unit>
```

Queues BlockApi.setTrimLength, which the batch runs as the single call.

### setTrimOffset

```kotlin
fun setTrimOffset(block: DesignBlock, offset: Double): BatchResult<Unit>
```

```kotlin
fun setTrimOffset(block: DesignBlock, offset: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setTrimOffset(block: BatchValue<out DesignBlock?>, offset: Double): BatchResult<Unit>
```

```kotlin
fun setTrimOffset(block: BatchValue<out DesignBlock?>, offset: BatchParam<Double>): BatchResult<Unit>
```

```kotlin
fun setTrimOffset(blocks: List<DesignBlock>, offset: Double): BatchResult<Unit>
```

```kotlin
fun setTrimOffset(blocks: List<DesignBlock>, offset: BatchParam<Double>): BatchResult<Unit>
```

Queues BlockApi.setTrimOffset, which the batch runs as the single call.

### setVisible

```kotlin
fun setVisible(block: DesignBlock, visible: Boolean): BatchResult<Unit>
```

```kotlin
fun setVisible(block: DesignBlock, visible: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setVisible(block: BatchValue<out DesignBlock?>, visible: Boolean): BatchResult<Unit>
```

```kotlin
fun setVisible(block: BatchValue<out DesignBlock?>, visible: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setVisible(blocks: List<DesignBlock>, visible: Boolean): BatchResult<Unit>
```

```kotlin
fun setVisible(blocks: List<DesignBlock>, visible: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setVisible, which the batch runs as the single call.

### setWidth

```kotlin
fun setWidth(block: DesignBlock, value: Float, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setWidth(block: DesignBlock, value: Float, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setWidth(block: DesignBlock, value: BatchParam<Float>, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setWidth(block: DesignBlock, value: BatchParam<Float>, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setWidth(block: BatchValue<out DesignBlock?>, value: Float, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setWidth(block: BatchValue<out DesignBlock?>, value: Float, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setWidth(block: BatchValue<out DesignBlock?>, value: BatchParam<Float>, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setWidth(block: BatchValue<out DesignBlock?>, value: BatchParam<Float>, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setWidth(blocks: List<DesignBlock>, value: Float, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setWidth(blocks: List<DesignBlock>, value: Float, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

```kotlin
fun setWidth(blocks: List<DesignBlock>, value: BatchParam<Float>, maintainCrop: Boolean = false): BatchResult<Unit>
```

```kotlin
fun setWidth(blocks: List<DesignBlock>, value: BatchParam<Float>, maintainCrop: BatchParam<Boolean>): BatchResult<Unit>
```

Queues BlockApi.setWidth, which the batch runs as the single call.

### supportsFill

```kotlin
fun supportsFill(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun supportsFill(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.supportsFill, which the batch runs as the single call.

### supportsStroke

```kotlin
fun supportsStroke(block: DesignBlock): BatchResult<Boolean>
```

```kotlin
fun supportsStroke(block: BatchValue<out DesignBlock?>): BatchResult<Boolean>
```

Queues BlockApi.supportsStroke, which the batch runs as the single call.
