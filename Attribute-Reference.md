### Attribute description
Attribute descriptions are in the following format: section.attributename, `valuetype`, short attribute description

**This reference is generated from in-source documentation, so please do not edit it directly.**

#### Valuetype syntax

`[val1, ...]`, Multiple values between a set of square brackets denotes possible types/values for a single field.

`"..."`, Anything between double quotes is a string literal. This is mostly used in conjunction with the above square brackets syntax.

`list(...)`, Lists are a series of values that can repeat on a single line, separated by commas/semicolons. Example of list(int, bool): "1,false;2,true"

`repeatable(...)`, Repeatable keys can be used for multiple lines. An example of this would be an item with multiple "bonus" lines.

#### List of available valuetypes

`bool`, a string value of `true` or `false`

`int`, a signed integer value

`string`, a text string value

`float`, a floating point number

`item_id`, specifies an integer item identifer (greater than 0)

`power_id`, specifies an integer power identifer (greater than 0)

`icon_id`, specifies an integer icon identifer (greater than or equal to 0)

`point`, defined as: `int, int : X, Y`

`rectangle`, defined as: `int, int, int, int : X, Y, Width, Height`

`filename`, a string path to a file relative to the base of the mod directory (e.g. "animations/hero.txt")

`color`, defined as: `int, int, int : Red, Green, Blue`

`predefined_string`, same as a string, but uses a value defined elsewhere

`alignment`, defined as: `["topleft", "top", "topright", "left", "center", "right", "bottomleft", "bottom", "bottomright", "frame_topleft", "frame_top", "frame_topright", "frame_left", "frame_center", "frame_right", "frame_bottomleft", "frame_bottom", "frame_bottomright"]`

`direction`, defined as: `["N", "NE", "E", "SE", "S", "SW", "W", "NW", int]`. If defined as an integer, the value must be between 0-7 inclusive, mapping to `["SW", "W", "NW", "N", "NE", "E", "SE", "S"]` respectively.

`duration`, durations can be specified in seconds and milliseconds with integer suffix s, ms (eg. 20s, 20000ms)

`label`, defined as: `"hidden"` **or** `int, int, ["left", "right", "center"], ["top", "center", "bottom"], string : X, Y, Justify, Vertical Align, Font style`. The font style can be any style defined in engine/font\_settings.txt.

`loot`, defined as: `filename` **or** `["currency", item_id], ["fixed", float], int, int : Item, Drop chance, Min quantity, Max quantity`. There is a limitation when defining as part of a list(...): filenames can only be used in the first list element.

`version`, defined as: a string of three numbers, separated by dots (e.g. "1.2.03")

`raw`, This is plain text, including line breaks. It is used only for map layer data.

`stat_id`, a string that can be any of the following: A base stat (e.g. `hp` or `avoidance`); A min or max damage type from `engine/damage_types.txt` (e.g. `dmg_melee_min` or `dmg_ment_max`); An elemental resistance from `engine/elements.txt`. To use an element as a resistance, `_resist` is appened to the element id (e.g. `fire_resist`)

`level_scaled_value`, a string representing a key/value pair that is delimited by a colon (':'). The first half represents the scaling method, and can be one of the following values: `base`, `player_level`, `item_level`, or a primary stat ID. The second half is the value, which is a float. For convenience, it is possible to specify only the value part to define the 'base' value (e.g. `price=10` is the same as `price=base:10`). Level scaling assumes level 1 is included in the base. So a level 5 item with `price=item_level:1` would equate to 4, not 5. Additionally, the result can be rounded and/or clamped. To round, use `round:true`. To set the minimum to, for example, 0, use `min:0`. Likewise, `max:1` would set the maximum to 1.

`status`, a string expression for setting and checking campaign statuses. The simplest form is a plain identifier with no parentheses, which is treated as a boolean flag. The other form is an expression that uses the following rules:

Format: `(<id><operator><integer>)`

Operators (for setting status): `= + - * / %`

Operators (for checking status): `== < > <= >= !=`

Examples:

- `set_status=my_boolean`
- `set_status=(golbins_killed+1)`
- `requires_status=(goblins_killed>0)`

***
#### AnimationSet
Description of animations in animations/

**image** | `filename, string : Filename, ID` | Filename of sprite-sheet image along with an identifier string. The identifier string may be omitted if there is only a single image.

**render\_size** | `int, int : Width, Height` | Width and height of animation.

**render\_offset** | `int, int : X offset, Y offset` | Render x/y offset.

**blend\_mode** | `["normal", "add"]` | The type of blending used when rendering this animation.

**alpha\_mod** | `int` | Changes the default alpha of this animation. 255 is fully opaque.

**color\_mod** | `color` | Changes the default color mod of this animation. "255,255,255" is no color mod.

**animation.position** | `int` | Number of frames to the right to use as the first frame. Unpacked animations only.

**animation.frames** | `int` | The total number of frames

**animation.duration** | `duration` | The duration of the entire animation in 'ms' or 's'.

**animation.type** | `["play_once", "back_forth", "looped"]` | How to loop (or not loop) this animation.

**animation.active\_frame** | `[list(int), "all"]` | A list of frames marked as "active". Also, "all" can be used to mark all frames as active.

**animation.active\_sub\_frame** | `["end", "start", "all"]` | Each frame of animation gets rendered for multiple "sub-frames" based on playback speed and the max\_fps setting. This property controls which of these sub-frames will trigger active frames. Defaults to "end".

**animation.image** | `predefined_string` | Uncompressed animations only. Sets the image to be used by its ID. For compressed animations, use the last parameter of the 'frame' property instead.

**animation.frame** | `int, int, int, int, int, int, int, int, string : Index, Direction, X, Y, Width, Height, X offset, Y offset, Image ID` | A single frame of a compressed animation. The image ID may be omitted, in which case the first available image will be used.



***
#### Avatar: Step sounds
Description of items/step\_sounds.txt

**id** | `string` | An identifier name for a set of step sounds.

**step** | `filename` | Filename of a step sound effect.



***
#### CombatText
Description of engine/combat\_text.txt

**duration** | `duration` | Duration of the combat text in 'ms' or 's'.

**speed** | `float` | Motion speed of the combat text.

**offset** | `int` | The vertical offset for the combat text's starting position.

**fade\_duration** | `duration` | How long the combat text will spend fading out in 'ms' or 's'.

**font** | `predefined_string` | The font to use for combat text.



***
#### CursorManager
Description of engine/mouse\_cursor.txt

**normal** | `filename` | Filename of an image for the normal cursor.

**interact** | `filename` | Filename of an image for the object interaction cursor.

**talk** | `filename` | Filename of an image for the NPC interaction cursor.

**attack** | `filename` | Filename of an image for the cursor when attacking enemies.

**lowhp\_normal** | `filename` | Filename of an image for the normal cursor when health is low.

**lowhp\_interact** | `filename` | Filename of an image for the object interaction cursor when health is low.

**lowhp\_talk** | `filename` | Filename of an image for the NPC interaction cursor when health is low.

**lowhp\_attack** | `filename` | Filename of an image for the cursor when attacking enemies and health is low.





***
#### EnemyGroupManager
Description of enemies in enemies/

**level** | `int` | Level of the enemy

**rarity** | `["common", "uncommon", "rare"]` | Enemy rarity

**categories** | `list(predefined_string)` | Comma separated list of enemy categories



***
#### EngineSettings: Misc
Description of engine/misc.txt

**save\_hpmp** | `bool` | When saving the game, keep the hero's current HP and MP.

**corpse\_timeout** | `duration` | Duration that a corpse can exist on the map in 'ms' or 's'. Use 0 to keep corpses indefinitely.

**sell\_without\_vendor** | `bool` | Allows selling items when not at a vendor via CTRL-Click.

**aim\_assist** | `int` | The pixel offset for powers that use aim\_assist.

**window\_title** | `string` | Sets the text in the window's titlebar.

**save\_prefix** | `string` | A string that's prepended to save filenames to prevent conflicts between mods.

**sound\_falloff** | `int` | The maximum radius in tiles that any single sound is audible.

**party\_exp\_percentage** | `float` | The percentage of XP given to allies.

**enable\_ally\_collision** | `bool` | Allows allies to block the player's path.

**enable\_ally\_collision\_ai** | `bool` | Allows allies to block the path of other AI creatures.

**currency\_id** | `item_id` | An item id that will be used as currency.

**interact\_range** | `float` | Distance where the player can interact with objects and NPCs.

**menus\_pause** | `bool` | Opening any menu will pause the game.

**save\_onload** | `bool` | Save the game upon changing maps.

**save\_onexit** | `bool` | Save the game upon quitting to the title screen or desktop.

**save\_pos\_onexit** | `bool` | If the game gets saved on exiting, store the player's current position instead of the map spawn position.

**save\_oncutscene** | `bool` | Saves the game when triggering any cutscene via an Event.

**save\_onstash** | `[bool, "private", "shared"]` | Saves the game when changing the contents of a stash. The default is true (i.e. save when using both stash types). Use caution with the values "private" and false, since not saving shared stashes exposes an item duplication exploit.

**save\_anywhere** | `bool` | Enables saving the game with a button in the pause menu.

**camera\_speed** | `float` | Modifies how fast the camera moves to recenter on the player. Larger values mean a slower camera. Default value is 10.

**save\_buyback** | `bool` | Saves the vendor buyback stock whenever the game is saved.

**keep\_buyback\_on\_map\_change** | `bool` | If true, NPC buyback stocks will persist when the map changes. If false, save\_buyback is disabled.

**sfx\_unable\_to\_cast** | `filename` | Sound to play when the player lacks the MP to cast a power.

**combat\_aborts\_npc\_interact** | `bool` | If true, the NPC dialog and vendor menus will be closed if the player is attacked.

**fogofwar** | `int` | Set the fog of war type. 0-disabled, 1-minimap, 2-tint, 3-overlay.

**save\_fogofwar** | `bool` | If true, the fog of war layer keeps track of the progress.

**mouse\_move\_enabled** | `bool` | If true, enables the use of the "Move hero using mouse" input option. Defaults to true.

**mouse\_move\_deadzone** | `float, float : Deadzone while moving, Deadzone while not moving` | Adds a deadzone circle around the player to prevent erratic behavior when using mouse movement. Ideally, the deadzone when moving should be less than the deadzone when not moving. Defaults are 0.25 and 0.75 respectively.

**passive\_trigger\_effect\_stacking** | `bool` | For backwards compatibility. Allows adding multiple of the same effect from a power with the same passive trigger. False by default.

**fade\_wall\_alpha** | `int` | The minimum opacity which walls will be faded to when covering the player, ranging from 0-255. Use 255 to disable this feature.

**raycast\_resolution** | `float` | Determines the number of steps used when testing line-of-sight and line-of-movement. A smaller value equates to more accurate results at the cost of performance. Defaults to 0.1.

**min\_fps** | `int` | Sets the minimum frame limit that can be selected in the Video options. It will not change the player's saved max\_fps setting if it is lower. If set to 0, this property will be ignored.



***
#### EngineSettings: Resolution
Description of engine/resolutions.txt

**menu\_frame\_width** | `int` | Width of frame for New Game, Configuration, etc. menus.

**menu\_frame\_height** | `int` | Height of frame for New Game, Configuration, etc. menus.

**icon\_size** | `int` | Size of icons.

**required\_width** | `int` | Minimum window/screen resolution width.

**required\_height** | `int` | Minimum window/screen resolution height.

**virtual\_height** | `list(int)` | A list of heights (in pixels) that the game can use for its actual rendering area. The virtual height chosen is based on the current window height. The width will be resized to match the window's aspect ratio, and everything will be scaled up to fill the window.

**virtual\_dpi** | `float` | A target diagonal screen DPI used to determine how much to scale the internal render resolution.

**ignore\_texture\_filter** | `bool` | If true, this ignores the "Texture Filtering" video setting and uses only nearest-neighbor scaling. This is good for games that use pixel art assets.



***
#### EngineSettings: Gameplay
Description of engine/gameplay.txt

**enable\_playgame** | `bool` | Enables the "Play Game" button on the main menu.



***
#### EngineSettings: Combat
Description of engine/combat.txt

**absorb\_percent** | `float, float : Minimum, Maximum` | Limits the percentage of damage that can be absorbed. A max value less than 100 will ensure that the target always takes at least 1 damage from non-elemental attacks.

**resist\_percent** | `float, float : Minimum, Maximum` | Limits the percentage of damage that can be resisted. A max value less than 100 will ensure that the target always takes at least 1 damage from elemental attacks.

**block\_percent** | `float, float : Minimum, Maximum` | Limits the percentage of damage that can be absorbed when the target is in the 'block' animation state. A max value less than 100 will ensure that the target always takes at least 1 damage from non-elemental attacks.

**avoidance\_percent** | `float, float : Minimum, Maximum` | Limits the percentage chance that damage will be avoided.

**miss\_damage\_percent** | `float, float : Minimum, Maximum` | The percentage of damage dealt when a miss occurs.

**crit\_damage\_percent** | `float, float : Minimum, Maximum` | The percentage of damage dealt when a critical hit occurs.

**overhit\_damage\_percent** | `float, float : Minimum, Maximum` | The percentage of damage dealt when an overhit occurs.

**resource\_round\_method** | `[none, round, floor, ceil]` | Rounds the numbers for most combat events that affect HP/MP. For example: damage taken, HP healed, MP consumed. Defaults to 'round'.

**offscreen\_enemy\_encounters** | `bool` | If true, enemies can enter combat even if they are off-screen. Defaults to false.

**poise\_style** | `[chance, hp, absorb]` | Controls how the poise stat behaves. The default is "chance", which succeeds if a random roll is less than the target's poise value. The "hp" style succeeds if the ratio of damage taken to the target's maximum HP is less than or equal to the target's poise stat. The "absorb" style succeeds if the ratio of the target's calculated absorption to the damage taken is greater than the target's poise stat.



***
#### EngineSettings: Equip flags
Description of engine/equip\_flags.txt

**flag.id** | `string` | An identifier for this equip flag.

**flag.name** | `string` | The displayed name of this equip flag.



***
#### EngineSettings: Primary Stats
Description of engine/primary\_stats.txt

**stat.id** | `string` | An identifier for this primary stat.

**stat.name** | `string` | The displayed name of this primary stat.



***
#### EngineSettings: Classes
Description of engine/classes.txt

**name** | `string` | The displayed name of this class.

**description** | `string` | A description of this class.

**currency** | `int` | The amount of currency this class will start with.

**equipment** | `list(item_id)` | A list of items that are equipped when starting with this class.

**equipment\_set** | `int, list(item_id) : Equipment set ID, Item IDs` | A list of items that are equipped to the specified equipment set when starting with this class.

**carried** | `list(item_id)` | A list of items that are placed in the normal inventorty when starting with this class.

**primary** | `predefined_string, int : Primary stat name, Default value` | Class starts with this value for the specified stat.

