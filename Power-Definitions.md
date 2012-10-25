Power definitions are defined in mods/[mod-name]/powers/powers.txt

## Common properties
**id** is a unique integer that a power will be referenced by. ***It must be the first component defined for each power and must be greater than 0.***

**type** can be any of:
* *effect* - has a fixed position
* *missle* - a single hazard moves towards a target
* *repeater* - a sequence of hazards move towards a target
* *spawn* - spawns a creature
* *transform* - player transforms into a creatue

**name** is the display name

**description** is flavor-text for the tooltips in the Powers menu

**icon** is an integer id relating to an icon to display in the Powers menu or Actionbar. Icon ids start at 0 for the top-left corner of mods/[mod-name]/images/icons/icons.png. The ids are then counted from left-to-right, top-to-bottom.

**new_state** is for setting the caster's animation state:
* *swing* - for melee attacks
* *shoot* - for ranged bow attacks
* *cast* - for magic attacks
* *block* - for blocking
* *instant* - no animation, power is effective immediately

**face** (boolean) If true, the caster will turn towards their target when using the power

**source_type** can be any of:
* *hero* - can affect enemies, but not the player
* *neutral* - can affect both enemies and the player
* *enemy* - can affect the player, but not enemies

**beacon** is a boolean used for a special power that alerts nearby creatures. This special power is typically casted when a creature enters combat.

**count** can either be:
* the number of instances of a missle (e.g. 3 arrows for Flare's Multishot)
* the length of a repeater (e.g. 10 chunks of ice for Flare's Freeze)

## Usage Requirements
**requires_physical_weapon** (boolean) If true, a melee weapon is needed.

**requires_mental_weapon** (boolean) If true, a magic weapon is needed.

**requires_offense_weapon** (boolean) If true, a ranged weapon needed.

**requires_mp** is the amount of MP required.

**requires_hp** is the amount of HP required.

**sacrifice** (boolean) If true, the caster can kill themselves with a power that requires HP.

**requires_los** (boolean) If true, the caster must be able to see their target.

**requires_empty_target** (boolean) If true, the target must be on an empty tile. This is typically used for teleportation powers to make sure there's a clean landing spot.

**requires_item** is the item id of the item the player must have in their inventory.

**requires_targeting** (boolean) If true, the power needs a target (e.g. can't use a Teleport scroll by right-clicking on it in the inventory).

**cooldown** is the number of frames that must pass before the power can be used again.

## Visuals & Sound
**animation** is the filename (with extension) for the power's animation file. Power animation files are stored in mods/[mod-name]/animations/powers/.

**sfx** is the filename (with extension) for the sound effect that plays when cast. Power sounds are stored in mods/[mod-name]/soundfx/powers/.

**directional** (boolean) If true, animation is based on trajectory. Overrides visual_random and visual_option.

**visual_random** picks a random animation between 0 and this number (?). Overrides visual_option.

**visual_option** defines an animation "flavor" (e.g. the blast.png graphic in Flare has both fire and ice variants).

**aim_assist** (boolean) If true, use the add a y-offset to the target as defined in mods/[mod-name]/engine/misc.txt.

**speed** is the number of map units per frame the hazard(s) traverse.

**lifespan** is the number of frames the hazard exists for (?).

**floor** (boolean) If true, the animation is rendered below front objects to appear on the ground.

**complete_animation** (boolean) If true, let's the animation finish instead of abruptly ending after hitting a creature.

## Hazard Traits
**use_hazard** (boolean) If true, the power creates a hazard. This is used for all attacking powers.

**no_attack** (boolean) If true, prevents further attacking while the power is animating. This is used in Flare for teleportation powers.

**radius** is of the effective hit circle of the power's hazard, measured in map units.

**base_damage** can be any of:
* *melee*
* *ranged*
* *ment*

**damage_multiplier** is a percentage (default: 100%) of the total damage that would be done (power damage + weapon damage).

**starting_pos** can be any of:
* *source* - starts at the caster's position
* *target* - starts at the selected target
* *melee* - starts at a target that depends on the caster's direction and melee range

**multitarget** allows the power to affect more than one creature with a single hazard.

**trait_armor_penetration** (boolean) If true, hazard ignores armor absorption.

**trait_crits_impaired** adds an additional percentage chance to get a critical hit when the target has impaired movement (immobilize/slow).

**trait_elemental** is the elemental type for the power. This should correspond to an element name in mods/[mod-name]/engine/elements.txt.

**forced_move** forces the victim to move in the direction they are facing. It takes two values, separated by a comma. The first is the speed in map units per frame. The second is the duration in frames.

**range** is the maximum number of map units away from the caster the power will reach.

## Steal effects
**hp_steal** is a percentage of the damage done, returned as HP to the caster.

**mp_steal** is a percentage of the damage done, returned as MP to the caster.

## Missile modifiers
**missile_angle** is the angle (in degrees) between each missle.

**angle_variance** is how many degrees can each missile be randomly off by.

**speed_variance** is how random each missile speed can vary.

## Repeater modifiers
**delay** is the number of frames to delay each hazard

## Pre/Post power effects
**post_power** is the id of an additional power that is activated when the hazard does damage to a creature. Flare uses this for fire/ice/blood "sparks".

**wall_power** is the id of additional power that is activated when a hazard hits a wall. Flare uses this to create arrows stuck to walls.

**allow_power_mod** (boolean) If true, allow a weapon's special power to be used alongside this power.

## Spawn info
**spawn_type** is the name of a creature. For spawn powers, this is the creature that will be spawned. For transform powers, this is the creature that the caster will be transformed into.

**target_neighbor** is a range in map tiles. From the initial target, a random tile is picked from within that range as the new target.

## Buffs & Debuffs
**buff_heal** (boolean) If true, power will restore HP based on Mental damage stat.

**buff_shield** (boolean) If true, power will create a shield with HP based on Mental damage stat.

**buff_teleport** (boolean) If true, power is a teleport spell.

**buff_immunity** (boolean) If true, power will clear and grant immunity to all negative status effects.

**buff_restore_hp** is a fixed amount of HP to restore.

**buff_restore_mp** is a fixed amount of MP to restore.

**manual_untransform** (boolean) If true, allows manual player untransformation for transform powers.

**bleed_duration** is the number of frames the target will bleed.

**stun_duration** is the number of frames the target will be stunned.

**slow_duration** is the number of frames the target will be slowed.

**immobilize_duration** is the number of frames the target will be immobilized.

**transform_duration** is the number of frames the target will be transformed.

**haste_duration** is the number of frames the target will have increased speed.

**hot_duration** is the number of frames the target will have healing over time.

**hot_value** is how much HP/second will be healed over time.
