### Attribute description
Attribute descriptions are in the following format: section.attributename, _valuetype_, short attribute description

Here follows a list of defined attribute valuetypes used in the reference documentation:

_bool_, a string value of _true_ or _false_

_integer_, a signed integer value

_string_, a string value

_xyz_id_, specifies an id reference of type xyz

_duration_, durations can be specified in frames, seconds and milliseconds with integer suffix s, ms, f eg. 20s, 20000ms

_[val1 : val2]_, this describes a list of fixed string values for attribute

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

**speed**, _integer_, Motion speed of the combat text.



***
#### enemies
Describing enemies files in enemies/

**level**, _integer_, Level of the enemy

**rarity**, _[common,uncommon,rare]_, Enemy rarity

**categories**, _string,..._, Comma separated list of enemy categories

**quest_loot**, [requires_status, requires_not_status, id] Enemy will drop Quest item on death.

**loot**, [id, percent_chance, [count_min, count_max] ] Enemy will drop these items on death. id 0 means currency. The keyword "currency" can also be used.

***
#### events
Describing events

**event.type**, _[on_trigger:on_mapexit:on_leave:on_load:on_clear]_, Type of map event.

**event.location**, _[x,y,w,h]_, Defines the location area for the event.

**event.hotspot**, _[ [x, y, w, h] : location ]_, Event uses location as hotspot or defined by rect.

**event.cooldown**, _duration_, Duration for event cooldown.

**event.reachable_from**, _[x,y,w,h]_, If the hero is inside this rectangle, they can activate the event.

**event.tooltip**, _string_, Tooltip for event

**event.power_path**, _[hero:[x,y]]_, Event power path

**event.power_damage**, _min(integer), max(integer)_, Range of power damage

**event.intermap**, _[map(string),x(integer),y(integer)]_, Jump to specific map at location specified.

**event.intramap**, _[x(integer),y(integer)]_, Jump to specific position within current map.

**event.mapmod**, _[string,int,int,int],.._, Modify map tiles

**event.soundfx**, _[soundfile(string),x(integer),y(integer)]_, Play a sound at optional location

**event.loot**, _[string,x(integer),y(integer),drop_chance([fixed:chance(integer)]),quantity_min(integer),quantity_max(integer)],..._, Add loot to the event

**event.msg**, _string_, Adds a message to be displayed for the event.

**event.shakycam**, _integer_, 

**event.requires_status**, _string,..._, Event requires list of statuses

**event.requires_not**, _string,..._, Event requires not list of statuses

**event.requires_level**, _integer_, Event requires hero level

**event.requires_not_level**, _integer_, Event requires not hero level

**event.requires_currency**, _integer_, Event requires atleast this much currency

**event.requires_item**, _integer,..._, Event requires specific item

**event.set_status**, _string,..._, Sets specified statuses

**event.unset_status**, _string,..._, Unsets specified statuses

**event.remove_currency**, _integer_, Removes specified amount of currency from hero inventory

**event.remove_item**, _integer,..._, Removes specified item from hero inventory

**event.reward_xp**, _integer_, Reward hero with specified amount of experience points.

**event.reward_currency**, _integer_, Reward hero with specified amount of currency.

**event.reward_item**, _x(integer),y(integer)_, Reward hero with y number of item x.

**event.restore**, _string_, Restore the hero's HP, MP, and/or status.

**event.power**, _power_id_, Specify power coupled with event.

**event.spawn**, _[string,x(integer),y(integer)], ..._, Spawn specified enemies at location

**event.stash**, _string_, 

**event.npc**, _string_, 

**event.music**, _string_, Change background music to specified file.

**event.cutscene**, _string_, Show specified cutscene.

**event.repeat**, _string_, 



***
#### Cutscene
Description of cutscenes in cutscenes/

**scene.caption**, _string_, A caption that will be shown.

**scene.image**, _string_, An image that will be shown.

**scene.pause**, _integer_, Pause before next component

**scene.soundfx**, _string_, A sound that will be played

**scale_gfx**, _bool_, The graphics will be scaled to fit screen width

**caption_margins**, _[x,y]_, Percentage-based margins for the caption text based on screen size



***
#### Item
Description about the class and it usage, items/items.txt...

**id**, _integer_, An uniq id of the item used as reference from other classes.

**name**, _string_, Item name displayed on long and short tooltips.

**flavor**, _string_, 

**level**, _integer_, 

**icon**, _integer_, 

**quality**, _[low:high:epic]_, Item quality, corresponds to item color.

**item_type**, _string_, Equipment slot [artifact, head, chest, hands, legs, feets, main, off, ring] or base item type [gem, consumable]

