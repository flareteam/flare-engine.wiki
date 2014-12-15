### Attribute description
Attribute descriptions are in the following format: section.attributename, _valuetype_, short attribute description

Here follows a list of defined attribute valuetypes used in the reference documentation:

_bool_, a string value of _true_ or _false_

_integer_, a signed integer value

_string_, a string value

_xyz_id_, specifies an id reference of type xyz

_duration_, durations can be specified in seconds and milliseconds with integer suffix s, ms (eg. 20s, 20000ms)

_[val1 : val2]_, this describes a list of fixed string values for attribute

_[val1 (xyz_id), val2 (duration), val3 (integer)]_, comma seperated values ex: 43,4s,200

_[val1 (string), ...]_, comma separated list of _n_ values

_float_, a floating point number

_alignment_, can be any of: topleft, top, topright, left, center, right, bottomleft, bottom, bottomright

_label_, specified as: "hidden" or as: x (integer), y (integer), justify (string), valign (string), style (string); justify can be [left:center:right]; valign can be [top:center:bottom]; style is any font style defined in engine/font_settings.txt


***
#### Animation
Description of animations in animations/

**image**, _string_, Filename of sprite-sheet image.

**position**, _integer_, Number of frames to the right to use as the first frame. Unpacked animations only.

**frames**, _integer_, The total number of frames

**duration**, _integer_, The duration of the entire animation in 'ms' or 's'.

**type**, _[play_once, back_forth, looped]_, How to loop (or not loop) this animation.

**render_size**, _w (integer), h (integer)_, Width and height of animation.

**render_offset**, _x (integer), y (integer)_, Render x/y offset.

**active_frame**, _[all:frame (integer), ...]_, A list of frames marked as "active". Also, "all" can be used to mark all frames as active.

**frame**, _index (integer), direction (integer), x (integer), y (integer), w (integer), h (integer), x offset (integer), y offset (integer)_, A single frame of a compressed animation.



***
#### Avatar: Step sounds
Description of items/step_sounds.txt

**id**, _string_, An identifier name for a set of step sounds.

**step**, _string_, Filename of a step sound effect.



***
#### Avatar: Hero layers
Description of engine/hero_layers.txt

**layer**, _direction (integer), string, ...]_, Defines the hero avatar sprite layer



***
#### CombatText
Description of engine/combat_text.txt

**duration**, _duration_, Duration of the combat text in 'ms' or 's'.

**speed**, _integer_, Motion speed of the combat text.

**offset**, _integer_, The vertical offset for the combat text's starting position.



***
#### CursorManager
Description of engine/mouse_cursor.txt

**normal**, _string_, Filename of an image for the normal cursor.

**interact**, _string_, Filename of an image for the object interaction cursor.

**talk**, _string_, Filename of an image for the NPC interaction cursor.

**attack**, _string_, Filename of an image for the cursor when attacking enemies.



***
#### EffectManager
Description of "type" in powers/effects.txt

**damage**, Damage per second

**hpot**, HP restored per second

**mpot**, MP restored per second

**speed**, Changes movement speed. A magnitude of 100 is 100% speed (aka normal speed).

**immunity**, Removes and prevents bleed, slow, stun, and immobilize. Magnitude is ignored.

**stun**, Can't move or attack. Being attacked breaks stun.

**revive**, Revives the player. Typically attached to a power that triggers when the player dies.

**convert**, Causes an enemy or an ally to switch allegiance

**fear**, Causes enemies to run away

**offense**, Increase Offense stat.

**defense**, Increase Defense stat.

**physical**, Increase Physical stat.

**mental**, Increase Mental stat.

**$STATNAME**, Increases $STATNAME, where $STATNAME is any of the base stats. Examples: hp, dmg_melee_min, xp_gain

**$ELEMENT_resist**, Increase Resistance % to $ELEMENT, where $ELEMENT is any found in engine/elements.txt. Example: fire_resist

**death_sentence**, Causes sudden death at the end of the effect duration.

**shield**, Create a damage absorbing barrier based on Mental damage stat. Duration is ignored.

**heal**, Restore HP based on Mental damage stat.



***
#### EnemyGroupManager
Description of enemies in enemies/

**level**, _integer_, Level of the enemy

**rarity**, _[common,uncommon,rare]_, Enemy rarity

**categories**, _string,..._, Comma separated list of enemy categories



***
#### EventManager
Description of events in maps/ and npcs/

**event.type**, _[on_trigger:on_mapexit:on_leave:on_load:on_clear]_, Type of map event.

**event.location**, _[x,y,w,h]_, Defines the location area for the event.

**event.hotspot**, _[ [x, y, w, h] : location ]_, Event uses location as hotspot or defined by rect.

**event.cooldown**, _duration_, Duration for event cooldown in 'ms' or 's'.

**event.reachable_from**, _[x,y,w,h]_, If the hero is inside this rectangle, they can activate the event.

**event.tooltip**, _string_, Tooltip for event

**event.power_path**, _[hero:[x,y]]_, Event power path

**event.power_damage**, _min(integer), max(integer)_, Range of power damage

**event.intermap**, _[map(string),x(integer),y(integer)]_, Jump to specific map at location specified.

**event.intramap**, _[x(integer),y(integer)]_, Jump to specific position within current map.

**event.mapmod**, _[string,int,int,int],.._, Modify map tiles

**event.soundfx**, _[soundfile(string),x(integer),y(integer)]_, Filename of a sound to play at an optional location

**event.loot**, _[string,drop_chance([fixed:chance(integer)]),quantity_min(integer),quantity_max(integer)],..._, Add loot to the event; either a filename or an inline definition.

**event.msg**, _string_, Adds a message to be displayed for the event.

**event.shakycam**, _duration_, Makes the camera shake for this duration in 'ms' or 's'.

**event.requires_status**, _string,..._, Event requires list of statuses

**event.requires_not_status**, _string,..._, Event requires not list of statuses

**event.requires_level**, _integer_, Event requires hero level

**event.requires_not_level**, _integer_, Event requires not hero level

**event.requires_currency**, _integer_, Event requires atleast this much currency

**event.requires_item**, _integer,..._, Event requires specific item

**event.requires_class**, _string_, Event requires this base class

**event.set_status**, _string,..._, Sets specified statuses

**event.unset_status**, _string,..._, Unsets specified statuses

**event.remove_currency**, _integer_, Removes specified amount of currency from hero inventory

**event.remove_item**, _integer,..._, Removes specified item from hero inventory

**event.reward_xp**, _integer_, Reward hero with specified amount of experience points.

**event.reward_currency**, _integer_, Reward hero with specified amount of currency.

**event.reward_item**, _x(integer),y(integer)_, Reward hero with y number of item x.

**event.restore**, _string_, Restore the hero's HP, MP, and/or status.

**event.power**, _power_id_, Specify power coupled with event.

**event.spawn**, _[string,x(integer),y(integer)], ..._, Spawn an enemy from this category at location

