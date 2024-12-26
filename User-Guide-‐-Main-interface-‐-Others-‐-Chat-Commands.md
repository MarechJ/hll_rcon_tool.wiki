🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Others / [Chat Commands](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Chat-Commands)
***

Create your own custom chat commands from a (limited but will grow in the future) set of info.

> NOTE  
Unfortunately, as of v15.2 of the game, this feature is only available to PC (Steam / GamePass) users, as it requires keyboard inputs.

- Command words must start with either a `!` or `@` character : `!word` or `@word`
- `?word` is automatically available and will describe the command when triggered

Chat commmands are in the form below, the `message` is what will be sent to the player in game and the `description` will be used when the command is described with either `?` or one of the configured `describe_words`.

**The message variables** must be enclosed in brackets like `{last_nemesis_weapon}` and you can only use those from the list below.

(a partially snipped example of a specific configured chat command word)
```json
{
  "words": [
    "!wkm",
    "@wkm"
  ],
  "message": "You were last killed by {last_nemesis_name} with {last_nemesis_weapon}",
  "description": "Who killed me"
}
```

* If you configure one or more describe_words (these also must start with either ! or @), and you have set a description for each of your command_words, it will message the player with all of your configured commands and their descriptions.

## What variables are available?
At the moment you can use any of these and this will be expanded in the future

```
player_name 
player_steam_id_64
last_victim_steam_id_64
last_victim_name
last_nemesis_steam_id_64
last_nemesis_name
last_victim_weapon
last_nemesis_weapon
last_tk_victim_steam_id_64
last_tk_victim_name
last_tk_victim_weapon
last_tk_nemesis_steam_id_64
last_tk_nemesis_name
last_tk_nemesis_weapon
vip_status
vip_expiration
server_name
server_short_name
discord_invite_url
admin_ping_trigger_words
num_online_mods
num_ingame_mods
next_map
map_rotation
top_kills_player_name
top_kills_player_score
top_kill_streak_player_name
top_kill_streak_player_score
```