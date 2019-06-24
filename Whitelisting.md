# Understanding whitelisting

### whitelist.json
Inside the resource folder, you will see a file called `whitelist.json`, if you want to use a whitelist, you will need to edit this file.

To disable the whitelist, find this section near the top of `client.lua`:
```lua
-- Local whitelist variable
local whitelist = {}
-- Boolean for whether the whitelist is enabled
whitelist.enabled = true
-- All whitelisted ids
whitelist.ids = {}
-- Whitelist variable for commands
whitelist.command = {}
-- Boolean for whether player is whitelisted for pager command
whitelist.command.pager = false
-- Boolean for whether player is whitelisted for page command
whitelist.command.page = false
-- Boolean for whether player is whitelisted for firesiren command
whitelist.command.firesiren = false
```
Then, change `whitelist.enabled = true` to `whitelist.enabled = false`. The whitelist is now disabled.

By default, the file contains one entry, as seen here:
```json
[
	{
		"steamhex"	:	"steam:1100001076264E1",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	}
]
```
* `steamhex` - A user's steam hex id, you can find it using http://vacbanned.com/ (Steam3 ID (64bit) -> (Hex), prefixed with `steam:` as seen in the example above)
* `pager` - Whether or not this person can use the pager command
* `page` - Whether or not this person can use the page command
* `firesiren` - Whether or not this person can use the firesiren command

To add more users, simply copy the entry, making sure to add a `,` after each entry, except the last entry, as seen here:
```json
[
	{
		"steamhex"	:	"steam:1",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	},
	{
		"steamhex"	:	"steam:2",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	},
	{
		"steamhex"	:	"steam:3",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	}
]
```
***
If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/5GZ3Jzt).