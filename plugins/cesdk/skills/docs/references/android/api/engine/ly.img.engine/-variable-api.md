# VariableApi

- **Module:** `ly.img:engine`
- **Package:** `ly.img.engine`

```kotlin
interface VariableApi
```


## Members

### createValueSet

```kotlin
abstract fun createValueSet(name: String): ValueSetId
```

Create an empty value set in the scene. A value set holds alternative values for some scene variables. Write them with the target parameter of the setters. The scene saves its sets, and undo reverts their changes.

### destroyValueSet

```kotlin
abstract fun destroyValueSet(set: ValueSetId)
```

Destroy a value set and its values. When the set is active, no set is active afterwards, and text and bound properties show the default values again. Destroying the active set writes every bound property. So it can run an internal update, as setNumber and setImage can.

### detachUses

```kotlin
abstract fun detachUses(key: String, type: VariableType? = null)
```

Detach the uses of a key. Each property bound to it is unbound and keeps the value that it shows. Each {{key}} token of a text, a text keyframe and a page title becomes the plain text key. It does not become the value of the variable: "Dear {{name}}" becomes "Dear name". A token whose content differs from key only in an unneeded emoji variation selector becomes that content. Title expressions stay. A variable of this key stays.

### findAllOfType

```kotlin
abstract fun findAllOfType(type: VariableType): List<String>
```

Get all variables of one type. Note that findAll returns only text variables.

### findAllUses

```kotlin
abstract fun findAllUses(variable: String? = null): List<VariableUse>
```

Find every use of the variables in the scene. A use is a bound property of a block. The block can be a part that a design block owns, such as a fill, a shape, an effect or a mask. A use is also a name that a text, a text keyframe or a page title reads. A name is listed whether a variable of that name exists or not, so a use of a removed variable shows. A token also reads a text variable whose name differs from its content only in an unneeded emoji variation selector. A text that reads a name twice gives one use.

### findAllValueSets

```kotlin
abstract fun findAllValueSets(): List<ValueSetId>
```

Get the value sets of the scene.

### findAll

```kotlin
abstract fun findAll(): List<String>
```

Get all text variables of the scene, or of the variables that wait for a scene.

### findValueSetByName

```kotlin
abstract fun findValueSetByName(name: String): ValueSetId?
```

Find a value set by its name.

### getActiveValueSet

```kotlin
abstract fun getActiveValueSet(): ValueSetId?
```

Get the active value set.

### getColor

```kotlin
abstract fun getColor(key: String, target: VariableTarget?): Color
```

```kotlin
open fun getColor(key: String): Color
```

Get a color variable.

### getImage

```kotlin
abstract fun getImage(key: String, target: VariableTarget?): Uri
```

```kotlin
open fun getImage(key: String): Uri
```

Get an image variable.

### getNumber

```kotlin
abstract fun getNumber(key: String, target: VariableTarget?): Float
```

```kotlin
open fun getNumber(key: String): Float
```

Get a number variable.

### getType

```kotlin
abstract fun getType(key: String, target: VariableTarget?): VariableType
```

```kotlin
open fun getType(key: String): VariableType
```

Get the type of a variable.

### getTypeface

```kotlin
abstract fun getTypeface(key: String, target: VariableTarget?): Typeface
```

```kotlin
open fun getTypeface(key: String): Typeface
```

Get a typeface variable.

### getValueSetName

```kotlin
abstract fun getValueSetName(set: ValueSetId): String
```

Get the name of a value set.

### get

```kotlin
abstract fun get(key: String, target: VariableTarget?): String
```

```kotlin
open fun get(key: String): String
```

Get a text variable.

### has

```kotlin
abstract fun has(key: String, target: VariableTarget? = null): Boolean
```

Check whether a layer holds a variable of any type. The call does not throw for a missing key.

### moveUses

```kotlin
abstract fun moveUses(from: String, to: String)
```

