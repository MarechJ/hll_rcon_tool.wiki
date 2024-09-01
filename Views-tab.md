Shows a connected players list, game logs and allows for administration actions on connected players.

# Contents
* [Players View](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#players-view)
    - [Sort/Filter the Player List](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#sortfilter-the-player-list)
    - [Administration Actions](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#administration-actions)
    - [Player Flags](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#player-flags)
    - [Steam Integration](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#steam-integration)
    - [Player Information](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#player-information)
* [Logs View](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#logs--view)
    - [Filter the Logs](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#filter-the-logs)
* [Other Features](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#other-features)
    - [Group Action](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#group-action)
    - [Unban](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#unban)

# Players View
The player list automatically updates every 15 seconds, with progress until next auto-refresh indicated by a status bar.  
The list can be manually updated by clicking `Refresh Now`.

![PlayerList](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/wiki_live_playerlist.PNG)

## Sort/Filter the Player List
The list can be filtered by user input or sorted by:
* time
* country
* number of sessions
* penalties
* VIP status
* alphabetically

*Note:* Penalties are weighted by type and sorted numerically (punish *[1]*, kick *[5]*, 2H-ban *[10]*, permaban *[100]*).

## Administration Actions
Inline with each player in the list are buttons for each action that can be taken against a player. 

![PlayerDetails](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/wiki_live_playerdetails.PNG)

Actions that can be taken:
* __Punish__  
    Instantly kills the player, indicating the reason on the 'death screen'.
* __Kick__  
    Kicks the player from the server, indicating the reason.
* __2H Ban__  
    Bans a player for two hours, indicating the reason.
* __Switch__  
    Instantly switches the team of a player. `Team switched by Admin` is displayed on screen (this is a game server message).
* __Switch on Death__  
    Switches the team of a player upon the next death.
* __Permaban__  
    Bans a player permanently, indicating the reason.
* __Flag__  
    Flags, via emojis, can be added to a player. See [Player Flags](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab#player-flags).

*Note:* `Switch` and `Switch on Death` are instantaneous actions, whereas `Punish`, `Kick`, `2H Ban` and `Permaban` require a reason. This can be entered in the confirmation popup, or upon button press if a  reason is entered in the message box above the player list.


## Player Flags
### Adding Flags
By clicking the `Flag` ![Flag](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/wiki_flag.PNG) icon, a custom message can be added to a player record. *Note:* and emoji 'flag' must be selected.

![AddFlag](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/wiki_live_addflag.PNG)

### Viewing Flags
Flags can be viewed in the following ways:  
* Underneath a player-name within the player list (mouse-over for comment tooltip)
* In a player record on the History Tab (mouse-over unavailable)
* Within [player information](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#player-information)

### Removing flags
Flags are removed by clicking each and accepting the confirmation dialog.

## Steam Integration
* __Steam Profile__  
    Quick access to a steam profile by clicking the Steam icon next to the player-name.
* __VAC/Game/Economy Bans__  
    Presence of a ban issued by Valve is indicated via a red `!` under a player. Mouse-over for details (ban type/number, days since last ban, etc.)
* __Player Country__  
    If present on a steam profile, the player country flag will be displayed next to the player-name.
    
*Note:* See [Administration Actions](https://github.com/MarechJ/hll_rcon_tool/wiki/Live-Tab/#administration-actions)

## Player Information
Extended player information can be accessed by clicking the SteamID under a player-name. This opens a series of fields in a new tab.

*Note:* This information is 'raw', improvements are planned in a future update.


# Logs  View
The game logs automatically update every 30 seconds, with progress until next auto-refresh indicated by a status bar.  
The logs can be manually refreshed by clicking `Refresh`.  
Logs are shown over the last `N` minutes (15, 30, 60, 90, 120 or 180).

![LogsView](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/wiki_live_logview.PNG)

## Filter the Logs
The logs can be filtered to show:  
* All
* Connected
* Disconnected
* Kills
* Teamkills
* Chat
* Chat Allies (All/Team/Unit)
* Chat Axis (All/Team/Unit)

This can be filtered to a specific player by searching in the `Filter by Player` box above.


# Other Features

## Group Action
The same action can be performed on a group of players connected to the game server by using the `Group Action` button.  
Search using the textbox and add a reason for punish/kick/2H ban/permaban (mandatory).

![GroupAction](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/wiki_live_groupaction.PNG)

*Note:* Players cannot be flagged using `Group Action`.


## Unban
Players can be unbanned using `Unban'.  
Bans are listed chronologically (newest first).

![Unban](https://github.com/MarechJ/hll_rcon_tool/blob/master/images/wiki_live_unban.PNG)

*Note:* If a player was permabanned or blacklisted previously, it is required to unban **and** remove their blacklist. This is achieved via the History Tab. Failure to remove the blacklist will result in another permaban upon reconnection to the game server. This mechanism will be updated in a future version. 