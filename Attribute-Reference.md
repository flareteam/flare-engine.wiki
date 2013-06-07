### Attribute description
Attribute descriptions are in the following format: attributename, _valuetype_, short attribute description

Here follows a list of defined attribute valuetypes used in the reference documentation:

_bool_, a string value of _true_ or _false_

_integer_, a signed integer value

_string_, a string value

_xyz_id_, specifies an id reference of type xyz

_duration_, durations can be specified in frames, seconds and milliseconds with integer suffix s, ms, f eg. 20s, 20000ms

_[val1 | val2]_, this describes a list of fixed string values for attribute

_[val1 (xyz_id), val2 (duration), val3 (integer)]_, comma seperated values ex: 43,4s,200

_[val1 (string), ...]_, comma separated list of _n_ values

***
#### Avatar
Description of engine/hero_options.txt

**layer**, _direction (integer), string, ...]_, Defines the hero avatar sprite layer



***
#### CombatText
Description of engine/combat_text.txt

**duration**, _integer_, Duration of the combat text.

**duration**, _integer_, Motion speed of the combat text.



***
#### enemies
Describing enemies files in enemies/

**level**, _integer_, Level of the enemy

**rarity**, _[common,uncommon,rare]_, Enemy rarity

**categories**, _string,..._, Comma separated list of enemy categories



***
#### Cutscene
Description of cutscenes in cutscenes/

**scene.caption**, _string_, A caption that will be shown.

**scene.image**, _string_, An image that will be shown.

**scene.pause**, _integer_, Pause before next component

**scene.soundfx**, _string_, A sound that will be played

**scale_gfx**, _bool_, The graphics will be scaled to fit screen width



***
#### Item
Description about the class and it usage, items/items.txt...

**id**, _integer_, An uniq id of the item used as reference from other classes.

**name**, _string_, Item name displayed on long and short tooltips.

**flavor**, _string_, 

**level**, _integer_, 

**icon**, _integer_, 

**quality**, _[low, high, epic]_, Item quality, corresponds to item color.

**item_type**, _string_, Equipment slot [artifact, head, chest, hands, legs, feets, main, off, ring] or base item type [gem, consumable]

**dmg_melee**, _[min (integer), max (integer)]_, Defines the item melee damage, if only min is specified the melee damage is fixed.

**dmg_ranged**, _[min (integer), max (integer)]_, Defines the item ranged damage, if only min is specified the ranged damage is fixed.

**dmg_ment**, _[min (integer), max (integer)]_, Defines the item mental damage, if only min is specified the ranged damage is fixed.

**abs**, _[min (integer), max (integer)]_, Defines the item absorb value, if only min is specified the absorb value is fixed.

**req**, _[[p,m,o,d], amount (integer)]_, Make item require specific stat level ex. req=p,6 will require hero to have level 6 in physical stats 

**bonus**, _[power_tag (string), amount (integer)]_, Adds a bonus to the item power_tag being a uniq tag of a power definition, e.: bonus=HP regen, 50

**soundfx**, _string_, Sound effect for the specific item.

**gfx**, _string_, Graphics for the specific item.

**loot_animation**, _string_, Specifies the loot animation for the item.

**power**, _power_id_, Adds a specific power to the item which makes it usable as a power and can be placed in action bar.

**power_mod**, _integer_, Power modifier of item.

**power_desc**, _string_, A string describing the additional power.

**price**, _integer_, The amount of currency the item costs, if set to 0 the item cannot be sold.

**sell_price**, _integer_, The amount of currency the item is sold for, if set to 0 the sell prices is prices*vendor_ratio.

**max_quantity**, _integer_, Max item count per stack.

**rand_loot**, _integer_, Max amount appearing in loot stack.

**rand_vendor**, _integer_, Max amount appearing in vendor stack.

**pickup_status**, _string_, Set a campaign status when item is picked up, this is used for quest items.

**stepfx**, _string_, Sound effect when walking, this applies only to armors.

**class**, _[classname (string), ...]_, A comma separated list of classes the item belongs too.



***
#### Item Type
Definition of a item types, items/types.txt...

**name**, _string_, Item type name.

**description**, _string_, Item type description.



***
#### Item Set
Definition of a item sets, items/sets.txt...

**id**, _integer_, A uniq id for the item set.

**name**, _string_, Name of the item set.

**name**, _[item_id,...]_, List of item id's that is part of the set.