**event.stash**, _boolean_, Opens the Stash menu.

**event.npc**, _string_, Filename of an NPC to start dialog with.

**event.music**, _string_, Change background music to specified file.

**event.cutscene**, _string_, Show specified cutscene by filename.

**event.repeat**, _boolean_, Allows the event to be triggered again.

**event.save_game**, _boolean_, Saves the game when the event is triggered. The respawn position is set to where the player is standing.



***
#### FontEngine: Font settings
Description of engine/font_settings.txt

**$STYLE.default, $STYLE.$LANGUAGE**, _filename (string), point size (integer), blending (boolean)_, Filename, point size, and blend mode of the font to use for this language. $STYLE can be something like "font_normal" or "font_bold". $LANGUAGE can be a 2-letter region code.

**menu_normal, menu_bonus, menu_penalty, widget_normal, widget_disabled**, _r (integer), g (integer), b (integer)_, Colors for menus and widgets

**combat_givedmg, combat_takedmg, combat_crit, combat_buff, combat_miss**, _r (integer), g (integer), b (integer)_, Colors for combat text

**requirements_not_met, item_bonus, item_penalty, item_flavor**, _r (integer), g (integer), b (integer)_, Colors for tooltips

**item_$QUALITY**, _r (integer), g (integer), b (integer)_, Colors for item quality. $QUALITY should match qualities used in items/items.txt



***
#### GameStateConfigBase
Description of menus/config.txt

**listbox_scrollbar_offset**, _integer_, Horizontal offset from the right of listboxes (mods, languages, etc) to place the scrollbar.

**music_volume**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Music Volume" slider relative to the frame.

**sound_volume**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Sound Volume" slider relative to the frame.

**language**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Language" list box relative to the frame.

**combat_text**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Show combat text" checkbox relative to the frame.

**show_fps**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Show FPS" checkbox relative to the frame.

**show_hotkeys**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Show Hotkey Labels" checkbox relative to the frame.

**colorblind**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Colorblind Mode" checkbox relative to the frame.

**hardware_cursor**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Hardware mouse cursor" checkbox relative to the frame.

**dev_mode**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Developer Mode" checkbox relative to the frame.

**show_target**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Show targeting animation" checkbox relative to the frame.

**loot_tooltips**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Always show loot labels" checkbox relative to the frame.

**activemods**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Active Mods" list box relative to the frame.

**inactivemods**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Available Mods" list box relative to the frame.

**activemods_shiftup**, _x (integer), y (integer)_, Position of the button to shift mods up in "Active Mods" relative to the frame.

**activemods_shiftdown**, _x (integer), y (integer)_, Position of the button to shift mods down in "Active Mods" relative to the frame.

**activemods_deactivate**, _x (integer), y (integer)_, Position of the "Disable" button relative to the frame.

**inactivemods_activate**, _x (integer), y (integer)_, Position of the "Enable" button relative to the frame.



***
#### GameStateConfigDesktop
Description of menus/config.txt

**resolution**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Resolution" list box relative to the frame.

**fullscreen**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Full Screen Mode" checkbox relative to the frame.

**mouse_move**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Move hero using mouse" checkbox relative to the frame.

**hwsurface**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Hardware surfaces" checkbox relative to the frame.

**doublebuf**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Double buffering" checkbox relative to the frame.

**change_gamma**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Allow changing gamma" checkbox relative to the frame.

**gamma**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Gamma" slider relative to the frame.

**hws_note**, _x (integer), y (integer)_, Position of the "Disable for performance" label (next to Hardware surfaces) relative to the frame.

**dbuf_note**, _x (integer), y (integer)_, Position of the "Disable for performance" label (next to Double buffering) relative to the frame.

**test_note**, _x (integer), y (integer)_, Position of the "Experimental" label relative to the frame.

**enable_joystick**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Use joystick" checkbox relative to the frame.

**joystick_device**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Joystick" list box relative to the frame.

**mouse_aim**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Mouse aim" checkbox relative to the frame.

**no_mouse**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Do not use mouse" checkbox relative to the frame.

**joystick_deadzone**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Joystick Deadzone" slider relative to the frame.

**handheld_note**, _x (integer), y (integer)_, Position of the "For handheld devices" label relative to the frame.

**secondary_offset**, _x (integer), y (integer)_, Offset of the second (and third) columns of keybinds.

**keybinds_bg_color**, _r (integer), g (integer), b (integer)_, Background color for the keybindings scrollbox.

**scrollpane**, _x (integer), y (integer), w (integer), h (integer)_, Position of the keybinding scrollbox relative to the frame.

**scrollpane_contents**, _integer_, The vertical size of the keybinding scrollbox's contents.

**cancel**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Cancel" keybind relative to the keybinding scrollbox.

**accept**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Accept" keybind relative to the keybinding scrollbox.

**up**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Up" keybind relative to the keybinding scrollbox.

**down**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Down" keybind relative to the keybinding scrollbox.

**left**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Left" keybind relative to the keybinding scrollbox.

**right**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Right" keybind relative to the keybinding scrollbox.

**bar1**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar1" keybind relative to the keybinding scrollbox.

**bar2**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar2" keybind relative to the keybinding scrollbox.

**bar3**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar3" keybind relative to the keybinding scrollbox.

**bar4**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar4" keybind relative to the keybinding scrollbox.

**bar5**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar5" keybind relative to the keybinding scrollbox.

**bar6**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar6" keybind relative to the keybinding scrollbox.

**bar7**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar7" keybind relative to the keybinding scrollbox.

**Bar8**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar8" keybind relative to the keybinding scrollbox.

**bar9**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar9" keybind relative to the keybinding scrollbox.

**bar0**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Bar0" keybind relative to the keybinding scrollbox.

**main1**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Main1" keybind relative to the keybinding scrollbox.

**main2**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Main2" keybind relative to the keybinding scrollbox.

**character**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Character" keybind relative to the keybinding scrollbox.

**inventory**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Inventory" keybind relative to the keybinding scrollbox.

**powers**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Powers" keybind relative to the keybinding scrollbox.

**log**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Log" keybind relative to the keybinding scrollbox.

**ctrl**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Ctrl" keybind relative to the keybinding scrollbox.

**shift**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Shift" keybind relative to the keybinding scrollbox.

**alt**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Alt" keybind relative to the keybinding scrollbox.

**delete**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Delete" keybind relative to the keybinding scrollbox.

**actionbar**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "ActionBar Accept" keybind relative to the keybinding scrollbox.

**actionbar_back**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "ActionBar Left" keybind relative to the keybinding scrollbox.

**actionbar_forward**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "ActionBar Right" keybind relative to the keybinding scrollbox.

**actionbar_use**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "ActionBar Use" keybind relative to the keybinding scrollbox.

**developer_menu**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Developer Menu" keybind relative to the keybinding scrollbox.



