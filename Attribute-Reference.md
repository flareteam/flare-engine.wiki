### Attribute description
Attribute descriptions are in the following format: section.attributename, _valuetype_, short attribute description

Here follows a list of defined attribute valuetypes used in the reference documentation:

_bool_, a string value of _true_ or _false_

_integer_, a signed integer value

_string_, a string value

_xyz\_id_, specifies an id reference of type xyz

_duration_, durations can be specified in seconds and milliseconds with integer suffix s, ms (eg. 20s, 20000ms)

_[val1 : val2]_, this describes a list of fixed string values for attribute

_[val1 (xyz\_id), val2 (duration), val3 (integer)]_, comma seperated values ex: 43,4s,200

_[val1 (string), ...]_, comma separated list of _n_ values

_float_, a floating point number

_alignment_, can be any of: topleft, top, topright, left, center, right, bottomleft, bottom, bottomright

_label_, specified as: "hidden" or as: x (integer), y (integer), justify (string), valign (string), style (string); justify can be [left:center:right]; valign can be [top:center:bottom]; style is any font style defined in engine/font_settings.txt

_direction_, directions can be N, NE, E, SE, S, SW, W, NW, or an integer value in the range of [0-7] inclusive


***
#### Animation
Description of animations in animations/

**image**, _string_, Filename of sprite-sheet image.

**position**, _integer_, Number of frames to the right to use as the first frame. Unpacked animations only.

**frames**, _integer_, The total number of frames

**duration**, _integer_, The duration of the entire animation in 'ms' or 's'.

**type**, _[play\_once, back\_forth, looped]_, How to loop (or not loop) this animation.

**render\_size**, _w (integer), h (integer)_, Width and height of animation.

**render\_offset**, _x (integer), y (integer)_, Render x/y offset.

**active\_frame**, _[all:frame (integer), ...]_, A list of frames marked as "active". Also, "all" can be used to mark all frames as active.

**frame**, _index (integer), direction (integer), x (integer), y (integer), w (integer), h (integer), x offset (integer), y offset (integer)_, A single frame of a compressed animation.



***
#### Avatar: Step sounds
Description of items/step\_sounds.txt

**id**, _string_, An identifier name for a set of step sounds.

**step**, _string_, Filename of a step sound effect.



***
#### Avatar: Hero layers
Description of engine/hero\_layers.txt

**layer**, _direction (integer), string, ...]_, Defines the hero avatar sprite layer



***
#### CombatText
Description of engine/combat\_text.txt

**duration**, _duration_, Duration of the combat text in 'ms' or 's'.

**speed**, _integer_, Motion speed of the combat text.

**offset**, _integer_, The vertical offset for the combat text's starting position.



***
#### CursorManager
Description of engine/mouse\_cursor.txt

**normal**, _string_, Filename of an image for the normal cursor.

**interact**, _string_, Filename of an image for the object interaction cursor.

**talk**, _string_, Filename of an image for the NPC interaction cursor.

**attack**, _string_, Filename of an image for the cursor when attacking enemies.



***
#### EffectManager
Description of "type" in powers/effects.txt

**damage**, Damage per second

**damage\_percent**, Damage per second (percentage of max HP)

**hpot**, HP restored per second

**hpot\_percent**, HP restored per second (percentage of max HP)

**mpot**, MP restored per second

**mpot\_percent**, MP restored per second (percentage of max MP)

**speed**, Changes movement speed. A magnitude of 100 is 100% speed (aka normal speed).

**immunity**, Applies all immunity effects. Magnitude is ignored.

**immunity\_damage**, Removes and prevents damage over time. Magnitude is ignored.

**immunity\_slow**, Removes and prevents slow effects. Magnitude is ignored.

**immunity\_stun**, Removes and prevents stun effects. Magnitude is ignored.

**immunity\_hp\_steal**, Prevents HP stealing. Magnitude is ignored.

**immunity\_mp\_steal**, Prevents MP stealing. Magnitude is ignored.

**immunity\_knockback**, Removes and prevents knockback effects. Magnitude is ignored.

**immunity\_damage\_reflect**, Prevents damage reflection. Magnitude is ignored.

**stun**, Can't move or attack. Being attacked breaks stun.

**revive**, Revives the player. Typically attached to a power that triggers when the player dies.

**convert**, Causes an enemy or an ally to switch allegiance

**fear**, Causes enemies to run away

**knockback**, Pushes the target away from the source caster. Speed is the given value divided by the framerate cap.

**offense**, Increase Offense stat.

**defense**, Increase Defense stat.

**physical**, Increase Physical stat.

**mental**, Increase Mental stat.

**$STATNAME**, Increases $STATNAME, where $STATNAME is any of the base stats. Examples: hp, dmg\_melee\_min, xp\_gain

**$ELEMENT\_resist**, Increase Resistance % to $ELEMENT, where $ELEMENT is any found in engine/elements.txt. Example: fire\_resist

**death\_sentence**, Causes sudden death at the end of the effect duration.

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

**event.type**, _[on\_trigger:on\_mapexit:on\_leave:on\_load:on\_clear]_, Type of map event.

**event.location**, _[x,y,w,h]_, Defines the location area for the event.

**event.hotspot**, _[ [x, y, w, h] : location ]_, Event uses location as hotspot or defined by rect.

**event.cooldown**, _duration_, Duration for event cooldown in 'ms' or 's'.

**event.reachable\_from**, _[x,y,w,h]_, If the hero is inside this rectangle, they can activate the event.

**event.tooltip**, _string_, Tooltip for event

**event.power\_path**, _[hero:[x,y]]_, Event power path

**event.power\_damage**, _min(integer), max(integer)_, Range of power damage

**event.intermap**, _[map(string),x(integer),y(integer)]_, Jump to specific map at location specified.

**event.intramap**, _[x(integer),y(integer)]_, Jump to specific position within current map.

**event.mapmod**, _[string,int,int,int],.._, Modify map tiles

**event.soundfx**, _[soundfile(string),x(integer),y(integer),loop(boolean)]_, Filename of a sound to play. Optionally, it can be played at a specific location and/or looped.

**event.loot**, _[string,drop\_chance([fixed:chance(integer)]),quantity\_min(integer),quantity\_max(integer)],..._, Add loot to the event; either a filename or an inline definition.

**event.loot\_count**, _min (integer), max (integer)_, Sets the minimum (and optionally, the maximum) amount of loot this event can drop. Overrides the global drop\_max setting.

**event.msg**, _string_, Adds a message to be displayed for the event.

**event.shakycam**, _duration_, Makes the camera shake for this duration in 'ms' or 's'.

**event.requires\_status**, _string,..._, Event requires list of statuses

**event.requires\_not\_status**, _string,..._, Event requires not list of statuses

**event.requires\_level**, _integer_, Event requires hero level

**event.requires\_not\_level**, _integer_, Event requires not hero level

**event.requires\_currency**, _integer_, Event requires atleast this much currency

**event.requires\_not\_currency**, _integer_, Event requires no more than this much currency

