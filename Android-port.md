## Download

- [**1.12rc1 APK**](https://github.com/flareteam/flare-game/releases/download/v1.12rc1/flare-engine-android-v1.12rc1.apk) (6.56 MB)
- [1.11 APK](https://sourceforge.net/projects/flare-game/files/Android/flare-v1.11.apk/download) (4.7 MB)

## Installing game data

Flare's Android port is fully functional, but has one major caveat: the game data must be manually installed. Attempting to launch Flare without any game data will pop up an error that displays two paths where Flare is looking for the data. We're interested in the **first path**, so make a note of it.

To acquire the game data, we'll use the Windows release:

- [**Flare 1.12rc1 for Windows zip bundle**](https://github.com/flareteam/flare-game/releases/download/v1.12rc1/flare-win32-v1.12rc1.zip) (129 MB)
- [Flare 1.11 for Windows zip bundle](https://sourceforge.net/projects/flare-game/files/Windows/flare-game_v1.11.zip/download) (131.5 MB)

Once you've extracted the contents of the Windows zip, copy the contents of the `mods/` directory to the previously mentioned directory. If done correctly, Flare should now be able to launch without error.

## Log file

If you encounter any issues, the log file can be located at `../config/flare_log.txt` relative to the `mods/` directory. So if you copied to mods to `/sdcard/Flare/mods/`, then the log file will be located at `/sdcard/Flare/config/flare_log.txt`.