**actionbar** | `list(power_id)` | A list of powers to place in the action bar for the class.

**powers** | `list(power_id)` | A list of powers that are unlocked when starting this class.

**campaign** | `list(status)` | A list of campaign statuses that are set when starting this class.

**power\_tree** | `string` | Power tree that will be loaded by MenuPowers

**hero\_options** | `list(int)` | A list of indicies of the hero options this class can use.

**default\_power\_tab** | `int` | Index of the tab to switch to when opening the Powers menu



***
#### EngineSettings: Damage Types
Description of engine/damage\_types.txt

**damage\_type.id** | `string` | The identifier used for Item damage\_type and Power base\_damage.

**damage\_type.name** | `string` | The displayed name for the value of this damage type.

**damage\_type.name\_short** | `string` | An optional, shorter displayed name for this damage type. Used for labels for 'Resist Damage' stats. If left blank, 'name' will be used instead.

**damage\_type.description** | `string` | The description that will be displayed in the Character menu tooltips.

**damage\_type.min** | `string` | The identifier used as a Stat type and an Effect type, for the minimum damage of this type. If not defined, the ID is wrapped with 'dmg\_' and '\_min' (ex: 'fire' creates 'dmg\_fire\_min').

**damage\_type.max** | `string` | The identifier used as a Stat type and an Effect type, for the maximum damage of this type. If not defined, the ID is wrapped with 'dmg\_' and '\_max' (ex: 'fire' creates 'dmg\_fire\_max').

**damage\_type.resist** | `string` | The identifier used as a Stat type and an Effect type, for the resistance to this type. If not defined, '\_resist' is appended to the ID (ex: 'fire' creates 'fire\_resist').

**damage\_type.elemental** | `bool` | If true, this damage type will be flagged as elemental. Elemental damage will be additionally applied to Powers with non-elemental base damage.



***
#### EngineSettings: Elements
(Deprecated in v1.14.85, use engine/damage\_types.txt instead) Description of engine/elements.txt

**element.id** | `string` | An identifier for this element. When used as a resistance, "\_resist" is appended to the id. For example, if the id is "fire", the resist id is "fire\_resist".

**element.name** | `string` | The displayed name of this element.



***
#### EngineSettings: Death penalty
Description of engine/death\_penalty.txt

**enable** | `bool` | Enable the death penalty.

**permadeath** | `bool` | Force permadeath for all new saves.

**currency** | `float` | Remove this percentage of currency.

**xp\_total** | `float` | Remove this percentage of total XP.

**xp\_current\_level** | `float` | Remove this percentage of the XP gained since the last level.

**random\_item** | `bool` | Removes a random item from the player's inventory.



***
#### EngineSettings: Tooltips
Description of engine/tooltips.txt

**tooltip\_offset** | `int` | Offset in pixels from the origin point (usually mouse cursor).

**tooltip\_width** | `int` | Maximum width of tooltip in pixels.

**tooltip\_margin** | `int` | Padding between the text and the tooltip borders.

**npc\_tooltip\_margin** | `int` | Vertical offset for NPC labels.

**tooltip\_background\_border** | `int` | The pixel size of the border in "images/menus/tooltips.png".

**tooltip\_visible\_max** | `int` | The maximum number of floating tooltips on screen at once. Defaults to 3.

**prompt\_menus\_pos** | `point` | Base X and Y position for the input prompt tooltip shown in menus.

**prompt\_menus\_align** | `alignment` | Position of the menu input prompt tooltip relative to screen edges.

**prompt\_ingame\_pos** | `point` | Base X and Y position for the input prompt tooltip shown in game.

**prompt\_ingame\_align** | `alignment` | Position of the in-game input prompt tooltip relative to screen edges.



***
#### EngineSettings: Loot
Description of engine/loot.txt

**tooltip\_margin** | `int` | Vertical offset of the loot tooltip from the loot itself.

**autopickup\_currency** | `bool` | Enable autopickup for currency

**autopickup\_range** | `float` | Minimum distance the player must be from loot to trigger autopickup.

**currency\_name** | `string` | Define the name of currency in game

**vendor\_ratio\_buy** | `float` | Global multiplier for item prices on the "Buy" tab of vendors. Defaults to 1.0.

**vendor\_ratio\_sell** | `float` | Global multiplier for the currency gained when selling an item and the price of items on the "Sell" tab of vendors. Defaults to 0.25.

**vendor\_ratio\_sell\_old** | `float` | Global multiplier for item prices on the "Sell" tab of vendors after the player has left the map or quit the game. Falls back to the value of vendor\_ratio\_sell by default.

**sfx\_loot** | `filename` | Filename of a sound effect to play for dropping loot.

**drop\_max** | `int` | The maximum number of random item stacks that can drop at once

**drop\_radius** | `int` | The distance (in tiles) away from the origin that loot can drop

**hide\_radius** | `float` | If an entity is within this radius relative to a piece of loot, the label will be hidden unless highlighted with the cursor.

**vendor\_ratio** | `int` | (Deprecated in v1.12.85; use 'vendor\_ratio\_sell' instead) Percentage of item buying price to use as selling price. Also used as the buyback price until the player leaves the map.

**vendor\_ratio\_buyback** | `int` | (Deprecated in v1.12.85; use 'vendor\_ratio\_sell\_old' instead) Percentage of item buying price to use as the buying price for previously sold items.

**extended\_items\_offset** | `item_id` | Sets the starting item ID that extended items will be stored at. The default value, 0, will place extended items at the directly after the last item ID defined in items/items.txt.



***
#### EngineSettings: Tileset config
Description of engine/tileset\_config.txt

**tile\_size** | `int, int : Width, Height` | The width and height of a tile.

**orientation** | `["isometric", "orthogonal"]` | The perspective of tiles; isometric or orthogonal.



***
#### EngineSettings: Widgets
Description of engine/widget\_settings.txt

**misc.selection\_rect\_color** | `color, int : Color, Alpha` | Color of the selection rectangle when navigating widgets without a mouse.

**misc.selection\_rect\_active\_color** | `color, int : Color, Alpha` | Color of the activated selection rectangle when navigating widgets without a mouse.

**misc.selection\_rect\_corner\_size** | `int` | Size of the corners on the selection rectangle shown when navigating widgets. Set to 0 to drawn the entire rectangle instead.

**misc.colorblind\_highlight\_offset** | `int, int : X offset, Y offset` | The pixel offset of the '*' marker on highlighted icons in colorblind mode.

**tab.padding** | `int, int : Left/right padding, Top padding` | The pixel padding around tabs. Controls how the left and right edges are drawn.

**tab.text\_padding** | `int : Left/right padding` | The padding (in pixels) on the left and right sides of the tab's text label. In contrast to 'padding', this does not affect how the tab background is drawn.

**slot.quantity\_label** | `label` | Setting for the slot quantity text.

**slot.quantity\_color** | `color` | Text color for the slot quantity text.

**slot.quantity\_bg\_color** | `color, int : Color, Alpha` | If a slot has a quantity, a rectangle filled with this color will be placed beneath the text.

**slot.hotkey\_label** | `label` | Setting for the slot hotkey text.

**slot.hotkey\_color** | `color` | Text color for the slot hotkey text.

**slot.hotkey\_bg\_color** | `color, int : Color, Alpha` | If a slot has a hotkey, a rectangle filled with this color will be placed beneath the text.

**listbox.text\_margin** | `int, int : Left margin, Right margin` | The pixel margin to leave on the left and right sides of listbox element text.

**horizontal\_list.text\_width** | `int` | The pixel width of the text area that displays the currently selected item. Default is 150 pixels;

**scrollbar.bg\_color** | `color, int : Color, Alpha` | The background color for the entire scrollbar.

**log.padding** | `int` | The padding in pixels of the log text area.

**sound.activate** | `filename` | The sound effect file to play when certain widgets are activated/clicked.



***
#### EngineSettings: XP table
Description of engine/xp\_table.txt

**level** | `int, int : Level, XP` | The amount of XP required for this level.



***
#### EngineSettings: Number Format
Description of engine/number\_format.txt

**player\_statbar** | `int` | Number of digits after the decimal place to display for values in the player's statbars (HP/MP).

**enemy\_statbar** | `int` | Number of digits after the decimal place to display for values in the enemy HP statbar.

**combat\_text** | `int` | Number of digits after the decimal place to display for values in combat text.

**character\_menu** | `int` | Number of digits after the decimal place to display for values in the 'Character' menu.

**item\_tooltips** | `int` | Number of digits after the decimal place to display for values in item tooltips.

**power\_tooltips** | `int` | Number of digits after the decimal place to display for values in power tooltips (except durations).

**durations** | `int` | Number of digits after the decimal place to display for durations.

**death\_penalty** | `int` | Number of digits after the decimal place to display for death penalty messages.



***
#### EngineSettings: Resource Stats
Description of engine/resource\_stats.txt

**resource\_stat.stat\_base** | `string` | The identifier used for the base ("Max") stat.

**resource\_stat.stat\_regen** | `string` | The identifier used for the regeneration stat.

**resource\_stat.stat\_steal** | `string` | The identifier used for steal stat.

**resource\_stat.stat\_resist\_steal** | `string` | The identifier used for the resistance to steal stat.

**resource\_stat.stat\_heal** | `string` | The identifier used for heal-over-time effects.

**resource\_stat.stat\_heal\_percent** | `string` | The identifier used for percentage-based heal-over-time effects.

**resource\_stat.menu\_filename** | `filename` | The MenuStatBar definition file to use for displaying this stat.

**resource\_stat.text\_base** | `string` | The printed name of the base ("Max") stat as seen in-game.

**resource\_stat.text\_base\_desc** | `string` | The printed description of the base ("Max") stat as seen in-game.

**resource\_stat.text\_regen** | `string` | The name of the regeneration stat as seen in-game.

**resource\_stat.text\_regen\_desc** | `string` | The description of the regeneration stat as seen in-game.

**resource\_stat.text\_steal** | `string` | The name of the steal stat as seen in-game.

**resource\_stat.text\_steal\_desc** | `string` | The description of the steal stat as seen in-game.

**resource\_stat.text\_resist\_steal** | `string` | The name of the resistance to steal stat as seen in-game.

**resource\_stat.text\_resist\_steal\_desc** | `string` | The description of the resistance to steal stat as seen in-game.

**resource\_stat.text\_combat\_heal** | `string` | The name of the stat in combat text as seen during heal-over-time.

**resource\_stat.text\_log\_restore** | `string` | The text in the player's log when this stat is restored via EventManager's 'restore' property.

**resource\_stat.text\_log\_low** | `string` | The text in the player's log when trying to use a Power that requires more than the available amount of this resource.

**resource\_stat.text\_tooltip\_heal** | `string` | The text in Power tooltips used for heal-over-time Effects.

**resource\_stat.text\_tooltip\_cost** | `string` | The text in Power tooltips that describes the casting cost of this resource.

**resource\_stat.levelup\_restore** | `bool` | If true, this resource stat will be restored on level up. Defaults to true.



***
#### EventManager
Description of events in maps/ and npcs/

**event.type** | `string` | (IGNORED BY ENGINE) The "type" field, as used by Tiled and other mapping tools.

**event.activate** | `["on_trigger", "on_interact", "on_load", "on_leave", "on_mapexit", "on_clear", "static"]` | Set the state in which the event will be activated (map events only). on\_trigger = the player is standing in the event area or the player interacts with the hotspot. on\_interact = the player ineracts with the hotspot. on\_mapexit = as the player leaves the map. on\_leave = as the player steps outside of an event area they were previously inside of. on\_load = as the player enters a map. on\_clear = all of the enemies on a map have been defeated. static = constantly, every frame.

**event.location** | `rectangle` | Defines the location area for the event.

**event.hotspot** | `["location", rectangle]` | Event uses location as hotspot or defined by rect.

**event.cooldown** | `duration` | Duration for event cooldown in 'ms' or 's'.

**event.delay** | `duration` | Event will execute after a specified duration.

**event.reachable\_from** | `rectangle` | If the hero is inside this rectangle, they can activate the event.

**event.tooltip** | `string` | Tooltip for event

**event.intermap** | `filename, int, int, string : Map file, X, Y, Spawn point ID` | Jump to specific map. X/Y (optional) can be used to specifiy the spawn position. Alternatively, use position (-1, -1) and an ID to use the location of an intermap\_id event as the spawn point.

**event.intermap\_id** | `string` | Identifier used to specify an alternate spawn point for intermap events.

**event.intermap\_random** | `filename` | Pick a random map from a map list file and teleport to it.

**event.intramap** | `int, int : X, Y` | Jump to specific position within current map.

**event.mapmod** | `list(predefined_string, int, int, int) : Layer, X, Y, Tile ID` | Modify map tiles

**event.mapmod\_toggle** | `list(predefined_string, int, int, int, int) : Layer, X, Y, Tile ID A, Tile ID B` | Same as mapmod, except this will alternate between two tile IDs.

**event.soundfx** | `filename, int, int, bool : Sound file, X, Y, loop` | Filename of a sound to play. Optionally, it can be played at a specific location and/or looped. Note: Sounds attached to 'on\_load' events will loop by default.

**event.loot** | `list(loot)` | Add loot to the event.

**event.loot\_count** | `int, int : Min, Max` | Sets the minimum (and optionally, the maximum) amount of loot this event can drop. Overrides the global drop\_max setting.

**event.msg** | `string` | Adds a message to be displayed for the event.

**event.shakycam** | `duration` | Makes the camera shake for this duration in 'ms' or 's'.

**event.requires\_status** | `list(string)` | Event requires list of statuses

**event.requires\_not\_status** | `list(string)` | Event requires not list of statuses

**event.requires\_level** | `int` | Event requires hero level

**event.requires\_not\_level** | `int` | Event requires not hero level

**event.requires\_currency** | `int` | Event requires atleast this much currency

**event.requires\_not\_currency** | `int` | Event requires no more than this much currency

**event.requires\_item** | `list(item_id)` | Event requires specific item (not equipped). Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**event.requires\_not\_item** | `list(item_id)` | Event requires not having a specific item (not equipped). Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**event.requires\_class** | `predefined_string` | Event requires this base class

**event.requires\_not\_class** | `predefined_string` | Event requires not this base class

**event.requires\_tile** | `list(predefined_string, int, int, int) : Layer, X, Y, Tile ID` | Event requires tile at this layer and X/Y to match the ID

**event.requires\_not\_tile** | `list(predefined_string, int, int, int) : Layer, X, Y, Tile ID` | Event requires tile at this layer and X/Y to not match the ID

**event.set\_status** | `list(string)` | Sets specified statuses

**event.unset\_status** | `list(string)` | Unsets specified statuses

**event.remove\_currency** | `int` | Removes specified amount of currency from hero inventory

**event.remove\_item** | `list(item_id)` | Removes specified item from hero inventory. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**event.reward\_xp** | `int` | Reward hero with specified amount of experience points.