**event.requires\_item**, _integer,..._, Event requires specific item (not equipped)

**event.requires\_not\_item**, _integer,..._, Event requires not having a specific item (not equipped)

**event.requires\_class**, _string_, Event requires this base class

**event.requires\_not\_class**, _string_, Event requires not this base class

**event.set\_status**, _string,..._, Sets specified statuses

**event.unset\_status**, _string,..._, Unsets specified statuses

**event.remove\_currency**, _integer_, Removes specified amount of currency from hero inventory

**event.remove\_item**, _integer,..._, Removes specified item from hero inventory

**event.reward\_xp**, _integer_, Reward hero with specified amount of experience points.

**event.reward\_currency**, _integer_, Reward hero with specified amount of currency.

**event.reward\_item**, _x(integer),y(integer)_, Reward hero with y number of item x.

**event.restore**, _string_, Restore the hero's HP, MP, and/or status.

**event.power**, _power\_id_, Specify power coupled with event.

**event.spawn**, _[string,x(integer),y(integer)], ..._, Spawn an enemy from this category at location

**event.stash**, _boolean_, Opens the Stash menu.

**event.npc**, _string_, Filename of an NPC to start dialog with.

**event.music**, _string_, Change background music to specified file.

**event.cutscene**, _string_, Show specified cutscene by filename.

**event.repeat**, _boolean_, Allows the event to be triggered again.

**event.save\_game**, _boolean_, Saves the game when the event is triggered. The respawn position is set to where the player is standing.

**event.book**, _string_, Opens a book by filename.



***
#### GameStateConfigBase
Description of menus/config.txt

**listbox\_scrollbar\_offset**, _integer_, Horizontal offset from the right of listboxes (mods, languages, etc) to place the scrollbar.

**music\_volume**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Music Volume" slider relative to the frame.

**sound\_volume**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Sound Volume" slider relative to the frame.

**language**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Language" list box relative to the frame.

**combat\_text**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Show combat text" checkbox relative to the frame.

**show\_fps**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Show FPS" checkbox relative to the frame.

**colorblind**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Colorblind Mode" checkbox relative to the frame.

**hardware\_cursor**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Hardware mouse cursor" checkbox relative to the frame.

**dev\_mode**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Developer Mode" checkbox relative to the frame.

**show\_target**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Show targeting animation" checkbox relative to the frame.

**loot\_tooltips**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Always show loot labels" checkbox relative to the frame.

**statbar\_labels**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Always show stat bar labels" checkbox relative to the frame.

**auto\_equip**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Automatically equip items" checkbox relative to the frame.

**activemods**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Active Mods" list box relative to the frame.

**inactivemods**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Available Mods" list box relative to the frame.

**activemods\_shiftup**, _x (integer), y (integer)_, Position of the button to shift mods up in "Active Mods" relative to the frame.

**activemods\_shiftdown**, _x (integer), y (integer)_, Position of the button to shift mods down in "Active Mods" relative to the frame.

**activemods\_deactivate**, _x (integer), y (integer)_, Position of the "Disable" button relative to the frame.

**inactivemods\_activate**, _x (integer), y (integer)_, Position of the "Enable" button relative to the frame.



***
#### GameStateConfigDesktop
Description of menus/config.txt

**fullscreen**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Full Screen Mode" checkbox relative to the frame.

**mouse\_move**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Move hero using mouse" checkbox relative to the frame.

**hwsurface**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Hardware surfaces" checkbox relative to the frame.

**vsync**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "V-Sync" checkbox relative to the frame.

**texture\_filter**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Texture Filtering" checkbox relative to the frame.

**change\_gamma**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Allow changing gamma" checkbox relative to the frame.

**gamma**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Gamma" slider relative to the frame.

**hws\_note**, _x (integer), y (integer)_, Position of the "Disable for performance" label (next to Hardware surfaces) relative to the frame.

**dbuf\_note**, _x (integer), y (integer)_, Position of the "Disable for performance" label (next to Double buffering) relative to the frame.

**test\_note**, _x (integer), y (integer)_, Position of the "Experimental" label relative to the frame.

**enable\_joystick**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Use joystick" checkbox relative to the frame.

**joystick\_device**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Joystick" list box relative to the frame.

**mouse\_aim**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Mouse aim" checkbox relative to the frame.

**no\_mouse**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Do not use mouse" checkbox relative to the frame.

**joystick\_deadzone**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Joystick Deadzone" slider relative to the frame.

**handheld\_note**, _x (integer), y (integer)_, Position of the "For handheld devices" label relative to the frame.

**secondary\_offset**, _x (integer), y (integer)_, Offset of the second (and third) columns of keybinds.

**keybinds\_bg\_color**, _r (integer), g (integer), b (integer)_, Background color for the keybindings scrollbox.

**scrollpane**, _x (integer), y (integer), w (integer), h (integer)_, Position of the keybinding scrollbox relative to the frame.

**scrollpane\_contents**, _integer_, The vertical size of the keybinding scrollbox's contents.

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

**actionbar\_back**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "ActionBar Left" keybind relative to the keybinding scrollbox.

**actionbar\_forward**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "ActionBar Right" keybind relative to the keybinding scrollbox.

**actionbar\_use**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "ActionBar Use" keybind relative to the keybinding scrollbox.

**developer\_menu**, _label x (integer), label y (integer), x (integer), y (integer)_, Position of the "Developer Menu" keybind relative to the keybinding scrollbox.



***
#### Cutscene
Description of cutscenes in cutscenes/

**scale\_gfx**, _bool_, The graphics will be scaled to fit screen width

**caption\_margins**, _[x,y]_, Percentage-based margins for the caption text based on screen size

**menu\_backgrounds**, _bool_, This cutscene will use a random fullscreen background image, like the title screen does

**scene.caption**, _string_, A caption that will be shown.

**scene.image**, _string_, Filename of an image that will be shown.

**scene.pause**, _duration_, Pause before next component in 'ms' or 's'.

**scene.soundfx**, _string_, Filename of a sound that will be played



***
#### GameStateLoad
Description of menus/gameload.txt

**button\_new**, _x (integer), y (integer)_, Position of the "New Game" button.

**button\_load**, _x (integer), y (integer)_, Position of the "Load Game" button.

**button\_delete**, _x (integer), y (integer)_, Position of the "Delete Save" button.

**portrait**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the portrait image.

**gameslot**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the first game slot.

**preview**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the preview area in the first game slot. Only 'h' is used?

**name**, _label_, The label for the hero's name. Position is relative to game slot position.

**level**, _label_, The label for the hero's level. Position is relative to game slot position.

**class**, _label_, The label for the hero's class. Position is relative to game slot position.

**map**, _label_, The label for the hero's current location. Position is relative to game slot position.

**loading\_label**, _label_, The label for the "Entering game world..."/"Loading saved game..." text.

**sprite**, _x (integer), y (integer)_, Position for the avatar preview image in each slot

**visible\_slots**, _integer_, The maximum numbers of visible save slots.



