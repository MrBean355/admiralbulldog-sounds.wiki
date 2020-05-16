Why does the app need to know where Dota is installed?

## Game State Integration
Dota 2 has a feature called *Game State Integration* (GSI). When enabled, Dota will constantly send the current game state to some application. This information is limited to general map data (e.g. current time) and data about the current hero being played. No data on allied or enemies heroes is sent, as this could easily be used to gain an unfair advantage.

In order to enable this feature, the app creates a text file within your Dota 2 installation: `dota 2 beta/game/dota/cfg/gamestate_integration/`. This basically says to Dota: "Please send me data of the game's state". This data is then used to trigger the various sounds. For example, when the game time is 285 seconds (4 mins 45 seconds), play the bounty runes sound byte.

Again, **this is a feature built into Dota 2**, nothing illegal! This is what the tournament organisers use to show those fancy overlays.

You can find more information on GSI [here](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration) (it goes to a CS: GO page, but the same applies to Dota).

## Dota Mod
If you enable the Dota mod, two things happen in the Dota files:
1. Copy the mod's content VPK file.
2. Modify `gameinfo.gi` to enable the mod.

### VPK File
This is just an archive file (similar to a ZIP file) which is downloaded from this project's page. It contains all the mod's content (e.g. custom sounds & icons).

The file is just copied into this folder: `dota 2 beta/game/admiralbulldog/`.

### gameinfo.gi File
This is a text file that the app modifies: `dota 2 beta/game/dota/gameinfo.gi`. We need to load the mod's content before the game's normal content, thereby replacing some assets.

The only change in this file is to add a single line: 
```
Game				admiralbulldog
```
above this line:
```
Game				dota
```
To my knowledge, this is also not illegal. We're just asking Dota to load the mod's content first.