**event.reward\_currency** | `int` | Reward hero with specified amount of currency.

**event.reward\_item** | `(list(item_id)` | Reward hero with a specified item. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer. To maintain backwards compatibility, the quantity must be defined for at least the first item in the list in order to use this syntax.

**event.reward\_item** | `item_id, int : Item, Quantity` | Reward hero with y number of item x. NOTE: This syntax is maintained for backwards compatibility. It is recommended to use the above syntax instead.

**event.reward\_loot** | `list(loot)` | Reward hero with random loot.

**event.reward\_loot\_count** | `int, int : Min, Max` | Sets the minimum (and optionally, the maximum) amount of loot that reward\_loot can give the hero. Defaults to 1.

**event.restore** | `list(["hp", "mp", "hpmp", "status", "all", predefined_string])` | Restore the hero's HP, MP, and/or status. Resource stat base IDs are also valid.

**event.power** | `power_id` | Specify power coupled with event.

**event.power\_path** | `int, int, ["hero", point] : Source X, Source Y, Destination` | Path that an event power will take.

**event.power\_damage** | `float, float : Min, Max` | Range of power damage

**event.power\_stats** | `filename` | Entity stat file to use for this event's power spawner.

**event.power\_level** | `["default", "fixed", "source_level", "source_stat", "hero_level", "hero_stat"], float, predefined_string : Mode, Multiplier, Primary stat` | Level of this event's power spawner. The need for the last two parameters depends on the mode being used. The "default" mode will just use the entity's normal level and doesn't require any additional parameters. The "fixed" mode sets the multiplier as the enemy level. The level modes multiply with the target's level. The stat modes multiply by one of the target's primary stats. The stat is defined with the last parameter, which is simply the ID of the primary stat that should be used for scaling. Because the map has no level/stats of its own, the source modes use the hero's level/stats.

**event.spawn** | `list(predefined_string, int, int) : Enemy category, X, Y` | Spawn an enemy from this category at location

**event.spawn\_level** | `["default", "fixed", "source_level", "source_stat", "hero_level", "hero_stat"], float, predefined_string : Mode, Multiplier, Primary stat` | Level of the spawned entities. The need for the last two parameters depends on the mode being used. The "default" mode will just use the entity's normal level and doesn't require any additional parameters. The "fixed" mode sets the multiplier as the entity level. The level modes multiply with the target's level. The stat modes multiply by one of the target's primary stats. The stat is defined with the last parameter, which is simply the ID of the primary stat that should be used for scaling. Because the map has no level/stats of its own, the source modes use the hero's level/stats.

**event.stash** | `bool` | If true, the Stash menu if opened.

**event.npc** | `filename` | Filename of an NPC to start dialog with.

**event.music** | `filename` | Change background music to specified file.

**event.cutscene** | `filename` | Show specified cutscene by filename.

**event.repeat** | `bool` | If true, the event to be triggered again.

**event.save\_game** | `bool` | If true, the game is saved when the event is triggered. The respawn position is set to where the player is standing.

**event.book** | `["close", filename]` | Opens a book by filename. 'close' can be used in place of the filename to close an already open book.

**event.script** | `filename` | Loads and executes an Event from a file.

**event.chance\_exec** | `float` | Percentage chance that this event will execute when triggered.

**event.respec** | `["xp", "stats", "powers"], bool : Respec mode, Ignore class defaults` | Resets various aspects of the character's progression. Resetting "xp" also resets "stats". Resetting "stats" also resets "powers".

**event.show\_on\_minimap** | `bool` | If true, this event will be shown on the minimap if it is the appropriate type (e.g. an intermap teleport).

**event.parallax\_layers** | `filename` | Filename of a parallax layers definition to load.

**event.random\_status** | `repeatable(["append", "clear", "roll", "set", "unset"], list(string)) : Action, Statuses (append action only)` | Used to randomly pick a status from a list, and then set or unset it. Statuses are added to the list with the "append" action. The "roll" action will randomly pick from the list and set it as the current random status. The "set" and "unset" commands will function like set\_status and unset\_status, with the parameter being the current random status. Lastly, the "clear" action will empty the pool of random statuses. It is recommended to clear the list before you use it, as well as after you're done to prevent unintended side-effects.

**event.procgen\_filename** | `filename` | Filename of procedural map generation rules file.

**event.procgen\_link** | `["north", "south", "west", "east"]` | Only used in maps with the procgen\_type of "links". Defines a region to be used as a link. The tiles and objects in this region will replace the matching region of the target chunk that has the specified link.

**event.procgen\_door\_level** | `int` | Event will only be active on a specific door level. For procedural generation chunks only.



***
#### EventManager: Random Map List
Description of maps/random/lists/

**map** | `filename, int, int : Map file, X, Y` | Adds a map and optional spawn position to the random list of maps to teleport to.



***
#### FogOfWar
Description of engine/fow\_mask.txt

**header.radius** | `int` | Fog of war mask radius, also how far the player can see.

**header.bits\_per\_tile** | `int` | How may bits(subdivisions) a tile is made of. In powers of two. Example: if it is set to 4 then the tile will be subdivided in 4, let's say North, South, East, West.

**header.color\_dark** | `color` | Tint color for dark tiles. Used by fog of war type 2-tint.

**header.color\_fog** | `color` | Tint color for fog tiles. Used by fog of war type 2-tint.

**header.tileset\_dark** | `filename` | Filename of a tileset definition to use for unvisited areas. Used by fog of war type 3-overlay.

**header.tileset\_fog** | `filename` | Filename of a tileset definition to use for foggy areas. Used by fog of war type 3-overlay.

**bits.bit** | `string, int : Name, Value` | A fog of war bit definition can have any name. Better to keep it simple and short. There must be a bit definition that has the value 0. Example: If we have 4 bits per tile then we define: bit=BIT\_0,0, bit=BIT\_N,1, bit=BIT\_W,2, bit=BIT\_S,3, bit=BIT\_E,4.

**tiles.tile** | `string, repeatable(predefined_string) : Name, Bit definitions` | A fog of war tile definition can have any name. Better to keep it simple and short. There must be a tile definition that contains no bits and a tile definition that contains all bits. Example: A tile containing North and West bits will be tile=NW,BIT\_N,BIT\_W.

**mask.data** | `raw` | The mask definition is a matrix (2\*radius+1 by 2\*radius+1) that contains fog of war tile definitions. All the margins of the matrix must be the tile definition that contains all bits.



***
#### FontEngine: Font colors
Description of engine/font\_colors.txt

**menu\_normal** | `color` | Basic menu text color. Recommended: white.

**menu\_bonus** | `color` | Positive menu text color. Recommended: green.

**menu\_penalty** | `color` | Negative menu text color. Recommended: red.

**widget\_normal** | `color` | Basic widget text color. Recommended: white.

**widget\_disabled** | `color` | Disabled widget text color. Recommended: grey.

**combat\_givedmg** | `color` | Enemy damage text color. Recommended: white.

**combat\_takedmg** | `color` | Player damage text color. Recommended: red.

**combat\_crit** | `color` | Enemy critical damage text color. Recommended: yellow.

**combat\_buff** | `color` | Healing/buff text color. Recommended: green.

**combat\_miss** | `color` | Missed attack text color. Recommended: grey.

**requirements\_not\_met** | `color` | Unmet requirements text color. Recommended: red.

**item\_bonus** | `color` | Item bonus text color. Recommended: green.

**item\_penalty** | `color` | Item penalty text color. Recommended: red.

**item\_flavor** | `color` | Item flavor text color. Recommended: grey.

**hardcore\_color\_name** | `color` | Permadeath save slot player name color. Recommended: red.



***
#### Cutscene
Description of cutscenes in cutscenes/

**caption\_margins** | `float, float : X margin, Y margin` | Percentage-based margins for the caption text based on screen size

**caption\_background** | `color, int : Color, Alpha` | Color (RGBA) of the caption area background.

**vscroll\_speed** | `float` | The speed at which elements will scroll in 'vscroll' scenes. Defaults to 0.5.

**menu\_backgrounds** | `bool` | This cutscene will use a random fullscreen background image, like the title screen does

**music** | `filename` | The music file that will play during this cutscene.

**scene.caption** | `string` | A caption that will be shown.

**scene.image** | `filename, int : Filename, Scaling type` | Filename of an image that will be shown. The scaling type is a value between 0-2, corresponding to: none, fit height, fit screen.

**scene.pause** | `duration` | Pause before next component in 'ms' or 's'. A value of '-1' may be used to pause indefinitely.

**scene.soundfx** | `filename` | Filename of a sound that will be played

**vscroll.text** | `string` | A single, non-wrapping line of text.

**vscroll.image** | `filename` | Filename of an image that will be shown.

**vscroll.separator** | `int` | Places an invisible gap of a specified height between elements.



***
#### GameStateLoad
Description of menus/gameload.txt

**button\_new** | `int, int, alignment : X, Y, Alignment` | Position of the "New Game" button.

**button\_load** | `int, int, alignment : X, Y, Alignment` | Position of the "Load Game" button.

**button\_delete** | `int, int, alignment : X, Y, Alignment` | Position of the "Delete Save" button.

**button\_exit** | `int, int, alignment : X, Y, Alignment` | Position of the "Exit to Title" button.

**portrait** | `rectangle` | Position and dimensions of the portrait image.

**gameslot** | `rectangle` | Position and dimensions of the first game slot.

**name** | `label` | The label for the hero's name. Position is relative to game slot position.

**level** | `label` | The label for the hero's level. Position is relative to game slot position.

**class** | `label` | The label for the hero's class. Position is relative to game slot position.

**map** | `label` | The label for the hero's current location. Position is relative to game slot position.

**slot\_number** | `label` | The label for the save slot index. Position is relative to game slot position.

**loading\_label** | `label` | The label for the "Entering game world..."/"Loading saved game..." text.

**sprite** | `point` | Position for the avatar preview image in each slot

**visible\_slots** | `int` | The maximum numbers of visible save slots.

**text\_trim\_boundary** | `int` | The position of the right-side boundary where text will be shortened with an ellipsis. Position is relative to game slot position.

**show\_frame\_background** | `bool` | If true, the frame background image is drawn behind the menu.



***
#### GameStateNew: Layout
Description of menus/gamenew.txt

**button\_prev** | `int, int, alignment : X, Y, Alignment` | Position of button to choose the previous preset hero.

**button\_next** | `int, int, alignment : X, Y, Alignment` | Position of button to choose the next preset hero.

**button\_exit** | `int, int, alignment : X, Y, Alignment` | Position of "Cancel" button.

**button\_create** | `int, int, alignment : X, Y, Alignment` | Position of "Create" button.

**button\_permadeath** | `int, int, alignment : X, Y, Alignment` | Position of checkbox for toggling permadeath.

**button\_randomize** | `int, int, alignment : X, Y, Alignment` | Position of the "Randomize" button.

**name\_input** | `int, int, alignment : X, Y, Alignment` | Position of the hero name textbox.

**portrait\_label** | `label` | Label for the "Choose a Portrait" text.

**name\_label** | `label` | Label for the "Choose a Name" text.

**permadeath\_label** | `label` | Label for the "Permadeath?" text.

**classlist\_label** | `label` | Label for the "Choose a Class" text.

**classlist\_height** | `int` | Number of visible rows for the class list widget.

**portrait** | `rectangle` | Position and dimensions of the portrait image.

**class\_list** | `int, int, alignment : X, Y, Alignment` | Position of the class list.

**show\_classlist** | `bool` | Allows hiding the class list.

**class\_tip** | `int, int, alignment : X, Y, Alignment` | Position of the class description tooltip.

**show\_class\_tip** | `bool` | When true, shows a persistent tooltip with the description of the selected class. Defaults to false.

**show\_randomize** | `bool` | Toggles the visibility of the "Randomize" button.

**show\_permadeath** | `bool` | Toggles the visibility of the "Permadeath?" checkbox.

**random\_option** | `bool` | Initially picks a random character option (aka portrait/name).

**random\_class** | `bool` | Initially picks a random character class.

**show\_frame\_background** | `bool` | If true, the frame background image is drawn behind the menu.



***
#### GameStateNew: Hero options
Description of engine/hero\_options.txt

**option** | `int, string, string, filename, string : Index, Base, Head, Portrait, Name` | A default body, head, portrait, and name for a hero.



***
#### GameStatePlay: Titles
Description of engine/titles.txt

**title.title** | `string` | The displayed title.

**title.level** | `int` | Requires level.

**title.power** | `power_id` | Requires power.

**title.requires\_status** | `list(status)` | Requires status.

**title.requires\_not\_status** | `list(status)` | Requires not status.

**title.primary\_stat** | `predefined_string, predefined_string : Primary stat, Lesser primary stat` | Required primary stat(s). The lesser stat is optional.



***
#### GameStateTitle
Description of menus/gametitle.txt

**logo** | `filename, int, int, alignment : Image file, X, Y, Alignment` | Filename and position of the main logo image.

**play\_pos** | `int, int, alignment : X, Y, Alignment` | Position of the "Play Game" button.

**config\_pos** | `int, int, alignment : X, Y, Alignment` | Position of the "Configuration" button.

**credits\_pos** | `int, int, alignment : X, Y, Alignment` | Position of the "Credits" button.

**exit\_pos** | `int, int, alignment : X, Y, Alignment` | Position of the "Exit Game" button.



***
#### GameSwitcher: Default music
Description of engine/default\_music.txt

**music** | `filename` | Filename of a music file to play during game states that don't already have music.



***
#### GameSwitcher: Background images
Description of engine/menu\_backgrounds.txt

**background** | `repeatable(filename)` | Filename of a background image to be added to the pool of random menu backgrounds



***
#### GameSwitcher: FPS counter
Description of menus/fps.txt

**position** | `int, int, alignment : X, Y, Alignment` | Position of the fps counter.

**color** | `color` | Color of the fps counter text.



***
#### IconManager
Description of engine/icons.txt

**icon\_set** | `repeatable(icon_id, filename) : First ID, Image file` | Defines an icon graphics file to load, as well as the index of the first icon.

**text\_offset** | `point` | A pixel offset from the top-left to place item quantity text on icons.



***
#### InputState: Default Keybindings
Description of engine/default\_keybindings.txt. Use a bind value of '-1' to clear all bindings for an action. Type may be any of the follwing: 0 = Keyboard, 1 = Mouse, 2 = Gamepad button, 3 = Gamepad Axis. Human-readable key and gamepad mapping names may be used by prefixing the bind with "SDL:" (e.g. "SDL:space" or "SDL:leftstick"). If using the "SDL:" prefix for a gamepad axis, add ":-" to the end of the bind to get the negative direction (e.g. "SDL:leftx:-").

**default.cancel** | `[int, string], int : Bind, Type` | Bindings for "Cancel".

**default.accept** | `[int, string], int : Bind, Type` | Bindings for "Accept".

**default.up** | `[int, string], int : Bind, Type` | Bindings for "Up".

