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
| animList* | table | Table of pet animations. Can instead use `set_pet_anims()` for named fields. | `animList = {'idle', 'follow', 'petted', 'dance'}` |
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
- `i` the pet ID to affect
- `petInfo` a table of properties. Same as `add_pet()`, but all fields are optional.

**Example:**
```
_G.wpets.edit_pet(ID_HPG, {scale = 2.0})
```

## `add_pet_alt(i, modelID)`

Adds an alternate model choice to an existing pet. Alt models can be swapped between by re-selecting a pet in the menu.
- `i` the pet ID to affect
- `modelID` the pet alt model ID, from `smlua_model_util_get_id()`

**Example:**
```
_G.wpets.add_pet_alt(ID_HPG, E_MODEL_HEADPHONELESS_GOOMBA)
```

## `set_pet_anims(i, anims)`

Sets up animations for the specified pet. You can either specify one of the default pet animations, or a custom one added using `smlua_anim_util_register_animation()`.
- `i` the pet ID to affect
- `anims' a table of animation names.

| Field | Default Options |
| - | - |
| idle | `2leg_idle`, `4leg_idle`, `wing_idle`, `head_idle` |
| follow | `2leg_follow`, `4leg_follow`, `wing_follow`, `head_follow` |
| petted | `2leg_petted`, `4leg_petted`, `wing_petted`, `head_petted` |
| dance | `2leg_dance`, `4leg_dance`, `wing_dance`, `head_dance` |

**Example:**
```
_G.wpets.set_pet_anims(ID_HPG, {
	idle = 'hp_goob_idle',
	follow = 'hp_goob_follow',
	petted = 'hp_goob_petted',
	dance = 'hp_goob_dance'
})
```

### `set_pet_anims_2leg(i)`
Shorthand for setting all animation fields to their `2leg` defaults.
### `set_pet_anims_4leg(i)`
Shorthand for setting all animation fields to their `4leg` defaults.
### `set_pet_anims_wing(i)`
Shorthand for setting all animation fields to their `wing` defaults.
### `set_pet_anims_head(i)`
Shorthand for setting all animation fields to their `head` defaults.

## `set_pet_sounds(i, sounds)`

Sets up sound effects for a specified pet. Entries can be either: a filename string, an integer sound ID, or a table of multiple entries.
- `i` the pet ID to affect
- `sounds' a table of sound entries.

**Example:**
```
_G.wpets.set_pet_sounds(ID_HPG, {
	spawn = {'goob_spawn.ogg', 'goob_happy.ogg'},
	happy = 'goob_happy.ogg',
	step = SOUND_OBJ_GOOMBA_WALK
})
```

## `process_pet_samples(i)`

Required function to properly load and play sample audio files for pets. This function call needs to be copied for each pet that uses any amount of audio samples, and placed inside of a `HOOK_UPDATE` hooked function (see example).
- `i` the pet ID to affect

**Example:**
```
hook_event(HOOK_UPDATE, function ()
    _G.wpets.process_pet_samples(ID_HPG)
end)
```

## `get_pet_field(i, field)`

Returns the value of any specified property from an existing pet. Cannot obtain animation or sound fields.
- `i` the pet ID to reference
- `field` the field name (refer to `add_pet()`)

**Example:**
```
local x = _G.wpets.get_pet_field(ID_HPG, 'modelID')
```

## `get_index_from_name(name)`

Returns the ID of the pet with the specified name (case insensitive).
- `name` the string name to search for.

**Example:**
```
local ID = _G.wpets.get_index_from_name("headphone goomba")
```