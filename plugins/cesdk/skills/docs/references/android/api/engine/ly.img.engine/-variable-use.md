# VariableUse

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

A use of a variable by a block: a bound property, or a name that a text or a page title reads.

```kotlin
data class VariableUse(val variable: String, val block: DesignBlock, val property: String, val keyframe: Int?, val type: VariableType?, val kind: VariableUseKind, val designBlocks: List<DesignBlock>)
```


## Members

### VariableUse

```kotlin
constructor(variable: String, block: DesignBlock, property: String, keyframe: Int?, type: VariableType?, kind: VariableUseKind, designBlocks: List<DesignBlock>)
```

### block

```kotlin
val block: DesignBlock
```

The block that holds the use: a design block, or a fill, shape, effect or other part that it owns.

### designBlocks

```kotlin
val designBlocks: List<DesignBlock>
```

The design blocks that show the use, as findAll lists them, in ascending order. The holder itself when it is a design block, else every design block that owns it: two for a fill that two graphics share. Empty for a part that no design block owns.

### keyframe

```kotlin
val keyframe: Int?
```

The index of the text keyframe in getKeyframes(block, property), or null for the static string or a binding.

### kind

```kotlin
val kind: VariableUseKind
```

How the block uses the variable.

### property

```kotlin
val property: String
```

The bound property, or the string that reads the name: "text/text", "caption/text", "page/titleTemplate" or "page/titleTemplateWithPageSlices".

### type

```kotlin
val type: VariableType?
```

The type of variable that the use needs: VariableType.STRING for a text or a title, the bindable type for a binding. Null for a binding of a property that no variable type binds to, which only a loaded scene can hold.

### variable

```kotlin
val variable: String
```

The key of the variable. A variable of this key may exist or not.