***
#### GameStateNew: Layout
Description of menus/gamenew.txt

**button\_prev**, _x (integer), y (integer)_, Position of button to choose the previous preset hero.

**button\_next**, _x (integer), y (integer)_, Position of button to choose the next preset hero.

**button\_permadeath**, _x (integer), y (integer)_, Position of checkbox for toggling permadeath.

**name\_input**, _x (integer), y (integer)_, Position of the hero name textbox.

**portrait\_label**, _label_, Label for the "Choose a Portrait" text.

**name\_label**, _label_, Label for the "Choose a Name" text.

**permadeath\_label**, _label_, Label for the "Permadeath?" text.

**classlist\_label**, _label_, Label for the "Choose a Class" text.

**portrait**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the portrait image.

**class\_list**, _x (integer), y (integer)_, Position of the class list.

**show\_classlist**, _boolean_, Allows hiding the class list.



***
#### GameStateNew: Hero options
Description of engine/hero\_options.txt

**option**, _base (string), head (string), portrait (string), name (string)_, A default body, head, portrait, and name for a hero.



***
#### GameStatePlay: Titles
Description of engine/titles.txt

**title.title**, _string_, The displayed title.

**title.level**, _integer_, Requires level.

**title.power**, _integer_, Requires power.

**title.requires\_status**, _string_, Requires status.

**title.requires\_not\_status**, _string_, Requires not status.

**title.primary\_stat**, _[physical, mental, offense, defense, physoff, physment, physdef, mentoff, offdef, mentdef]_, Required primary stat.



***
#### GameStateTitle
Description of menus/gametitle.txt

**logo**, _filename (string), x (integer), y (integer), align (alignment)_, Filename and position of the main logo image.

**play\_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Play Game" button.

**config\_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Configuration" button.

**credits\_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Credits" button.

**exit\_pos**, _x (integer), y (integer), align (alignment)_, Position of the "Exit Game" button.



***
#### GameSwitcher: Default music
Description of engine/default\_music.txt

**music**, _string_, Filename of a music file to play during game states that don't already have music.



***
#### GameSwitcher: Background images
Description of engine/menu\_backgrounds.txt

**background**, _string_, Filename of a background image to be added to the pool of random menu backgrounds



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

**quality**, _string_, Item quality matching an id in items/qualities.txt

**item\_type**, _string_, Equipment slot [artifact, head, chest, hands, legs, feets, main, off, ring] or base item type [gem, consumable]

**equip\_flags**, _flag (string), ..._, A comma separated list of flags to set when this item is equipped. See engine/equip\_flags.txt.

**dmg\_melee**, _[min (integer), max (integer)]_, Defines the item melee damage, if only min is specified the melee damage is fixed.

**dmg\_ranged**, _[min (integer), max (integer)]_, Defines the item ranged damage, if only min is specified the ranged damage is fixed.

**dmg\_ment**, _[min (integer), max (integer)]_, Defines the item mental damage, if only min is specified the ranged damage is fixed.

**abs**, _[min (integer), max (integer)]_, Defines the item absorb value, if only min is specified the absorb value is fixed.

**requires\_level**, _integer_, The hero's level must match or exceed this value in order to equip this item.

**requires\_stat**, _[ [physical:mental:offense:defense], amount (integer) ]_, Make item require specific stat level ex. requires\_stat=physical,6 will require hero to have level 6 in physical stats

**requires\_class**, _string_, The hero's base class (engine/classes.txt) must match for this item to be equipped.

**bonus**, _[stat\_name (string), amount (integer)]_, Adds a bonus to the item power\_tag being a uniq tag of a power definition, e.: bonus=HP regen, 50

**soundfx**, _string_, Sound effect filename to play for the specific item.

**gfx**, _string_, Filename of an animation set to display when the item is equipped.

**loot\_animation**, _filename (string), min quantity (int), max quantity (int)_, Specifies the loot animation file for the item. The max quantity, or both quantity values, may be omitted.

**power**, _power\_id_, Adds a specific power to the item which makes it usable as a power and can be placed in action bar.

**replace\_power**, _old (integer), new (integer)_, Replaces the old power id with the new power id in the action bar when equipped.

**power\_desc**, _string_, A string describing the additional power.

**price**, _integer_, The amount of currency the item costs, if set to 0 the item cannot be sold.

**price\_per\_level**, _integer_, Additional price for each player level above 1

**price\_sell**, _integer_, The amount of currency the item is sold for, if set to 0 the sell prices is prices*vendor\_ratio.

**max\_quantity**, _integer_, Max item count per stack.

**pickup\_status**, _string_, Set a campaign status when item is picked up, this is used for quest items.

**stepfx**, _string_, Sound effect when walking, this applies only to armors.

**disable\_slots**, _type (string), ..._, A comma separated list of equip slot types to disable when this item is equipped.

**quest\_item**, _bool_, If true, this item is a quest item and can not be dropped, stashed, or sold.



***
#### ItemManager: Types
Definition of a item types, items/types.txt...

**type.id**, _string_, Item type identifier.

**type.name**, _string_, Item type name.



***
#### ItemManager: Qualities
Definition of a item qualities, items/types.txt...

**quality.id**, _string_, Item quality identifier.

**quality.name**, _string_, Item quality name.

**quality.color**, _r (integer), g (integer), b (integer)_, Item quality color.



***
#### ItemManager: Sets
Definition of a item sets, items/sets.txt...

**id**, _integer_, A uniq id for the item set.

**name**, _string_, Name of the item set.

**items**, _[item\_id,...]_, List of item id's that is part of the set.

**color**, _color_, A specific of color for the set.

**bonus**, _[requirements (integer), bonus stat (string), bonus (integer)]_, Bonus to append to items in the set.



***
#### Loot
Description of engine/loot.txt

**tooltip\_margin**, _integer_, Vertical offset of the loot tooltip from the loot itself.

**autopickup\_currency**, _boolean_, Enable autopickup for currency

**autopickup\_range**, _float_, Minimum distance the player must be from loot to trigger autopickup.

**vendor\_ratio**, _integer_, Prices ratio for vendors

**sfx\_loot**, _string_, Filename of a sound effect to play for dropping loot.

**drop\_max**, _integer_, The maximum number of random item stacks that can drop at once

**drop\_radius**, _integer_, The distance (in tiles) away from the origin that loot can drop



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

**enemygroup.direction**, _direction_, Direction that enemies will initially face.

**enemygroup.waypoints**, _[x(integer), y(integer)]_, Enemy waypoints; single enemy only; negates wander\_radius

**enemygroup.wander\_radius**, _integer_, The radius (in tiles) that an enemy will wander around randomly; negates waypoints

**enemygroup.requires\_status**, _string_, Status required for loading enemies

**enemygroup.requires\_not\_status**, _string_, Status required to be missing for loading enemies

**npc.type**, _string_, Filename of an NPC definition.

**npc.requires\_status**, _string_, Status required for NPC load. There can be multiple states, separated by comma

