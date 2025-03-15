# Resource Swapper
Resource Swapper (hereinafter referred to as swapper) allows the user to swap game resources, such as images, models, sounds, etc.

### Usage
To use Swapper, a custom file must be prepared, differing from the original game asset, with the correct file name for swapping.
1. Enable swapper in the Settings Modal by pressing `F1`, then restart the client to activate swapper.
2. Prepare a modified resource (e.g., a custom texture, model, or sound). Make sure that the modified resource is in the correct format and compatible with the game.
3. Find the exact name of the game resource:  
3.1. Open Developer Tools by pressing `F12`.  
3.2. Navigate to the `Sources` or `Network` section to locate the file and its name.  
3.3. To find the file in the `Sources` section, expand the file structure to locate the game's asset folders.
3.4. To find the file in the `Network` section, make sure that recording is enabled, then refresh the game page to capture all asset requests. Use filters to locate the file.
4. Place the custom file in the swapper folder with the correct name (case-sensitive):
4.1. On Windows, press `Win + R`, type `%USERPROFILE%\Documents\VoxtulateClient\swapper`, and press `Enter`.
5. Refresh the page or restart the client to apply the changes.

### Example
* The user wants to swap the player kill sound.
* Example URL: `https://voxiom.io/package/d6d5be65465643ffbdfc.mp3`.
* From the URL, take only the last part: `d6d5be65465643ffbdfc.mp3`.
* Rename the custom file with the name `d6d5be65465643ffbdfc.mp3`. Make sure that the file is in the correct format.
* Move the renamed file to the swapper folder.
* Refresh the game page or restart the client to apply the changes.  

Note: swapper only checks the last part of each request URL. For example, if the file is loaded from `https://voxiom.io/package/d6d5be65465643ffbdfc.mp3`, Swapper will look for a file named `d6d5be65465643ffbdfc.mp3` in the swapper folder. No folder paths are used, only the file name itself.