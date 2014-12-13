## Effects

Below is a description of the possible values of the **effect_type** variable in `powers/effects.txt`

* *heal* - Restore HP based on Mental damage stat.
* *shield* - Create a damage absorbing barrier based on Mental damage stat. Duration is ignored.
* *hpot* - HP restored per second
* *mpot* - MP restored per second
* *immunity* - Removes & prevents bleed, slow, stun, and immobilize. Magnitude is ignored.
* *damage* - Damage per second
* *stun* - Can't move or attack. Being attacked breaks stun.
* *speed* - Changes movement speed. A magnitude of 100 is 100% speed (aka normal speed).
* *convert* - Causes an enemy or an ally to switch allegiance
* *death_sentence* - Causes sudden death at the end of the effect duration
* *fear* - Causes enemies to run away
* *revive* - Revives the player. Typically attached to a power that triggers when the player dies.
* *[element]_resist* - Increase Resistance % to [element], where [element] is any found in engine/elements.txt. Example: `fire_resist`
* *offense* - Increase Offense
* *defense* - Increase Defense
* *physical* - Increase Physical
* *mental* - Increase Mental
* *dmg_melee_min* - Increase minimum melee damage
* *dmg_melee_max* - Increase maximum melee damage
* *dmg_ranged_min* - Increase minimum ranged damage
* *dmg_ranged_max* - Increase maximum ranged damage
* *dmg_ment_min* - Increase minimum mental damage
* *dmg_ment_max* - Increase maximum mental damage
* *absorb_min* - Increase minimum absorb
* *absorb_max* - Increase maximum absorb
* *hp* - Increase HP
* *hp_regen* - Increase HP regeneration
* *hp_percent* - Scale HP by a percentage
* *mp* - Increase MP
* *mp_regen* - Increase MP regeneration
* *mp_percent* - Scale MP by a percentage
* *accuracy* - Increase Accuracy %
* *avoidance* - Increase Avoidance %
* *crit* - Increase Crit %
* *xp_gain* - Increase XP gain rate %
* *currency_find* - Increase Gold drop amount %
* *item_find* - Increase chance to find items by %
* *stealth* - Decrease the distance required to alert enemies by %
* *poise* - Reduced % chance of entering "hit" animation when damaged