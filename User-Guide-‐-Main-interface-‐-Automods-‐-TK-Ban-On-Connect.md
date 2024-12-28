🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Automods / [TK Ban On Connect](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-TK-Ban-On-Connect)
***

This allows to automatically blacklist the players that only do teamkills when entering a game.

## Enabled

## Message
The message the player will get when kicked/banned by the blacklist.
```json
  "message": "You can't play on this server\nbecause you have intentionnaly teamkilled people the last time you have played on it.",
```

## Author Name
This is the blaklisting's author name.  
Default : `TK Ban On Connect`
```json
  "author_name": "TK Ban On Connect",
```

## Blacklist Id
The ID of the blacklist the players will be sent to.  
Default : `0` (the default and always available blacklist)
```json
  "blacklist_id": 0,
```

## Ban Duration
The time the player will be banned.  
Note : all lines add up. So setting `"days": 1` and `"weeks": 1` means 8 days.  
Default : all vaules to `0` (no expiration - permanently blacklisted)  
```json
  "ban_duration": {
    "minutes": 0,
    "hours": 0,
    "days": 0,
    "weeks": 0,
    "years": 0
  },
```