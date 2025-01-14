🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Others / [Chat Commands](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-Chat-Commands)
***

![image](https://github.com/user-attachments/assets/b7090586-62b7-473d-bc8c-d98c7e030178)

Create your own custom chat commands from a (limited but will grow in the future) set of infos.

> [!NOTE]  
> Unfortunately, as of v15.2 of the game, this feature is only available to PC (Steam / GamePass / Epic Games) users, as it requires keyboard inputs.

- Command words must start with either a `!` or `@` character : `!word` or `@word`
- `?word` is automatically available and will describe the command when triggered

Chat commmands are in the form below, the `message` is what will be sent to the player in game and the `description` will be used when the command is described with either `?` or one of the configured `describe_words`.

**The message variables** must be enclosed in brackets like `{last_nemesis_weapon}` and you can only use those from [the list below](#available-variables).

## Example (CODE view)

```json
{
  "command_words": [
    {
      "words": [
        "!die"
      ],
      "description": "Affiche le nom de la dernière personne qui t'a tué(e).\n",
      "message": "(Message automatique)\n\nTu viens d'être tué(e) par\n{last_nemesis_name}\n\nqui a utilisé\n{last_nemesis_weapon}"
    },
    {
      "words": [
        "!discord"
      ],
      "description": "Affiche l'adresse du serveur Discord LvL.\n",
      "message": "(Message automatique)\n\nTu veux entrer dans la team ?\nActiver un VIP ?\nSuggérer une idée ?\nNous dire qu'on est les meilleurs ?\n\nRetrouve-nous\nsur le serveur Discord\nLes Vieux Loups [LvL]\n\n{discord_invite_url}"
    },
    {
      "words": [
        "!kill"
      ],
      "description": "Affiche le nom de ta dernière victime.\n",
      "message": "(Message automatique)\n\nTa dernière victime :\n{last_victim_name}\n\nTu l'as tuée avec\n{last_victim_weapon}"
    },
    {
      "words": [
        "!règles",
        "!régles",
        "!regles"
      ],
      "description": "Affiche les règles en vigueur sur le serveur.\n",
      "message": "(Message automatique)\n\n────┤ OBLIGATOIRES ├────\nCourtoisie, communication,\ncache-map (streamers).\nLvl min. : commandant 85,\nreco 60, chef de char 40, équipier de char 30, SL 20\n\n─────┤ INTERDITS ├─────\nTK (+revenge), glitch,\nsquad fermée.\nLe spawnkilling est autorisé\n(même dans les HQ).\n\n──┤ INTERDITS EN SEED (<40) ├──\naller en zone rouge au-delà du 3e point,\ndétruire les garnies ennemies en zone rouge au-delà du 3e point (même à la roquette/satchel depuis la zone centrale),\nartillerie, blindés, reco, bombings\n(mitraillages et frappes de précision\nsont autorisés)."
    },
    {
      "words": [
        "!rules"
      ],
      "description": "Displays the server's rules.\n",
      "message": "(Message automatique)\n\n────┤ MANDATORY ├────\nPoliteness, fair play, communication,\nmap cache (streamers).\nLvl min. : commander 85,\nreco 60, armor officer 40, armor crew 30, SL 20\n\n─────┤ FORBIDDEN ├─────\nTK (+revenge), glitch,\nlocked squad.\nSpawnkilling allowed\n(even in HQs).\n\n─┤ FORBIDDEN WHILE SEEDING (<40) ├─\nGo beyond the 3rd point,\ndestroying garrisons beyond the central zone (including using a bazooka/satchel from the central zone),\nartillery, armor, reco, bombings\n(straffing runs and precision strikes\nare allowed)."
    },
    {
      "words": [
        "!seed"
      ],
      "description": "Affiche le rappel du nombre de joueurs pour activer ou non le seed.\n",
      "message": "(Message automatique)\n\nLe serveur est en seed\ntant qu'il n'y a pas\n40 joueurs connectés.\n\nIl n'est PLUS en seed\nà partir de 40 joueurs connectés.\n Ex. : 20-20, 21-19 ou 22-18"
    },
    {
      "words": [
        "!vip"
      ],
      "description": "Affiche ton statut VIP.\n",
      "message": "(Message automatique)\n\nVIP actif ? :\n{vip_status}\n\nExpiration :\n{vip_expiration}"
    },
    {
      "words": [
        "!wik"
      ],
      "description": "Displays your last victim's name.\n",
      "message": "(Message automatique)\n\nYou've just killed by\n{last_victim_name}\n\nusing a\n{last_victim_weapon}"
    },
    {
      "words": [
        "!wkm"
      ],
      "description": "Displays your last killer name and weapon.\n",
      "message": "(Message automatique)\n\nYou've just been killed by\n{last_nemesis_name}\n\nusing a\n{last_nemesis_weapon}"
    }
  ],
  "enabled": true,
  "describe_words": [
    "!help",
    "!info",
    "!aide"
  ]
}
```

* If you configure one or more describe_words (these also must start with either ! or @), and you have set a description for each of your command_words, it will message the player with all of your configured commands and their descriptions.

## Available variables
```
player_name 
player_steam_id_64

last_victim_name
last_victim_steam_id_64
last_victim_weapon

last_nemesis_name
last_nemesis_steam_id_64
last_nemesis_weapon

last_tk_victim_name
last_tk_victim_steam_id_64
last_tk_victim_weapon

last_tk_nemesis_name
last_tk_nemesis_steam_id_64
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