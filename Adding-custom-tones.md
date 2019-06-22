# How to add custom tones
### This works for both adding new tones, as well as replacing default tones

***
Video tutorial coming soon
***

1. Open the top level folder (resources/[inferno-collection]/inferno-fire-ems-pager)
2. Open the `__resource.lua` file
3. Find this section, near the bottom:
```lua
-- Tones, see here for how to add custom tones:
-- https://github.com/inferno-collection/Fire-EMS-Pager/wiki/Adding-custom-tones
"html/sounds/rescue.mp3",
"html/sounds/medical.mp3",
"html/sounds/fire.mp3",
"html/sounds/other.mp3"
```
4. Add your new tone to the bottom, making sure to add `,`s where needed. For example:
```lua
-- Tones, see here for how to add custom tones:
-- https://github.com/inferno-collection/Fire-EMS-Pager/wiki/Adding-custom-tones
"html/sounds/rescue.mp3",
"html/sounds/medical.mp3",
"html/sounds/fire.mp3",
"html/sounds/other.mp3",
"html/sounds/myNewTone.mp3"
```
5. Open the `client.lua` file
6. Find this section, near the top
```lua
-- List of tones, feel free to add more to this list
-- https://github.com/inferno-collection/Fire-EMS-Pager/wiki/Adding-custom-tones
pager.tones = {"medical", "rescue", "fire", "other"}
```
7. Add your new tone to the end, making sure to add `,`s where needed. For example:
```lua
-- List of tones, feel free to add more to this list
-- https://github.com/inferno-collection/Fire-EMS-Pager/wiki/Adding-custom-tones
pager.tones = {"medical", "rescue", "fire", "other", "myNewTone"}
```
8. Add the tone MP3 to the `html/sounds` folder.
9. Enjoy!
***
Note: Make sure your MP3 file name, file path in `__resource.lua`, and name in `client.lua` are all the same. If you add a tone longer than 7 seconds, you will need to edit `pager.waitTime = 7500` in your `client.lua` file, please note, I do not advise you do this, as FiveM does not like large sound files. If you tone abruptly stops playing halfway through a page, this is the issue, and you will need to reduce its file size.

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/k3Jm6va).