***
#### Cutscene
Description of cutscenes in cutscenes/

**scale_gfx**, _bool_, The graphics will be scaled to fit screen width

**caption_margins**, _[x,y]_, Percentage-based margins for the caption text based on screen size

**scene.caption**, _string_, A caption that will be shown.

**scene.image**, _string_, Filename of an image that will be shown.

**scene.pause**, _duration_, Pause before next component in 'ms' or 's'.

**scene.soundfx**, _string_, Filename of a sound that will be played



***
#### GameStateLoad
Description of menus/gameload.txt

**action_button**, _x (integer), y (integer)_, Position of the "New Game"/"Load Game" button.

**alternate_button**, _x (integer), y (integer)_, Position of the "Delete Save" button.

**portrait**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the portrait image.

**gameslot**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the first game slot.

**preview**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the preview area in the first game slot. Only 'h' is used?

**name**, _label_, The label for the hero's name. Position is relative to game slot position.

**level**, _label_, The label for the hero's level. Position is relative to game slot position.

**map**, _label_, The label for the hero's current location. Position is relative to game slot position.

**loading_label**, _label_, The label for the "Entering game world..."/"Loading saved game..." text.

**sprite**, _x (integer), y (integer)_, Position for the avatar preview image in each slot



***
#### GameStateNew: Layout
Description of menus/gamenew.txt

**button_prev**, _x (integer), y (integer)_, Position of button to choose the previous preset hero.

**button_next**, _x (integer), y (integer)_, Position of button to choose the next preset hero.

**button_permadeath**, _x (integer), y (integer)_, Position of checkbox for toggling permadeath.

**name_input**, _x (integer), y (integer)_, Position of the hero name textbox.

**portrait_label**, _label_, Label for the "Choose a Portrait" text.

**name_label**, _label_, Label for the "Choose a Name" text.

**permadeath_label**, _label_, Label for the "Permadeath?" text.

**classlist_label**, _label_, Label for the "Choose a Class" text.

**portrait**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the portrait image.

**class_list**, _x (integer), y (integer)_, Position of the class list.

**show_classlist**, _boolean_, Allows hiding the class list.



***
#### GameStateNew: Hero options
Description of engine/hero_options.txt

**option**, _base (string), head (string), portrait (string), name (string)_, A default body, head, portrait, and name for a hero.



***
#### GameStatePlay: Titles
Description of engine/titles.txt

**title.title**, _string_, The displayed title.

**title.level**, _integer_, Requires level.

**title.power**, _integer_, Requires power.

**title.requires_status**, _string_, Requires status.

**title.requires_not_status**, _string_, Requires not status.

**title.primary_stat**, _[physical, mental, offense, defense, physoff, physment, physdef, mentoff, offdef, mentdef]_, Required primary stat.



***
#### GameStateTitle
Description of menus/gametitle.txt

**logo**, _filename (string), x (integer), y (integer), align (alignment)_, Filename and position of the main logo image.

**play_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Play Game" button.

**config_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Configuration" button.

**credits_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Credits" button.

**exit_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Exit Game" button.



***
#### GameSwitcher: Default music
Description of engine/default_music.txt

**music**, _string_, Filename of a music file to play during game states that don't already have music.



***
#### GameSwitcher: FPS counter
Description of menus/fps.txt

**position**, _x (integer), y (integer), align (alignment)_, Position of the fps counter.

**color**, _r (integer), g (integer), b (integer)_, Color of the fps counter text.



***
#### ItemManager: Items
Description about the class and it usage, items/items.txt...

**id**, _integer_, An uniq id of the item used as reference from other classes.

**name**, _string_, Item name displayed on long and short tooltips.

**flavor**, _string_, A description of the item.

**level**, _integer_, The item's level. Has no gameplay impact. (Deprecated?)

**icon**, _integer_, An id for the icon to display for this item.

**book**, _string_, A book file to open when this item is activated.

**quality**, _[low:high:epic]_, Item quality, corresponds to item color.

**item_type**, _string_, Equipment slot [artifact, head, chest, hands, legs, feets, main, off, ring] or base item type [gem, consumable]

**equip_flags**, _flag (string), ..._, A comma separated list of flags to set when this item is equipped. See engine/equip_flags.txt.

**dmg_melee**, _[min (integer), max (integer)]_, Defines the item melee damage, if only min is specified the melee damage is fixed.

**dmg_ranged**, _[min (integer), max (integer)]_, Defines the item ranged damage, if only min is specified the ranged damage is fixed.

**dmg_ment**, _[min (integer), max (integer)]_, Defines the item mental damage, if only min is specified the ranged damage is fixed.

**abs**, _[min (integer), max (integer)]_, Defines the item absorb value, if only min is specified the absorb value is fixed.

**requires_stat**, _[ [physical:mental:offense:defense], amount (integer) ]_, Make item require specific stat level ex. requires_stat=physical,6 will require hero to have level 6 in physical stats

**requires_class**, _string_, The hero's base class (engine/classes.txt) must match for this item to be equipped.

**bonus**, _[power_tag (string), amount (integer)]_, Adds a bonus to the item power_tag being a uniq tag of a power definition, e.: bonus=HP regen, 50

**soundfx**, _string_, Sound effect filename to play for the specific item.

**gfx**, _string_, Filename of an animation set to display when the item is equipped.

**loot_animation**, _filename (string), min quantity (int), max quantity (int)_, Specifies the loot animation file for the item. The max quantity, or both quantity values, may be omitted.

**power**, _power_id_, Adds a specific power to the item which makes it usable as a power and can be placed in action bar.

**replace_power**, _old (integer), new (integer)_, Replaces the old power id with the new power id in the action bar when equipped.

**power_desc**, _string_, A string describing the additional power.

**price**, _integer_, The amount of currency the item costs, if set to 0 the item cannot be sold.

**price_sell**, _integer_, The amount of currency the item is sold for, if set to 0 the sell prices is prices*vendor_ratio.

**max_quantity**, _integer_, Max item count per stack.

**pickup_status**, _string_, Set a campaign status when item is picked up, this is used for quest items.

**stepfx**, _string_, Sound effect when walking, this applies only to armors.

**disable_slots**, _type (string), ..._, A comma separated list of slot types to disable when this item is equipped.



***
#### ItemManager: Types
Definition of a item types, items/types.txt...

**name**, _string_, Item type name.

**description**, _string_, Item type description.



***
#### ItemManager: Sets
Definition of a item sets, items/sets.txt...

**id**, _integer_, A uniq id for the item set.

**name**, _string_, Name of the item set.

**items**, _[item_id,...]_, List of item id's that is part of the set.

**color**, _color_, A specific of color for the set.

**bonus**, _[requirements (integer), bonus stat (string), bonus (integer)]_, Bonus to append to items in the set.



***
#### Loot
Description of engine/loot.txt

**tooltip_margin**, _integer_, Vertical offset of the loot tooltip from the loot itself.

