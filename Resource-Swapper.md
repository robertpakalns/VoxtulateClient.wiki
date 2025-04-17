# Resource Swapper
Resource Swapper (hereinafter referred to as swapper) allows users to swap game resources such as images, models, sounds, and more.

### Usage
To use the swapper, a custom file must be prepared, differing from the original game asset, with the correct file name.
1. Enable the swapper in the Settings Modal (`F1`), then restart the client to activate it.
2. Prepare a modified resource (e.g., a custom texture, model, or sound). Make sure that the modified resource is in the correct format and compatible with the game.
3. Find the exact name of the game resource:  
3.1. Open Developer Tools (`F12`).  
3.2. Navigate to the `Sources` or `Network` section to locate the asset file name.  
3.3. To find the file in the `Sources` tab, expand the file structure to browse game asset folders.
3.4. To find the file in the `Network` tab, make sure that recording is enabled, then refresh the game page to capture all asset requests. Use filters to find the file.
4. Place the custom file in the swapper folder with the correct name (case-sensitive):  
4.1. On Windows, press `Win + R`, type `%USERPROFILE%\Documents\VoxtulateClient\swapper`, and press `Enter`.
5. Refresh the game page or restart the client to apply the changes.

### Example
* The user wants to swap the player kill sound.
* Original asset URL: `https://voxiom.io/package/d6d5be65465643ffbdfc.mp3`.
* Extract only the file name: `d6d5be65465643ffbdfc.mp3`.
* Rename the custom file exactly as above. Make sure that the file is in the correct format.
* Place it in the swapper folder.
* Refresh the game page or restart the client to apply the changes.  

**Note**: the swapper only checks the last part of each request URL. For example, from `https://voxiom.io/package/d6d5be65465643ffbdfc.mp3`, only `d6d5be65465643ffbdfc.mp3` is used. No folder paths are used, only the file name itself.