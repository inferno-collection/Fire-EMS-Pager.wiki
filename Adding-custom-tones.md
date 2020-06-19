# How to add custom tones
### This works for both adding new tones, as well as replacing default tones

***
### Video Tutorial
[![Watch the Video Tutorial](https://img.youtube.com/vi/7ri7Ubpy7t8/maxresdefault.jpg)](https://www.youtube.com/watch?v=7ri7Ubpy7t8&start=277)
***

1. Open the top level folder (`resources/[local]/[inferno-collection]/inferno-fire-ems-pager`)
2. Open the `client.lua` file
3. Find the config, then the list of tones, near the top
4. Add your new tone to the end, making sure to add `,`s where needed. For example:
```lua
-- List of tones that can be paged, read the wiki page below to learn how to add more
-- https://github.com/inferno-collection/Fire-EMS-Pager/wiki/Adding-custom-tones
Config.Tones = {"medical", "rescue", "fire", "other", "mynewtone"}
```
5. Add the tone MP3 sound file with the same name to the `html/sounds` folder.
6. Enjoy!
***
Note: Make sure your MP3 file name and the name in `client.lua`, are the same, and **make sure the name is in all lowercase**. If you add a tone longer than 7 seconds, you will need to edit `config.WaitTime = 7500` in the config of your `client.lua` file; however, please note this is not advised, as FiveM does not like large sound files. If you tone abruptly stops playing halfway through a page, or repeats a few times, this is the issue, and you will need to reduce its file size.

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact us on Discord](https://discord.gg/5GZ3Jzt).