**default.down** | `[int, string], int : Bind, Type` | Bindings for "Down".

**default.left** | `[int, string], int : Bind, Type` | Bindings for "Left".

**default.right** | `[int, string], int : Bind, Type` | Bindings for "Right".

**default.bar1** | `[int, string], int : Bind, Type` | Bindings for "Bar1".

**default.bar2** | `[int, string], int : Bind, Type` | Bindings for "Bar2".

**default.bar3** | `[int, string], int : Bind, Type` | Bindings for "Bar3".

**default.bar4** | `[int, string], int : Bind, Type` | Bindings for "Bar4".

**default.bar5** | `[int, string], int : Bind, Type` | Bindings for "Bar5".

**default.bar6** | `[int, string], int : Bind, Type` | Bindings for "Bar6".

**default.bar7** | `[int, string], int : Bind, Type` | Bindings for "Bar7".

**default.bar8** | `[int, string], int : Bind, Type` | Bindings for "Bar8".

**default.bar9** | `[int, string], int : Bind, Type` | Bindings for "Bar9".

**default.bar0** | `[int, string], int : Bind, Type` | Bindings for "Bar0".

**default.main1** | `[int, string], int : Bind, Type` | Bindings for "Main1".

**default.main2** | `[int, string], int : Bind, Type` | Bindings for "Main2".

**default.character** | `[int, string], int : Bind, Type` | Bindings for "Character".

**default.inventory** | `[int, string], int : Bind, Type` | Bindings for "Inventory".

**default.powers** | `[int, string], int : Bind, Type` | Bindings for "Powers".

**default.log** | `[int, string], int : Bind, Type` | Bindings for "Log".

**default.equipment\_swap** | `[int, string], int : Bind, Type` | Bindings for "Next Equip Set".

**default.equipment\_swap\_prev** | `[int, string], int : Bind, Type` | Bindings for "Previous Equip Set".

**default.minimap\_mode** | `[int, string], int : Bind, Type` | Bindings for "Mini-map Mode".

**default.loot\_tooltip\_mode** | `[int, string], int : Bind, Type` | Bindings for "Loot Tooltip Mode".

**default.actionbar** | `[int, string], int : Bind, Type` | Bindings for "Action Bar".

**default.menu\_page\_next** | `[int, string], int : Bind, Type` | Bindings for "Menu: Next Page".

**default.menu\_page\_prev** | `[int, string], int : Bind, Type` | Bindings for "Menu: Previous Page".

**default.menu\_activate** | `[int, string], int : Bind, Type` | Bindings for "Menu: Activate".

**default.pause** | `[int, string], int : Bind, Type` | Bindings for "Pause Game".

**default.cycle\_menus** | `[int, string], int : Bind, Type` | Bindings for "Cycle Menus".

**default.aim\_up** | `[int, string], int : Bind, Type` | Bindings for "Aim Up".

**default.aim\_down** | `[int, string], int : Bind, Type` | Bindings for "Aim Down".

**default.aim\_left** | `[int, string], int : Bind, Type` | Bindings for "Aim Left".

**default.aim\_right** | `[int, string], int : Bind, Type` | Bindings for "Aim Right".

**default.developer\_menu** | `[int, string], int : Bind, Type` | Bindings for "Developer Menu".

**default.developer\_cmd\_1** | `[int, string], int : Bind, Type` | Bindings for "Developer Command 1".

**default.developer\_cmd\_2** | `[int, string], int : Bind, Type` | Bindings for "Developer Command 2".

**default.developer\_cmd\_3** | `[int, string], int : Bind, Type` | Bindings for "Developer Command 3".



***
#### ItemManager: Items
Description of Items in items/items.txt.

**id** | `item_id` | An uniq id of the item used as reference from other classes.

**name** | `string` | Item name displayed on long and short tooltips.

**flavor** | `string` | A description of the item.

**level** | `int` | The item's level.

**icon** | `icon_id` | An id for the icon to display for this item.

**book** | `filename` | A book file to open when this item is activated.

**book\_is\_readable** | `bool` | If true, "read" is displayed in the tooltip instead of "use". Defaults to true.

**quality** | `predefined_string` | Item quality matching an id in items/qualities.txt

**item\_type** | `predefined_string` | Equipment slot matching an id in items/types.txt

**equip\_flags** | `list(predefined_string)` | A comma separated list of flags to set when this item is equipped. See engine/equip\_flags.txt.

**dmg** | `predefined_string, float, float : Damage type, Min, Max` | Defines the item's base damage type and range. Max may be ommitted and will default to Min.

**dmg\_min** | `predefined_string, level_scaled_value : Damage type, Min` | Same as the 'min' component of the 'dmg' property, but supports level-scaled syntax.

**dmg\_max** | `predefined_string, level_scaled_value : Damage type, Max` | Same as the 'max' component of the 'dmg' property, but supports level-scaled syntax.

**abs** | `float, float : Min, Max` | Defines the item absorb value, if only min is specified the absorb value is fixed.

**abs\_min** | `level_scaled_value` | Same as the 'min' component of the 'abs' property, but supports level-scaled syntax.

**abs\_max** | `level_scaled_value` | Same as the 'max' component of the 'abs' property, but supports level-scaled syntax.

**requires\_level** | `list(level_scaled_value)` | The hero's level must match or exceed this value in order to equip this item.

**requires\_stat** | `repeatable(predefined_string, list(level_scaled_value)) : Primary stat name, Value` | Make item require specific stat level ex. requires\_stat=physical,6 will require hero to have level 6 in physical stats

**requires\_class** | `predefined_string` | The hero's base class (engine/classes.txt) must match for this item to be equipped.

**bonus** | `repeatable(stat_id, list(level_scaled_value)) : Stat ID, Value` | Adds a bonus to the item by stat ID, example: bonus=hp,50

**bonus\_power\_level** | `repeatable(power_id, list(level_scaled_value)) : Base power, Bonus levels` | Grants bonus levels to a given base power.

**soundfx** | `filename` | Sound effect filename to play for the specific item.

**soundfx\_craft** | `filename` | Sound effect filename to play when crafting this item in the Vendor menu's Craft tab.

**soundfx\_craft\_override** | `bool` | If false (the default), this item's soundfx\_craft will play in unison with the Vendor's soundfx\_craft. Otherwise, only this item's soundfx\_craft will play.

**gfx** | `filename` | Filename of an animation set to display when the item is equipped.

**loot\_animation** | `repeatable(filename, int, int) : Loot image, Min quantity, Max quantity` | Specifies the loot animation file for the item. The max quantity, or both quantity values, may be omitted.

**power** | `power_id` | Adds a specific power to the item which makes it usable as a power and can be placed in action bar.

**replace\_power** | `repeatable(power_id, power_id) : Old power, New power` | Replaces the old power id with the new power id in the action bar when equipped.

**power\_desc** | `string` | A string describing the additional power.

**price** | `list(level_scaled_value)` | The amount of currency the item costs, if set to 0 the item cannot be sold.

**price\_per\_level** | `int` | (Deprecated in v1.14.17; Use 'price=player\_level:{value}' instead). Additional price for each player level above 1

**price\_sell** | `list(level_scaled_value)` | The amount of currency the item is sold for, if set to 0 the sell prices is prices*vendor\_ratio.

**max\_quantity** | `int` | Max item count per stack.

**pickup\_status** | `list(status)` | Set campaign statuses when item is picked up. Typically used for quest items.

**stepfx** | `predefined_string` | Sound effect when walking, this applies only to armors.

**disable\_slots** | `list(predefined_string)` | A comma separated list of equip slot types to disable when this item is equipped.

**quest\_item** | `bool` | If true, this item is a quest item and can not be dropped or sold. The item also can't be stashed, unless the no\_stash property is set to something other than "all".

**no\_stash** | `["ignore", "private", "shared", "all"]` | If not set to 'ignore', this item will not be able to be put in the corresponding stash.

**script** | `filename` | Loads and executes a script file when the item is activated from the player's inventory.

**loot\_drops\_max** | `int` | The number of instances of this item that can drop during a single loot event.

**randomizer\_def** | `filename` | Randomizer definition file for this item. See "ItemManager: Randomizer Definition".

**crafting\_items** | `repeatable(list(item_id))` | A list of items that are required to craft this item from within the vendor menu. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.



***
#### ItemManager: Types
Definition of a item types, items/types.txt...

**settings.sort\_order** | `list(predefined_string)` | Defines the order to be used when sorting items by type.

**type.id** | `string` | Item type identifier.

**type.name** | `string` | Item type name.

**type.auto\_pickup** | `bool` | Allows items of this type to be picked up automatically.

**type.auto\_actionbar** | `bool` | Flags items of this type to be automatically added to the actionbar (if the item has a power) when obtained. Defaults to false, except if the 'id' of this type is 'consumable'.



***
#### ItemManager: Qualities
Definition of a item qualities, items/types.txt...

**settings.sort\_order** | `list(predefined_string)` | Defines the order to be used when sorting items by quality.

**quality.id** | `string` | Item quality identifier.

**quality.name** | `string` | Item quality name.

**quality.color** | `color` | Item quality color.

**quality.overlay\_icon** | `icon_id` | The icon to be used as an overlay.



***
#### ItemManager: Sets
Definition of a item sets, items/sets.txt...

**id** | `int` | A uniq id for the item set.

**name** | `string` | Name of the item set.

**items** | `list(item_id)` | List of item id's that is part of the set.

**color** | `color` | A specific of color for the set.

**bonus** | `repeatable(int, stat_id, list(level_scaled_value)) : Required set item count, Stat ID, Value` | Bonus to append to items in the set.

**bonus\_power\_level** | `repeatable(int, power_id, list(level_scaled_value)) : Required set item count, Base power, Bonus levels` | Grants bonus levels to a given base power.



***
#### ItemManager: Randomizer Definition
Description of item randomizer configuration in items/random/...

**option.chance** | `float` | Percent chance that this option will be picked when generating an item.

**option.quality** | `predefined_string` | The quality ID that will be assigned to the item.

**option.bonus\_count** | `int, int : Minimum count, Maximum count` | The range used to determine the number of bonuses for the item.

**option.level\_src** | `["base", "hero"]` | Determines how option.level\_range will be applied. If "base", the source item's level will be used. If "hero", the player's current level will be used.

**option.level\_range** | `int, int : Minimum level, Maximum level` | The range used to determine the item level. The resulting item level is relative, depending on the value of option.level\_src.

**bonuses.bonus** | `repeatable(stat_id, list(level_scaled_value)) : Stat ID, Value` | Adds a bonus to the item by stat ID. The level\_scaled\_value here is extended for randomization to also support the maximum value and the step. These additional values are delimited by colons. Example: bonus=hp,base:50:100:1

**bonuses.bonus\_power\_level** | `repeatable(power_id, list(level_scaled_value)) : Base power, Bonus levels` | Grants bonus levels to a given base power. The level\_scaled\_value here is extended for randomization to also support the maximum value and the step. These additional values are delimited by colons. Example: bonus=1,base:1:5:1





***
#### LootManger
Description of loot tables in loot/

**loot** | `loot` | Compact form of defining a loot table entry.

**status\_loot** | `string, loot : Required status, Loot definition` | Compact form of defining a loot table entry with a required campaign status.

**loot.id** | `[item_id, "currency"]` | The ID of the loot item. "currency" will use the item ID defined as currency\_id in engine/misc.txt.

**loot.chance** | `[float, "fixed"]` | The chance that the item will drop. "fixed" will drop the item no matter what before the random items are picked. This is different than setting a chance of 100, in which the item could be replaced with another random item.

**loot.quantity** | `int, int : Min quantity, Max quantity (optional)` | The quantity of item in the dropped loot stack.

**loot.requires\_status** | `string` | A single campaign status that is required for the item to be able to drop. Status IDs only; status expressions are not supported here.

**loot.requires\_level** | `int, int : Min player level, Max player level` | The player's level must be in this range for the item to drop.

**loot.quantity\_per\_level** | `int, int : Min quantity, Max quantity` | Multiplied by the player level minus one and added on top of 'quantity'.



***
#### Map
Description of maps/

**title** | `string` | Title of map

**width** | `int` | Width of map

**height** | `int` | Height of map

**tileset** | `filename` | Filename of a tileset definition to use for map

**music** | `filename` | Filename of background music to use for map

**hero\_pos** | `point` | The player will spawn in this location if no point was previously given.

**parallax\_layers** | `filename` | Filename of a parallax layers definition.

**background\_color** | `color, int : Color, alpha` | Background color for the map.

**fogofwar** | `int` | Set the fog of war type. 0-disabled, 1-minimap, 2-tint, 3-overlay. Overrides engine settings.

**save\_fogofwar** | `bool` | If true, the fog of war layer keeps track of the progress. Overrides engine settings.

**tilewidth** | `int` | Inherited from Tiled map file. Unused by engine.

**tileheight** | `int` | Inherited from Tiled map file. Unused by engine.

**procgen\_type** | `["links", "normal", "start", "end", "key", "door_north_south", "door_west_east"]` | Defines the type of chunk this map is when used in procedural map generation.

**procgen\_unique\_status** | `status` | Sets this campaign status once this map is placed as a chunk during procedural generation. Once the status is set, the chunk will no longer be eligible to be placed.

**procgen\_reset\_status** | `status` | If the map contains a procgen region, it will be regenerated if this campaign status is set.

**layer.type** | `string` | Map layer type.

**layer.format** | `string` | Format for map layer, must be 'dec'

**layer.data** | `raw` | Raw map layer data

**enemygroup.type** | `string` | (IGNORED BY ENGINE) The "type" field, as used by Tiled and other mapping tools.

**enemygroup.category** | `predefined_string` | The category of enemies that will spawn in this group.

**enemygroup.level** | `int, int : Min, Max` | Defines the level range of enemies in group. If only one number is given, it's the exact level.

**enemygroup.location** | `rectangle` | Location area for enemygroup

**enemygroup.number** | `int, int : Min, Max` | Defines the range of enemies in group. If only one number is given, it's the exact amount.

**enemygroup.chance** | `float` | Initial percentage chance that this enemy group will be able to spawn enemies.

**enemygroup.direction** | `direction` | Direction that enemies will initially face.

**enemygroup.waypoints** | `list(point)` | Enemy waypoints; single enemy only; negates wander\_radius

**enemygroup.wander\_radius** | `int` | The radius (in tiles) that an enemy will wander around randomly; negates waypoints

**enemygroup.requires\_status** | `list(string)` | Statuses required to be set for enemy group to load

**enemygroup.requires\_not\_status** | `list(string)` | Statuses required to be unset for enemy group to load

**enemygroup.requires\_level** | `int` | Player level must be equal or greater to load enemy group

**enemygroup.requires\_not\_level** | `int` | Player level must be lesser to load enemy group

**enemygroup.requires\_currency** | `int` | Player currency must be equal or greater to load enemy group

**enemygroup.requires\_not\_currency** | `int` | Player currency must be lesser to load enemy group

