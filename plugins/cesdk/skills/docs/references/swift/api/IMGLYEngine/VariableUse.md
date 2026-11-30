# VariableUse

- **Module:** `IMGLYEngine`
- **DocC identifier:** `/documentation/IMGLYEngine/VariableUse`

A use of a variable by a block: a bound property, or a name that a text or a page title reads.

```swift
struct VariableUse
```

## Members

### block

```swift
let block: DesignBlockID
```

The block that holds the use: a design block, or a fill, shape, effect or other part that it owns.

### designBlocks

```swift
let designBlocks: [DesignBlockID]
```

The design blocks that show the use, in ascending order. The holder itself when it is a design block, else every design block that owns it: two for a fill that two graphics share. Empty for a part that no design block owns.

### init(variable:block:property:keyframe:type:kind:designBlocks:)

```swift
init(variable: String, block: DesignBlockID, property: String, keyframe: Int? = nil, type: VariableType? = nil, kind: VariableUseKind, designBlocks: [DesignBlockID])
```

Creates a description of a variable use. `variable`

### keyframe

```swift
let keyframe: Int?
```

The index of the text keyframe in the keyframes of the block and property, or `nil` for the static string or a binding.

### kind

```swift
let kind: VariableUseKind
```

How the block uses the variable.

### property

```swift
let property: String
```

The bound property, or the string that reads the name: `"text/text"`, `"caption/text"`, `"page/titleTemplate"` or `"page/titleTemplateWithPageSlices"`.

### type

```swift
let type: VariableType?
```

The type of variable that the use needs: [`VariableType.string`](../variabletype/string.md) for a text or a title, the bindable type for a binding. `nil` for a binding of a property that no variable type binds to, which only a loaded scene can hold.

### variable

```swift
let variable: String
```

The name of the variable. A variable of this name may exist or not.