**npc.requires\_not\_status**, _string_, Status required to be missing for NPC load. There can be multiple states, separated by comma

**npc.location**, _[x(integer), y(integer)]_, Location of NPC



***
#### MenuActionBar
Description of menus/actionbar.txt

**slot**, _index(integer), x (integer), y (integer)_, Index (max 10) and position for power slot.

**slot\_M1**, _x (integer), y (integer)_, Position for the primary action slot.

**slot\_M2**, _x (integer), y (integer)_, Position for the secondary action slot.

**char\_menu**, _x (integer), y (integer)_, Position for the Character menu button.

**inv\_menu**, _x (integer), y (integer)_, Position for the Inventory menu button.

**powers\_menu**, _x (integer), y (integer)_, Position for the Powers menu button.

**log\_menu**, _x (integer), y (integer)_, Position for the Log menu button.



***
#### MenuActiveEffects
Description of menus/activeeffects.txt

**orientation**, _boolean_, True is vertical orientation; False is horizontal orientation.



***
#### MenuBook
Description of books in books/

**close**, _x (integer), y (integer)_, Position of the close button.

**background**, _string_, Filename for the background image.

**image.image\_pos**, _x (integer), y (integer)_, Position of the image.

**image.image**, _string_, Filename of the image.

**text.text\_pos**, _x (integer), y (integer), w (integer), [left:center:right]_, Position of the text.

**text.text\_font**, _r (integer), g (integer), b (integer), style (string)_, Font color and style.

**text.text**, _string_, The text to be displayed.



***
#### MenuCharacter
Description of menus/character.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**label\_title**, _label_, Position of the "Character" text.

**upgrade\_physical**, _x (integer), y (integer)_, Position of the button used to add a stat point to Physical.

**upgrade\_mental**, _x (integer), y (integer)_, Position of the button used to add a stat point to Mental.

**upgrade\_offense**, _x (integer), y (integer)_, Position of the button used to add a stat point to Offense.

**upgrade\_defense**, _x (integer), y (integer)_, Position of the button used to add a stat point to Defense.

**statlist**, _x (integer), y (integer)_, Position of the scrollbox containing non-primary stats.

**statlist\_rows**, _integer_, The height of the statlist in rows.

**statlist\_scrollbar\_offset**, _integer_, Right margin in pixels for the statlist's scrollbar.

**label\_name**, _label_, Position of the "Name" text.

**label\_level**, _label_, Position of the "Level" text.

**label\_physical**, _label_, Position of the "Physical" text.

**label\_mental**, _label_, Position of the "Mental" text.

**label\_offense**, _label_, Position of the "Offense" text.

**label\_defense**, _label_, Position of the "Defense" text.

**name**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's name and dimensions of the tooltip hotspot.

**level**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's level and dimensions of the tooltip hotspot.

**physical**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's physical stat and dimensions of the tooltip hotspot.

**mental**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's mental stat and dimensions of the tooltip hotspot.

**offense**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's offense stat and dimensions of the tooltip hotspot.

**defense**, _x (integer), y (integer), w (integer), h (integer)_, Position of the player's defense stat and dimensions of the tooltip hotspot.

**unspent**, _label_, Position of the label showing the number of unspent stat points.

**show\_upgrade\_physical**, _boolean_, Hide the Physical upgrade button if set to false.

**show\_upgrade\_mental**, _boolean_, Hide the Mental upgrade button if set to false.

**show\_upgrade\_offense**, _boolean_, Hide the Offense upgrade button if set to false.

**show\_upgrade\_defense**, _boolean_, Hide the Defense upgrade button if set to false.

**show\_resists**, _boolean_, Hide the elemental "Resistance" stats in the statlist if set to false.

**show\_$STAT**, _boolean_, Hide the matching stat in the statlist if set to false.



***
#### Menu
Description of menus in menus/

**pos**, _x (integer), y (integer), w (integer), h (integer)_, Menu position and dimensions

**align**, _alignment_, Position relative to screen edges

**soundfx\_open**, _string_, Filename of a sound to play when opening this menu.

**soundfx\_close**, _string_, Filename of a sound to play when closing this menu.



***
#### MenuDevConsole
Description of menus/devconsole.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**label\_title**, _label_, Position of the "Developer Console" label.

**confirm**, _x (integer), y (integer)_, Position of the "Execute" button.

**input**, _x (integer), y (integer)_, Position of the command entry widget.

**history**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the command history.



***
#### MenuDevHUD
Description of menus/devhud.txt



***
#### MenuEnemy
Description of menus/enemy.txt

**bar\_pos**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the health bar.

**text\_pos**, _label_, Position of the "$ENEMY level $LEVEL" text. Optional.



***
#### MenuInventory
Description of menus/inventory.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**equipment\_slot**, _x (integer), y (integer), size (integer), slot\_type (string)_, Position and item type of an equipment slot.

**slot\_name**, _string_, The displayed name of the last defined equipment slot.

**carried\_area**, _x (integer), y (integer)_, Position of the first normal inventory slot.

**carried\_cols**, _integer_, The number of columns for the normal inventory.

**carried\_rows**, _integer_, The number of rows for the normal inventory.

**label\_title**, _label_, Position of the "Inventory" label.

**currency**, _label_, Position of the label that displays the total currency being carried.

**help**, _x (integer), y (integer), w (integer), h (integer)_, A mouse-over area that displays some help text for inventory shortcuts.



***
#### MenuLog
Description of menus/log.txt

**label\_title**, _label_, Position of the "Log" text.

**close**, _x (integer), y (integer)_, Position of the close button.

**tab\_area**, _x (integer), y (integer), w (integer), h (integer)_, The position of the row of tabs, followed by the dimensions of the log text area.



***
#### MenuMiniMap
Description of menus/minimap.txt

**map\_pos**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the map.

**text\_pos**, _label_, Position of the text label with the map name.



***
#### MenuNPCActions
Description of menus/npc.txt

**background\_color**, _r (integer), g (integer), b (integer), a (integer)_, Color and alpha of the menu's background.

**topic\_normal\_color**, _r (integer), g (integer), b (integer)_, The normal color of a generic topic text.

**topic\_hilight\_color**, _r (integer), g (integer), b (integer)_, The color of generic topic text when it's hovered over or selected.

**vendor\_normal\_color**, _r (integer), g (integer), b (integer)_, The normal color of the vendor option text.

**vendor\_hilight\_color**, _r (integer), g (integer), b (integer)_, The color of vendor option text when it's hovered over or selected.

**cancel\_normal\_color**, _r (integer), g (integer), b (integer)_, The normal color of the option to close the menu.

**cancel\_hilight\_color**, _r (integer), g (integer), b (integer)_, The color of the option to close the menu when it's hovered over or selected.



***
#### MenuNumPicker
Description of menus/num\_picker.txt

**label\_title**, _label_, Position of the "Enter amount:" text.

**confirm**, _x (integer), y (integer)_, Position of the "OK" button.