**enemygroup.requires\_item** | `list(item_id)` | Item required to exist in player inventory to load enemy group. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**enemygroup.requires\_not\_item** | `list(item_id)` | Item required to not exist in player inventory to load enemy group. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**enemygroup.requires\_class** | `predefined_string` | Player base class required to load enemy group

**enemygroup.requires\_not\_class** | `predefined_string` | Player base class not required to load enemy group

**enemygroup.invincible\_requires\_status** | `list(string)` | Enemies in this group are invincible to hero attacks when these statuses are set.

**enemygroup.invincible\_requires\_not\_status** | `list(string)` | Enemies in this group are invincible to hero attacks when these statuses are not set.

**enemygroup.spawn\_level** | `["default", "fixed", "source_level", "source_stat", "hero_level", "hero_stat"], float, predefined_string : Mode, Multiplier, Primary stat` | The level of spawned creatures. The need for the last two parameters depends on the mode being used. The "default" mode will just use the entity's normal level and doesn't require any additional parameters. The "fixed" mode sets the multiplier as the enemy level. The level modes multiply with the target's level. The stat modes multiply by one of the target's primary stats. The stat is defined with the last parameter, which is simply the ID of the primary stat that should be used for scaling. Because the map has no level/stats of its own, the source modes use the hero's level/stats.

**npc.type** | `string` | (IGNORED BY ENGINE) The "type" field, as used by Tiled and other mapping tools.

**npc.filename** | `filename` | Filename of an NPC definition.

**npc.location** | `point` | Location of NPC

**npc.requires\_status** | `list(string)` | Statuses required to be set for NPC load

**npc.requires\_not\_status** | `list(string)` | Statuses required to be unset for NPC load

**npc.requires\_level** | `int` | Player level must be equal or greater to load NPC

**npc.requires\_not\_level** | `int` | Player level must be lesser to load NPC

**npc.requires\_currency** | `int` | Player currency must be equal or greater to load NPC

**npc.requires\_not\_currency** | `int` | Player currency must be lesser to load NPC

**npc.requires\_item** | `list(item_id)` | Item required to exist in player inventory to load NPC. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**npc.requires\_not\_item** | `list(item_id)` | Item required to not exist in player inventory to load NPC. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**npc.requires\_class** | `predefined_string` | Player base class required to load NPC

**npc.requires\_not\_class** | `predefined_string` | Player base class not required to load NPC

**npc.direction** | `direction` | Direction that NPC will initially face.

**npc.waypoints** | `list(point)` | NPC waypoints; negates wander\_radius

**npc.wander\_radius** | `int` | The radius (in tiles) that an NPC will wander around randomly; negates waypoints



***
#### Map: Procedural generation rules
Description of maps/procgen\_rules

**settings.doors\_max** | `int` | Maximum number of door chunks that can be placed in this region.

**settings.main\_path\_length\_min** | `int` | Minimum length of the 'main' path (start chunk to end chunk).

**settings.main\_path\_length\_max** | `int` | Maximum length of the 'main' path (start chunk to end chunk).

**settings.main\_path\_attempts\_max** | `int` | Maximum number of attempts to generate the main path to match the min/max constraints.

**settings.branch\_length\_min** | `int` | Minimum number of steps taken when creating a branch off the main path.

**settings.branch\_length\_max** | `int` | Maximum number of steps taken when creating a branch off the main path.

**settings.branches\_per\_door\_level\_max** | `int` | Maximum number of branches that can be created between each 'door level'. A door level is defined as the set of chunks between a set of 2 door chunks (start and end chunks count as doors here).

**settings.door\_spacing\_min** | `int` | The minimum number of chunk length of each door level.

**chunks.filename** | `repeatable(filename)` | Map chunk file.



***
#### MapParallax
Description of maps/parallax/

**layer.image** | `filename` | Image file to use as a scrolling background.

**layer.speed** | `float` | Speed at which the background will move relative to the camera.

**layer.fixed\_speed** | `float, float : X speed, Y speed` | Speed at which the background will move independent of the camera movement.

**layer.map\_layer** | `string` | The tile map layer that this parallax layer will be rendered on top of.



***
#### MenuActionBar
Description of menus/actionbar.txt

**slot** | `repeatable(int, int, int, bool) : Index, X, Y, Locked` | Index (max 10) and position for power slot. If a slot is locked, its Power can't be changed by the player.

**slot\_M1** | `point, bool : Position, Locked` | Position for the primary action slot. If the slot is locked, its Power can't be changed by the player.

**slot\_M2** | `point, bool : Position Locked` | Position for the secondary action slot. If the slot is locked, its Power can't be changed by the player.

**char\_menu** | `point` | Position for the Character menu button.

**inv\_menu** | `point` | Position for the Inventory menu button.

**powers\_menu** | `point` | Position for the Powers menu button.

**log\_menu** | `point` | Position for the Log menu button.

**tooltip\_length** | `["short", "long_menu", "long_all"]` | The length of power descriptions in tooltips. 'short' will display only the power name. 'long\_menu' (the default setting) will display full tooltips, but only for powers that are in the Powers menu. 'long\_all' will display full tooltips for all powers.

**powers\_overlap\_slots** | `bool` | When true, the power icon is drawn on top of the empty slot graphic for any given slot. If false, the empty slot graphic will only be drawn if there's not a power in the slot. The default value is false.

**enable\_gamepad\_nav** | `bool` | When true, the actionbar can be interacted with via the next/prev/activate menu bindings. Defaults to true.

**enable\_main2\_activate** | `bool` | Enables using MAIN2 on slots to activate powers. Defaults to true.



***
#### MenuActiveEffects
Description of menus/activeeffects.txt

**vertical** | `bool` | True is vertical orientation; False is horizontal orientation.

**wrap\_before** | `bool` | Determines where to place icons when they need to wrap to fit on the screen. The default is false, which will place icons from top to bottom (or left to right if using the vertical orientation).



***
#### MenuBook
Description of books in books/

**close** | `point` | Position of the close button.

**image.image\_pos** | `point` | Position of the image.

**image.image** | `filename` | Filename of the image.

**image.image\_icon** | `icon_id` | Use an icon as the image instead of a file.

**image.requires\_status** | `list(status)` | Image requires these campaign statuses in order to be visible.

**image.requires\_not\_status** | `list(status)` | Image must not have any of these campaign statuses in order to be visible.

**text.text\_pos** | `int, int, int, ["left", "center", "right"] : X, Y, Width, Text justify` | Position of the text.

**text.text\_font** | `color, string : Font color, Font style` | Font color and style.

**text.text\_shadow** | `bool` | If true, the text will have a black shadow like the text labels in various menus.

**text.text** | `string` | The text to be displayed.

**text.requires\_status** | `list(status)` | Text requires these campaign statuses in order to be visible.

**text.requires\_not\_status** | `list(status)` | Text must not have any of these campaign statuses in order to be visible.

**button.button\_pos** | `point` | Position of the button.

**button.button\_image** | `filename` | Image file to use for this button. Default is the normal menu button.

**button.text** | `string` | Optional text label for the button.

**button.${EVENT\_COMPONENT}** | `Event components to execute when the button is clicked. See the definitions in EventManager for possible attributes.` | 

**event\_open.${EVENT\_COMPONENT}** | `Event components to execute when the book is opened. See the definitions in EventManager for possible attributes.` | 

**event\_close.${EVENT\_COMPONENT}** | `Event components to execute when the book is closed. See the definitions in EventManager for possible attributes.` | 



***
#### MenuCharacter
Description of menus/character.txt

**close** | `point` | Position of the close button.

**label\_title** | `label` | Position of the "Character" text.

**upgrade\_primary** | `predefined_string, point : Primary stat name, Button position` | Position of the button used to add a stat point to this primary stat.

**statlist** | `point` | Position of the scrollbox containing non-primary stats.

**statlist\_rows** | `int` | The height of the statlist in rows.

**statlist\_scrollbar\_offset** | `int` | Right margin in pixels for the statlist's scrollbar.

**label\_name** | `label` | Position of the "Name" text.

**label\_level** | `label` | Position of the "Level" text.

**label\_primary** | `predefined_string, label : Primary stat name, Text positioning` | Position of the text label for this primary stat.

**name** | `rectangle` | Position of the player's name and dimensions of the tooltip hotspot.

**level** | `rectangle` | Position of the player's level and dimensions of the tooltip hotspot.

**primary** | `predefined_string, rectangle : Primary stat name, Hotspot position` | Position of this primary stat value display and dimensions of its tooltip hotspot.

**unspent** | `label` | Position of the label showing the number of unspent stat points.

**show\_resists** | `bool` | Hide the "Resist Damage" stats in the statlist if set to false.

**show\_stat** | `stat_id, bool : Stat ID, Visible` | Hide the matching stat ID in the statlist if set to false.

**name\_max\_width** | `int` | The maxiumum width, in pixels, that the character name can occupy until it is abbreviated.



***
#### MenuConfig
Description of menus/config.txt

**button\_ok** | `int, int, alignment : X, Y, Alignment` | Position of the "OK" button. Not used in the pause menu.

**button\_defaults** | `int, int, alignment : X, Y, Alignment` | Position of the "Defaults" button. Not used in the pause menu.

**button\_cancel** | `int, int, alignment : X, Y, Alignment` | Position of the "Cancel" button. Not used in the pause menu.

**show\_frame\_background** | `bool` | If true, the frame background image is drawn behind the menu. Not used in the pause menu.

**listbox\_scrollbar\_offset** | `int` | Horizontal offset from the right of listboxes (mods, languages, etc) to place the scrollbar.

**frame\_offset** | `point` | Offset for all the widgets contained under each tab.

**tab\_offset** | `point` | Offset for the row of tabs.

**background\_offset** | `point` | Offset of the background image. Defaults to a calculated value based on the tab height.

**activemods** | `int, int, int, int : Label X, Label Y, Widget X, Widget Y` | Position of the "Active Mods" list box relative to the frame.

**activemods\_height** | `int` | Number of visible rows for the "Active Mods" list box.

**inactivemods** | `int, int, int, int : Label X, Label Y, Widget X, Widget Y` | Position of the "Available Mods" list box relative to the frame.

**inactivemods\_height** | `int` | Number of visible rows for the "Available Mods" list box.

**activemods\_shiftup** | `point` | Position of the button to shift mods up in "Active Mods" relative to the frame.

**activemods\_shiftdown** | `point` | Position of the button to shift mods down in "Active Mods" relative to the frame.

**activemods\_deactivate** | `point` | Position of the "Disable" button relative to the frame.

**inactivemods\_activate** | `point` | Position of the "Enable" button relative to the frame.

**inactivemods\_filter** | `point` | Position of the game filter widget for inactive mods.

**scrollpane** | `rectangle` | Position of the keybinding scrollbox relative to the frame.

**scrollpane\_padding** | `int, int : Horizontal padding, Vertical padding` | Pixel padding for each item listed in a tab's scroll box.

**scrollpane\_separator\_color** | `color` | Color of the separator line in between scroll box items.

**keybinds\_bg\_color** | `color, int : Color, Alpha` | Background color and alpha for the keybindings scrollbox.



***
#### MenuConfirm
Description of menus/confirm.txt

**close** | `point` | Position of the close button.

**label\_title** | `label` | Position of the title text.

**action\_list** | `point` | Position of the action selector widget.



***
#### Menu
Description of menus in menus/

**pos** | `rectangle` | Menu position and dimensions

**align** | `alignment` | Position relative to screen edges

**soundfx\_open** | `filename` | Filename of a sound to play when opening this menu.

**soundfx\_close** | `filename` | Filename of a sound to play when closing this menu.

**background** | `filename` | Filename of the background image for this menu.

**enabled** | `bool` | Used to toggle the ability to open this menu. Only used for Character, Inventory, Powers, and Log menus.



***
#### MenuDevConsole
Description of menus/devconsole.txt

**font** | `predefined_string` | Regular font to use. Defaults to "font\_regular".

**font\_bold** | `predefined_string` | Regular font to use. Defaults to "font\_bold".

**color\_background** | `color, alpha` | Background fill color for menu.

**color\_resize\_handle** | `color, alpha` | Fill color for resize handle at the bottom of the menu.



***
#### MenuEnemy
Description of menus/enemy.txt

**bar\_pos** | `rectangle` | Position and dimensions of the health bar.

**text\_pos** | `label` | Position of the text displaying the enemy's name and level.

**bar\_fill\_offset** | `point` | Offset of the bar's fill graphics relative to the bar\_pos X/Y.

**bar\_fill\_size** | `int, int : Width, Height` | Size of the bar's fill graphics. If not defined, the width/height of bar\_pos is used.

**bar\_gfx** | `filename` | Filename of the image to use for the "fill" of the bar.

**timeout** | `duration` | The amount of time before the menu disappears when no enemy is targeted. Defaults to 10 seconds.



***
#### MenuGameOver
Description of menus/game\_over.txt

**label\_title** | `label` | Position of the "Game Over" text.

**button\_continue** | `point` | Position of the "Continue" button.

**button\_exit** | `point` | Position of the "Exit" button.



***
#### MenuHUDLog
Description of menus/hudlog.txt

**enable\_overlay** | `bool` | If true, shows an overlay of the last message on top of other menus.

**start\_at\_bottom** | `bool` | If true, messages start at the bottom and get pushed up. If false, messages start at the top and get pushed down.

**overlay\_at\_bottom** | `bool` | If true, the overlay message will be at the bottom of the HUD log area. If false, it will be at the top.



***
#### MenuInventory
Description of menus/inventory.txt

**close** | `point` | Position of the close button.

**set\_button** | `int, int, int, filename : ID, Widget X, Widget Y, Image file` | Set number, position and image filename for an equipment swap set button.

**set\_previous** | `int, int, filename : Widget X, Widget Y, Image file` | Position and image filename for an equipment swap set previous button.

**set\_next** | `int, int, filename : Widget X, Widget Y, Image file` | Position and image filename for an equipment swap set next button.

**label\_equipment\_set** | `label` | Label showing the active equipment set.

**equipment\_slot** | `repeatable(int, int, string, int) : X, Y, Slot Type, Equipment set` | Position, item type and equipment set number of an equipment slot. Equipment set number is "0" for shared items."

**carried\_area** | `point` | Position of the first normal inventory slot.

**carried\_cols** | `int` | The number of columns for the normal inventory.

**carried\_rows** | `int` | The number of rows for the normal inventory.

**label\_title** | `label` | Position of the "Inventory" label.

**currency** | `label` | Position of the label that displays the total currency being carried.

**help** | `rectangle` | A mouse-over area that displays some help text for inventory shortcuts.

**preview\_enabled** | `bool` | When enabled, the player is drawn in the inventory menu as they appear in the game world. Disabled by default.

**preview\_pos** | `point` | Position of the preview image. The character is drawn so that this point should lie between their feet, or thereabouts.

