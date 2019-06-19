# How to install custom tones
### This works for both adding new tones, and replacing default ones

***
Video tutorial coming soon
***

1. Open the top level folder (resources/[inferno-collection]/inferno-fire-ems-pager)
2. Open the `__resource.lua` file
3. Find this section, near the bottom:
```lua
-- Tones, if you add/change/remove sound, check the
-- config in the 'client.lua' file
"html/sounds/rescue.mp3",
"html/sounds/medical.mp3",
"html/sounds/fire.mp3",
"html/sounds/other.mp3"
```
4. Add your new tone to the bottom, making sure to add `,`s where needed. For example:
```lua
-- Tones, if you add/change/remove sound, check the
-- config in the 'client.lua' file
"html/sounds/rescue.mp3",
"html/sounds/medical.mp3",
"html/sounds/fire.mp3",
"html/sounds/other.mp3",
"html/sounds/myNewTone.mp3"
```
5. Open the `client.lua` file
6. Find this section, near the top
```lua
-- Feel free to add more to this list, just make sure
-- they are in lowercase, and match up with an audio
-- file with the same name in .mp3 format
pager.tones = {"medical", "rescue", "fire", "other"}
```
7. Add your new tone to the end, making sure to add `,`s where needed. For example:
```lua
-- Feel free to add more to this list, just make sure
-- they are in lowercase, and match up with an audio
-- file with the same name in .mp3 format
pager.tones = {"medical", "rescue", "fire", "other", "myNewTone"}
```
8. Add the tone MP3 to the `html/sounds` folder.
9. Enjoy!
***
Note: Make sure your MP3 file name, file path in `__resource.lua`, and name in `client.lua` are all the same. If you add a tone longer than 7 seconds, you will need to edit `pager.waitTime = 7500` in your `client.lua` file, please note, I do not advise you do this, as FiveM does not like long sound files.