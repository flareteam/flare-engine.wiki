### Attribute description
Attribute descriptions are in the following format: attributename, _valuetype_, short attribute description

Here follows a list of defined attribute valuetypes used in the reference documentation:

_bool_, A string value of _true_ or _false_

_integer_, a signed integer value

_string_, a string value

_xyz_id_, specifies an id reference of type xyz

_duration_, durations can be specified in frames, seconds and milliseconds with integer suffix s, ms, f eg. 20s, 20000ms

_[val1 | val2]_, this describes a list of fixed string values for attribute

_[val1 (xyz_id), val2 (duration), val3 (integer)]_, comma seperated values ex: 43,4s,200

_[val1 (string), ...]_, comma separated list of _n_ values

***


#### Power Attributes
**id**, _integer_, A uniq id of the power used for reference.

**type**, _[fixed, missile, repeater, spawn, transform, effect]_, Defines the type of the power.

**name**, _string_, The name of the power

**description**, _string_, Description of the power

**tag**, _string_, A uniq name for the power which is used to reference the power as item bonus within item definition.

**icon**, _string_, The icon to visually represent the power eg. in skill tree or action bar.

**new_state**, _[swing, shoot, cast, block, instant]_, When power is used, hero or enemy will change to this state.

**face**, _bool_, Power will make hero or enemy to face the target location.

**source_type**, _[hero, neutral, enemy]_,

**beacon**, _bool_, True if enemy is calling its allies.

**count**, _integer_, The count of hazards/effect or spawns to be created by this power.

**passive**, _bool_, If power is unlocked when the hero or enemy spawns it will be automatically activated.

**passive_trigger**, _[on_block, on_hit, on_halfdeath, on_joincombat, on_death]_, This will only activate a passive power under a certain condition.

**requires_physical_weapon**, _bool_,

**requires_mental_weapon**, _bool_,

**requires_offense_weapon**, _bool_,

**requires_mp**, _integer_, Restrict power usage to a specified MP level

**requires_hp**, _integer_, Restrict power usage to a specified HP level

**sacrifice**, _bool_,

**requires_los**, _bool_, Requires a line-of-sight to target

**requires_empty_target**, _bool_, The power can only be cast when target tile is empty.

**requires_item**, _item_id_, Requires a specific item in inventory

**requires_equipped_item**, _item_id_, Requires a specific item to be equipped on hero

**requires_targeting**, _bool_, Power is only used when targeting using click-to-target

**cooldown**, _duration_, Cooldown duration of the power

**animation**, _string_, 

**soundfx**, _string_, Sound effect when used

**directional**, _bool_, The animation sprite sheet contains options for 8 directions, one per row. 

**visual_random**, _integer_, The animation sprite sheet contains rows of random options

**visual_option**, _integer_, The animation sprite sheet containers rows of similar effects, use a specific option.

**aim_assist**, _bool_, 

**speed**, _integer_, The speed of missile hazard, the unit is defined as map units per frame.

**lifespan**, _duration_, How long the hazard/animation lasts.

**floor**, _bool_, The hazard is drawn between the background and the object layer.

**complete_animation**, _bool_, 

**use_hazard**, _bool_, Power uses hazard.

**no_attack**, _bool_,

**radius**, _integer_, Radius in pixels

**base_damage**, _[melee, ranged, ment]_,

**damage_multiplier**, _integer_, Percentages of base damage done by power (eg. 200 doubles damage and 50 halves it)

**starting_pos**, _[source, target, melee]_,

**multitarget**, _bool_, 

**trait_armor_penetration**, _bool_,

**trait_crits_impaired**, _integer_,

**trait_elemental**, ,

**range**, _integer_, 

**hp_steal**, _integer_, Percentages of damage done into HP regain.

**mp_steal**, _integer_, Percentages of damages done into MP regain.

**missile_angle**, _integer_, 

**angle_variance**, _integer_, 

**speed_variance**, _integer_, 

**delay**, _duration_, Optional delay for hazards created.

**transform_duration**, _integer_,

**mutual_untransform**, _bool_,

**buff**, _bool_, 

**buff_teleport**, _bool_,

**post_effect**, _[id, magnitude (integer), dur (duration)]_,

**effect_type**, _string_,

**effect_additive**, _bool_,

**effect_render_above**, _bool_, 

**post_power**, _power_id_, 

**wall_power**, _power_id_, 

**allow_power_mod**, _bool_, 

**spawn_type**, _string_, 

**target_neighbour**, _integer_,


***


#### Item Attributes

**id**, _integer_, A uniq id of the item used for reference.

**name**, _string_, Item name displayed on long and short tool tips.

**flavor**, _string_, Optional flavor text describing the item

**level**, _integer_, Rough estimate of quality, used in loot algorithm

**icon**, _integer_, Icon index on small sprite sheet.

**quality**, _[low, high, epic]_, Defines the item quality; corresponds to item name color

**item_type**, _string_, Equipment slot _[artifact, head, chest, hands, legs, feets, main, off, ring]_ or base item type _[gem, consumable]_

**dmg_melee**, _[min (integer), max (integer)]_, Defines the item melee damage, if only _min_ is specified the melee damage is fixed.
 
**dmg_ranged**, _[min (integer), max (integer)]_, Defines the item ranged damage, if only _min_ is specified the ranged damage is fixed. 

**dmg_ment**, _[min (integer), max (intger)]_, Defines the item mental damage, if only _min_ is specified the mental damage is fixed.
 
**abs**, _[min (integer), max (integer)]_, Defines the item absorb value, if only _min_ is specified the absorb value is fixed.

**req**, _[[p,m,o,d], amount (integer)]_, Make item require specfic stat level ex. `req=p,6` will require hero to have level 6 in phys stats for the item to be used.

**bonus**, _[power_tag (string), amount (integer)]_, Adds a bonus to the item power_tag being a uniq tag of a power definition, ex `bonus=HP regen,50`

**soundfx**, _string_, Sound effect for the specific item. 

**gfx**, _string_, Graphics for the specific item.
 
**loot_animation**, _string_, Specifies the loot animation for the item.

**power**, _power_id_, Adds a specific power to the item which makes it usable as a power and can be placed in action bar.

**power_mod**, _integer_, 

**power_desc**, _string_, A string describing the additional power.

**price**, _integer_, The amount of currency the item costs, if set to 0 the item cannot be sold.

**sell_price**, _integer_, The amount of currency the item is sold for, if set to 0 the sell prices is prices*vendor_ratio.

**max_quantity**, _integer_, Max count per stack.

**rand_loot**, _integer_, Max amount appearing in loot stack.

**rand_vendor**, _integer_, Max amount appearing in vendor stack.

**pickup_status**, _string_, Set a campaign status when item is picked up, this is used for quest items.

**stepfx**, _string_, Sound effect when walking, this applies only to armors.

**class**, _[classname (string), ...]_, A comma separated list of classes the item belongs too.  
