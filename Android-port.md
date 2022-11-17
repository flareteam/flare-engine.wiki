## Download

- [**1.14rc1 APK**](https://github.com/flareteam/flare-game/releases/download/v1.14rc1/flare-engine-android-v1.14rc1.apk) (12 MB) 

## Installing game data

Flare's Android port is fully functional, but has one major caveat: the game data must be manually installed. Attempting to launch Flare without any game data will pop up an error that displays two paths where Flare is looking for the data. We're interested in the **first path**, so make a note of it.

To acquire the game data, we'll use the Windows release:

[**Flare 1.14rc1 for Windows zip bundle**](https://github.com/flareteam/flare-game/releases/download/v1.14rc1/flare-win-v1.14rc1.zip) (136 MB)

Once you've extracted the contents of the Windows zip, copy the contents of the `mods/` directory to the previously mentioned directory. If done correctly, Flare should now be able to launch without error.

## Log file

If you encounter any issues, the log file can be located at `../config/flare_log.txt` relative to the `mods/` directory. So if you copied to mods to `/sdcard/Flare/mods/`, then the log file will be located at `/sdcard/Flare/config/flare_log.txt`.