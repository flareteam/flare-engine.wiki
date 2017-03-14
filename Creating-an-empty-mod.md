Here's how to create an empty mod.

1. In the `mods/` directory, create a directory with the desired name of your mod.
2. Create a `settings.txt` file in this new directory.
3. Edit `settings.txt` to describe your mod:

```
# settings.txt

description=Some text describing the mod

# list of mods we depend on
requires=fantasycore,empyrean_campaign

# "games" are used to group mods that work together
# using "default" as the game will allow it to be used with any game
game=flare-game

# the following control which engine versions are required for the mod
# if in doubt, feel free to omit these
# version_min=0.20
# version_max=1.0
```

4. Start making your mod!

-----

When your mod is placed after other mods, it will replace files in the lower mods with the ones in your mod. If you don't want to replace an entire file, you can append your file to the end of it by making the first line **APPEND**:

```
APPEND
# to engine/resolutions.txt

virtual_height=480,600,768
```

And while we're on the topic of file parsing directives, you may also use **INCLUDE** to insert the entire contents of another file into a file:

```
# items/items.txt

[item]
id=1
INCLUDE items/base/sword.txt
```

```
# items/base/sword.txt
gfx=sword
icon=1
```

```
# how the engine sees items/items.txt
[item]
id=1
gfx=sword
icon=1
```