**sort\_enabled** | `bool` | Enables the button for sorting carried items. Defaults to false. The button image is expected to be located at 'images/menus/buttons/button\_sort.png'.

**sort\_pos** | `point` | Position of the sort button.



***
#### MenuLog
Description of menus/log.txt

**label\_title** | `label` | Position of the "Log" text.

**close** | `point` | Position of the close button.

**tab\_area** | `rectangle` | The position of the row of tabs, followed by the dimensions of the log text area.



***
#### MenuMiniMap
Description of menus/minimap.txt

**map\_pos** | `rectangle` | Position and dimensions of the map.

**text\_pos** | `label` | Position of the text label with the map name.

**color\_wall** | `color, int : Color, Alpha` | Color used for walls.

**color\_obst** | `color, int : Color, Alpha` | Color used for small obstacles and pits.

**color\_hero** | `color, int : Color, Alpha` | Color used for the player character.

**color\_enemy** | `color, int : Color, Alpha` | Color used for enemies engaged in combat.

**color\_ally** | `color, int : Color, Alpha` | Color used for allies.

**color\_npc** | `color, int : Color, Alpha` | Color used for NPCs.

**color\_teleport** | `color, int : Color, Alpha` | Color used for intermap teleports.

**button\_config** | `point` | Position of the 'Configuration' button. The button will be hidden if not defined.

**default\_zoom\_level** | `int` | Zoom level of the map when viewed at "1x". By default, this is 1, which equates to each tile being 1 pixel tall.



***
#### MenuNumPicker
Description of menus/num\_picker.txt

**label\_title** | `label` | Position of the "Enter amount:" text.

**confirm** | `point` | Position of the "OK" button.

**increase** | `point` | Position of the button used to increase the value.

**decrease** | `point` | Position of the button used to decrease the value.

**close** | `point` | Position of the button used to close the number picker window.

**input** | `point` | Position of the text input box.



***
#### MenuPowers: Menu layout
Description of menus/powers.txt

**label\_title** | `label` | Position of the "Powers" text.

**unspent\_points** | `label` | Position of the text that displays the amount of unused power points.

**close** | `point` | Position of the close button.

**tab\_area** | `rectangle` | Position and dimensions of the tree pages.

**upgrade\_button\_offset** | `point` | X/Y offset of the upgrade button relative to each power icon. Defaults to (ICON\_SIZE, 0)

**tooltip\_text\_shield** | `string` | Text to use in place of "Magical Shield".

**tooltip\_text\_heal** | `string` | Text to use in place of "Healing".



***
#### MenuPowers: Power tree layout
Description of powers/trees/

**background** | `filename` | Filename of the default background image

**tab.title** | `string` | The name of this power tree tab

**tab.background** | `filename` | Filename of the background image for this tab's power tree

**power.id** | `power_id` | A power id from powers/powers.txt for this slot.

**power.tab** | `int` | Tab index to place this power on, starting from 0.

**power.position** | `point` | Position of this power icon; relative to MenuPowers "pos".

**power.requires\_point** | `bool` | Power requires a power point to unlock.

**power.requires\_primary** | `predefined_string, int : Primary stat name, Required value` | Power requires this primary stat to be at least the specificed value.

**power.requires\_level** | `int` | Power requires at least this level for the hero.

**power.requires\_power** | `power_id` | Power requires another power id.

**power.requires\_status** | `repeatable(status)` | Power requires this campaign status.

**power.requires\_not\_status** | `repeatable(status)` | Power requires not having this campaign status.

**power.visible\_requires\_status** | `repeatable(status)` | (Deprecated as of v1.11.75) Hide the power if we don't have this campaign status.

**power.visible\_requires\_not\_status** | `repeatable(status)` | (Deprecated as of v1.11.75) Hide the power if we have this campaign status.

**power.upgrades** | `list(power_id)` | A list of upgrade power ids that this power slot can upgrade to. Each of these powers should have a matching upgrade section.

**power.visible** | `bool` | Controls whether or not a power is visible or hidden regardless of unlocked state. Defaults to true.

**power.visible\_check\_locked** | `bool` | When set to true, the power will be hidden if it is locked. Defaults to false.

**power.visible\_check\_status** | `bool` | When set to true, the power will be hidden if its status requirements are not met. Defaults to false.

**upgrade.id** | `power_id` | A power id from powers/powers.txt for this upgrade.

**upgrade.requires\_primary** | `predefined_string, int : Primary stat name, Required value` | Upgrade requires this primary stat to be at least the specificed value.

**upgrade.requires\_point** | `bool` | Upgrade requires a power point to unlock.

**upgrade.requires\_level** | `int` | Upgrade requires at least this level for the hero.

**upgrade.requires\_power** | `int` | Upgrade requires another power id.

**upgrade.requires\_status** | `repeatable(status)` | Upgrade requires this campaign status.

**upgrade.requires\_not\_status** | `repeatable(status)` | Upgrade requires not having this campaign status.

**upgrade.visible\_requires\_status** | `repeatable(status)` | (Deprecated as of v1.11.75) Hide the upgrade if we don't have this campaign status.

**upgrade.visible\_requires\_not\_status** | `repeatable(status)` | (Deprecated as of v1.11.75) Hide the upgrade if we have this campaign status.

**upgrade.visible** | `bool` | Controls whether or not a power is visible or hidden regardless of unlocked state. Defaults to true.

**upgrade.visible\_check\_locked** | `bool` | When set to true, the power will be hidden if it is locked. Defaults to false.

**upgrade.visible\_check\_status** | `bool` | When set to true, the power will be hidden if its status requirements are not met. Defaults to false.



***
#### MenuRegionTitle
Description of menus/region\_title.txt

**label\_title** | `label` | Position of the text displaying the map name.

**hold\_duration** | `duration` | Duration that the text is shown in between the fade animations.

**fade\_in\_duration** | `duration` | Duration of the "fade in" animation.

**fade\_out\_duration** | `duration` | Duration of the "fade out" animation.



***
#### MenuStash
Description of menus/stash.txt

**close** | `point` | Position of the close button.

**slots\_area** | `point` | Position of the top-left slot.

**stash\_cols** | `int` | The number of columns for the grid of slots.

**stash\_rows** | `int` | The number of rows for the grid of slots.

**label\_title** | `label` | Position of the "Stash" label.

**currency** | `label` | Position of the label displaying the amount of currency stored in the stash.

**sort\_enabled** | `bool` | Enables the button for sorting items in the active stash tab. Defaults to false. The button image is expected to be located at 'images/menus/buttons/button\_sort.png'.

**sort\_pos** | `point` | Position of the sort button.

**tab.name** | `["Private", "Shared", string]` | The displayed name of this tab. It is also used to determine the filename of the stash file that the engine will create. 'Private' and 'Shared' will use their legacy filenames for compatibility.

**tab.is\_private** | `bool` | If true, this stash will not be shared across other saves.



***
#### MenuStatBar
Description of menus/hp.txt, menus/mp.txt, menus/xp.txt

**bar\_pos** | `rectangle` | Position and dimensions of the bar graphics.

**text\_pos** | `label` | Position of the text displaying the current value of the relevant stat.

**orientation** | `bool` | True is vertical orientation; false is horizontal.

**bar\_gfx** | `filename` | Filename of the image to use for the "fill" of the bar.

**bar\_gfx\_background** | `filename` | Filename of the image to use for the base of the bar.

**hide\_timeout** | `duration` | Hide HP and MP bar if full mana or health, after given amount of seconds; Hide XP bar if no changes in XP points for given amount of seconds. 0 disable hiding.

**bar\_fill\_offset** | `point` | Offset of the bar's fill graphics relative to the bar\_pos X/Y.

**bar\_fill\_size** | `int, int : Width, Height` | Size of the bar's fill graphics. If not defined, the width/height of bar\_pos is used.

**enabled** | `bool` | Determines if the bar will be rendered. Disable the bar completely by setting this to false.

**visible\_when\_empty** | `bool` | Determines if the bar will be visible when the stat's value is zero. Defaults to true.



***
#### MenuTalker
Description of menus/talker.txt

**close** | `point` | Position of the close button.

**advance** | `point` | Position of the button to advance dialog.

**dialogbox** | `rectangle` | Position and dimensions of the text box graphics.

**dialogtext** | `rectangle` | Rectangle where the dialog text is placed.

**text\_offset** | `point` | Margins for the left/right and top/bottom of the dialog text.

**portrait\_he** | `rectangle` | Position and dimensions of the NPC portrait graphics.

**portrait\_you** | `rectangle` | Position and dimensions of the player's portrait graphics.

**font\_who** | `predefined_string` | Font style to use for the name of the currently talking person.

**font\_dialog** | `predefined_string` | Font style to use for the dialog text.

**topic\_color\_normal** | `color` | The normal color for topic text.

**topic\_color\_hover** | `color` | The color for topic text when highlighted.

**topic\_color\_pressed** | `color` | The color for topic text when clicked.

**trade\_color\_normal** | `color` | The normal color for the "Trade" text.

**trade\_color\_hover** | `color` | The color for the "Trade" text when highlighted.

**trade\_color\_normal** | `color` | The color for the "Trade" text when clicked.



***
#### MenuVendor
Description of menus/vendor.txt

**close** | `point` | Position of the close button.

**slots\_area** | `point` | Position of the top-left slot.

**vendor\_cols** | `int` | The number of columns in the grid of slots.

**vendor\_rows** | `int` | The number of rows in the grid of slots.

**label\_title** | `label` | The position of the text that displays the NPC's name.

**sort\_stock\_buy** | `["none", "type", "quality", "level", "price", "id"]` | Sorts all vendors' "Buy" stock by the given metric.

**sort\_stock\_craft** | `["none", "type", "quality", "level", "price", "id"]` | Sorts all vendors' "Craft" stock by the given metric.

**soundfx\_craft** | `filename` | Filename of the default sound to play when crafting an item on from the Craft tab.



***
#### ModManager
Description of mod settings.txt

**description** | `string` | Some text describing the mod.

**description\_locale** | `string, string : Language, Translated description` | A translated description for a language (specified by 2-letter code).

**version** | `version` | The version number of this mod.

**requires** | `list(string)` | A comma-separated list of the mods that are required in order to use this mod. The dependency version requirements can also be specified and separated by colons (e.g. fantasycore:0.1:2.0).

**game** | `string` | The game which this mod belongs to (e.g. flare-game).

**engine\_version\_min** | `version` | The minimum engine version required to use this mod.

**engine\_version\_max** | `version` | The maximum engine version required to use this mod.



***
#### NPC
Description of NPCs in npcs/

**dialog.id** | `string` | A unique identifer used to reference this dialog.

**dialog.him** | `repeatable(string)` | A line of dialog from the NPC.

**dialog.her** | `repeatable(string)` | A line of dialog from the NPC.

**dialog.you** | `repeatable(string)` | A line of dialog from the player.

**dialog.voice** | `repeatable(string)` | Filename of a voice sound file to play.

**dialog.topic** | `string` | The name of this dialog topic. Displayed when picking a dialog tree.

**dialog.group** | `string` | Adds this dialog node to the specified group and skips adding it to the dialog tree. For each group, one dialog node is selected at random and added to the dialog tree.

**dialog.allow\_movement** | `bool` | Restrict the player's mvoement during dialog.

**dialog.portrait\_him** | `repeatable(filename)` | Filename of a portrait to display for the NPC during this dialog.

**dialog.portrait\_her** | `repeatable(filename)` | Filename of a portrait to display for the NPC during this dialog.

**dialog.portrait\_you** | `repeatable(filename)` | Filename of a portrait to display for the player during this dialog.

**dialog.take\_a\_party** | `bool` | Start/stop taking a party with player.

**dialog.response** | `repeatable(string)` | A dialog ID to present as a selectable response. This key must precede the dialog text line.

**dialog.response\_only** | `bool` | If true, this dialog topic will only appear when explicitly referenced with the "response" key.

**dialog.visual\_effect** | `predefined_string` | This dialog node will trigger a visual effect by its ID.

**npc.name** | `string` | NPC's name.

**npc.direction** | `direction` | The direction to use for this NPC's stance animation.

**npc.show\_on\_minimap** | `bool` | If true, this NPC will be shown on the minimap. The default is true.

**npc.talker** | `bool` | Allows this NPC to be talked to.

**npc.portrait** | `filename` | Filename of the default portrait image.

**npc.vendor** | `bool` | Allows this NPC to buy/sell items.

**npc.vendor\_requires\_status** | `list(status)` | The player must have these statuses in order to use this NPC as a vendor.

**npc.vendor\_requires\_not\_status** | `list(status)` | The player must not have these statuses in order to use this NPC as a vendor.

**npc.constant\_stock** | `repeatable(list(item_id))` | A list of items this vendor has for sale. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**npc.status\_stock** | `repeatable(string, list(item_id)) : Required status, Item(s)` | A list of items this vendor will have for sale if the required status is met. Quantity can be specified by appending ":Q" to the item\_id, where Q is an integer.

**npc.random\_stock** | `list(loot)` | Use a loot table to add random items to the stock; either a filename or an inline definition.

**npc.random\_stock\_count** | `int, int : Min, Max` | Sets the minimum (and optionally, the maximum) amount of random items this npc can have.

**npc.vendor\_ratio\_buy** | `float` | NPC-specific version of vendor\_ratio\_buy from engine/loot.txt. Uses the global setting when set to 0.

**npc.vendor\_ratio\_sell** | `float` | NPC-specific version of vendor\_ratio\_sell from engine/loot.txt. Uses the global setting when set to 0.

**npc.vendor\_ratio\_sell\_old** | `float` | NPC-specific version of vendor\_ratio\_sell\_old from engine/loot.txt. Uses the global setting when set to 0.

**npc.vox\_intro** | `repeatable(filename)` | Filename of a sound file to play when initially interacting with the NPC.

**npc.craft\_constant\_stock** | `repeatable(list(item_id))` | A list of items this vendor can craft.

**npc.craft\_status\_stock** | `repeatable(string, list(item_id)) : Required status, Item(s)` | A list of items this vendor can craft if the required status is met.

**npc.craft\_random\_stock** | `list(loot)` | Use a loot table to add random items to the Craft stock; either a filename or an inline definition.

**npc.craft\_random\_stock\_count** | `int, int : Min, Max` | Sets the minimum (and optionally, the maximum) amount of random items this npc can have in their Craft stock.

**npc.vendor\_tab\_enabled** | `repeatable(["buy", "sell", "craft"], bool) : Tab, Enabled` | Sets the enabled state of the specified vendor tab for this NPC. The "buy" and "sell" tabs are enabled by default.

**npc.vendor\_gamble\_buy** | `bool` | If true (the default is false), the damage, absorb and bonuses for randomized items on the Buy tab will be hidden until purchase.

**npc.vendor\_gamble\_craft** | `bool` | If true (the default is false), the damage, absorb and bonuses for randomized items on the Craft tab will be hidden until purchase.

