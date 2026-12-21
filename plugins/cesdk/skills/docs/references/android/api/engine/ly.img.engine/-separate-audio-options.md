# SeparateAudioOptions

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
data class SeparateAudioOptions(val trackIndex: Int? = null, val parent: DesignBlock? = null, val index: Int? = null, val name: String = "", val alwaysOnTop: Boolean = false)
```


## Members

### index

```kotlin
val index: Int? = null
```

The child index of the first audio block in parent. The next tracks follow at the next indices. The audio blocks are appended when null. The default value is null.

### SeparateAudioOptions

```kotlin
constructor(trackIndex: Int? = null, parent: DesignBlock? = null, index: Int? = null, name: String = "", alwaysOnTop: Boolean = false)
```

### alwaysOnTop

```kotlin
val alwaysOnTop: Boolean = false
```

If true, the audio blocks stay above every other child of parent, as with BlockApi.setAlwaysOnTop. The default value is false.

### name

```kotlin
val name: String
```

The name of the audio blocks. With several tracks, the name of each block ends with its track number, starting at 1, such as "Audio 2". The blocks have no name when it is empty. The default value is "".

### parent

```kotlin
val parent: DesignBlock? = null
```

The block that the audio blocks go into. The page of the clip when null or 0. The default value is null.

### trackIndex

```kotlin
val trackIndex: Int? = null
```

The audio track to separate, 0-based. Every track is separated when null. The default value is null.
