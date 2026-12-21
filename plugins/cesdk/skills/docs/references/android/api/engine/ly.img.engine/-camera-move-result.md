# CameraMoveResult

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

How a camera move of SceneApi.setCameraView ended.

```kotlin
enum CameraMoveResult : Enum<CameraMoveResult>
```


## Members

### FINISHED

```kotlin
enum entry FINISHED
```

The camera arrived at the target.

### INTERRUPTED

```kotlin
enum entry INTERRUPTED
```

Something else set the camera first, such as a call, an input or SceneApi.stopCameraAnimation.

### entries

```kotlin
val entries: EnumEntries<CameraMoveResult>
```

Returns a representation of an immutable list of all enum entries, in the order they're declared. This method may be used to iterate over the enum entries.

### valueOf

```kotlin
fun valueOf(value: String): CameraMoveResult
```

Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.)

### values

```kotlin
fun values(): Array<CameraMoveResult>
```

Returns an array containing the constants of this enum type, in the order they're declared. This method may be used to iterate over the constants.