**increase**, _x (integer), y (integer)_, Position of the button used to increase the value.

**decrease**, _x (integer), y (integer)_, Position of the button used to decrease the value.

**input**, _x (integer), y (integer)_, Position of the text input box.



***
#### MenuPowers: Menu layout
Description of menus/powers.txt

**label\_title**, _label_, Position of the "Powers" text.

**unspent\_points**, _label_, Position of the text that displays the amount of unused power points.

**close**, _x (integer), y (integer)_, Position of the close button.

**tab\_area**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the tree pages.



***
#### MenuPowers: Power tree layout
Description of powers/trees/

**background**, _string_, Filename of the default background image

**tab.title**, _string_, The name of this power tree tab

**tab.background**, _string_, Filename of the background image for this tab's power tree

**power.id**, _integer_, A power id from powers/powers.txt for this slot.

**power.tab**, _integer_, Tab index to place this power on, starting from 0.

**power.position**, _x (integer), y (integer)_, Position of this power icon; relative to MenuPowers "pos".

**power.requires\_physoff**, _integer_, Power requires Physical and Offense stat of this value.

**power.requires\_physdef**, _integer_, Power requires Physical and Defense stat of this value.

**power.requires\_mentoff**, _integer_, Power requires Mental and Offense stat of this value.

**power.requires\_mentdef**, _integer_, Power requires Mental and Defense stat of this value.

**power.requires\_defense**, _integer_, Power requires Defense stat of this value.

**power.requires\_offense**, _integer_, Power requires Offense stat of this value.

**power.requires\_physical**, _integer_, Power requires Physical stat of this value.

**power.requires\_mental**, _integer_, Power requires Mental stat of this value.

**power.requires\_point**, _boolean_, Power requires a power point to unlock.

**power.requires\_level**, _integer_, Power requires at least this level for the hero.

**power.requires\_power**, _integer_, Power requires another power id.

**power.visible\_requires\_status**, _string_, Hide the power if we don't have this campaign status.

**power.visible\_requires\_not\_status**, _string_, Hide the power if we have this campaign status.

**power.upgrades**, _id (integer), ..._, A list of upgrade power ids that this power slot can upgrade to. Each of these powers should have a matching upgrade section.

**upgrade.id**, _integer_, A power id from powers/powers.txt for this upgrade.

**upgrade.requires\_physoff**, _integer_, Upgrade requires Physical and Offense stat of this value.

**upgrade.requires\_physdef**, _integer_, Upgrade requires Physical and Defense stat of this value.

**upgrade.requires\_mentoff**, _integer_, Upgrade requires Mental and Offense stat of this value.

**upgrade.requires\_mentdef**, _integer_, Upgrade requires Mental and Defense stat of this value.

**upgrade.requires\_defense**, _integer_, Upgrade requires Defense stat of this value.

**upgrade.requires\_offense**, _integer_, Upgrade requires Offense stat of this value.

**upgrade.requires\_physical**, _integer_, Upgrade requires Physical stat of this value.

**upgrade.requires\_mental**, _integer_, Upgrade requires Mental stat of this value.

**upgrade.requires\_point**, _boolean_, Upgrade requires a power point to unlock.

**upgrade.requires\_level**, _integer_, Upgrade requires at least this level for the hero.

**upgrade.requires\_power**, _integer_, Upgrade requires another power id.

**upgrade.visible\_requires\_status**, _string_, Hide the upgrade if we don't have this campaign status.

**upgrade.visible\_requires\_not\_status**, _string_, Hide the upgrade if we have this campaign status.



***
#### MenuStash
Description of menus/stash.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**slots\_area**, _x (integer), y (integer)_, Position of the top-left slot.

**stash\_cols**, _integer_, The number of columns for the grid of slots.

**stash\_rows**, _integer_, The number of rows for the grid of slots.

**label\_title**, _label_, Position of the "Stash" label.

**currency**, _label_, Position of the label displaying the amount of currency stored in the stash.



***
#### MenuStatBar
Description of menus/hp.txt, menus/mp.txt, menus/xp.txt

**bar\_pos**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the bar graphics.

**text\_pos**, _label_, Position of the "$CURRENT/$TOTAL" text.

**orientation**, _boolean_, True is vertical orientation; false is horizontal.

**bar\_gfx**, _string_, Filename of the image to use for the "fill" of the bar.

**bar\_gfx\_background**, _string_, Filename of the image to use for the base of the bar.



***
#### MenuTalker
Description of menus/talker.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**advance**, _x (integer), y (integer)_, Position of the button to advance dialog.

**dialogbox**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the text box graphics.

**dialogtext**, _x (integer), y (integer), w (integer), h (integer)_, Rectangle where the dialog text is placed.

**text\_offset**, _x (integer), y (integer)_, Margins for the left/right and top/bottom of the dialog text.

**portrait\_he**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the NPC portrait graphics.

**portrait\_you**, _x (integer), y (integer), w (integer), h (integer)_, Position and dimensions of the player's portrait graphics.

**font\_who**, _string_, Font style to use for the name of the currently talking person.

**font\_dialog**, _string_, Font style to use for the dialog text.



***
#### MenuVendor
Description of menus/vendor.txt

**close**, _x (integer), y (integer)_, Position of the close button.

**slots\_area**, _x (integer), y (integer)_, Position of the top-left slot.

**vendor\_cols**, _integer_, The number of columns in the grid of slots.

**vendor\_rows**, _integer_, The number of rows in the grid of slots.

**label\_title**, _label_, The position of the text that displays the NPC's name.



***
#### NPC
Description of NPCs in npcs/

**dialog.him, dialog.her**, _string_, A line of dialog from the NPC.

**dialog.you**, _string_, A line of dialog from the player.

**dialog.voice**, _string_, Filename of a voice sound file to play.

**dialog.topic**, _string_, The name of this dialog topic. Displayed when picking a dialog tree.

**dialog.group**, _string_, Dialog group.

**dialog.allow\_movement**, _boolean_, Restrict the player's mvoement during dialog.

**name**, _string_, NPC's name.

**gfx**, _string_, Filename of an animation definition.

**talker**, _boolean_, Allows this NPC to be talked to.

**portrait**, _string_, Filename of a portrait image.

**vendor**, _string_, Allows this NPC to buy/sell items.

**constant\_stock**, _item (integer), ..._, A list of items this vendor has for sale.

**status\_stock**, _status (string), item (integer), ..._, A list of items this vendor will have for sale if the required status is met.

**random\_stock**, _[string,drop\_chance([fixed:chance(integer)]),quantity\_min(integer),quantity\_max(integer)],..._, Use a loot table to add random items to the stock; either a filename or an inline definition.

**random\_stock\_count**, _min (integer), max (integer)_, Sets the minimum (and optionally, the maximum) amount of random items this npc can have.

**vox\_intro**, _string_, Filename of a sound file to play when initially interacting with the NPC.



***
#### Effects
Description of powers/effects.txt

**effect.id**, _string_, Unique identifier for the effect definition.

