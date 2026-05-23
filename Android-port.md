## Download

- [**1.15 APK**](https://github.com/flareteam/flare-game/releases/download/v1.15/flare-engine-android-v1.15.apk) (10.4 MB)

*Note for v1.15: If you do not have config data from a previous version, you will need to launch then game, go to the Configuration menu, and click Defaults. This bug has been [fixed](https://github.com/flareteam/flare-engine/commit/035ef4cbc3a1ba14b46f5d2f79c7ce185d44e0d8) for the next release version.*

## Installing game data

Flare's Android port is fully functional, but has one major caveat: the game data must be manually installed. Attempting to launch Flare without any game data will pop up an error that displays two paths where Flare is looking for the data. We're interested in the **first path**, so make a note of it.

**NOTE**: The game will initially try to use `Android/data/org.flare.app/files/` on your device's internal storage. If you can't write to this directory (common for newer versions of Android), create a `Flare` directory on your device's internal storage and launch the game. It will create the `mods` subdirectory that you can then copy the data to. Future versions of the engine will automatically create and use the `Flare` directory (see https://github.com/flareteam/flare-engine/issues/1870).

To acquire the game data, we'll use the Windows release:

[**Flare 1.15 for Windows zip bundle**](https://github.com/flareteam/flare-game/releases/download/v1.15/flare-win-v1.15.zip) (613 MB)

Once you've extracted the contents of the Windows zip, copy the contents of the `mods/` directory to the previously mentioned directory. If done correctly, Flare should now be able to launch without error.

## Log file

If you encounter any issues, the log file can be located at `../config/flare_log.txt` relative to the `mods/` directory. So if you copied to mods to `/sdcard/Flare/mods/`, then the log file will be located at `/sdcard/Flare/config/flare_log.txt`.