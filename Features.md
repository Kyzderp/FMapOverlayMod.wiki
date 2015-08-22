FMapOverlay works by looking at your chat, parsing the /f map, then displaying a visual overlay of the faction claims. Note that this may not work on servers other than TE if their Factions plugin is newer! The newer /f map is larger and my derpy hardcoded values do not support that currently.

###General Usage
The shortcut key (not bound by default) can be changed by going into Minecraft Options > Controls and changing the "FMapOverlay Shortcut" key. 

To use the mod, first press the key; it will automatically run /f map for you. Then, press the key again to display the overlay. To clear the current overlay, hold down SHIFT while pressing the shortcut key.

SafeZone will always be displayed in a gold color; WarZone is always red. Chunks belonging to different factions will be of different colors. Wilderness is not colored at all.

####Locking the Overlay
Occasionally, you will want the overlay to stop following your feet position and stay in place. You can use /fmo lock to do this. However, if you move under where you've locked the overlay, you won't be able to see it anymore. To make the overlay follow you again, use /fmo unlock.