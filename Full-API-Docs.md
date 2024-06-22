This page provides info on all of the functions, etc. exposed by the WiddlePets API. This page assumes a baseline understanding of Lua.

***

## `_G.wpets`

The mod's global table of functions and values to be accessed by other mods. All API function calls need to be preceded by this.

## `add_pet(petInfo)`

Adds a pet to the mod's menu. Returns its integer ID.
- `petInfo` a table of properties. ( * optional field. )

| Field | Type | Description | Example |
| - | :-: | - | - |
| name | string | The pet's name. | `name = "Bob-Omb Buddy"` |
| credit | string | The model creator + contributors | `credit = "wibblus"` |
| description* | string | The short description shown in the menu. | `description = "A cool lil pet."` |
| modelID | ModelExtendedId / integer | The pet's model ID, from `smlua_model_util_get_id()` | `modelID = E_MODEL_WPET` |
| flying* | boolean | Whether the pet should fly or walk to move around. | `flying = true` |
| scale* | number | The visual scale of the pet model from its base scale. | `scale = 1.0` |
| yOffset* | integer | A positive or negative unit amount to vertically offset the pet model by. | `yOffset = 0` |
| animList* | table | Table of pet animations. Can instead use `set_pet_anims()` for named fields. | `animList = {'2leg_idle', '2leg_follow', '2leg_petted', '2leg_dance'}` |
| soundList* | table | Table of pet sounds. Can instead use `set_pet_sounds()` for named fields. | `soundList = {'spawn.ogg', 'happy.ogg', 'vanish.ogg', 'step.ogg'}` |
| animPointer* | Pointer_ObjectAnimPointer | Legacy field. Sets the built-in object animation to use if no animations are set for this pet. | `animPointer = gObjectAnimations.koopa_seg6_anims_06011364` |

**Example:**
```
local ID_HPG = _G.wpets.add_pet({
	name = "Headphone Goomba", credit = "wibblus, Nintendo",
	description = "His tunes are the best in the mushroom kingdom.",
	modelID = E_MODEL_HEADPHONE_GOOMBA,
	scale = 0.74, yOffset = 0
})
```

## `edit_pet(i, petInfo)`

Edit the properties of an existing pet.
- `i` the pet ID to edit
- `petInfo` a table of properties. Same as `add_pet()`, but all fields are optional.

**Example:**
```
_G.wpets.edit_pet(ID_HPG, {scale = 2.0})
```

## `add_pet_alt(i, modelID)`

Adds an alternate model choice to an existing pet. 