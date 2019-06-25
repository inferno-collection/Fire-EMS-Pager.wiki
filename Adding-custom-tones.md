# How to add custom tones
### This works for both adding new tones, as well as replacing default tones

***
### Video Tutorial
[![Watch the Video Tutorial](https://img.youtube.com/vi/7ri7Ubpy7t8/maxresdefault.jpg)](https://www.youtube.com/watch?v=7ri7Ubpy7t8&start=277)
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
"html/sounds/mynewtone.mp3"
```
5. Open the `client.lua` file
6. Find the config, near the top
7. Add your new tone to the end, making sure to add `,`s where needed. For example:
```lua
-- List of tones that can be paged, feel free to add more to this list
-- https://github.com/inferno-collection/Fire-EMS-Pager/wiki/Adding-custom-tones
config.tones = {"medical", "rescue", "fire", "other", "mynewtone"}
```
8. Add the tone MP3 sound file with the same name to the `html/sounds` folder.
9. Enjoy!
***
Note: Make sure your MP3 file name, file path in `__resource.lua`, and name in `client.lua` are all the same, and **make sure the name is in all lowercase**. If you add a tone longer than 7 seconds, you will need to edit `config.waitTime = 7500` in the config of your `client.lua` file, please note this is not advised, as FiveM does not like large sound files. If you tone abruptly stops playing halfway through a page, or repeats a few times, this is the issue, and you will need to reduce its file size.

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/5GZ3Jzt).