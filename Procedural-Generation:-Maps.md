Flare v1.15 introduces procedural generation of maps. The process contains a few major components:

1. The "parent" map, which is a regular map that contains an event to define the region where map chunks will be placed.
2. The "chunk" maps, which are smaller maps of a uniform size. These are placed inside of a region of the parent map.
3. The procedural generation rule definition. This defines which chunk maps will be used, and also allows controlling some of the parameters used during map generation.

## The Parent Map

The parent map serves as a base for our generated map. In order to place our chunk maps, we need to define the region that they will reside within. This is done by creating an event with the `procgen_filename` property. The value of this property should be the filename of your procedural generation rule file. **It is mandatory that the dimensions of this region are evenly divisible by the dimensions of the chunk maps.**

If you want to make it possible to regenerate the map after it has already been generated, you can define `procgen_reset_status` in the map properties. If this status is set when loading the map, the map will be regenerated. Otherwise, the previously generated version will be loaded.

## The Chunk Maps

Chunk maps are smaller maps that will make up the majority of your procedural map. There are some rules that apply to all chunk types:

1. They should have the same layers in the same order as the parent map.
2. All chunk maps should be uniform in size.

There are several chunk types. The type can be defined with `procgen_type` in the map properties. Here are the available types:

- `start` **(required)** - The chunk where the player enters the map.
- `end` **(required)** - The chunk where the player can go to the next map.
- `links` **(required)** - This chunk defines 4 regions that are used to make the north/south/west/east connections between chunks. Use events with `procgen_link` to define the regions (possible values are `north`, `south`, `west`, and `east`).
- `normal` - A generic chunk with no special properties. These will make up the bulk of your map.
- `door_north_south` - A chunk used to gate the player's passage. Can only connect north to south.
- `door_west_east` - A chunk used to gate the player's passage. Can only connect west to east.
- `key` - A chunk that contains a key. Key chunks will be placed so that there is one before each door chunk.

## Rule Definitions

Rule files are divided into two sections: settings and chunks. Settings control the parameters of the map generator, and full details can be found in the [Attribute Reference](https://github.com/flareteam/flare-engine/wiki/Attribute-Reference#map-procedural-generation-rules). The chunks section simply contains the filenames of the chunks that can be used when generating the map. If there are multiple chunks of the same type, one is selected at random each time a chunk of that type is placed on the generated map.

As an example, let's look at the configuration for the first floor of the Empyrean Campaign's Iron Labyrinth. This is split into 2 files, since one contains data that is common to all three floors.

```
# maps/procgen_rules/iron_labyrinth.txt

[settings]
doors_max=2
door_spacing_min=2
main_path_length_min=10
main_path_length_max=20
main_path_attempts_max=1000
branch_length_min=5
branch_length_max=10
branches_per_door_level_max=2

[chunks]
filename=maps/iron_labyrinth/links1.txt
filename=maps/iron_labyrinth/links2.txt
filename=maps/iron_labyrinth/links3.txt
filename=maps/iron_labyrinth/links4.txt
filename=maps/iron_labyrinth/key1.txt
filename=maps/iron_labyrinth/door_ns1.txt
filename=maps/iron_labyrinth/door_we1.txt
filename=maps/iron_labyrinth/room1.txt
filename=maps/iron_labyrinth/room2.txt
filename=maps/iron_labyrinth/room3.txt
filename=maps/iron_labyrinth/room4.txt
filename=maps/iron_labyrinth/room5.txt
filename=maps/iron_labyrinth/room6.txt
filename=maps/iron_labyrinth/room7.txt
filename=maps/iron_labyrinth/room8.txt
filename=maps/iron_labyrinth/room9.txt
filename=maps/iron_labyrinth/room10.txt
filename=maps/iron_labyrinth/room11.txt
filename=maps/iron_labyrinth/room12.txt
filename=maps/iron_labyrinth/room13.txt
filename=maps/iron_labyrinth/room14.txt
filename=maps/iron_labyrinth/room15.txt
```

```
# maps/procgen_rules/iron_labyrinth_f1.txt

INCLUDE maps/procgen_rules/iron_labyrinth.txt

[chunks]
filename=maps/iron_labyrinth/f1/start.txt
filename=maps/iron_labyrinth/f1/end.txt
```