**effect.type**, _string_, Defines the type of effect

**effect.icon**, _integer_, The icon to visually represent the effect in the status area

**effect.animation**, _string_, The filename of effect animation.

**effect.can\_stack**, _bool_, Allows multiple instances of this effect

**effect.render\_above**, _bool_, Effect is rendered above



***
#### Powers
Description of powers/powers.txt

**id**, _integer_, Uniq identifier for the power definition.

**type**, _[fixed:missile:repeater:spawn:transform:block]_, Defines the type of power definiton

**name**, _string_, The name of the power

**description**, _string_, Description of the power

**icon**, _string_, The icon to visually represent the power eg. in skill tree or action bar.

**new\_state**, _string_, When power is used, hero or enemy will change to this state. Must be one of the states [instant, user defined]

**state\_duration**, _duration_, Sets the length of time the caster is in their state animation. A time longer than the animation length will cause the animation to pause on the last frame. Times shorter than the state animation length will have no effect.

**face**, _bool_, Power will make hero or enemy to face the target location.

**source\_type**, _[hero:neutral:enemy]_, Determines which entities the power can effect.

**beacon**, _bool_, True if enemy is calling its allies.

**count**, _integer_, The count of hazards/effect or spawns to be created by this power.

**passive**, _bool_, If power is unlocked when the hero or enemy spawns it will be automatically activated.

**passive\_trigger**, _[on\_block:on\_hit:on\_halfdeath:on\_joincombat:on\_death]_, This will only activate a passive power under a certain condition.

**meta\_power**, _boolean_, If true, this power can not be used on it's own. Instead, it should be replaced via an item with a replace\_power entry.

**requires\_flags**, _flag (string), ..._, A comma separated list of equip flags that are required to use this power. See engine/equip\_flags.txt

**requires\_mp**, _integer_, Restrict power usage to a specified MP level.

**requires\_hp**, _integer_, Restrict power usage to a specified HP level.

**sacrifice**, _bool_, If the power has requires\_hp, allow it to kill the caster.

**requires\_los**, _bool_, Requires a line-of-sight to target.

**requires\_empty\_target**, _bool_, The power can only be cast when target tile is empty.

**requires\_item**, _item\_id, quantity (integer)_, Requires a specific item of a specific quantity in inventory.

**requires\_equipped\_item**, _item\_id, quantity (integer) _, Requires a specific item of a specific quantity to be equipped on hero.

**requires\_targeting**, _bool_, Power is only used when targeting using click-to-target.

**requires\_spawns**, _integer_, The caster must have at least this many summoned creatures to use this power.

**cooldown**, _duration_, Specify the duration for cooldown of the power in 'ms' or 's'.

**animation**, _string_, The filename of the power animation.

**soundfx**, _string_, Filename of a sound effect to play when the power is used.

**soundfx\_hit**, _string_, Filename of a sound effect to play when the power's hazard hits a valid target.

**directional**, _bool_, The animation sprite sheet contains 8 directions, one per row.

**visual\_random**, _integer_, The animation sprite sheet contains rows of random options

**visual\_option**, _integer_, The animation sprite sheet containers rows of similar effects, use a specific option.

**aim\_assist**, _bool_, Power is aim assisted.

**speed**, _integer_, The speed of missile hazard, the unit is defined as map units per frame.

**lifespan**, _duration_, How long the hazard/animation lasts in 'ms' or 's'.

**floor**, _bool_, The hazard is drawn between the background and the object layer.

**complete\_animation**, _bool_, For hazards; Play the entire animation, even if the hazard has hit a target.

**charge\_speed**, _float_, Moves the caster at this speed in the direction they are facing until the state animation is finished.

**use\_hazard**, _bool_, Power uses hazard.

**no\_attack**, _bool_, Hazard won't affect other entities.

**radius**, _integer_, Radius in pixels

**base\_damage**, _[melee:ranged:ment]_, 

**starting\_pos**, _[source, target, melee]_, Start position for hazard

**relative\_pos**, _bool_, Hazard will move relative to the caster's position.

**multitarget**, _bool_, Allows a hazard power to hit more than one entity.

**multihit**, _bool_, Allows a hazard power to hit the same entity more than once.

**expire\_with\_caster**, _bool_, If true, hazard will disappear when the caster dies.

**trait\_armor\_penetration**, _bool_, Ignores the target's Absorbtion stat

**trait\_avoidance\_ignore**, _bool_, Ignores the target's Avoidance stat

**trait\_crits\_impaired**, _integer_, Increases critical hit percentage for slowed/immobile targets

**trait\_elemental**, _string_, Damage done is elemental. See engine/elements.txt

**target\_range**, _float_, The distance from the caster that the power can be activated

**hp\_steal**, _integer_, Percentage of damage to steal into HP

**mp\_steal**, _integer_, Percentage of damage to steal into MP

**missile\_angle**, _integer_, Angle of missile

**angle\_variance**, _integer_, Percentage of variance added to missile angle

**speed\_variance**, _integer_, Percentage of variance added to missile speed

**delay**, _duration_, Delay between repeats in 'ms' or 's'.

**transform\_duration**, _duration_, Duration for transform in 'ms' or 's'.

**manual\_untransform**, _bool_, Force manual untranform

**keep\_equipment**, _bool_, Keep equipment while transformed

**untransform\_on\_hit**, _bool_, Force untransform when the player is hit

**buff**, _bool_, Power is cast upon the caster.

**buff\_teleport**, _bool_, Power is a teleportation power.

**buff\_party**, _bool_, Power is cast upon party members

**buff\_party\_power\_id**, _integer_, Buffs a power id for all party members

**post\_effect**, _[effect\_id, magnitude (integer), duration (duration)]_, Post effect. Duration is in 'ms' or 's'.

**post\_power**, _power\_id_, Trigger a power if the hazard did damage.

**wall\_power**, _power\_id_, Trigger a power if the hazard hit a wall.

**spawn\_type**, _string_, Type of spawn.

**target\_neighbor**, _integer_, Target is changed to an adjacent tile within a radius.

**spawn\_limit**, _[fixed:stat:unlimited],stat[physical:mental:offense:defens]_, 

**spawn\_level**, _[default:fixed:stat:level],stat[physical:mental:offense:defens]_, 

**target\_party**, _bool_, Hazard will only affect party members.

**target\_categories**, _string,..._, Hazard will only affect enemies in these categories.

**modifier\_accuracy**, _[multiply:add:absolute], integer_, Changes this power's accuracy.

**modifier\_damage**, _[multiply:add:absolute], min (integer), max (integer)_, Changes this power's damage. The "max" value is ignored, except in the case of "absolute" modifiers.

**modifier\_critical**, _[multiply:add:absolute], integer_, Changes the chance that this power will land a critical hit.

**loot**, _[string,drop\_chance([fixed:chance(integer)]),quantity\_min(integer),quantity\_max(integer)],..._, Give the player this loot when the power is used

**target\_movement\_normal**, _bool_, Power can affect entities with normal movement (aka walking on ground)