**visual\_effect.id** | `string` | An identifer for this visual effect. Required.

**visual\_effect.animation** | `filename` | The animation that will be played when this visual effect is triggered. Required.

**visual\_effect.render\_above** | `bool` | Determines if the animation is rendered above or below the NPC. Defaults to true.

**visual\_effect.automatic** | `bool` | Determines if the visual effect will be applied automatically without having to be triggered from a dialog node. Defaults to false.

**visual\_effect.duration** | `duration` | Sets how long the visual effect will last.

**visual\_effect.requires\_status** | `repeatable(list(status))` | A list of campaign statuses that are required to be set in order to trigger this visual effect.

**visual\_effect.requires\_not\_status** | `repeatable(list(status))` | A list of campaign statuses that are required to be not set in order to trigger this visual effect.



***
#### PowerManager: Effects
Description of powers/effects.txt

**effect.id** | `string` | Unique identifier for the effect definition.

**effect.type** | `string` | Defines the type of effect

**effect.name** | `string` | A displayed name that is shown when hovering the mouse over the effect icon.

**effect.icon** | `icon_id` | The icon to visually represent the effect in the status area

**effect.animation** | `filename` | The filename of effect animation.

**effect.can\_stack** | `bool` | Allows multiple instances of this effect

**effect.max\_stacks** | `int` | Maximum allowed instances of this effect, -1 for no limits

**effect.group\_stack** | `bool` | For effects that can stack, setting this to true will combine those effects into a single status icon.

**effect.render\_above** | `bool` | Effect is rendered above

**effect.color\_mod** | `color` | Changes the color of the afflicted entity.

**effect.alpha\_mod** | `int` | Changes the alpha of the afflicted entity.

**effect.attack\_speed\_anim** | `string` | If the type of Effect is attack\_speed, this defines the attack animation that will have its speed changed.

**effect.ignore\_resist** | `bool` | If true, this effect will ignore the target's effect resistance stats (not to be confused with elemental/damage type resistances).

**effect.damage\_type** | `predefined_string` | Only applies to damage and damage\_percent effects. The ID from engine/damage\_types.txt that defines what type damage this effect will do.



***
#### PowerManager: Powers
Description of powers/powers.txt

**power.id** | `power_id` | Uniq identifier for the power definition.

**power.type** | `["fixed", "missile", "repeater", "spawn", "transform", "block"]` | Defines the type of power definiton

**power.name** | `string` | The name of the power

**power.description** | `string` | Description of the power

**power.icon** | `icon_id` | The icon to visually represent the power eg. in skill tree or action bar.

**power.new\_state** | `predefined_string` | When power is used, hero or enemy will change to this state. Must be one of the states ["instant", user defined]

**power.state\_duration** | `duration` | Sets the length of time the caster is in their state animation. A time longer than the animation length will cause the animation to pause on the frame specified by state\_hold\_mode (active frame if not specified). Times shorter than the state animation length will have no effect.

**power.state\_hold\_mode** | `["active_frame", "frame"], int : Mode, Frame (when using "frame" mode)` | Determines which frame will be held when using state\_duration.

**power.prevent\_interrupt** | `bool` | Prevents the caster from being interrupted by a hit when casting this power.

**power.face** | `bool` | Power will make hero or enemy to face the target location.

**power.source\_type** | `["hero", "neutral", "enemy"]` | Determines which entities the power can effect.

**power.beacon** | `bool` | True if enemy is calling its allies.

**power.count** | `int` | The count of hazards/effect or spawns to be created by this power.

**power.passive** | `bool` | If power is unlocked when the hero or enemy spawns it will be automatically activated.

**power.passive\_trigger** | `["on_block", "on_hit", "on_halfdeath", "on_joincombat", "on_death", "on_active_power"]` | This will only activate a passive power under a certain condition.

**power.meta\_power** | `bool` | If true, this power can not be used on it's own. Instead, it should be replaced via an item with a replace\_power entry.

**power.meta\_power\_provides\_tooltip** | `bool` | If this power is a meta power and is replaced, this flag being true will cause the actionbar to use this meta power for its tooltip. Defaults to true.

**power.no\_actionbar** | `bool` | If true, this power is prevented from being placed on the actionbar.

**power.requires\_flags** | `list(predefined_string)` | A comma separated list of equip flags that are required to use this power. See engine/equip\_flags.txt

**power.requires\_mp** | `float` | Require an amount of MP to use the power. The amount will be consumed on usage.

**power.requires\_hp** | `float` | Require an amount of HP to use the power. The amount will be consumed on usage.

**power.requires\_resource\_stat** | `repeatable(predefined_string, float) : Resource stat ID, Required amount` | Requires an amount of a given resource to use the power. The amount will be consumed on usage.

**power.sacrifice** | `bool` | If the power has requires\_hp, allow it to kill the caster.

**power.requires\_los** | `bool` | Requires a line-of-sight to target.

**power.requires\_empty\_target** | `bool` | The power can only be cast when target tile is empty.

**power.requires\_item** | `repeatable(item_id, int) : Item, Quantity` | Requires a specific item of a specific quantity in inventory. If quantity &gt; 0, then the item will be removed.

**power.requires\_equipped\_item** | `repeatable(item_id, int) : Item, Quantity` | Requires a specific item of a specific quantity to be equipped on hero. If quantity &gt; 0, then the item will be removed.

**power.requires\_targeting** | `bool` | Power is only used when targeting using click-to-target.

**power.requires\_spawns** | `int` | The caster must have at least this many summoned creatures to use this power.

**power.cooldown** | `duration` | Specify the duration for cooldown of the power in 'ms' or 's'.

**power.requires\_hpmp\_state** | `["all", "any"], ["percent", "not_percent", "percent_exact", "ignore"], float , ["percent", "not_percent", "percent_exact", "ignore"], float : Mode, HP state, HP Percentage value, MP state, MP Percentage value` | Power can only be used when HP/MP matches the specified state. In 'all' mode, both HP and MP must meet the requirements, where as only one must in 'any' mode. To check a single stat, use 'all' mode and set the 'ignore' state for the other stat.

**power.requires\_resource\_stat\_state** | `predefined_string, ["percent", "not_percent", "percent_exact", "ignore"], float : Resource stat ID, State, Percentage value` | Power can only be used when the resource stat matches the specified state. See 'requires\_resource\_stat\_state\_mode' for combining multiple resource states and, optionally, HP/MP state.

**power.requires\_resource\_stat\_state\_mode** | `["all", "any", "any_hpmp"]` | Determines how required resource state is handled for multiple resources. "all" means that HP/MP state AND all resource stat states must pass. "any" means that HP/MP state must pass AND at least one resource stat state must pass. "any\_hpmp" means that HP/MP state OR at least one resource stat state is required to pass.

**power.animation** | `filename` | The filename of the power animation.

**power.soundfx** | `filename` | Filename of a sound effect to play when the power is used.

**power.soundfx\_hit** | `filename` | Filename of a sound effect to play when the power's hazard hits a valid target.

**power.directional** | `bool` | The animation sprite sheet contains 8 directions, one per row.

**power.visual\_option** | `int` | If the power is not directional, this option determines which direction should be used for the animation.

**power.visual\_random** | `int` | If the power is not directional, this option determines which direction should be used for the animation. The resulting direction is random in the range of (visual\_option, visual\_option + visual\_random).

**power.aim\_assist** | `bool` | If true, power targeting will be offset vertically by the number of pixels set with "aim\_assist" in engine/misc.txt.

**power.speed** | `float` | The speed of missile hazard, the unit is defined as map units per frame.

**power.lifespan** | `duration` | How long the hazard/animation lasts in 'ms' or 's'.

**power.floor** | `bool` | The hazard is drawn between the background and the object layer.

**power.complete\_animation** | `bool` | For hazards; Play the entire animation, even if the hazard has hit a target.

**power.charge\_speed** | `float` | Moves the caster at this speed in the direction they are facing for the duration specified by charge\_duration or until the state animation is finished (whichever is shorter).

**power.charge\_duration** | `duration` | Defines how long the charge\_speed is applied. If set to 0, this property is ignored and the state animation is used to set the duration.

**power.attack\_speed** | `float` | Changes attack animation speed for this Power. A value of 100 is 100% speed (aka normal speed).

**power.use\_hazard** | `bool` | Power uses hazard.

**power.no\_attack** | `bool` | Hazard won't affect other entities.

**power.no\_aggro** | `bool` | If true, the Hazard won't put its target in a combat state.

**power.radius** | `float` | Radius in map units

**power.base\_damage** | `predefined_string : Damage type ID` | Determines which damage stat will be used to calculate damage.

**power.starting\_pos** | `["source", "target", "melee", "melee_unlocked"]` | Start position for hazard.

**power.relative\_pos** | `bool` | Hazard will move relative to the caster's position.

**power.multitarget** | `bool` | Allows a hazard power to hit more than one entity.

**power.multihit** | `bool` | Allows a hazard power to hit the same entity more than once.

**power.expire\_with\_caster** | `bool` | If true, hazard will disappear when the caster dies.

**power.ignore\_zero\_damage** | `bool` | If true, hazard can still hit the player when damage is 0, triggering post\_power and post\_effects.

**power.lock\_target\_to\_direction** | `bool` | If true, the target is "snapped" to one of the 8 directions.

**power.movement\_type** | `["ground", "flying", "intangible"]` | For moving hazards (missile/repeater), this defines which parts of the map it can collide with. The default is "flying".

**power.trait\_armor\_penetration** | `bool` | Ignores the target's Absorption stat

**power.trait\_avoidance\_ignore** | `bool` | Ignores the target's Avoidance stat

**power.trait\_crits\_impaired** | `int` | Increases critical hit percentage for slowed/immobile targets

**power.trait\_elemental** | `predefined_string` | Converts all damage done to a given damage type (see engine/damage\_types.txt). Despite the name, this is not restricted to "elemental" damage types.

**power.target\_range** | `float` | The distance from the caster that the power can be activated

**power.hp\_steal** | `float` | Percentage of damage to steal into HP

**power.mp\_steal** | `float` | Percentage of damage to steal into MP

**power.resource\_steal** | `repeatable(predefined_string, float) : Resource stat ID, Steal amount` | Percentage of damage to steal into the specified resource

**power.missile\_angle** | `float` | Angle of missile

**power.angle\_variance** | `float` | Percentage of variance added to missile angle

**power.speed\_variance** | `float` | Percentage of variance added to missile speed

**power.delay** | `duration` | Delay between repeats in 'ms' or 's'.

**power.transform\_duration** | `duration` | Duration for transform in 'ms' or 's'.

**power.manual\_untransform** | `bool` | Force manual untranform

**power.keep\_equipment** | `bool` | Keep equipment while transformed

**power.untransform\_on\_hit** | `bool` | Force untransform when the player is hit

**power.buff** | `bool` | Power is cast upon the caster.

**power.buff\_teleport** | `bool` | Power is a teleportation power.

**power.buff\_party** | `bool` | Power is cast upon party members

**power.buff\_party\_power\_id** | `power_id` | Only party members that were spawned with this power ID are affected by "buff\_party=true". Setting this to 0 will affect all party members.

**power.post\_effect** | `predefined_string, float, duration , float : Effect ID, Magnitude, Duration, Chance to apply` | Post effect to apply to target. Duration is in 'ms' or 's'.

**power.post\_effect\_src** | `predefined_string, float, duration , float : Effect ID, Magnitude, Duration, Chance to apply` | Post effect to apply to caster. Duration is in 'ms' or 's'.

**power.pre\_power** | `repeatable(power_id, float) : Power, Chance to cast` | Trigger a power immediately when casting this one.

**power.post\_power** | `repeatable(power_id, int) : Power, Chance to cast` | Trigger a power if the hazard did damage. For 'block' type powers, this power will be triggered when the blocker takes damage.

**power.wall\_power** | `repeatable(power_id, int) : Power, Chance to cast` | Trigger a power if the hazard hit a wall.

**power.expire\_power** | `repeatable(power_id, int) : Power, Chance to cast` | Trigger a power when the hazard's lifespan expires.

**power.wall\_reflect** | `bool` | Moving power will bounce off walls and keep going

**power.spawn\_type** | `predefined_string` | For non-transform powers, an enemy is spawned from this category. For transform powers, the caster will transform into a creature from this category.

**power.spawn\_limit** | `["unlimited", "fixed", "stat"], int, float, predefined_string : Mode, Entity Level, Ratio, Primary stat` | The maximum number of creatures that can be spawned and alive from this power. The need for the last three parameters depends on the mode being used. The "unlimited" mode requires no parameters and will remove any spawn limit requirements. The "fixed" mode takes one parameter as the spawn limit. The "stat" mode also requires the ratio and primary stat ID as parameters. The ratio adjusts the scaling of the spawn limit. For example, spawn\_limit=stat,1,2,physical will set the spawn limit to 1/2 the summoner's Physical stat.

**power.spawn\_level** | `["default", "fixed", "source_level", "source_stat", "hero_level", "hero_stat"], float, predefined_string : Mode, Multiplier, Primary stat` | The level of spawned creatures. The need for the last two parameters depends on the mode being used. The "default" mode will just use the entity's normal level and doesn't require any additional parameters. The "fixed" mode sets the multiplier as the enemy level. The level modes multiply with the target's level. The stat modes multiply by one of the target's primary stats. The stat is defined with the last parameter, which is simply the ID of the primary stat that should be used for scaling.

**power.spawn\_requires\_unlocked\_power** | `bool` | Defaults to true. When set to false, spawns won't be killed when the spawning power is locked.

**power.target\_neighbor** | `int` | Target is changed to an adjacent tile within a radius.

**power.target\_party** | `bool` | Hazard will only affect party members.

**power.target\_categories** | `list(predefined_string)` | Hazard will only affect enemies in these categories.

**power.modifier\_accuracy** | `["multiply", "add", "absolute"], float : Mode, Value` | Changes this power's accuracy.

**power.modifier\_damage** | `["multiply", "add", "absolute"], float, float : Mode, Min, Max` | Changes this power's damage. The "Max" value is ignored, except in the case of "absolute" modifiers.

**power.modifier\_critical** | `["multiply", "add", "absolute"], float : Mode, Value` | Changes the chance that this power will land a critical hit.

**power.target\_movement\_normal** | `bool` | Power can affect entities with normal movement (aka walking on ground)

**power.target\_movement\_flying** | `bool` | Power can affect flying entities

**power.target\_movement\_intangible** | `bool` | Power can affect intangible entities

**power.walls\_block\_aoe** | `bool` | When true, prevents hazard aoe from hitting targets that are behind walls/pits.

**power.script** | `["on_cast", "on_hit", "on_wall"], filename : Trigger, Filename` | Loads and executes a script file when the trigger is activated.

**power.remove\_effect** | `repeatable(predefined_string, int) : Effect ID, Number of Effect instances` | Removes a number of instances of a specific Effect ID. Omitting the number of instances, or setting it to zero, will remove all instances/stacks.