**autopickup_currency**, _boolean_, Enable autopickup for currency

**currency_name**, _string_, Define the name of currency in game

**vendor_ratio**, _integer_, Prices ratio for vendors

**sfx_loot**, _string_, Filename of a sound effect to play for dropping loot.

**drop_max**, _integer_, The maximum number of random item stacks that can drop at once

**drop_radius**, _integer_, The distance (in tiles) away from the origin that loot can drop



***
#### Map
Description of maps/

**title**, _string_, Title of map

**width**, _integer_, Width of map

**height**, _integer_, Height of map

**tileset**, _string_, Filename of a tileset definition to use for map

**music**, _string_, Filename of background music to use for map

**location**, _[x(integer), y(integer), direction(integer))_, Spawn point location in map

**tilewidth**, _integer_, Inherited from Tiled map file. Unused by engine.

**tileheight**, _integer_, Inherited from Tiled map file. Unused by engine.

**layer.type**, _string_, Map layer type.

**layer.format**, _string_, Format for map layer, must be 'dec'

**layer.data**, _raw_, Raw map layer data

**enemygroup.type**, _string_, The category of enemies that will spawn in this group.

**enemygroup.level**, _[min(integer), max(integer)]_, Defines the level range of enemies in group. If only one number is given, it's the exact level.

**enemygroup.location**, _[x(integer), y(integer), x2(integer), y2(integer)]_, Location area for enemygroup