**target\_movement\_flying**, _bool_, Power can affect flying entities

**target\_movement\_intangible**, _bool_, Power can affect intangible entities

**walls\_block\_aoe**, _bool_, When true, prevents hazard aoe from hitting targets that are behind walls/pits.



***
#### QuestLog
Description of quest files in quests/

**name**, _string_, A displayed name for this quest.

**quest.requires\_status**, _string_, Quest requires this campaign status

**quest.requires\_not\_status**, _string_, Quest requires not having this campaign status.

**quest.requires\_level**, _integer_, Quest requires hero level

**quest.requires\_not\_level**, _integer_, Quest requires not hero level

**quest.requires\_currency**, _integer_, Quest requires atleast this much currency

**quest.requires\_not\_currency**, _integer_, Quest requires no more than this much currency

**quest.requires\_item**, _integer,..._, Quest requires specific item (not equipped)

**quest.requires\_not\_item**, _integer,..._, Quest requires not having a specific item (not equipped)

**quest.requires\_class**, _string_, Quest requires this base class

**quest.requires\_not\_class**, _string_, Quest requires not this base class

**quest.quest\_text**, _string_, Text that gets displayed in the Quest log when this quest is active.



***
#### SDLFontEngine: Font settings
Description of engine/font\_settings.txt

**$STYLE.default, $STYLE.$LANGUAGE**, _filename (string), point size (integer), blending (boolean)_, Filename, point size, and blend mode of the font to use for this language. $STYLE can be something like "font\_normal" or "font\_bold". $LANGUAGE can be a 2-letter region code.

**menu\_normal, menu\_bonus, menu\_penalty, widget\_normal, widget\_disabled**, _r (integer), g (integer), b (integer)_, Colors for menus and widgets

**combat\_givedmg, combat\_takedmg, combat\_crit, combat\_buff, combat\_miss**, _r (integer), g (integer), b (integer)_, Colors for combat text

**requirements\_not\_met, item\_bonus, item\_penalty, item\_flavor**, _r (integer), g (integer), b (integer)_, Colors for tooltips

**item\_$QUALITY**, _r (integer), g (integer), b (integer)_, Colors for item quality. $QUALITY should match qualities used in items/items.txt



***
#### Settings: Tileset config
Description of engine/tileset\_config.txt

**tile\_size**, _w (integet), h (integer)_, The width and height of a tile.

**orientation**, _[isometric, orthogonal]_, The perspective of tiles; isometric or orthogonal.



***
#### Settings: Misc
Description of engine/misc.txt

**save\_hpmp**, _boolean_, When saving the game, keep the hero's current HP and MP.

**corpse\_timeout**, _duration_, Duration that a corpse can exist on the map in 'ms' or 's'.

**sell\_without\_vendor**, _boolean_, Allows selling items when not at a vendor via CTRL-Click.

**aim\_assist**, _integer_, The pixel offset for powers that use aim\_assist.

**window\_title**, _string_, Sets the text in the window's titlebar.

**save\_prefix**, _string_, A string that's prepended to save filenames to prevent conflicts between mods.

**sound\_falloff**, _integer_, The maximum radius in tiles that any single sound is audible.

**party\_exp\_percentage**, _integer_, The percentage of XP given to allies.

**enable\_ally\_collision**, _boolean_, Allows allies to block the player's path.

**enable\_ally\_collision\_ai**, _boolean_, Allows allies to block the path of other AI creatures.

**currency\_id**, _integer_, An item id that will be used as currency.

**interact\_range**, _float_, Distance where the player can interact with objects and NPCs.

**menus\_pause**, _boolean_, Opening any menu will pause the game.

**save\_onload**, _boolean_, Save the game upon changing maps.

**save\_onexit**, _boolean_, Save the game upon quitting to the title screen or desktop.



***
#### Settings: Resolution
Description of engine/resolutions.txt

**menu\_frame\_width**, _integer_, Width of frame for New Game, Configuration, etc. menus.

**menu\_frame\_height**, _integer_, Height of frame for New Game, Configuration, etc. menus.

**icon\_size**, _integer_, Size of icons.

**required\_width**, _integer_, Minimum window/screen resolution width.

**required\_height**, _integer_, Minimum window/screen resolution height.

**virtual\_height**, _integer_, The height (in pixels) of the game's actual rendering area. The width will be resized to match the window's aspect ration, and everything will be scaled up to fill the window.

**ignore\_texture\_filter**, _boolean_, If true, this ignores the "Texture Filtering" video setting and uses only nearest-neighbor scaling. This is good for games that use pixel art assets.



***
#### Settings: Gameplay
Description of engine/gameplay.txt

**enable\_playgame**, _boolean_, Enables the "Play Game" button on the main menu.



***
#### Settings: Combat
Description of engine/combat.txt

**max\_absorb\_percent**, _integer_, Maximum percentage of damage that can be absorbed.

**max\_resist\_percent**, _integer_, Maximum percentage of elemental damage that can be resisted.

**max\_block\_percent**, _integer_, Maximum percentage of damage that can be blocked.

**max\_avoidance\_percent**, _integer_, Maximum percentage chance that hazards can be avoided.

**min\_absorb\_percent**, _integer_, Minimum percentage of damage that can be absorbed.

**min\_resist\_percent**, _integer_, Minimum percentage of elemental damage that can be resisted.

**min\_block\_percent**, _integer_, Minimum percentage of damage that can be blocked.

**min\_avoidance\_percent**, _integer_, Minimum percentage chance that hazards can be avoided.



***
#### Settings: Elements
Description of engine/elements.txt

**element.id**, _string_, An identifier for this element.

**element.name**, _string_, The displayed name of this element.



***
#### Settings: Equip flags
Description of engine/equip\_flags.txt

**flag.id**, _string_, An identifier for this equip flag.

**flag.name**, _string_, The displayed name of this equip flag.



***
#### Settings: Classes
Description of engine/classes.txt

**name**, _string_, The displayed name of this class.

**description**, _string_, A description of this class.

**currency**, _integer_, The amount of currency this class will start with.

**equipment**, _item (integer), ..._, A list of items that are equipped when starting with this class.

**carried**, _item (integer), ..._, A list of items that are placed in the normal inventorty when starting with this class.

**physical**, _integer_, Class starts with this physical stat.

**mental**, _integer_, Class starts with this mental stat.

**offense**, _integer_, Class starts with this offense stat.

**defense**, _integer_, Class starts with this defense stat.

**actionbar**, _power (integer), ..._, A list of powers to place in the action bar for the class.

**powers**, _power (integer), ..._, A list of powers that are unlocked when starting this class.

**campaign**, _status (string), ..._, A list of campaign statuses that are set when starting this class.

**power\_tree**, _string_, Power tree that will be loaded by MenuPowers



***
#### Settings: Death penalty
Description of engine/death\_penalty.txt

**enable**, _boolean_, Enable the death penalty.

**permadeath**, _boolean_, Force permadeath for all new saves.

