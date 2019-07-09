# How to whitelist the fire siren to certain players
### If you want to whitelist the fire siren so only select people can hear it, follow this guide.
##### > Warning: Advanced Tutorial
***
1. Open the top level folder (resources/[inferno-collection]/inferno-fire-ems-pager)
2. Open the `whitelist.json` file
3. For each whitelist entry, add this key and value:
```json
"hearsiren"	:	true
```
For example:
```json
{
	"steamhex"	:	"steam:1100001076264E1",
	"pager"		:	true,
	"page"		:	true,
	"firesiren"	:	true,
	"cancelpage"	:	true,
	"hearsiren"	:	true
}
```
4. Open the `server.lua` file
5. Find this section, at the bottom:
```lua
-- Whitelist check on server join
RegisterServerEvent("fire-ems-pager:whitelistCheck")
AddEventHandler("fire-ems-pager:whitelistCheck", function()
	-- Local whitelist variable
	local whitelist = {}
	-- All whitelisted ids
	whitelist.ids = {}
	...
	end	
	TriggerClientEvent("fire-ems-pager:return:whitelistCheck", source, whitelist.command)
end)
```
6. Replace that entire section with the following:
```lua
-- Whitelist check on server join
RegisterServerEvent("fire-ems-pager:whitelistCheck")
AddEventHandler("fire-ems-pager:whitelistCheck", function()
	-- Local whitelist variable
	local whitelist = {}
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
	-- Boolean for whether player is whitelisted for cancelpage command
	whitelist.command.cancelpage= false
	-- Boolean for whether player is whitelisted to hear fire sirem
	whitelist.command.hearsiren = false
	-- Collect all the data from the whitelist.json file
	local data = LoadResourceFile(GetCurrentResourceName(), "whitelist.json")
	-- If able to collect data
	if data then
		-- Place the decoded whitelist into the array
		whitelist.ids = json.decode(data)
		
		-- Loop through the whitelist array
		for x, wId in ipairs(whitelist.ids) do
			-- Check if the player exists in the array.
			if GetPlayerIdentifier(source):lower() == wId.steamhex:lower() then
				-- Set the player's permissions based off of the whitelist file
				whitelist.command.pager = wId.pager
				whitelist.command.page = wId.page
				whitelist.command.firesiren = wId.firesiren
				whitelist.command.cancelpage = wId.cancelpage
				whitelist.command.hearsiren = wId.hearsiren
				-- Break the loop, no more searching needed
				break
			end
		end
	-- If unable to load json file
	else
		-- Print error message to server console
		print("===================================================================")
		print("==============================WARNING==============================")
		print("Unable to load whitelist file for Inferno-Fire-EMS-Pager. The white")
		print("list has been disabled. This message will appear every time someone")
		print("joins the server until the issue is corrected.")
		print("===================================================================")
		-- Grant player all permissions so the resource is not totally broken
		whitelist.command.pager = true
		whitelist.command.page = true
		whitelist.command.firesiren = true
		whitelist.command.cancelpage= true
		whitelist.command.hearsiren = true
	end	
	TriggerClientEvent("fire-ems-pager:return:whitelistCheck", source, whitelist.command)
end)
```
7. Open the `client.lua` file
8. Find this section, near the top:
```lua
-- Local whitelist variable
local whitelist = {}
-- Boolean for whether the whitelist is enabled
whitelist.enabled = config.whitelistEnabled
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
-- Boolean for whether player is whitelisted for cancelpage command
whitelist.command.cancelpage = false
```
9. Add this code directly below that section:
```lua
-- Boolean for whether player is whitelisted to hear fire siren
whitelist.command.hearsiren = false
```
10. Find this section, near the top:
```lua
-- If the whitelisted is enabled
if whitelist.enabled then
	TriggerServerEvent("fire-ems-pager:whitelistCheck")
else
	-- Grant player all permissions because the whitelist is disabled
	whitelist.command.pager = true
	whitelist.command.page = true
	whitelist.command.firesiren = true
	whitelist.command.cancelpage = true
end
```
11. Add this line of code below the other similar looking lines
```lua
whitelist.command.hearsiren = true
```
12. Find this section, near the bottom:
```lua
-- Play fire sirens
RegisterNetEvent("fire-ems-pager:playSirens")
AddEventHandler("fire-ems-pager:playSirens", function(stations)
	-- Loop though all stations
	for z, station in ipairs(stations) do
	...
	-- Wait for sound to finish
	Citizen.Wait(51000)
	-- Then allow more sirens to be sounded
	fireSiren.enabled = false
end)
```
13. Replace that entire section with the following:
```lua
-- Play fire sirens
RegisterNetEvent("fire-ems-pager:playSirens")
AddEventHandler("fire-ems-pager:playSirens", function(stations)
	-- Check if the player is whitelisted to hear the fire siren
	if whitelist.command.hearsiren then
		-- Loop though all stations
		for z, station in ipairs(stations) do
			-- Temporary array
			newStation = {}
			-- Set temporary name
			newStation.name = station.name
			-- Set temporary name and turn coordinates variables back into Vector3
			newStation.loc = vector3(station.x, station.y, station.z)
			-- Insert temporary array into enabled stations
			table.insert(fireSiren.enabledStations, newStation)
		end
		-- Stop sirens being paged over the top of others
		fireSiren.enabled = true
		-- Short pause before sirens are played
		Citizen.Wait(1000)
		
		-- New NEI message
		SendNUIMessage({
			-- Tell the NUI to play the siren sound
			transactionType = "playSiren"
		})

		-- Wait for sound to finish
		Citizen.Wait(51000)
		-- Then allow more sirens to be sounded
		fireSiren.enabled = false
	end
end)
```
14. Find this section, at the bottom:
```lua
-- Resource master loop
Citizen.CreateThread(function()
	-- Forever
    	while true do
		-- Allows safe looping
		Citizen.Wait(0)
		-- If fire siren is enabled
		if fireSiren.enabled then
		...
		end
	end
end)
```
13. Replace that entire section with the following:
```lua
-- Resource master loop
Citizen.CreateThread(function()
	-- Forever
    while true do
		-- Allows safe looping
		Citizen.Wait(0)
		-- Check if the player is whitelisted to hear the fire siren
		if whitelist.command.hearsiren then
			-- If fire siren is enabled
			if fireSiren.enabled then
				-- Get player position
				local pP = GetEntityCoords(GetPlayerPed(-1), false)
				-- Temporary array
				local stationDistances = {}
				-- Loop though all valid stations
				for x, station in ipairs(fireSiren.stations) do
					-- Calculate distance between player and station
					local distance = GetDistanceBetweenCoords(pP.x, pP.y, pP.z, station.loc.x, station.loc.y, station.loc.z, true)
					-- Insert distance into temporary array
					table.insert(stationDistances, {name = station.name, distance = distance + 0.01}) -- Stops divide by 0 errors
				end
				-- Sort array so the closest station to the player is first
				table.sort(stationDistances, function(a, b) return a.distance < b.distance end)
				-- Loop though all enabled stations
				for x, station in ipairs(fireSiren.enabledStations) do
					-- If the closest station to the player is an enabled station
					if stationDistances[1].name == station.name then
						-- If the distance to the closest station is within the fire siren radius
						if (stationDistances[1].distance <= fireSiren.size) then
							-- Volume is equal to 1 (max volume) mius the distance to the nearest station from the player
							-- divided the radius of the fire siren
							-- New NUI message
							SendNUIMessage({
								-- Tell the NUI to set the sire volume
								transactionType	= "setSirenVolume",
								-- The volume
								volume			= 1 - (stationDistances[1].distance / fireSiren.size)
							})
						-- If the cloest station is out of the radius of the fire siren
						else
							-- New NUI message
							SendNUIMessage({
								-- Tell the NUI to set the sire volume
								transactionType	= "setSirenVolume",
								-- The volume
								volume     		= 0
							})
						end
					end
				end
			end
		end
	end
end)
```
14. Enjoy!
***
Note: If a user is not on the whitelist, the default value for hearing the fire siren is false.

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/5GZ3Jzt).