🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / Developer Guides / [HLL RCONv2 Commands](https://github.com/MarechJ/hll_rcon_tool/wiki/Developer‐Guides-‐-HLL-RCONv2-Commands)  
***

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Protocol](#protocol)
  * [Executing Commands](#executing-commands)
  * [Authorization](#authorization)
  * [Responses & Errors](#responses--errors)
  * [Platforms](#platforms)
  * [Factions & Roles](#factions--roles)
- [Commands](#commands)
  * [Server](#server)
    + [`GetServerSession`](#getserversession)
    + [`GetServerConfig`](#getserverconfig)
    + [`GetBannedWords`](#getbannedwords)
    + [`SetWelcomeMessage`](#setwelcomemessage-message)
    + [`ServerBroadcast`](#serverbroadcast-message)
    + [`SetHighPingThreshold`](#sethighpingthreshold-ms)
    + [`SetIdleKickDuration`](#setidlekickduration-minutes)
    + [`SetMaxQueuedPlayers`](#setmaxqueuedplayers-num)
    + [`SetTeamSwitchCooldown`](#setteamswitchcooldown-minutes)
  * [Command Introspection](#command-introspection)
    + [`GetDisplayableCommands`](#getdisplayablecommands)
    + [`GetClientReferenceData`](#getclientreferencedata-command)
  * [Maps & Rotation](#maps--rotation)
    + [`GetServerInformation: maprotation`](#getserverinformation-maprotation)
    + [`GetServerInformation: mapsequence`](#getserverinformation-mapsequence)
    + [`ChangeMap`](#changemap-mapname)
    + [`AddMapToRotation`](#addmaptorotation-mapname-index)
    + [`RemoveMapFromRotation`](#removemapfromrotation-index)
    + [`AddMapToSequence`](#addmaptosequence-mapname-index)
    + [`RemoveMapFromSequence`](#removemapfromsequence-index)
    + [`MoveMapInSequence`](#movemapinsequence-currentindex-newindex)
    + [`SetMapShuffleEnabled`](#setmapshuffleenabled-enable)
    + [`SetSectorLayout`](#setsectorlayout-sector_1-sector_2-sector_3-sector_4-sector_5)
    + *(Helpers)* [`GetAvailableMaps`](#helper-getavailablemaps) · [`GetAvailableSectorNames`](#helper-getavailablesectornames)
  * [Players](#players)
    + [`GetServerInformation: players`](#getserverinformation-players)
    + [`GetServerInformation: player`](#getserverinformation-player)
    + [`MessagePlayer`](#messageplayer-playerid-message)
    + [`PunishPlayer`](#punishplayer-playerid-reason)
    + [`KickPlayer`](#kickplayer-playerid-reason)
    + [`TemporaryBanPlayer` / `PermanentBanPlayer`](#temporarybanplayer--permanentbanplayer)
    + [`RemoveTemporaryBan`](#removetemporaryban-playerid)
    + [`RemovePermanentBan`](#removepermanentban-playerid)
    + *(Helper)* [`UnbanPlayer`](#helper-unbanplayer)
    + [`ForceTeamSwitch`](#forceteamswitch-playerid-forcemode)
    + [`RemovePlayerFromPlatoon`](#removeplayerfromplatoon-playerid-reason)
    + [`DisbandPlatoon`](#disbandplatoon-teamindex-squadindex-reason)
  * [Admins & Permissions](#admins--permissions)
    + [`GetAdminGroups`](#getadmingroups)
    + [`GetAdminUsers`](#getadminusers)
    + [`AddAdmin`](#addadmin-playerid-admingroup-comment)
    + [`RemoveAdmin`](#removeadmin-playerid)
  * [Bans & VIP](#bans--vip)
    + [`GetPermanentBans`](#getpermanentbans)
    + [`GetTemporaryBans`](#gettemporarybans)
    + [`AddVip`](#addvip-playerid-description)
    + [`RemoveVip`](#removevip-playerid)
    + [`SetVipSlotCount`](#setvipslotcount-num)
  * [Auto-balance & Vote-kick](#auto-balance--vote-kick)
    + [`SetAutoBalanceEnabled`](#setautobalanceenabled-enable)
    + [`SetAutoBalanceThreshold`](#setautobalancethreshold-autobalancethreshold)
    + [`SetVoteKickEnabled`](#setvotekickenabled-enable)
    + [`ResetVoteKickThreshold`](#resetvotekickthreshold)
    + [`SetVoteKickThreshold`](#setvotekickthreshold-thresholdvalue)
  * [Match Rules](#match-rules)
    + [`SetMatchTimer` / `RemoveMatchTimer`](#setmatchtimer--removematchtimer)
    + [`SetWarmupTimer` / `RemoveWarmupTimer`](#setwarmuptimer--removewarmuptimer)
    + [`SetDynamicWeatherEnabled`](#setdynamicweatherenabled-mapid-enable)
  * [Logs](#logs)
    + [`GetAdminLog`](#getadminlog-logbacktracktime-filters)
- [JSON Schemas (Selected Responses)](#json-schemas-selected-responses)
- [Notes & Gotchas](#notes--gotchas)

***

# Protocol

HLL RCONv2 is a **JSON-over-TCP** protocol with explicit **command versioning**.

## Executing Commands
Each request has the shape:
```json
{
  "command": "CommandName",
  "version": 2,
  "body": { "ParamA": "Value", "ParamB": 123 }
}
```

- **command** — Exact command identifier.
- **version** — Must be `2` for RCONv2 endpoints documented here.
- **body** — Object with command parameters; may be `{}` if none.

### Authorization
Authentication is performed when establishing the RCON TCP connection (outside the command body). Subsequent commands in the session are authorized automatically.

### Responses & Errors
Responses are JSON. When successful, the body structure matches the **Returns** section of each command below. Errors are surfaced as non-2xx statuses internally; some helpers here interpret specific status codes as *falsey outcomes* (see **Notes & Gotchas**).

### Platforms
Players can be on multiple platforms:
- `steam`, `epic`, `xbl`, `psn`, `ps5`, `xsx`

### Factions & Roles
Faction IDs: `0 GER`, `1 US`, `2 SOV`, `3 CW`, `4 DAK`, `5 B8A`, `6 UNASSIGNED`  
Role IDs: `0 Rifleman`, `1 Assault`, `2 Automatic Rifleman`, `3 Medic`, `4 Spotter`, `5 Support`, `6 Machine Gunner`, `7 Anti-Tank`, `8 Engineer`, `9 Officer`, `10 Sniper`, `11 Crewman`, `12 Tank Commander`, `13 Commander`

***

# Commands

## Server

### `GetServerSession`
Get current match/session information.

**Request**
```json
{"command":"GetServerInformation","version":2,"body":{"Name":"session","Value":""}}
```

**Returns**
```json
{
  "serverName":"...","mapName":"...","gameMode":"Warfare",
  "remainingMatchTime":1800,"matchTime":3600,
  "alliedScore":2,"axisScore":3,
  "playerCount":96,"alliedPlayerCount":48,"axisPlayerCount":48,
  "maxPlayerCount":100,
  "queueCount":6,"maxQueueCount":6,"vipQueueCount":1,"maxVipQueueCount":1
}
```

---

### `GetServerConfig`
Get server build & platform configuration.

**Request**
```json
{"command":"GetServerInformation","version":2,"body":{"Name":"serverconfig","Value":""}}
```

**Returns**
```json
{
  "serverName":"...",
  "buildNumber":"...",
  "buildRevision":"...",
  "supportedPlatforms":["Steam","WinGDK","eos"],
  "passwordProtected":false
}
```

---

### `GetBannedWords`
List banned words currently configured.

**Request**
```json
{"command":"GetServerInformation","version":2,"body":{"Name":"bannedwords","Value":""}}
```

**Returns**
```json
{ "bannedWords": ["word1","word2", "..."] }
```

---

### `SetWelcomeMessage <Message>`
Set/Update the welcome message (shown at deploy & on spawn).

**Request**
```json
{"command":"SetWelcomeMessage","version":2,"body":{"Message":"Welcome to our server!"}}
```

**Returns**
- `200 OK` with empty JSON body on success.

**Notes**
- Triggers a brief re-display to currently spawned players.

---

### `ServerBroadcast <Message>`
Display a broadcast message top-left to all players.

**Request**
```json
{"command":"ServerBroadcast","version":2,"body":{"Message":"Server restart in 10 minutes"}} 
```

**Returns**
- `200 OK` with empty JSON body on success.

---

### `SetHighPingThreshold <Ms>`
Kick players whose ping exceeds threshold (0 disables).

**Request**
```json
{"command":"SetHighPingThreshold","version":2,"body":{"HighPingThresholdMs":180}} 
```

**Returns**
- `200 OK` on success.

---

### `SetIdleKickDuration <Minutes>`
Kick players after being idle for N minutes (0 disables).

**Request**
```json
{"command":"SetIdleKickDuration","version":2,"body":{"IdleTimeoutMinutes":15}}
```

**Returns**
- `200 OK` on success.

---

### `SetMaxQueuedPlayers <Num>`
Set server-side queue capacity (0–6).

**Request**
```json
{"command":"SetMaxQueuedPlayers","version":2,"body":{"MaxQueuedPlayers":6}}
```

**Returns**
- `200 OK` on success.

---

### `SetTeamSwitchCooldown <Minutes>`
Minimum delay before players can switch teams again.

**Request**
```json
{"command":"SetTeamSwitchCooldown","version":2,"body":{"TeamSwitchTimer":10}}
```

**Returns**
- `200 OK` on success.

***

## Command Introspection

### `GetDisplayableCommands`
List commands recognized by the server.

**Request**
```json
{"command":"GetDisplayableCommands","version":2,"body":""}
```

**Returns**
```json
{ "entries": [ { "iD":"...", "friendlyName":"...", "isClientSupported":true }, ... ] }
```

---

### `GetClientReferenceData <Command>`
Describe a command’s UI text, description, and parameter schema.

**Request**
```json
{"command":"GetClientReferenceData","version":2,"body":"SetSectorLayout"}
```

**Returns**
```json
{
  "name":"SetSectorLayout",
  "text":"Set Sector Layout",
  "description":"Immediately restarts the match with the given sector layout",
  "dialogueParameters":[
    {"type":"Combo","name":"Sector 1","iD":"Sector_1","displayMember":"...","valueMember":"..."},
    ...
  ]
}
```

***

## Maps & Rotation

### `GetServerInformation: maprotation`
Get configured **rotation** (static order).

**Request**
```json
{"command":"GetServerInformation","version":2,"body":{"Name":"maprotation","Value":""}}
```

**Returns**
```json
{ "mAPS": [
  {"name":"...","gameMode":"Warfare","timeOfDay":"Day","iD":"utahbeach_warfare","position":1}
]}
```

---

### `GetServerInformation: mapsequence`
Get current **sequence** (may be shuffled).

**Request**
```json
{"command":"GetServerInformation","version":2,"body":{"Name":"mapsequence","Value":""}}
```

**Returns**
- Same shape as **maprotation**.

---

### `ChangeMap <MapName>`
Start a 60s countdown and load the target map (skips EoR).

**Request**
```json
{"command":"ChangeMap","version":2,"body":{"MapName":"utahbeach_warfare"}}
```

**Returns**
- `200 OK` on success.

**Notes**
- Not immediate; visible 60s countdown to players.

---

### `AddMapToRotation <MapName> <Index>`
Insert a map into the rotation at position `Index` (1-based).

**Request**
```json
{"command":"AddMapToRotation","version":2,"body":{"MapName":"utahbeach_warfare","Index":3}}
```

**Returns**
- `200 OK` on success.

---

### `RemoveMapFromRotation <Index>`
Remove map at `Index` from rotation.

**Request**
```json
{"command":"RemoveMapFromRotation","version":2,"body":{"Index":3}}
```

**Returns**
- `200 OK` on success.

---

### `AddMapToSequence <MapName> <Index>`
Insert a map into the sequence (the actual next maps list).

**Request**
```json
{"command":"AddMapToSequence","version":2,"body":{"MapName":"utahbeach_warfare","Index":2}}
```

**Returns**
- `200 OK` on success.

---

### `RemoveMapFromSequence <Index>`
Remove map at `Index` from sequence.

**Request**
```json
{"command":"RemoveMapFromSequence","version":2,"body":{"Index":2}}
```

**Returns**
- `200 OK` on success.

---

### `MoveMapInSequence <CurrentIndex> <NewIndex>`
Reorder maps in the sequence.

**Request**
```json
{"command":"MoveMapInSequence","version":2,"body":{"CurrentIndex":5,"NewIndex":2}}
```

**Returns**
- `200 OK` on success.

---

### `SetMapShuffleEnabled <Enable>`
Enable or disable shuffling of the **sequence**.

**Request**
```json
{"command":"SetMapShuffleEnabled","version":2,"body":{"Enable":true}}
```

**Returns**
- `200 OK` on success.

---

### `SetSectorLayout <Sector_1> <Sector_2> <Sector_3> <Sector_4> <Sector_5>`
Immediately restarts the match with the specified sector layout.

**Request**
```json
{"command":"SetSectorLayout","version":2,"body":{
  "Sector_1":"...", "Sector_2":"...", "Sector_3":"...", "Sector_4":"...", "Sector_5":"..."
}}
```

**Returns**
- `200 OK` on success.

**Notes / Warning**
- Use [`GetClientReferenceData("SetSectorLayout")`](#getclientreferencedata-command) to list valid sector names (`dialogueParameters` with `Sector_#` combos).

---

#### *(Helper)* `GetAvailableMaps`
Enumerate all maps supported by server-side UI for rotation/sequence operations.

**How**
- Call [`GetClientReferenceData("AddMapToRotation")`](#getclientreferencedata-command), read parameter `MapName.valueMember` (comma-separated).

---

#### *(Helper)* `GetAvailableSectorNames`
Enumerate valid sector names for the **current map**.

**How**
- Call [`GetClientReferenceData("SetSectorLayout")`](#getclientreferencedata-command) and read `Sector_1..Sector_5.valueMember` lists.

***

## Players

### `GetServerInformation: players`
Get detailed info for **all online players**.

**Request**
```json
{"command":"GetServerInformation","version":2,"body":{"Name":"players","Value":""}}
```

**Returns (excerpt)**
```json
{ "players":[{
  "name":"(WTH) Abu", "clanTag":"WTH", "iD":"7656...", "platform":"steam", "eosId":"...",
  "level":174, "team":1, "role":9, "platoon":"Able",
  "loadout":"NCO", "kills":5, "deaths":3,
  "scoreData":{"cOMBAT":50,"offense":0,"defense":40,"support":10},
  "worldPosition":{"x":1234.0,"y":5678.0,"z":90.0}
}]}
```

---

### `GetServerInformation: player`
Get detailed info for **one player** by ID (UID).

**Request**
```json
{"command":"GetServerInformation","version":2,"body":{"Name":"player","Value":"7656119..."}} 
```

**Returns**
- Same shape as single entry in **players** list.

---

### `MessagePlayer <PlayerId> <Message>`
Show a top-right message box to a specific player.

**Request**
```json
{"command":"MessagePlayer","version":2,"body":{"PlayerId":"7656119...","Message":"Read the rules, please."}}
```

**Returns**
- `200 OK` on success.

---

### `PunishPlayer <PlayerId> [Reason]`
Kill the player (optionally with a reason displayed).

**Request**
```json
{"command":"PunishPlayer","version":2,"body":{"PlayerId":"7656119...","Reason":"Teamkilling"}} 
```

**Returns**
- `200 OK` on success; may be interpreted as **false** in tooling if server returns status `500` (player not alive / not present).

**Note**
- See **Notes & Gotchas** on boolean casting for `kill_player`.

---

### `KickPlayer <PlayerId> <Reason>`
Kick a player with a displayed reason.

**Request**
```json
{"command":"KickPlayer","version":2,"body":{"PlayerId":"7656119...","Reason":"Language"}} 
```

**Returns**
- `200 OK` on success; may be interpreted as **false** by tooling when status `400` (player not found / already gone).

---

### `TemporaryBanPlayer` / `PermanentBanPlayer`
Ban player temporarily or permanently.

**Temporary Request**
```json
{"command":"TemporaryBanPlayer","version":2,"body":{
  "PlayerId":"7656119...","Duration":2,"Reason":"Toxicity","AdminName":"Some Admin"
}} 
```

**Permanent Request**
```json
{"command":"PermanentBanPlayer","version":2,"body":{
  "PlayerId":"7656119...","Reason":"Cheating","AdminName":"Some Admin"
}}
```

**Returns**
- `200 OK` on success.

---

### `RemoveTemporaryBan <PlayerId>`
Unban a **temporary** ban by player ID.

**Request**
```json
{"command":"RemoveTemporaryBan","version":2,"body":{"PlayerId":"7656119..."}}
```

**Returns**
- `200 OK` on success; tooling interprets status `400` as **false** (no temp ban).

---

### `RemovePermanentBan <PlayerId>`
Unban a **permanent** ban by player ID.

**Request**
```json
{"command":"RemovePermanentBan","version":2,"body":{"PlayerId":"7656119..."}}
```

**Returns**
- `200 OK` on success; tooling interprets status `400` as **false** (no perma ban).

---

#### *(Helper)* `UnbanPlayer`
Convenience behavior: call both `RemoveTemporaryBan` and `RemovePermanentBan` and return `true` if either succeeded.

---

### `ForceTeamSwitch <PlayerId> <ForceMode>`
Force a player to switch teams.

- `ForceMode`: `0` = **IMMEDIATE** (kills player if alive), `1` = **AFTER_DEATH**

**Request**
```json
{"command":"ForceTeamSwitch","version":2,"body":{"PlayerId":"7656119...","ForceMode":0}}
```

**Returns**
- `200 OK` on success; tooling interprets status `500` as **false** (could not switch).

---

### `RemovePlayerFromPlatoon <PlayerId> <Reason>`
Remove a player from their current squad (shown a message).

**Request**
```json
{"command":"RemovePlayerFromPlatoon","version":2,"body":{"PlayerId":"7656119...","Reason":"AFK"}} 
```

**Returns**
- `200 OK` on success.

---

### `DisbandPlatoon <TeamIndex> <SquadIndex> <Reason>`
Disband an entire squad (team + squad index).

**Request**
```json
{"command":"DisbandPlatoon","version":2,"body":{"TeamIndex":1,"SquadIndex":0,"Reason":"No SL"}} 
```

**Returns**
- `200 OK` on success.

***

## Admins & Permissions

### `GetAdminGroups`
List admin groups configured in server’s `AdminPermissions.ini`.

**Request**
```json
{"command":"GetAdminGroups","version":2,"body":""}
```

**Returns**
```json
{ "groupNames":["senior","camera","moderator","..."] }
```

---

### `GetAdminUsers`
List players with admin permissions (group & comment).

**Request**
```json
{"command":"GetAdminUsers","version":2,"body":""}
```

**Returns**
```json
{ "adminUsers":[{"userId":"7656...","group":"senior","comment":"(WTH) Abu"}, ...] }
```

---

### `AddAdmin <PlayerId> <AdminGroup> <Comment>`
Grant admin permissions to a player.

**Request**
```json
{"command":"AddAdmin","version":2,"body":{"PlayerId":"7656...","AdminGroup":"senior","Comment":"Abu"}} 
```

**Returns**
- `200 OK` on success.

---

### `RemoveAdmin <PlayerId>`
Revoke admin permissions from a player.

**Request**
```json
{"command":"RemoveAdmin","version":2,"body":{"PlayerId":"7656..."}} 
```

**Returns**
- `200 OK` on success.

***

## Bans & VIP

### `GetPermanentBans`
List permanent bans.

**Request**
```json
{"command":"GetPermanentBans","version":2,"body":""}
```

**Returns**
```json
{ "banList":[{"userId":"7656...","userName":"...","timeOfBanning":"...","durationHours":0,"banReason":"...","adminName":"..."}] }
```

---

### `GetTemporaryBans`
List temporary bans.

**Request**
```json
{"command":"GetTemporaryBans","version":2,"body":""}
```

**Returns**
- Same shape as **GetPermanentBans**, with non-zero `durationHours`.

---

### `AddVip <PlayerId> <Description>`
Add a VIP entry.

**Request**
```json
{"command":"AddVip","version":2,"body":{"PlayerId":"7656...","Description":"Frequent donor"}} 
```

**Returns**
- `200 OK` on success.

---

### `RemoveVip <PlayerId>`
Remove a VIP entry.

**Request**
```json
{"command":"RemoveVip","version":2,"body":{"PlayerId":"7656..."}} 
```

**Returns**
- `200 OK` on success.

---

### `SetVipSlotCount <Num>`
Set number of reserved VIP queue slots (server-side reserve).

**Request**
```json
{"command":"SetVipSlotCount","version":2,"body":{"VipSlotCount":5}} 
```

**Returns**
- `200 OK` on success.

***

## Auto-balance & Vote-kick

### `SetAutoBalanceEnabled <Enable>`
Enable/disable auto-balance logic.

**Request**
```json
{"command":"SetAutoBalanceEnabled","version":2,"body":{"Enable":true}} 
```

**Returns**
- `200 OK` on success.

---

### `SetAutoBalanceThreshold <AutoBalanceThreshold>`
Set max allowed team size delta **without** blocking joins.

**Request**
```json
{"command":"SetAutoBalanceThreshold","version":2,"body":{"AutoBalanceThreshold":2}} 
```

**Returns**
- `200 OK` on success.

**Note**
- Setting to `0` **does not** disable auto-balance; use `SetAutoBalanceEnabled` instead.

---

### `SetVoteKickEnabled <Enable>`
Enable/disable vote-kick system.

**Request**
```json
{"command":"SetVoteKickEnabled","version":2,"body":{"Enable":true}} 
```

**Returns**
- `200 OK` on success.

---

### `ResetVoteKickThreshold`
Restore default threshold curve.

**Request**
```json
{"command":"ResetVoteKickThreshold","version":2,"body":""}
```

**Returns**
- `200 OK` on success.

---

### `SetVoteKickThreshold <ThresholdValue>`
Define threshold curve as CSV pairs: `players,votes,players,votes,...`

**Request**
```json
{"command":"SetVoteKickThreshold","version":2,"body":{"ThresholdValue":"0,5,25,10,50,15"}} 
```

**Returns**
- `200 OK` on success.

***

## Match Rules

### `SetMatchTimer` / `RemoveMatchTimer`
Set or reset match duration **for a game mode** (future matches).

**Set**
```json
{"command":"SetMatchTimer","version":2,"body":{"GameMode":"Warfare","MatchLength":90}}
```

**Remove**
```json
{"command":"RemoveMatchTimer","version":2,"body":{"GameMode":"Offensive"}}
```

**Returns**
- `200 OK` on success.

---

### `SetWarmupTimer` / `RemoveWarmupTimer`
Set or reset warmup duration **for a game mode** (future matches).

**Set**
```json
{"command":"SetWarmupTimer","version":2,"body":{"GameMode":"Skirmish","WarmupLength":5}}
```

**Remove**
```json
{"command":"RemoveWarmupTimer","version":2,"body":{"GameMode":"Warfare"}}
```

**Returns**
- `200 OK` on success.

---

### `SetDynamicWeatherEnabled <MapId> <Enable>`
Toggle dynamic weather for a specific map (future matches; only where supported).

**Request**
```json
{"command":"SetDynamicWeatherEnabled","version":2,"body":{"MapId":"utahbeach","Enable":true}}
```

**Returns**
- `200 OK` on success.

***

## Logs

### `GetAdminLog <LogBackTrackTime> [Filters]`
Admin activity / moderation log entries within last N **seconds**.

**Request**
```json
{"command":"GetAdminLog","version":2,"body":{"LogBackTrackTime":600,"Filters":"kick,ban"}} 
```

**Returns**
```json
{ "entries":[ {"timestamp":"2025-08-30T20:51:02Z","message":"KICK: [...]"}, ... ] }
```

**Notes**
- `LogBackTrackTime` must be non-negative.
- `Filters` may be an empty string to include everything.

***

# JSON Schemas (Selected Responses)

> Shapes shown here are abbreviated for readability.

**Player**
```json
{
  "name":"string","clanTag":"string|null","iD":"string","platform":"steam|epic|xbl|psn|ps5|xsx","eosId":"string",
  "level":0,"team":0-6,"role":0-13,"platoon":"string|null","loadout":"string",
  "kills":0,"deaths":0,
  "scoreData":{"cOMBAT":0,"offense":0,"defense":0,"support":0},
  "worldPosition":{"x":-100000..100000,"y":-100000..100000,"z":float}
}
```

**Map Rotation Entry**
```json
{ "name":"string","gameMode":"id","timeOfDay":"Day|Night|...","iD":"LayerId","position":1 }
```

**Bans Entry**
```json
{ "userId":"string","userName":"string","timeOfBanning":"string","durationHours":int,"banReason":"string","adminName":"string" }
```

**Server Config**
```json
{ "serverName":"string","buildNumber":"string","buildRevision":"string","supportedPlatforms":["Steam","WinGDK","eos"],"passwordProtected":bool }
```

***

# Notes & Gotchas

- **Versioning**: All commands here use `"version": 2`.
- **Countdown on map change**: `ChangeMap` starts a ~60s countdown; it does not hard-swap immediately.
- **Sector layout**: Use `GetClientReferenceData("SetSectorLayout")` to retrieve valid sector names before calling `SetSectorLayout`.
- **Boolean-ish outcomes**: Some client libraries cast certain HTTP-like status codes to `False` instead of raising:
  - `PunishPlayer` / `ForceTeamSwitch`: status `500` → treated as `False` (e.g., already dead/not present/cannot switch).
  - `KickPlayer`, `RemoveTemporaryBan`, `RemovePermanentBan`: status `400` → treated as `False` (e.g., not found / not banned).
- **Auto-balance threshold**: Setting `AutoBalanceThreshold` to `0` does **not** disable auto-balance; use `SetAutoBalanceEnabled`.
- **Dynamic weather**: Only maps that support it will respond; others may no-op.