**enemygroup.number**, _[min(integer), max(integer]_, Defines the range of enemies in group. If only one number is given, it's the exact amount.

**enemygroup.chance**, _integer_, Percentage of chance

**enemygroup.direction**, _integer_, Direction of enemies

**enemygroup.waypoints**, _[x(integer), y(integer)]_, Enemy waypoints; single enemy only; negates wander_radius

**enemygroup.wander_radius**, _integer_, The radius (in tiles) that an enemy will wander around randomly; negates waypoints

**enemygroup.requires_status**, _string_, Status required for loading enemies

**enemygroup.requires_not_status**, _string_, Status required to be missing for loading enemies

**npc.type**, _string_, Filename of an NPC definition.

**npc.requires_status**, _string_, Status required for NPC load. There can be multiple states, separated by comma

**npc.requires_not_status**, _string_, Status required to be missing for NPC load. There can be multiple states, separated by comma

**npc.location**, _[x(integer), y(integer)]_, Location of NPC



***
#### MenuActionBar
Description of menus/actionbar.txt

**slot1**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 1.

**slot2**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 2.

**slot3**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 3.

**slot4**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 4.

**slot5**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 5.

**slot6**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 6.

**slot7**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 7.

**slot8**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 8.

**slot9**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 9.

**slot10**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 10.

**slot_M1**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 11.

**slot_M2**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for slot 12.

**char_menu**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for the Character menu button.

**inv_menu**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for the Inventory menu button.

**powers_menu**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for the Powers menu button.

**log_menu**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions for the Log menu button.

**numberArea**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the area containing slots 1-10.

**mouseArea**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the area containing slots M1 and M2.

**menuArea**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the area containing the menu buttons.



***
#### MenuActiveEffects
Description of menus/activeeffects.txt

**orientation**, _boolean_, True is vertical orientation; False is horizontal orientation.



***
#### MenuBook
Description of books in books/

**close**, _x (integer), y (integer)_, Position of the close button.

**background**, _string_, Filename for the background image.

**image.image_pos**, _x (integer), y (integer)_, Position of the image.

**image.image**, _string_, Filename of the image.

**text.text_pos**, _x (integer), y (integer), w (integer), [left:center:right]_, Position of the text.

**text.text_font**, _r (integer), g (integer), b (integer), style (string)_, Font color and style.

**text.text**, _string_, The text to be displayed.



***
#### MenuCharacter
Description of menus/character.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**label_title**, _label_, Position of the "Character" text.

**upgrade_physical**, _x (integer), y (integer)_, Position of the button used to add a stat point to Physical.

**upgrade_mental**, _x (integer), y (integer)_, Position of the button used to add a stat point to Mental.

**upgrade_offense**, _x (integer), y (integer)_, Position of the button used to add a stat point to Offense.

**upgrade_defense**, _x (integer), y (integer)_, Position of the button used to add a stat point to Defense.

**statlist**, _x (integer), y (integer)_, Position of the scrollbox containing non-primary stats.

**statlist_rows**, _integer_, The height of the statlist in rows.

**statlist_scrollbar_offset**, _integer_, Right margin in pixels for the statlist's scrollbar.

**label_name**, _label_, Position of the "Name" text.

**label_level**, _label_, Position of the "Level" text.

**label_physical**, _label_, Position of the "Physical" text.

**label_mental**, _label_, Position of the "Mental" text.

**label_offense**, _label_, Position of the "Offense" text.

**label_defense**, _label_, Position of the "Defense" text.

**name**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's name and dimensions of the tooltip hotspot.

**level**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's level and dimensions of the tooltip hotspot.

**physical**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's physical stat and dimensions of the tooltip hotspot.

**mental**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's mental stat and dimensions of the tooltip hotspot.

**offense**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's offense stat and dimensions of the tooltip hotspot.

**defense**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's defense stat and dimensions of the tooltip hotspot.

**unspent**, _label_, Position of the label showing the number of unspent stat points.

**show_upgrade_physical**, _boolean_, Hide the Physical upgrade button if set to false.

**show_upgrade_mental**, _boolean_, Hide the Mental upgrade button if set to false.

**show_upgrade_offense**, _boolean_, Hide the Offense upgrade button if set to false.

**show_upgrade_defense**, _boolean_, Hide the Defense upgrade button if set to false.

**show_maxhp**, _boolean_, Hide the "Max HP" stat in the statlist if set to false.

**show_hpregen**, _boolean_, Hide the "HP Regen" stat in the statlist if set to false.

**show_maxmp**, _boolean_, Hide the "Max MP" stat in the statlist if set to false.

**show_mpregen**, _boolean_, Hide the "MP Regen" stat in the statlist if set to false.

**show_accuracy**, _boolean_, Hide the "Accuracy" stat in the statlist if set to false.

**show_avoidance**, _boolean_, Hide the "Avoidance" stat in the statlist if set to false.

**show_melee**, _boolean_, Hide the "Melee Damage" stat in the statlist if set to false.

**show_ranged**, _boolean_, Hide the "Ranged Damage" stat in the statlist if set to false.

**show_mental**, _boolean_, Hide the "Mental Damage" stat in the statlist if set to false.

**show_crit**, _boolean_, Hide the "Crit" stat in the statlist if set to false.

**show_absorb**, _boolean_, Hide the "Absorb" stat in the statlist if set to false.

**show_poise**, _boolean_, Hide the "Poise" stat in the statlist if set to false.

**show_bonus_xp**, _boolean_, Hide the "Bonus XP" stat in the statlist if set to false.

**show_bonus_currency**, _boolean_, Hide the "Bonus Gold" stat in the statlist if set to false.

**show_bonus_itemfind**, _boolean_, Hide the "Bonus Item Find" stat in the statlist if set to false.

**show_bonus_stealth**, _boolean_, Hide the "Stealth" stat in the statlist if set to false.

**show_resists**, _boolean_, Hide the elemental "Resistance" stats in the statlist if set to false.



***
#### Menu
Description of menus in menus/

**pos**, _x (integer), y (integer), w (integer), h (integer)_, Menu position and dimensions

**align**, _alignment_, Position relative to screen edges

**soundfx_open**, _string_, Filename of a sound to play when opening this menu.

**soundfx_close**, _string_, Filename of a sound to play when closing this menu.



***
#### MenuDevConsole
Description of menus/devconsole.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**label_title**, _label_, Position of the "Developer Console" label.

**confirm**, _x (integer), y (integer)_, Position of the "Execute" button.

**input**, _x (integer), y (integer)_, Position of the command entry widget.

**history**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the command history.



***
#### MenuDevHUD
Description of menus/devhud.txt



***
#### MenuEnemy
Description of menus/enemy.txt

**bar_pos**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the health bar.

**text_pos**, _label_, Position of the "$ENEMY level $LEVEL" text. Optional.



***
#### MenuInventory
Description of menus/inventory.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**equipment_slot**, _x (integer), y (integer), size (integer), slot_type (string)_, Position and item type of an equipment slot.

**slot_name**, _string_, The displayed name of the last defined equipment slot.

**carried_area**, _x (integer), y (integer)_, Position of the first normal inventory slot.

**carried_cols**, _integer_, The number of columns for the normal inventory.

**carried_rows**, _integer_, The number of rows for the normal inventory.

**label_title**, _label_, Position of the "Inventory" label.

**currency**, _label_, Position of the label that displays the total currency being carried.

**help**, _x (integer), y (integer), w (integer), h (integer)_, A mouse-over area that displays some help text for inventory shortcuts.



***
#### MenuLog
Description of menus/log.txt

**label_title**, _label_, Position of the "Log" text.

**close**, _x (integer), y (integer)_, Position of the close button.

**tab_area**, _x (integer), y (integer), w (integer), h (integer)_, The position of the row of tabs, followed by the dimensions of the log text area.



***
#### MenuMiniMap
Description of menus/minimap.txt

**map_pos**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the map.

**text_pos**, _label_, Position of the text label with the map name.



***
#### MenuNPCActions
Description of menus/npc.txt

**background_color**, _r (integer), g (integer), b (integer), a (integer)_, Color and alpha of the menu's background.

**topic_normal_color**, _r (integer), g (integer), b (integer)_, The normal color of a generic topic text.

**topic_hilight_color**, _r (integer), g (integer), b (integer)_, The color of generic topic text when it's hovered over or selected.

**vendor_normal_color**, _r (integer), g (integer), b (integer)_, The normal color of the vendor option text.

**vendor_hilight_color**, _r (integer), g (integer), b (integer)_, The color of vendor option text when it's hovered over or selected.

**cancel_normal_color**, _r (integer), g (integer), b (integer)_, The normal color of the option to close the menu.

**cancel_hilight_color**, _r (integer), g (integer), b (integer)_, The color of the option to close the menu when it's hovered over or selected.



***
#### MenuPowers: Menu layout
Description of menus/powers.txt

**label_title**, _label_, Position of the "Powers" text.

**unspent_points**, _label_, Position of the text that displays the amount of unused power points.

**close**, _x (integer), y (integer)_, Position of the close button.

**tab_area**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the tree pages.



***
#### MenuPowers: Power tree layout
Description of powers/trees/

**background**, _string_, Filename of the default background image

**tab.title**, _string_, The name of this power tree tab

**tab.background**, _string_, Filename of the background image for this tab's power tree

**power.id**, _integer_, A power id from powers/powers.txt for this slot.

**power.tab**, _integer_, Tab index to place this power on, starting from 0.

**power.position**, _x (integer), y (integer)_, Position of this power icon; relative to MenuPowers "pos".

**power.requires_physoff**, _integer_, Power requires Physical and Offense stat of this value.

**power.requires_physdef**, _integer_, Power requires Physical and Defense stat of this value.

**power.requires_mentoff**, _integer_, Power requires Mental and Offense stat of this value.

**power.requires_mentdef**, _integer_, Power requires Mental and Defense stat of this value.

**power.requires_defense**, _integer_, Power requires Defense stat of this value.

**power.requires_offense**, _integer_, Power requires Offense stat of this value.

**power.requires_physical**, _integer_, Power requires Physical stat of this value.

**power.requires_mental**, _integer_, Power requires Mental stat of this value.

**power.requires_point**, _boolean_, Power requires a power point to unlock.

**power.requires_level**, _integer_, Power requires at least this level for the hero.

**power.requires_power**, _integer_, Power requires another power id.

**power.visible_requires_status**, _string_, Hide the power if we don't have this campaign status.

**power.visible_requires_not_status**, _string_, Hide the power if we have this campaign status.

**power.upgrades**, _id (integer), ..._, A list of upgrade power ids that this power slot can upgrade to. Each of these powers should have a matching upgrade section.

**upgrade.id**, _integer_, A power id from powers/powers.txt for this upgrade.

**upgrade.requires_physoff**, _integer_, Upgrade requires Physical and Offense stat of this value.

**upgrade.requires_physdef**, _integer_, Upgrade requires Physical and Defense stat of this value.

**upgrade.requires_mentoff**, _integer_, Upgrade requires Mental and Offense stat of this value.

**upgrade.requires_mentdef**, _integer_, Upgrade requires Mental and Defense stat of this value.

**upgrade.requires_defense**, _integer_, Upgrade requires Defense stat of this value.

**upgrade.requires_offense**, _integer_, Upgrade requires Offense stat of this value.

**upgrade.requires_physical**, _integer_, Upgrade requires Physical stat of this value.

**upgrade.requires_mental**, _integer_, Upgrade requires Mental stat of this value.

**upgrade.requires_point**, _boolean_, Upgrade requires a power point to unlock.

**upgrade.requires_level**, _integer_, Upgrade requires at least this level for the hero.

**upgrade.requires_power**, _integer_, Upgrade requires another power id.

**upgrade.visible_requires_status**, _string_, Hide the upgrade if we don't have this campaign status.

**upgrade.visible_requires_not_status**, _string_, Hide the upgrade if we have this campaign status.



***
#### MenuStash
Description of menus/stash.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**slots_area**, _x (integer), y (integer)_, Position of the top-left slot.

**stash_cols**, _integer_, The number of columns for the grid of slots.

**stash_rows**, _integer_, The number of rows for the grid of slots.

**label_title**, _label_, Position of the "Stash" label.

**currency**, _label_, Position of the label displaying the amount of currency stored in the stash.



***
#### MenuStatBar
Description of menus/hp.txt, menus/mp.txt, menus/xp.txt

**bar_pos**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the bar graphics.

**text_pos**, _label_, Position of the "$CURRENT/$TOTAL" text.

**orientation**, _boolean_, True is vertical orientation; false is horizontal.

**bar_gfx**, _string_, Filename of the image to use for the "fill" of the bar.

**bar_gfx_background**, _string_, Filename of the image to use for the base of the bar.



***
#### MenuTalker
Description of menus/talker.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**advance**, _x (integer), y (integer)_, Position of the button to advance dialog.

**dialogbox**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the text box graphics.

**dialogtext**, _x (integer), y (integer), w (integer), h (integer)_, Rectangle where the dialog text is placed.

**text_offset**, _x (integer), y (integer)_, Margins for the left/right and top/bottom of the dialog text.

**portrait_he**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the NPC portrait graphics.

**portrait_you**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the player's portrait graphics.

**font_who**, _string_, Font style to use for the name of the currently talking person.

**font_dialog**, _string_, Font style to use for the dialog text.



***
#### MenuVendor
Description of menus/vendor.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**slots_area**, _x (integer), y (integer)_, Position of the top-left slot.

**vendor_cols**, _integer_, The number of columns in the grid of slots.

**vendor_rows**, _integer_, The number of rows in the grid of slots.

**label_title**, _label_, The position of the text that displays the NPC's name.



***
#### NPC
Description of NPCs in npcs/

**dialog.him, dialog.her**, _string_, A line of dialog from the NPC.

**dialog.you**, _string_, A line of dialog from the player.

**dialog.voice**, _string_, Filename of a voice sound file to play.

**dialog.topic**, _string_, The name of this dialog topic. Displayed when picking a dialog tree.

**dialog.group**, _string_, Dialog group.

**dialog.allow_movement**, _boolean_, Restrict the player's mvoement during dialog.

**name**, _string_, NPC's name.

**gfx**, _string_, Filename of an animation definition.

**talker**, _boolean_, Allows this NPC to be talked to.

**portrait**, _string_, Filename of a portrait image.

**vendor**, _string_, Allows this NPC to buy/sell items.

**constant_stock**, _item (integer), ..._, A list of items this vendor has for sale.

**status_stock**, _status (string), item (integer), ..._, A list of items this vendor will have for sale if the required status is met.

**vox_intro**, _string_, Filename of a sound file to play when initially interacting with the NPC.



***
#### NPCManager
Description of engine/tooltips.txt

**npc_tooltip_margin**, _integer_, Vertical offset for NPC labels.



***
#### Effects
Description of powers/effects.txt

**name**, _string_, Unique identifier for the effect definition.

**type**, _string_, Defines the type of effect

**icon**, _integer_, The icon to visually represent the effect in the status area

**animation**, _string_, The filename of effect animation.

**can_stack**, _bool_, Allows multiple instances of this effect

**render_above**, _bool_, Effect is rendered above



***
#### Powers
Description of powers/powers.txt

**id**, _integer_, Uniq identifier for the power definition.

**type**, _[fixed:missile:repeater:spawn:transform]_, Defines the type of power definiton

**name**, _string_, The name of the power

**description**, _string_, Description of the power

**icon**, _string_, The icon to visually represent the power eg. in skill tree or action bar.

**new_state**, _string_, When power is used, hero or enemy will change to this state. Must be one of the states [block, instant, user defined]

**face**, _bool_, Power will make hero or enemy to face the target location.

**source_type**, _[hero:neutral:enemy]_, Determines which entities the power can effect.

**beacon**, _bool_, True if enemy is calling its allies.

**count**, _integer_, The count of hazards/effect or spawns to be created by this power.

**passive**, _bool_, If power is unlocked when the hero or enemy spawns it will be automatically activated.

**passive_trigger**, _[on_block:on_hit:on_halfdeath:on_joincombat:on_death]_, This will only activate a passive power under a certain condition.

**meta_power**, _boolean_, If true, this power can not be used on it's own. Instead, it should be replaced via an item with a replace_power entry.

**requires_flags**, _flag (string), ..._, A comma separated list of equip flags that are required to use this power. See engine/equip_flags.txt

**requires_mp**, _integer_, Restrict power usage to a specified MP level.

**requires_hp**, _integer_, Restrict power usage to a specified HP level.

**sacrifice**, _bool_, If the power has requires_hp, allow it to kill the caster.

**requires_los**, _bool_, Requires a line-of-sight to target.

**requires_empty_target**, _bool_, The power can only be cast when target tile is empty.

**requires_item**, _item_id, quantity (integer)_, Requires a specific item of a specific quantity in inventory.

**requires_equipped_item**, _item_id, quantity (integer) _, Requires a specific item of a specific quantity to be equipped on hero.

**requires_targeting**, _bool_, Power is only used when targeting using click-to-target.

**cooldown**, _duration_, Specify the duration for cooldown of the power in 'ms' or 's'.

**animation**, _string_, The filename of the power animation.

**soundfx**, _string_, Filename of a sound effect to play when use of power.

**directional**, _bool_, The animation sprite sheet contains 8 directions, one per row.

**visual_random**, _integer_, The animation sprite sheet contains rows of random options

**visual_option**, _integer_, The animation sprite sheet containers rows of similar effects, use a specific option.

**aim_assist**, _bool_, Power is aim assisted.

**speed**, _integer_, The speed of missile hazard, the unit is defined as map units per frame.

**lifespan**, _duration_, How long the hazard/animation lasts in 'ms' or 's'.

**floor**, _bool_, The hazard is drawn between the background and the object layer.

**complete_animation**, _bool_, For hazards; Play the entire animation, even if the hazard has hit a target.

**use_hazard**, _bool_, Power uses hazard.

**no_attack**, _bool_, Hazard won't affect other entities.

**radius**, _integer_, Radius in pixels

**base_damage**, _[melee:ranged:ment]_, 

**starting_pos**, _[source, target, melee]_, Start position for hazard

**multitarget**, _bool_, Allows a hazard power to hit more than one entity.

**trait_armor_penetration**, _bool_, Ignores the target's Absorbtion stat

**trait_avoidance_ignore**, _bool_, Ignores the target's Avoidance stat

**trait_crits_impaired**, _integer_, Increases critical hit percentage for slowed/immobile targets

**trait_elemental**, _string_, Damage done is elemental. See engine/elements.txt

**target_range**, _float_, 

**hp_steal**, _integer_, Percentage of damage to steal into HP

**mp_steal**, _integer_, Percentage of damage to steal into MP

**missile_angle**, _integer_, Angle of missile

**angle_variance**, _integer_, Percentage of variance added to missile angle

**speed_variance**, _integer_, Percentage of variance added to missile speed

**delay**, _duration_, Delay between repeats in 'ms' or 's'.

**transform_duration**, _duration_, Duration for transform in 'ms' or 's'.

**manual_untransform**, _bool_, Force manual untranform

**keep_equipment**, _bool_, Keep equipment while transformed

**untransform_on_hit**, _bool_, Force untransform when the player is hit

**buff**, _bool_, Power is cast upon the caster.

**buff_teleport**, _bool_, Power is a teleportation power.

**buff_party**, _bool_, Power is cast upon party members

**buff_party_power_id**, _integer_, Buffs a power id for all party members

**post_effect**, _[effect_id, magnitude (integer), duration (duration)]_, Post effect. Duration is in 'ms' or 's'.

**post_power**, _power_id_, Trigger a power if the hazard did damage.

**wall_power**, _power_id_, Trigger a power if the hazard hit a wall.

**spawn_type**, _string_, Type of spawn.

**target_neighbor**, _integer_, Target is changed to an adjacent tile within a radius.

**spawn_limit**, _[fixed:stat:unlimited],stat[physical:mental:offense:defens]_, 

**spawn_level**, _[default:fixed:stat:level],stat[physical:mental:offense:defens]_, 

**target_party**, _bool_, Hazard will only affect party members.

**target_categories**, _string,..._, Hazard will only affect enemies in these categories.

**modifier_accuracy**, _[multiply:add:absolute], integer_, Changes this power's accuracy.

**modifier_damage**, _[multiply:add:absolute], integer_, Changes this power's damage.

**modifier_critical**, _[multiply:add:absolute], integer_, Changes the chance that this power will land a critical hit.

**loot**, _[string,drop_chance([fixed:chance(integer)]),quantity_min(integer),quantity_max(integer)],..._, Give the player this loot when the power is used



***
#### QuestLog
Description of quest files in quests/

**quest.requires_status**, _string_, Quest requires this campaign status

**quest.requires_not_status**, _string_, Quest requires not having this campaign status.

**quest.quest_text**, _string_, Text that gets displayed in the Quest log when this quest is active.



***
#### Settings: Tileset config
Description of engine/tileset_config.txt

**tile_size**, _w (integet), h (integer)_, The width and height of a tile.

**orientation**, _[isometric, orthogonal]_, The perspective of tiles; isometric or orthogonal.



***
#### Settings: Misc
Description of engine/misc.txt

**save_hpmp**, _boolean_, When saving the game, keep the hero's current HP and MP.

**corpse_timeout**, _duration_, Duration that a corpse can exist on the map in 'ms' or 's'.

**sell_without_vendor**, _boolean_, Allows selling items when not at a vendor via CTRL-Click.

**aim_assist**, _integer_, The pixel offset for powers that use aim_assist.

**window_title**, _string_, Sets the text in the window's titlebar.

**save_prefix**, _string_, A string that's prepended to save filenames to prevent conflicts between mods.

**sound_falloff**, _integer_, The maximum radius in tiles that any single sound is audible.

**party_exp_percentage**, _integer_, The percentage of XP given to allies.

**enable_ally_collision**, _boolean_, Allows allies to block the player's path.

**enable_ally_collision_ai**, _boolean_, Allows allies to block the path of other AI creatures.

**currency_id**, _integer_, An item id that will be used as currency.

**interact_range**, _float_, Distance where the player can interact with objects and NPCs.

**menus_pause**, _boolean_, Opening any menu will pause the game.

**save_onload**, _boolean_, Save the game upon changing maps.

**save_onexit**, _boolean_, Save the game upon quitting to the title screen or desktop.



***
#### Settings: Resolution
Description of engine/resolutions.txt

**menu_frame_width**, _integer_, Width of frame for New Game, Configuration, etc. menus.

**menu_frame_height**, _integer_, Height of frame for New Game, Configuration, etc. menus.

**icon_size**, _integer_, Size of icons.

**required_width**, _integer_, Minimum window/screen resolution width.

**required_height**, _integer_, Minimum window/screen resolution height.



***
#### Settings: Gameplay
Description of engine/gameplay.txt

**enable_playgame**, _boolean_, Enables the "Play Game" button on the main menu.



***
#### Settings: Combat
Description of engine/combat.txt

**max_absorb_percent**, _integer_, Maximum percentage of damage that can be absorbed.

**max_resist_percent**, _integer_, Maximum percentage of elemental damage that can be resisted.

**max_block_percent**, _integer_, Maximum percentage of damage that can be blocked.

**max_avoidance_percent**, _integer_, Maximum percentage chance that hazards can be avoided.

**min_absorb_percent**, _integer_, Minimum percentage of damage that can be absorbed.

**min_resist_percent**, _integer_, Minimum percentage of elemental damage that can be resisted.

**min_block_percent**, _integer_, Minimum percentage of damage that can be blocked.

**min_avoidance_percent**, _integer_, Minimum percentage chance that hazards can be avoided.



***
#### Settings: Elements
Description of engine/elements.txt

**name**, _string_, An identifier for this element.

**description**, _string_, The displayed name of this element.



***
#### Settings: Equip flags
Description of engine/equip_flags.txt

**name**, _string_, An identifier for this equip flag.

**description**, _string_, The displayed name of this equip flag.



***
#### Settings: Classes
Description of engine/classes.txt

**name**, _string_, The displayed name of this class.

**description**, _string_, A description of this class.

**currency**, _integer_, The amount of currency this class will start with.

**equipment**, _item (integer), ..._, A list of items that are equipped when starting with this class.

**physical**, _integer_, Class starts with this physical stat.

**mental**, _integer_, Class starts with this mental stat.

**offense**, _integer_, Class starts with this offense stat.

**defense**, _integer_, Class starts with this defense stat.

**actionbar**, _power (integer), ..._, A list of powers to place in the action bar for the class.

**powers**, _power (integer), ..._, A list of powers that are unlocked when starting this class.

**campaign**, _status (string), ..._, A list of campaign statuses that are set when starting this class.

**power_tree**, _string_, Power tree that will be loaded by MenuPowers



***
#### Settings: Death penalty
Description of engine/death_penalty.txt

**enable**, _boolean_, Enable the death penalty.

**permadeath**, _boolean_, Force permadeath for all new saves.

**currency**, _integer_, Remove this percentage of currency.

**xp_total**, _integer_, Remove this percentage of total XP.

**xp_current_level**, _integer_, Remove this percentage of the XP gained since the last level.

**random_item**, _integer_, Removes a random item from the player's inventory.



***
#### StatBlock: Core stats
Description of engine/stats.txt and enemies in enemies/

**speed**, _float_, Movement speed

**$STATNAME**, _integer_, The starting value for this stat.

**$STATNAME_per_level**, _integer_, The value for this stat added per level.

**$STATNAME_per_physical**, _integer_, The value for this stat added per Physical.

**$STATNAME_per_mental**, _integer_, The value for this stat added per Mental.

**$STATNAME_per_offense**, _integer_, The value for this stat added per Offense.

**$STATNAME_per_defense**, _integer_, The value for this stat added per Defense.

**vulnerable_$ELEMENT**, _integer_, Percentage weakness to this element.



***
#### StatBlock: Sound effects
Description of heroes in engine/avatar/ and enemies in enemies/

**sfx_phys**, _string_, Filename of sound effect for physical attack.

**sfx_ment**, _string_, Filename of sound effect for mental attack.

**sfx_hit**, _string_, Filename of sound effect for being hit.

**sfx_die**, _string_, Filename of sound effect for dying.

**sfx_critdie**, _string_, Filename of sound effect for dying to a critical hit.

**sfx_block**, _string_, Filename of sound effect for blocking an incoming hit.

**sfx_levelup**, _string_, Filename of sound effect for leveling up.



***
#### StatBlock: Enemies
Description of enemies in enemies/

**name**, _string_, Name

**humanoid**, _boolean_, This creature gives human traits when transformed into, such as the ability to talk with NPCs.

**level**, _integer_, Level

**xp**, _integer_, XP awarded upon death.

**loot**, _[currency:item (integer)], chance (integer), min (integer), max (integer)_, Possible loot that can be dropped on death.

**defeat_status**, _string_, Campaign status to set upon death.

**convert_status**, _string_, Campaign status to set upon being converted to a player ally.

**first_defeat_loot**, _integer_, Drops this item upon first death.

**quest_loot**, _[requires status (string), requires not status (string), item (integer)_, Drops this item when campaign status is met.

**cooldown**, _integer_, Cooldown between attacks in 'ms' or 's'.

**flying**, _boolean_, Creature can move over gaps/water.

**intangible**, _boolean_, Creature can move through walls.

**facing**, _boolean_, Creature can turn to face their target.

**waypoint_pause**, _duration_, Duration to wait at each waypoint in 'ms' or 's'.

**turn_delay**, _duration_, Duration it takes for this creature to turn and face their target in 'ms' or 's'.

**chance_pursue**, _integer_, Percentage change that the creature will chase their target.

**chance_flee**, _integer_, Percentage chance that the creature will run away from their target.

**chance_melee_phys**, _integer_, Percentage chance that the creature will use their physical melee power.

**chance_melee_ment**, _integer_, Percentage chance that the creature will use their mental melee power.

**chance_ranged_phys**, _integer_, Percentage chance that the creature will use their physical ranged power.

**chance_ranged_ment**, _integer_, Percentage chance that the creature will use their mental ranged power.

**power_melee_phys**, _integer_, Power index for the physical melee power.

**power_melee_ment**, _integer_, Power index for the mental melee power.

**power_ranged_phys**, _integer_, Power index for the physical ranged power.

**power_ranged_ment**, _integer_, Power index for the mental ranged power.

**power_beacon**, _integer_, Power index of a "beacon" power used to aggro nearby creatures.

**power_on_hit**, _integer_, Power index that is triggered when hit.

**power_on_death**, _integer_, Power index that is triggered when dead.

**power_on_half_dead**, _integer_, Power index that is triggered when at half health.

**power_on_debuff**, _integer_, Power index that is triggered when under a negative status effect.

**power_on_join_combat**, _integer_, Power index that is triggered when initiating combat.

**chance_on_hit**, _integer_, Percentage chance that power_on_hit will be triggered.

**chance_on_death**, _integer_, Percentage chance that power_on_death will be triggered.

**chance_on_half_dead**, _integer_, Percentage chance that power_on_half_dead will be triggered.

**chance_on_debuff**, _integer_, Percentage chance that power_on_debuff will be triggered.

**chance_on_join_combat**, _integer_, Percentage chance that power_on_join_combat will be triggered.

**cooldown_hit**, _duration_, Duration of cooldown after being hit in 'ms' or 's'.

**passive_powers**, _power (integer), ..._, A list of passive powers this creature has.

**melee_range**, _float_, Minimum distance from target required to use melee powers.

**threat_range**, _float_, Radius of the area this creature will be able to start chasing the hero.

**combat_style**, _[default:aggressive:passive]_, How the creature will enter combat. Default is within range of the hero; Aggressive is always in combat; Passive must be attacked to enter combat.

**animations**, _string_, Filename of an animation definition.

**suppress_hp**, _boolean_, Hides the enemy HP bar for this creature.

**categories**, _category (string), ..._, Categories that this enemy belongs to.



***
#### StatBlock: Hero stats
Description of engine/stats.txt

**max_points_per_stat**, _integer_, Maximum points for each primary stat.

**sfx_step**, _string_, An id for a set of step sound effects. See items/step_sounds.txt.

**stat_points_per_level**, _integer_, The amount of stat points awarded each level.

**power_points_per_level**, _integer_, The amount of power points awarded each level.



***
#### StatBlock: XP table
Description of engine/xp_table.txt

**$LEVEL**, _integer_, The amount of XP required for this level.



***
#### Stats
Description of the base stats, aka $STATNAME

**dmg_melee_min**, Minimum melee damage

**dmg_melee_max**, Maximum melee damage

**dmg_ranged_min**, Minimum ranged damage

**dmg_ranged_max**, Maximum ranged damage

**dmg_ment_min**, Minimum mental damage

**dmg_ment_max**, Maximum mental damage

**absorb_min**, Minimum damage absorption

**absorb_max**, Maximum damage absorption

**hp**, Hit points

**hp_regen**, HP restored per minute

**hp_percent**, Base HP altered by percentage

**mp**, Magic points

**mp_regen**, MP restored per minute

**mp_percent**, Base MP altered by percentage

**accuracy**, Accuracy %. Higher values mean less likely to miss.

**avoidance**, Avoidance %. Higher values means more likely to not get hit.

**crit**, Critical hit chance %

**xp_gain**, Percentage boost to the amount of experience points gained per kill.

**currency_find**, Percentage boost to the amount of gold dropped per loot event.

**item_find**, Increases the chance of finding items in loot.

**stealth**, Decrease the distance required to alert enemies by %

**poise**, Reduced % chance of entering "hit" animation when damaged



***
#### TileSet
Description of tilesets in tilesets/

**img**, _string_, Filename of a tile sheet image.

**tile**, _index (integer), x (integer), y (integer), w (integer), h (integer), x offset (integer), y offset (integer)_, A single tile definition.

**transparency**, _r (integer), g (integer), b (integer)_, An RGB color to key out and treat as transparent.

**animation**, _tile index (integer), x (integer), y (integer), duration (duration), ..._, An animation for a tile. Durations are in 'ms' or 's'.



***
#### WidgetTooltip
Description of engine/tooltips.txt

**tooltip_offset**, _integer_, Offset in pixels from the origin point (usually mouse cursor).

**tooltip_width**, _integer_, Maximum width of tooltip in pixels.

**tooltip_margin**, _integer_, Padding between the text and the tooltip borders.



