# How to sound the fire siren from an external resource
### If you want to connect the Fire/EMS Pager + Fire Siren resource with other resources, follow this guide.
##### > Warning: Advanced tutorial.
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
export "soundFireSiren"
```
5. Open the `client.lua` file
6. Find this section, near the middle:
```lua
-- Base fire siren command
-- Used to play a fire siren at a specific station/s
RegisterCommand("firesiren", function(source, args)
	-- Check if the player is whitelisted to use this command
	if whitelist.command.firesiren then
		-- If fire sirens are not already being sounded
		if not fireSiren.enabled then
		...
		-- If sirens are already being sounded
		else
			-- Draw new notification on client's screen
			newNoti("~r~~h~Sirens are already being sounded!", true)
		end
	-- If player is not whitelisted
	else
		-- Draw error message on player screen
		newNoti("~r~You are not whitelisted for this command.", true)
	end
end)
```
7. Replace that entire section with the following:
```lua
-- Base fire siren command
-- Used to play a fire siren at a specific station/s
RegisterCommand("firesiren", function(source, args)
	soundFireSiren(args)
end)
```
8. Find this section, near the bottom:
```lua
-- Draws notification on client's screen
function newNoti(text, flash)
	-- Tell GTA that a string will be passed
	SetNotificationTextEntry("STRING")
	-- Pass temporary variable to notification
	AddTextComponentString(text)
	-- Draw new notification on client's screen
	DrawNotification(flash, true)
end
```
9. Add this code above that function:
```lua
-- Sounds fire siren
-- Check if the player is whitelisted to use this command
function soundFireSiren(args)
	if whitelist.command.firesiren then
		-- If fire sirens are not already being sounded
		if not fireSiren.enabled then
			-- Local array to store stations to be sounded
			local toBeSirened = {}
			-- Loop though all the stations provided in the command
			for z, providedStation in ipairs(args) do
				-- Loop through all the valid stations
				for x, validStation in ipairs(fireSiren.stations) do
					-- If a provided station matches a valid station
					if providedStation:lower() == validStation.name then
						-- Temporary array for station information
						local newStation = {}
						-- Add station name to new array
						newStation.name = validStation.name
						-- Vector3's cannot be sent to the server, so it is
						-- stored as 3 new variables and add it to new array
						newStation.x, newStation.y, newStation.z = table.unpack(validStation.loc)
						-- Add it to the list of stations to be sounded
						table.insert(toBeSirened, newStation)
					end
				end
			end
			
			-- If the number of originally provided stations matches
			-- the number of stations, and there where stations acutally
			-- provided in the first place
			if not #args ~= #toBeSirened and #args ~= 0 then
				-- Create a temporary variable to add more text to
				local notificationText = "~g~Sounding:~y~"
				-- Loop though all stations
				for z, station in ipairs(toBeSirened) do
					-- Add station to temporary variable
					notificationText = notificationText .. " " .. station.name:upper()
				end
				-- Draw new notification on client's screen
				newNoti(notificationText, false)
				-- Bounces stations off of server
				TriggerServerEvent("fire-ems-pager:soundSirens", toBeSirened)
			-- If there is a mismatch, i.e. invalid/no stations/s provided
			else
				-- Draw new notification on client's screen
				newNoti("~r~~h~Invalid stations for sounding, please check your command arguments.", true)
			end
		-- If sirens are already being sounded
		else
			-- Draw new notification on client's screen
			newNoti("~r~~h~Sirens are already being sounded!", true)
		end
	-- If player is not whitelisted
	else
		-- Draw error message on player screen
		newNoti("~r~You are not whitelisted for this command.", true)
	end
end
```
10. You can now call this function from any resource, using this code:
```lua
exports["inferno-fire-ems-pager"]:soundFireSiren(stations)
```
Where `stations` is an array containing the name/s of the station/s to be sounded, with each station being a new element in said array, for example:
```lua
stations = {"pb", "fz", "ss"}
```
11. Enjoy!
***
Note: Whitelisting still applies, if enabled. Passing incorrect stations, or an invalid argument will break your script, ensure you are passing an array, and never trust user input!

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/5GZ3Jzt).