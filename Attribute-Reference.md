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

#### Power Attributes
**id**, _integer_, A uniq id of the power used for reference.

**type**, _[fixed, missile, repeater, spawn, transform, effect]_, Defines the type of the power.

**name**, _string_, The name of the power

**description**, _string_, Description of the power

**tag**, _string_, A uniq name for the power which is used to reference the power as item bonus within item definition.

**icon**, _string_, The icon to visually represent the power eg. in skill tree or action bar.

**new_state**, _[swing, shoot, cast, block, instant]_,

**face**, _bool_,

**source_type**, _[hero, neutral, enemy]_,

**beacon**, _bool_, 

**count**, _integer_,

**passive**, _bool_,

**passive_trigger**, _[on_block, on_hit, on_halfdeath, on_joincombat, on_death]_

**requires_physical_weapon**, _bool_,

**requires_mental_weapon**, _bool_,

**requires_offense_weapon**, _bool_,

**requires_mp**, _integer_, Restrict power usage to a specified MP level

**requires_hp**, _integer_, Restrict power usage to a specified HP level

**sacrifice**, _bool_,

**requires_los**, _bool_, Requires a line-of-sight to target

**requires_empty_target**, _bool_, 

**requires_item**, _item_id_, Requires a specific item in inventory

**requires_equipped_item**, _item_id_, Requires a specific item to be equipped on hero

**requires_targeting**, _bool_,

**cooldown**, _duration_, Cooldown duration of the power

**animation**, _string_, 

**soundfx**, _string_, Sound effect when used

**directional**, _bool_,

**visual_random**, _integer_,

**visual_option**, _integer_,

**aim_assist**, _bool_,

**speed**, _integer_, 

**lifespan**, _duration_,

**floor**, _bool_, 

**complete_animation**, _bool_, 

**use_hazard**, _bool_,

**no_attack**, _bool_,

**radius**, _integer_, Radius in pixels

**base_damage**, _[melee, ranged, ment]_,

**damage_multiplier**, _integer_, 

**starting_pos**, _[source, target, melee]_,

**multitarget**, _bool_, 

**trait_armor_penetration**, _bool_,

**trait_crits_impaired**, _integer_,

**trait_elemental**, ,

**range**, _integer_, 

**hp_steal**, _integer_, HP that power steals from hero when used.

**mp_steal**, _integer_, MP that power steals from hero when used.

**missile_angle**, _integer_, 

**angle_variance**, _integer_, 

**speed_variance**, _integer_, 

**delay**, _duration_, 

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