**color**, _color_, A specific of color for the set.

**bonus**, _[requirements (integer), bonus stat (string), bonus (integer)]_, Bonus to append to items in the set.



***
#### Loot
Description of engine/loot.txt

**loot_animation**, _x(int), y(int), w(int), h(int)_, 

**loot_animation_offset**, _x (integer), y (integer)_, 

**tooltip_margin**, _integer_, 

**autopickup_range**, _integer_, Define the range for autopickup feature

**autopickup_currency**, _integer_, Enable autopickup for currency

**currenct_name**, _string_, Define the name of currency in game

**vendor_ratio**, _integer_, Prices ratio for vendors

**currency_range**, _filename (string),low (integer), high (integer)_, 

**sfx_loot**, _string_, Sound effect for dropping loot.

**sfx_currency**, _string_, Sound effect for dropping currency.



***
#### Power
Description about powers...

**id**, _integer_, Uniq identifier for the power definition.

**fixed**, _[missile, repeater, spawn, transform, effect]_, Defines the type of power definiton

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

**requires_physical_weapon**, _bool_, Requires a physical weapon

**requires_mental_weapon**, _bool_, Requires a mental weapon

**requires_offense_weapon**, _bool_, Requires a offense weapon.

**requires_mp**, _integer_, Restrict power usage to a specified MP level.

**requires_hp**, _integer_, Restrict power usage to a specified HP level.

**sacrifice**, _bool_, 

**requires_los**, _bool_, Requires a line-of-sight to target.

**requires_empty_target**, _bool_, The power can only be cast when target tile is empty.

**requires_item**, _item_id_, Requires a specific item in inventory.

**requires_equipped_item**, _item_id_, Requires a specific item to be equipped on hero.

**requires_targeting**, _bool_, Power is only used when targeting using click-to-target.

**cooldown**, _duration_, Specify the duration for cooldown of the power.

**animation**, _string_, The name of power animation.

**soundfx**, _string_, Sound effect to play when use of power.

**directional**, _bool_, The animation sprite sheet contains 8 directions, one per row.

**visual_random**, _integer_, The animation sprite sheet contains rows of random options

**visual_option**, _integer_, The animation sprite sheet containers rows of similar effects, use a specific option.

**aim_assist**, _bool_, Power is aim assisted.

**speed**, _integer_, The speed of missile hazard, the unit is defined as map units per frame.

**lifespan**, _duration_, How long the hazard/animation lasts.

**floor**, _bool_, The hazard is drawn between the background and the object layer.

**complete_animation**, _bool_, 

**use_hazard**, _bool_, Power uses hazard.

**no_attack**, _bool_, 

**radius**, _integer_, Radius in pixels

**base_damage**, _[melee, ranged, ment]_, 

**starting_pos**, _[source, target, melee]_, Start position for hazard

**multitarget**, _bool_, 

**trait_armor_penetration**, _bool_, 

**trait_avoidance_ignore**, _bool_, 

**trait_crits_impaired**, _bool_, 

**missile_angle**, _integer_, Angle of missile

**angle_variance**, _integer_, Percentage of variance added to missile angle

**speed_variance**, _integer_, Percentage of variance added to missile speed

**delay**, _duration_, Delay between repeats

**transform_duration**, _duration_, Duration for transform

**transform_duration**, _bool_, Force manual untranform

**keep_equipment**, _bool_, Keep  equipment while transformed

**buff**, _bool_, 

**buff_teleport**, _bool_, 

**buff_part**, _bool_, 

**buff_part_power_id**, _bool_, 

**post_effect**, _[effect_id, magnitude (integer), duration (integer)]_, Post effect.

**effect_type**, _string_, Effect type name.

**effect_additive**, _bool_, Effect is additive

**effect_render_above**, _bool_, Effect is rendered above

**post_power**, _power_id_, Post power

**wall_power**, _power_id_, Wall power

**allow_power_mod**, _bool_, Allow power modifiers

**spawn_type**, _string_, Type of spawn.

**target_neighbor**, _int_, Neigbor target.

**spawn_limit**, _[fixed,stat,unlimited],stat[physical, mental,offense,defens]_, .

**target_party**, _bool_, 

**target_categories**, _string,..._, 

**modifier_accuracy**, _[multiply, add, absolute], integer_, 

**modifier_damage**, _[multiply, add, absolute], integer_, 

**modifier_critical**, _[multiply, add, absolute], integer_, 