**power.replace\_by\_effect** | `repeatable(power_id, predefined_string, int) : Power ID, Effect ID, Number of Effect instances` | If the caster has at least the number of instances of the Effect ID, the defined Power ID will be cast instead.

**power.requires\_corpse** | `["consume", bool]` | If true, a corpse must be targeted for this power to be used. If "consume", then the corpse is also consumed on Power use.

**power.target\_nearest** | `float` | Will automatically target the nearest enemy within the specified range.

**power.disable\_equip\_slots** | `list(predefined_string)` | Passive powers only. A comma separated list of equip slot types to disable when this power is active.

**power.post\_hazards\_skip\_target** | `bool` | When this power's hazard hits a target, this property determines if hazards spawned by post\_power can hit the same target.

**power.can\_trigger\_passives** | `bool` | If true, this power can trigger passive powers that have passive\_trigger=on\_active\_power.

**power.passive\_effects\_persist** | `bool` | If true, post effects from this passive power will not be removed if the passive power is deactivated.

**power.dispel** | `list(power_id)` | Removes any colliding hazards that match the specified Power IDs. Works best with multitarget=true.



***
#### QuestLog
Description of quest files in quests/

**name** | `string` | A displayed name for this quest.

**complete\_status** | `list(status)` | If this status is set, the quest will be displayed as completed.

**quest.requires\_status** | `list(string)` | Quest requires this campaign status

**quest.requires\_not\_status** | `list(string)` | Quest requires not having this campaign status.

**quest.requires\_level** | `int` | Quest requires hero level

**quest.requires\_not\_level** | `int` | Quest requires not hero level

**quest.requires\_currency** | `int` | Quest requires atleast this much currency

**quest.requires\_not\_currency** | `int` | Quest requires no more than this much currency

**quest.requires\_item** | `list(item_id)` | Quest requires specific item (not equipped)

**quest.requires\_not\_item** | `list(item_id)` | Quest requires not having a specific item (not equipped)

**quest.requires\_class** | `predefined_string` | Quest requires this base class

**quest.requires\_not\_class** | `predefined_string` | Quest requires not this base class

**quest.quest\_text** | `string` | Text that gets displayed in the Quest log when this quest is active.

**quest.show\_status** | `string` | Displays the value of the given status ID after the quest text.



***
#### SDLFontEngine: Font settings
Description of engine/font\_settings.txt

**font.id** | `string` | An identifier used to reference this font.

**font.style** | `repeatable(["default", predefined_string], filename, int, bool, bool, bool, bool, int, int) : Language, Font file, Point size, Blending, Bold, Italic, Underline, Shadow offset X, Shadow offset Y` | Filename, point size, blend mode, style (optional), and shadow offset (optional) of the font to use for this language. Language can be "default" or a 2-letter region code.



***
#### SDLFontEngine: Input prompt fonts
Description of engine/input\_prompts.txt

**input\_prompts.font** | `["keyboard_mouse", "xbox", "playstation", "nintendo_switch", "steam_deck", "steam_controller"], filename, float : Input type, Font filename, Font scaling factor` | Defines a font to use for input glyphs. The font size is inherited from the size of 'font\_regular', but can be scaled by a given factor. For example, the Kenney fonts we ship with the engine seem to look right with a scaling factor of 2. Note that the font file should be paired with a mapping file, with the filename being [basename]\_map.txt. See the mods/default/fonts/input/ for examples.



***
#### StatBlock: Core stats
Description of engine/stats.txt, enemies/..., and npcs/...

**speed** | `float` | Movement speed

**cooldown** | `duration` | Cooldown between attacks in 'ms' or 's'.

**cooldown\_hit** | `duration` | Duration of cooldown after being hit in 'ms' or 's'.

**stat** | `stat_id, float : Stat ID, Value` | The starting value for this stat.

**stat\_per\_level** | `stat_id, float : Stat ID, Value` | The value for this stat added per level.

**stat\_per\_primary** | `predefined_string, stat_id, float : Primary Stat, Stat ID, Value` | The value for this stat added for every point allocated to this primary stat.

**vulnerable** | `predefined_string, float : Element, Value` | (Deprecated in v1.12.91; use a '...\_resist' value with 'stat' instead) Percentage weakness to this element.

**power\_filter** | `list(power_id)` | Only these powers are allowed to hit this entity.

**categories** | `list(string)` | Categories that this entity belongs to.

**melee\_range** | `float` | Determines the distance from the caster that some powers will be placed. For AI entities, it also means the minimum distance from target required to use melee powers.



***
#### StatBlock: Sound effects
Description of sound effect properties in engine/stats.txt, enemies/..., and npcs/...

**sfx\_attack** | `repeatable(predefined_string, filename) : Animation name, Sound file` | Filename of sound effect for the specified attack animation.

**sfx\_hit** | `repeatable(filename)` | Filename of sound effect for being hit.

**sfx\_die** | `repeatable(filename)` | Filename of sound effect for dying.

**sfx\_critdie** | `repeatable(filename)` | Filename of sound effect for dying to a critical hit.

**sfx\_block** | `repeatable(filename)` | Filename of sound effect for blocking an incoming hit.

**sfx\_levelup** | `filename` | Filename of sound effect for leveling up.

**sfx\_lowhp** | `filename, bool : Sound file, loop` | Filename of sound effect for low health warning. Optionally, it can be looped.



***
#### StatBlock: Render layers
Description of 'render\_layers' section in engine/stats.txt, enemies/..., and npcs/...

**render\_layers.layer** | `direction, list(string) : Direction, Layer name(s)` | Defines the layer order of slots for a given direction.



***
#### StatBlock: Animation slots
Description of 'animation\_slots' section in enemies/... and npcs/...

**animation\_slots.slot** | `string, filename : Slot name, Animation filename` | Assigns an animation to one of the slots defined in the render\_layers section.



***
#### StatBlock: Enemies
Description of enemies in enemies/

**name** | `string` | Name

**humanoid** | `bool` | This creature gives human traits when transformed into, such as the ability to talk with NPCs.

**lifeform** | `bool` | Determines whether or not this entity is referred to as a living thing, such as displaying "Dead" vs "Destroyed" when their HP is 0.

**level** | `int` | Level

**xp** | `int` | XP awarded upon death.

**xp\_scaling** | `filename` | XP multiplier table file. See: "XPScaling".

**loot** | `repeatable(loot)` | Possible loot that can be dropped on death.

**loot\_count** | `int, int : Min, Max` | Sets the minimum (and optionally, the maximum) amount of loot this creature can drop. Overrides the global drop\_max setting.

**defeat\_status** | `status` | Campaign status to set upon death.

**convert\_status** | `status` | Campaign status to set upon being converted to a player ally.

**first\_defeat\_loot** | `item_id` | Drops this item upon first death (requires defeat\_status to be set).

**quest\_loot** | `status, status, item_id : Required status, Required not status, Item` | Drops this item when campaign status is met. Can't drop at the same time as first\_defeat\_loot.

**flying** | `bool` | Creature can move over gaps/water.

**intangible** | `bool` | Creature can move through walls.

**facing** | `bool` | Creature can turn to face their target.

**waypoint\_pause** | `duration` | Duration to wait at each waypoint in 'ms' or 's'.

**turn\_delay** | `duration` | Duration it takes for this creature to turn and face their target in 'ms' or 's'.

**chance\_pursue** | `float` | Percentage change that the creature will chase their target.

**chance\_flee** | `float` | Percentage chance that the creature will run away from their target.

**power** | `["melee", "ranged", "beacon", "on_hit", "on_death", "on_half_dead", "on_join_combat", "on_debuff"], power_id, float : State, Power, Chance` | A power that has a chance of being triggered in a certain state.

**passive\_powers** | `list(power_id)` | A list of passive powers this creature has.

**threat\_range** | `float, float : Engage distance, Stop distance` | The first value is the radius of the area this creature will be able to start chasing the hero. The second, optional, value is the radius at which this creature will stop pursuing their target and defaults to double the first value.

**flee\_range** | `float` | The radius at which this creature will start moving to a safe distance. Defaults to half of the threat\_range.

**combat\_style** | `["default", "aggressive", "passive", "disabled"]` | How the creature will enter combat. Default is within range of the hero; Aggressive is always in combat; Passive must be attacked to enter combat. If the entity should never enter combat, set this to "disabled".

**animations** | `filename` | Filename of an animation definition.

**suppress\_hp** | `bool` | Hides the enemy HP bar for this creature.

**flee\_duration** | `duration` | The minimum amount of time that this creature will flee. They may flee longer than the specified time.

**flee\_cooldown** | `duration` | The amount of time this creature must wait before they can start fleeing again.

**corpse\_has\_collision** | `bool` | If true, the entity will have collision after it dies. Defaults to false.

**corpse\_has\_timeout** | `bool` | If true, the entity's corpse will fade out after the corpse\_timeout elapses (see EngineSettings: Misc). Defaults to true.

**corpse\_render\_below** | `bool` | If true, the entity's corpse will be rendered on the bottom-most layer. Defaults to true.

**cooldown\_los** | `duration` | If line-of-sight is broken for this amount of time, the entity will exit the combat state.

**resting\_hp\_regen\_time** | `duration` | When not in combat, this is how much time it will take to regenerate HP from zero to max. Default is 5 seconds. Set to 0 to disable resting HP regen.



***
#### StatBlock: Hero stats
Description of engine/stats.txt

**max\_points\_per\_stat** | `int` | Maximum points for each primary stat.

**sfx\_step** | `string` | An id for a set of step sound effects. See items/step\_sounds.txt.

**stat\_points\_per\_level** | `int` | The amount of stat points awarded each level.

**power\_points\_per\_level** | `int` | The amount of power points awarded each level.

**levelup\_restore\_hp** | `bool` | If true, HP will be restored on level up. Defaults to true.

**levelup\_restore\_mp** | `bool` | If true, MP will be restored on level up. Defaults to true.





***
#### Subtitles
Description of soundfx/subtitles.txt

**style.text\_pos** | `label` | Position and style of the subtitle text.

**style.pos** | `point` | Position of the subtitle text relative to alignment.

**style.align** | `alignment` | Alignment of the subtitle text.

**style.background\_color** | `color, int : Color, Alpha` | Color and alpha of the subtitle background rectangle.

**subtitle.id** | `filename` | Filename of the sound file that will trigger this subtitle.

**subtitle.text** | `string` | The subtitle text that will be displayed.



***
#### TileSet
Description of tilesets in tilesets/

**tileset.img** | `filename` | Filename of a tile sheet image.

**tileset.tile** | `int, int, int, int, int, int, int : Index, X, Y, Width, Height, X offset, Y offset` | A single tile definition.

**tileset.animation** | `list(int, int, int, duration) : Tile index, X, Y, duration` | An animation for a tile. Durations are in 'ms' or 's'.



***
#### XPScaling
Description of enemies/xp\_scaling/

**absolute.level** | `int, float : Level, Multiplier` | The multiplier that will be applied to the rewarded XP when an enemy is at a specific level. If the enemy's level is outside the defined scaling levels, the min or max level is used (whichever is closer).

**relative.level** | `int, float : Level, Multiplier` | The multiplier that will be applied to the rewarded XP when an enemy's level is X levels apart from the player's level. If the enemy's level is outside the defined scaling levels, the min or max level is used (whichever is closer).


***
### Predefined Strings


Below are some strings that are used in various attributes.










***
#### EffectManager
Description of "type" in powers/effects.txt

**death\_sentence** | Causes sudden death at the end of the effect duration.

**damage** | Damage per second

**damage\_percent** | Damage per second (percentage of max HP)

**hpot** | HP restored per second

**hpot\_percent** | HP restored per second (percentage of max HP)

**mpot** | MP restored per second

**mpot\_percent** | MP restored per second (percentage of max MP)

**speed** | Changes movement speed. A magnitude of 100 is 100% speed (aka normal speed).

**attack\_speed** | Changes attack speed. A magnitude of 100 is 100% speed (aka normal speed).

**resist\_all** | Applies a bonus to all of the non-elemental resistance stats.

**stun** | Can't move or attack. Being attacked breaks stun.

**revive** | Revives the player. Typically attached to a power that triggers when the player dies.

**convert** | Causes an enemy or an ally to switch allegiance

**fear** | Causes enemies to run away

**knockback** | Pushes the target away from the source caster. Speed is the given value divided by the framerate cap.

**${STAT}** | Increases ${STAT}, where ${STAT} is any valid stat\_id.

**${PRIMARYSTAT}** | Increases ${PRIMARYSTAT}, where ${PRIMARYSTAT} is any of the primary stats defined in engine/primary\_stats.txt. Example: physical

**shield** | Create a damage absorbing barrier based on Mental damage stat. Duration is ignored.

**heal** | Restore HP based on Mental damage stat.















































































***
#### ItemManager
Description of "bonus" attribute in items/items.txt

**speed** | Movement speed. A value of 100 is 100% speed (aka normal speed).

**attack\_speed** | Attack animation speed. A value of 100 is 100% speed (aka normal speed).

**${STAT}** | Increases ${STAT}, where ${STAT} is any valid stat\_id.

**${PRIMARYSTAT}** | Increases ${PRIMARYSTAT}, where ${PRIMARYSTAT} is any of the primary stats defined in engine/primary\_stats.txt. Example: physical

















































































***
#### Stats
Description of the base stats which may be used wherever a stat\_id is required.

**hp** | Hit points

**hp\_regen** | HP restored per minute

**mp** | Magic points

**mp\_regen** | MP restored per minute

**accuracy** | Accuracy %. Higher values mean less likely to miss.

**avoidance** | Avoidance %. Higher values means more likely to not get hit.

**absorb\_min** | Minimum damage absorption

**absorb\_max** | Maximum damage absorption

**crit** | Critical hit chance %

**xp\_gain** | Percentage boost to the amount of experience points gained per kill.

**currency\_find** | Percentage boost to the amount of gold dropped per loot event.

**item\_find** | Increases the chance of finding items in loot.

**stealth** | Decrease the distance required to alert enemies by %

**poise** | Reduced % chance of entering "hit" animation when damaged

**reflect\_chance** | Percentage chance to reflect missiles

**return\_damage** | Deals a percentage of the damage taken back to the attacker

**hp\_steal** | Percentage of HP stolen when damaging a target

**mp\_steal** | Percentage of MP stolen when damaging a target

**resist\_damage\_over\_time** | Percentage chance that damage-over-time effects will be negated

**resist\_slow** | Percentage chance that slow effects will be negated

**resist\_stun** | Percentage chance that stun effects will be negated

**resist\_knockback** | Percentage chance that knockback effects will be negated

**resist\_stat\_debuff** | Percentage chance that stat debuff effects will be negated

**resist\_damage\_reflect** | Percentage chance that damage reflection will be negated

**resist\_hp\_steal** | Percentage chance that HP steal will be negated

**resist\_mp\_steal** | Percentage chance that MP steal will be negated