**currency**, _integer_, Remove this percentage of currency.

**xp\_total**, _integer_, Remove this percentage of total XP.

**xp\_current\_level**, _integer_, Remove this percentage of the XP gained since the last level.

**random\_item**, _integer_, Removes a random item from the player's inventory.



***
#### Settings: Tooltips
Description of engine/tooltips.txt

**tooltip\_offset**, _integer_, Offset in pixels from the origin point (usually mouse cursor).

**tooltip\_width**, _integer_, Maximum width of tooltip in pixels.

**tooltip\_margin**, _integer_, Padding between the text and the tooltip borders.

**npc\_tooltip\_margin**, _integer_, Vertical offset for NPC labels.



***
#### Settings: Loot
Description of engine/loot.txt

**currency\_name**, _string_, Define the name of currency in game



***
#### StatBlock: Core stats
Description of engine/stats.txt and enemies in enemies/

**speed**, _float_, Movement speed

**cooldown**, _integer_, Cooldown between attacks in 'ms' or 's'.

**cooldown\_hit**, _duration_, Duration of cooldown after being hit in 'ms' or 's'.

**$STATNAME**, _integer_, The starting value for this stat.

**$STATNAME\_per\_level**, _integer_, The value for this stat added per level.

**$STATNAME\_per\_physical**, _integer_, The value for this stat added per Physical.

**$STATNAME\_per\_mental**, _integer_, The value for this stat added per Mental.

**$STATNAME\_per\_offense**, _integer_, The value for this stat added per Offense.

**$STATNAME\_per\_defense**, _integer_, The value for this stat added per Defense.

**vulnerable\_$ELEMENT**, _integer_, Percentage weakness to this element.



***
#### StatBlock: Sound effects
Description of heroes in engine/avatar/ and enemies in enemies/

**sfx\_phys**, _string_, Filename of sound effect for physical attack.

**sfx\_ment**, _string_, Filename of sound effect for mental attack.

**sfx\_hit**, _string_, Filename of sound effect for being hit.

**sfx\_die**, _string_, Filename of sound effect for dying.

**sfx\_critdie**, _string_, Filename of sound effect for dying to a critical hit.

**sfx\_block**, _string_, Filename of sound effect for blocking an incoming hit.

**sfx\_levelup**, _string_, Filename of sound effect for leveling up.



***
#### StatBlock: Enemies
Description of enemies in enemies/

**name**, _string_, Name

**humanoid**, _boolean_, This creature gives human traits when transformed into, such as the ability to talk with NPCs.

**level**, _integer_, Level

**xp**, _integer_, XP awarded upon death.

**loot**, _[currency:item (integer)], chance (integer), min (integer), max (integer)_, Possible loot that can be dropped on death.

**loot\_count**, _min (integer), max (integer)_, Sets the minimum (and optionally, the maximum) amount of loot this creature can drop. Overrides the global drop\_max setting.

**defeat\_status**, _string_, Campaign status to set upon death.

**convert\_status**, _string_, Campaign status to set upon being converted to a player ally.

**first\_defeat\_loot**, _integer_, Drops this item upon first death.

**quest\_loot**, _[requires status (string), requires not status (string), item (integer)_, Drops this item when campaign status is met.

**flying**, _boolean_, Creature can move over gaps/water.

**intangible**, _boolean_, Creature can move through walls.

**facing**, _boolean_, Creature can turn to face their target.

**waypoint\_pause**, _duration_, Duration to wait at each waypoint in 'ms' or 's'.

**turn\_delay**, _duration_, Duration it takes for this creature to turn and face their target in 'ms' or 's'.

**chance\_pursue**, _integer_, Percentage change that the creature will chase their target.

**chance\_flee**, _integer_, Percentage chance that the creature will run away from their target.

**power**, _type (string), power id (integer), chance (integer)_, A power that has a chance of being triggered in a certain state. States may be any of: melee, ranged, beacon, on\_hit, on\_death, on\_half\_dead, on\_join\_combat, on\_debuff

**passive\_powers**, _power (integer), ..._, A list of passive powers this creature has.

**melee\_range**, _float_, Minimum distance from target required to use melee powers.

**threat\_range**, _float_, Radius of the area this creature will be able to start chasing the hero.

**combat\_style**, _[default:aggressive:passive]_, How the creature will enter combat. Default is within range of the hero; Aggressive is always in combat; Passive must be attacked to enter combat.

**animations**, _string_, Filename of an animation definition.

**suppress\_hp**, _boolean_, Hides the enemy HP bar for this creature.

**categories**, _category (string), ..._, Categories that this enemy belongs to.



***
#### StatBlock: Hero stats
Description of engine/stats.txt

**max\_points\_per\_stat**, _integer_, Maximum points for each primary stat.

**sfx\_step**, _string_, An id for a set of step sound effects. See items/step\_sounds.txt.

**stat\_points\_per\_level**, _integer_, The amount of stat points awarded each level.

**power\_points\_per\_level**, _integer_, The amount of power points awarded each level.



***
#### StatBlock: XP table
Description of engine/xp\_table.txt

**$LEVEL**, _integer_, The amount of XP required for this level.



***
#### Stats
Description of the base stats, aka $STATNAME

**hp**, Hit points

**hp\_regen**, HP restored per minute

**mp**, Magic points

**mp\_regen**, MP restored per minute

**accuracy**, Accuracy %. Higher values mean less likely to miss.

**avoidance**, Avoidance %. Higher values means more likely to not get hit.

**dmg\_melee\_min**, Minimum melee damage

**dmg\_melee\_max**, Maximum melee damage

**dmg\_ranged\_min**, Minimum ranged damage

**dmg\_ranged\_max**, Maximum ranged damage

**dmg\_ment\_min**, Minimum mental damage

**dmg\_ment\_max**, Maximum mental damage

**absorb\_min**, Minimum damage absorption

**absorb\_max**, Maximum damage absorption

**crit**, Critical hit chance %

**xp\_gain**, Percentage boost to the amount of experience points gained per kill.

**currency\_find**, Percentage boost to the amount of gold dropped per loot event.

**item\_find**, Increases the chance of finding items in loot.

**stealth**, Decrease the distance required to alert enemies by %

**poise**, Reduced % chance of entering "hit" animation when damaged

**reflect\_chance**, Percentage chance to reflect missiles

**return\_damage**, Deals a percentage of the damage taken back to the attacker

**hp\_percent**, Base HP altered by percentage

**mp\_percent**, Base MP altered by percentage



***
#### TileSet
Description of tilesets in tilesets/

**img**, _string_, Filename of a tile sheet image.

**tile**, _index (integer), x (integer), y (integer), w (integer), h (integer), x offset (integer), y offset (integer)_, A single tile definition.

**transparency**, _r (integer), g (integer), b (integer)_, An RGB color to key out and treat as transparent.

**animation**, _tile index (integer), x (integer), y (integer), duration (duration), ..._, An animation for a tile. Durations are in 'ms' or 's'.