**dmg_melee**, _[min (integer), max (integer)]_, Defines the item melee damage, if only min is specified the melee damage is fixed.

**dmg_ranged**, _[min (integer), max (integer)]_, Defines the item ranged damage, if only min is specified the ranged damage is fixed.

**dmg_ment**, _[min (integer), max (integer)]_, Defines the item mental damage, if only min is specified the ranged damage is fixed.

**abs**, _[min (integer), max (integer)]_, Defines the item absorb value, if only min is specified the absorb value is fixed.

**req**, _[ [p:m:o:d], amount (integer) ]_, Make item require specific stat level ex. req=p,6 will require hero to have level 6 in physical stats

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

**autopickup_currency**, _boolean_, Enable autopickup for currency

**currenct_name**, _string_, Define the name of currency in game

**vendor_ratio**, _integer_, Prices ratio for vendors

**sfx_loot**, _string_, Sound effect for dropping loot.



***
#### Map
Description of maps/

**title**, _string_, Title of map

**width**, _integer_, Width of map

**height**, _integer_, Height of map

**tileset**, _string_, Tileset to use for map

**music**, _string_, Background music to use for map

**location**, _[x(integer), y(integer), direction(integer))_, Spawn point location in map

**layer.type**, _string_, Map layer type.

**layer.format**, _string_, Format for map layer, must be 'dec'

**layer.data**, _raw_, Raw map layer data

**enemy.type**, _string_, Enemy type

**enemy.location**, _[x(integer), y(integer)]_, Location of enemy

**enemy.direction**, _integer_, Direction of enemy

**enemy.waypoint**, _[x(integer), y(integer)]_, Enemy waypoint

**enemy.wander_area**, _[x(integer),y(integer),w(integer),h(integer)]_, Wander area for the enemy.

**enemy.requires_status**, _string_, Status required for enemy load

**enemy.requires_not_status**, _string_, Status required to be missing for enemy load

**enemygroup.type**, _string_, Type of enemy group

**enemygroup.level**, _[min(integer), max(integer)]_, Defines the level range of enemies in group.

**enemygroup.location**, _[x(integer), y(integer), x2(integer), y2(integer)]_, Location area for enemygroup

**enemygroup.number**, _[min(integer), max(integer]_, Defines the range of enemies in group. If only one number is given, it's the exact amount.

**enemygroup.chance**, _integer_, Percentage of chance

**npc.type**, _string_, Type of NPC

**npc.requires_status**, _string_, Status required for NPC load. There can be multiple states, separated by comma

**npc.requires_not**, _string_, Status required to be missing for NPC load. There can be multiple states, separated by comma

**npc.location**, _[x(integer), y(integer)]_, Location of NPC

**name**, _string_, Uniq identifier for the effect definition.

**type**, _string_, Defines the type of effect

**icon**, _integer_, The icon to visually represent the effect in the status area

**animation**, _string_, The name of effect animation.

**additive**, _bool_, Effect is additive

**render_above**, _bool_, Effect is rendered above



***
#### Power
Description about powers...

**id**, _integer_, Uniq identifier for the power definition.

**type**, _[fixed:missile:repeater:spawn:transform]_, Defines the type of power definiton

**name**, _string_, The name of the power

**description**, _string_, Description of the power

**icon**, _string_, The icon to visually represent the power eg. in skill tree or action bar.

**new_state**, _string_, When power is used, hero or enemy will change to this state. Must be one of the states [block, instant, user defined]

**face**, _bool_, Power will make hero or enemy to face the target location.

**source_type**, _[hero:neutral:enemy]_, 

**beacon**, _bool_, True if enemy is calling its allies.

**count**, _integer_, The count of hazards/effect or spawns to be created by this power.

**passive**, _bool_, If power is unlocked when the hero or enemy spawns it will be automatically activated.

**passive_trigger**, _[on_block:on_hit:on_halfdeath:on_joincombat:on_death]_, This will only activate a passive power under a certain condition.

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

**base_damage**, _[melee:ranged:ment]_, 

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

**post_power**, _power_id_, Post power

**wall_power**, _power_id_, Wall power

**allow_power_mod**, _bool_, Allow power modifiers

**spawn_type**, _string_, Type of spawn.

**target_neighbor**, _int_, Neigbor target.

**spawn_limit**, _[fixed:stat:unlimited],stat[physical:mental:offense:defens]_, 

**target_party**, _bool_, 

**target_categories**, _string,..._, 

**modifier_accuracy**, _[multiply:add:absolute], integer_, 

**modifier_damage**, _[multiply:add:absolute], integer_, 

**modifier_critical**, _[multiply:add:absolute], integer_, 