Move the uses of a key to an existing variable. Each property bound to from that binds the type of to is bound to to, and takes the value that to shows. For a text variable to, each {{from}} token of a text, a text keyframe and a page title becomes {{to}}, as rename rewrites it. A token whose content differs from from only in an unneeded emoji variation selector moves too. Only the uses that need the type of to move. The uses that need another type stay, and so do title expressions. A variable named from stays, and from can be a key with no variable. The call writes the bound properties. So it can run an internal update, as setNumber and setImage can.

### remove

```kotlin
abstract fun remove(key: String, target: VariableTarget?)
```

```kotlin
open fun remove(key: String)
```

Destroy a variable of any type. Bound properties keep their last value and their binding, so direct writes to them still fail with BLOCK.PROPERTY_BOUND. Setting a variable with the same key and type again makes them follow it again. With a value set as the target, the call writes the bound properties of the variable. So it can run an internal update, as setNumber and setImage can.

### rename

```kotlin
abstract fun rename(from: String, to: String)
```

Rename a variable of any type. The value, the type and the values in every value set move to the new key. Every block property bound to the variable follows the new key and keeps its value. For a text variable, every {{key}} token in text blocks and page titles is rewritten too. A key inside a longer expression or a statement, such as {% if key %}, is not renamed.

### setActiveValueSet

```kotlin
abstract fun setActiveValueSet(set: ValueSetId?)
```

Activate a value set, or no set. The values of the active set win over the default values in text, bound properties and getters. Exports show the active set, as the canvas does. A scene has one active set, and saves it. Undo reverts the change. The call writes every bound property. So it can run an internal update, as setNumber and setImage can.

### setColor

```kotlin
abstract fun setColor(key: String, value: Color, target: VariableTarget?)
```

```kotlin
open fun setColor(key: String, value: Color)
```

Set a color variable. Creates the variable if no variable has this key. Every block property bound to the variable takes the value that the scene shows. If a bound property rejects the value, the call throws its error, but the variable and the other bound properties change anyway.

### setImage

```kotlin
abstract fun setImage(key: String, uri: Uri, target: VariableTarget?)
```

```kotlin
open fun setImage(key: String, uri: Uri)
```

Set an image variable. Creates the variable if no variable has this key. Every block property bound to the variable takes the URI that the scene shows. If a bound property rejects the value, the call throws its error, but the variable and the other bound properties change anyway. A new URI resets the crop of the blocks that show a bound fill, so the call can run an internal update.

### setNumber

```kotlin
abstract fun setNumber(key: String, value: Float, target: VariableTarget?)
```

```kotlin
open fun setNumber(key: String, value: Float)
```

Set a number variable. Creates the variable if no variable has this key. Every block property bound to the variable takes the value that the scene shows. If a bound property rejects the value, the call throws its error, but the variable and the other bound properties change anyway. The call can run an internal update, because a bound property can need the laid-out frame. That is the rotation of a block, the position or the size of a group, or a crop property.

### setTypeface

```kotlin
abstract fun setTypeface(key: String, typeface: Typeface, target: VariableTarget?)
```

```kotlin
open fun setTypeface(key: String, typeface: Typeface)
```

Set a typeface variable. Creates the variable if no variable has this key. Every text block whose typeface is bound to the variable takes the typeface that the scene shows, over its whole text. Bold and italic text keeps its formatting where the typeface supports it. If a bound property rejects the value, the call throws its error, but the variable and the other bound properties change anyway.

### setValueSetName

```kotlin
abstract fun setValueSetName(set: ValueSetId, name: String)
```

Rename a value set. The id stays, and an active set stays active.

### set

```kotlin
abstract fun set(key: String, value: String, target: VariableTarget?)
```

```kotlin
open fun set(key: String, value: String)
```

Set a text variable. The key must not be "scene_root" or start with "ubq.", because those name the built-in placeholders. The scene saves its variables, and undo reverts their changes. A variable set while no scene exists waits for the next scene. That scene takes it when it is created or loaded, as this setter without a target writes it. A value of another type than the loaded variable is dropped.
