# Understanding whitelisting

***
### Video Tutorial
[![Watch the Video Tutorial](https://img.youtube.com/vi/7ri7Ubpy7t8/maxresdefault.jpg)](https://www.youtube.com/watch?v=7ri7Ubpy7t8&start=105)
***

### whitelist.json
Inside the resource folder, you will see a file called `whitelist.json`, if you want to use a whitelist, you will need to edit this file.

To disable the whitelist, find the config near the top of `client.lua`, then change this:
```lua
-- Whether or not to enable command whitelist
config.whitelistEnabled = true
```
to this:
```lua
-- Whether or not to enable command whitelist
config.whitelistEnabled = false
```

By default, the file contains one entry, as seen here:
```json
[
	{
		"steamhex"	:	"steam:1100001076264E1",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true,
		"cancelpage"	:	true
	}
]
```
* `steamhex` - A user's steam hex id, you can find it using http://vacbanned.com/ (Steam3 ID (64bit) -> (Hex), prefixed with `steam:` as seen in the example above)
* `pager` - Whether or not this person can use the pager command
* `page` - Whether or not this person can use the page command
* `firesiren` - Whether or not this person can use the firesiren command
* `cancelpage` - Whether or not this person can use the cancelpage command

To add more users, simply copy the entry, making sure to add a `,` after each entry, except the last entry, as seen here:
```json
[
	{
		"steamhex"	:	"steam:1",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true,
		"cancelpage"	:	true
	},
	{
		"steamhex"	:	"steam:2",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true,
		"cancelpage"	:	true
	},
	{
		"steamhex"	:	"steam:3",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true,
		"cancelpage"	:	true
	}
]
```
***
If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/5GZ3Jzt).