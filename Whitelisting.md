# Understanding whitelisting

### whitelist.json
Inside the resource folder, you will see a file called `whitelist.json`, if you want to use a whitelist, you will need to edit this file.

By default, the file contains one entry, as seen here:
```json
[
	{
		"steamid"	:	"steam:1100001076264E1",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	}
]
```
* `steamid` - A user's steam id
* `pager` - Whether or not this person can use the pager command
* `page` - Whether or not this person can use the page command
* `firesiren` - Whether or not this person can use the firesiren command

To add more users, simply copy the entry, making sure to add a `,` after each entry, except the last entry, as seen here:
```json
[
	{
		"steamid"	:	"steam:1",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	},
	{
		"steamid"	:	"steam:2",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	},
	{
		"steamid"	:	"steam:3",
		"pager"		:	true,
		"page"		:	true,
		"firesiren"	:	true
	}
]
```
***
If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/k3Jm6va).