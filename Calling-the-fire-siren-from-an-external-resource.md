# How to sound the fire siren from an external resource
### If you want to connect the Fire/EMS Pager + Fire Siren resource with other resources, follow this guide.
##### > Warning: Advanced Tutorial
***
1. Open the top level folder (resources/[inferno-collection]/inferno-fire-ems-pager)
2. Open the `__resource.lua` file
3. Find this section, near the middle:
```lua
-- Client Script
client_script "client.lua"

-- Server Script
server_script "server.lua"

-- NUI Page
ui_page "html/index.html"
```
4. Add the following entry under `ui_page "html/index.html"`, as seen here:
```lua
-- NUI Page
ui_page "html/index.html"

-- Export function
export "SoundFireSiren"
```
5. Open the `client.lua` file
6. Find this section, near the middle:
```lua
-- /firesiren command
-- Used to play a fire siren at a specific station/s
RegisterCommand("firesiren", function(Source, Args)
	-- Check if the player is whitelisted to use this command
	if Whitelist.Command.firesiren then
		-- If fire sirens are not already being sounded
		if not FireSiren.Enabled then
			-- Local array to store stations to be sounded
			local ToBeSirened = {}
			...
		-- If sirens are already being sounded
		else
			-- Draw new notification on client's screen
			NewNoti("~r~~h~Sirens are already being sounded!", true)
		end
	-- If player is not whitelisted
	else
		-- Draw error message on player screen
		NewNoti("~r~You are not whitelisted for this command.", true)
	end
end)
```
7. Replace that entire section with the following:
```lua
-- Base fire siren command
-- Used to play a fire siren at a specific station/s
RegisterCommand("firesiren", function(Source, Args)
	SoundFireSiren(Args)
end)
```
8. Find this section, near the bottom:
```lua
-- Draws notification on client's screen
function NewNoti(Text, Flash)
	-- Tell GTA that a string will be passed
	SetNotificationTextEntry("STRING")
	-- Pass temporary variable to notification
	AddTextComponentString(Text)
	-- Draw new notification on client's screen
	DrawNotification(Flash, true)
end
```
9. Add this code above that function:
```lua
-- Sounds fire siren
-- Check if the player is whitelisted to use this command
function soundFireSiren(Args)
	-- Check if the player is whitelisted to use this command
	if Whitelist.Command.firesiren then
		-- If fire sirens are not already being sounded
		if not FireSiren.Enabled then
			-- Local array to store stations to be sounded
			local ToBeSirened = {}
			-- Loop though all the stations provided in the command
			for _, ProvidedStation in ipairs(Args) do
				-- Loop through all the valid stations
				for _, ValidStation in ipairs(FireSiren.Stations) do
					-- If a provided station matches a valid station
					if ProvidedStation:lower() == ValidStation.Name then
						ValidStation.x, ValidStation.y, ValidStation.z = table.unpack(ValidStation.Loc)
						table.insert(ToBeSirened, ValidStation)
					end
				end
			end

			-- If the number of originally provided stations matches
			-- the number of stations, and there where stations acutally
			-- provided in the first place
			if not #Args ~= #ToBeSirened and #Args ~= 0 then
				-- Create a temporary variable to add more text to
				local NotificationText = "~g~Sounding:~y~"
				-- Loop though all stations
				for _, Station in ipairs(ToBeSirened) do
					-- Add station to temporary variable
					NotificationText = NotificationText .. " " .. Station.Name:upper()
				end
				-- Draw new notification on client's screen
				NewNoti(NotificationText, false)
				-- Bounces stations off of server
				TriggerServerEvent("Fire-EMS-Pager:SoundSirens", ToBeSirened)
			-- If there is a mismatch, i.e. invalid/no stations/s provided
			else
				-- Draw new notification on client's screen
				NewNoti("~r~~h~Invalid stations for sounding, please check your command arguments.", true)
			end
		-- If sirens are already being sounded
		else
			-- Draw new notification on client's screen
			NewNoti("~r~~h~Sirens are already being sounded!", true)
		end
	-- If player is not whitelisted
	else
		-- Draw error message on player screen
		NewNoti("~r~You are not whitelisted for this command.", true)
	end
end
```
10. You can now call this function from any resource, using this code:
```lua
exports["inferno-fire-ems-pager"]:SoundFireSiren(Stations)
```
Where `Stations` is an array containing the name/s of the station/s to be sounded, with each station being a new element in said array, for example:
```lua
stations = {"pb", "fz", "ss"}
```
11. Enjoy!
***
Note: Whitelisting still applies, if enabled. Passing incorrect stations, or an invalid argument will break your script, ensure you are passing an array, and never trust user input!

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/5GZ3Jzt).