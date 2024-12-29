🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Others / [CRCON Settings](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-CRCON-Settings)
***

## Short Name
This is the name CRCON will use to help you identify your game server in different places (mainly : logs).  
Prefer a short, simple string, with no space or special characters in it.  
ie : if your first (or only) server's name is "The mighty battlefield", you may use something like "tmb_1".
```json
  "short_name": "server_1",
```

## Server Url
This **MUST** be the URL that links to your CRCON's private UI
```json
  "server_url": "http://123.123.123.123:8010/",
```

## Discord Invite Url
You can enter any URL leading to your clan's web/Discord/anything server
```json
  "discord_invite_url": "https://discord.gg/myclan",
```

## Lock Stats API
Enabling this will forbid any access to the CRCON's public UI (stats page).  
Note it will break the tools that use it. [Scorebot](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Scorebot) is one of these.  
Default : `false`
```json
  "lock_stats_api": false,
```

## Broadcast Unbans
This option, when turned on, will forward the unban to all your servers.  
When it's off, unbanning a player will only apply on the server where the command was received.
```json
  "broadcast_unbans": false,
```

## Live Stats Refresh Seconds

## Live Stats Refresh Current Game Seconds

## Windows Store Players

### "enabled"

### "action"

### "player_message"

### "audit_message"

### "audit_message_author"

### "temp_ban_length_hours"

## Message Enhancements

### "enabled"

### "message_header"

### "message_footer"