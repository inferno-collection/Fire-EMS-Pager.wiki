# How to add custom stations
### How to add custom stations to your configuration

***
Video tutorial coming soon
***

1. Download and install [Show-Coords](https://github.com/IllusiveTea/show-coords) by [IllusiveTea](https://github.com/IllusiveTea/)
2. Go in-game and get the coordinates of your custom location
3. Open the top level folder (resources/[inferno-collection]/inferno-fire-ems-pager)
4. Open the `client.lua` file
5. Find this section, near the top
```lua
-- Fire Station Variables
fireSiren.stations = {}
-- Feel free to add more to this list
table.insert(fireSiren.stations, {name = "pb", loc = vector3(-379.53, 6118.32, 31.85)}) -- Paleto Bay
table.insert(fireSiren.stations, {name = "fz", loc = vector3(-2095.92, 2830.22, 32.96)}) -- Fort Zancudo
table.insert(fireSiren.stations, {name = "ss", loc = vector3(1691.24, 3585.83, 35.62)}) -- Sandy Shores
table.insert(fireSiren.stations, {name = "rh", loc = vector3(-635.09, -124.29, 39.01)}) -- Rockford Hills
table.insert(fireSiren.stations, {name = "els", loc = vector3(1193.42, -1473.72, 34.86)}) -- East Los Santos
table.insert(fireSiren.stations, {name = "sls", loc = vector3(199.83, -1643.38, 29.8)}) -- South Los Santos
table.insert(fireSiren.stations, {name = "dpb", loc = vector3(-1183.13, -1773.91, 4.05)}) -- Del Perro Beach
table.insert(fireSiren.stations, {name = "lsia", loc = vector3(-1068.74, -2379.96, 14.05)}) -- LSIA
```
6. Add your new location on a new line. For example:
```lua
-- Fire Station Variables
fireSiren.stations = {}
-- Feel free to add more to this list
table.insert(fireSiren.stations, {name = "pb", loc = vector3(-379.53, 6118.32, 31.85)}) -- Paleto Bay
table.insert(fireSiren.stations, {name = "fz", loc = vector3(-2095.92, 2830.22, 32.96)}) -- Fort Zancudo
table.insert(fireSiren.stations, {name = "ss", loc = vector3(1691.24, 3585.83, 35.62)}) -- Sandy Shores
table.insert(fireSiren.stations, {name = "rh", loc = vector3(-635.09, -124.29, 39.01)}) -- Rockford Hills
table.insert(fireSiren.stations, {name = "els", loc = vector3(1193.42, -1473.72, 34.86)}) -- East Los Santos
table.insert(fireSiren.stations, {name = "sls", loc = vector3(199.83, -1643.38, 29.8)}) -- South Los Santos
table.insert(fireSiren.stations, {name = "dpb", loc = vector3(-1183.13, -1773.91, 4.05)}) -- Del Perro Beach
table.insert(fireSiren.stations, {name = "lsia", loc = vector3(-1068.74, -2379.96, 14.05)}) -- LSIA
table.insert(fireSiren.stations, {name = "center", loc = vector3(0, 0, 0)}) -- Center of the map
```
6. Enjoy!
***
Note: Ensure the `name = ""` is unqiue, and only one word, also make your Vector3 arguments are floats (numbers with decimals)

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-EMS-Pager/wiki), [create a new issue](https://github.com/inferno-collection/Fire-EMS-Pager/issues/new), and/or [contact me on Discord](https://discord.gg/k3Jm6va).