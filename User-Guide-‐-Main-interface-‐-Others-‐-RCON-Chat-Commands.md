🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Others / [RCON Chat Commands](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Others-%E2%80%90-RCON-Chat-Commands)
***

You can run arbitrary RCON commands on chat messages

These commands can use parameters (either user-provided ones, or ones provided by the context, such as the player's ID (Steam/GamePass).

## Parameters

### Commands parameters

Each command entry has 5 main parameters :  
- the `words` that will trigger the command  
- the command's `description`  
- the API `commands` and their arguments  
- the `enabled` status
- the `conditions` that have to be met for the command to work

#### "words"
The word(s) the player has to enter in the chat to trigger the command.  
They must start either with a `!` or a `@` sign.  
```json
      "words": [
        "!switch",
        "@switch"
      ],
```

#### "description"
A short description of what the command does.  
It will be displayed in a message when the `describe_words` commands are entered.
```json
    "description": "Switch yourself in side",
```

#### "commands"
Can hold a list of commands that should be executed (in an undefined order).  

The syntax is the same as in autoSettings commands.  
See the API documentation (/api/get_api_documentation) for "auto_settings_capable" commands and their available parameters.  

Parameter values can have context parameters replace.  
Context parameters are things like `player_name` or `player_id` of the player issuing the command.

##### Example : `switch_player_now` API command and its `player_name` parameter
```json
        "commands": {

          "switch_player_now": {
            "player_name": "{player_name}"

          },
```

##### Example : `punish` API command and its `player_name`, `reason` and `by` parameters
```json
      "commands": {

        "punish": {
          "player_name": "{player_name}",
          "reason": "Fast redeploy",
          "by": "CRCON chat command"

        }

      },
```

#### "enabled"
Either `true`or `false`
```json
      "enabled": true,
```

#### "conditions"
The command(s) won't be executed if these aren't met.  
You can have multiple conditions (each one must be met for the command to be executed).  
Available conditions : `player_count`, `online_mods`, `ingame_mods`, `current_map`, `time_of_day`, `player_flags`, `player_id`.  
```json
      "conditions": {

        "player_flag": {
          "flags": [
            "👍"
          ]
        },

        "player_count": {
          "max": 49,
          "min": 0
        },

        "player_id": {
          "player_ids": [
            "765611...",
            "765612..."
          ]
        }

      },
```

### Full examples

### Switch
```json
    {
      "words": [
        "!switch"
      ],
      "description": "Switch yourself in side",
      "commands": {
        "switch_player_now": {
          "player_name": "{player_name}"
        }
      },
      "enabled": false,
      "conditions": {
        "player_flag": {
          "flags": [
            "👍"
          ]
        },
        "player_count": {
          "max": 49,
          "min": 0
        }
      }
    }
```


const RconChatCommandsNotes = `
  {
    "enabled": false,
  
    /* A list of commands, their trigger words, the rcon commands to execute and a description */
    "command_words": [
      {
        /* Only ! or @ are valid command prefixes */
        "words": [
          "!switch",
          "@switch"
        ],
        /* Can hold a list of commands that should be executed (in an undefined order). The syntax is the same as in AutoSettings commands. */
        "commands": {
          "switch_player_now": {
            /* Parameters of the command to execute, see the API documentation (/api/get_api_documentation) for possible parameters */
            /* Parameter values can have context parameters replace. Context parameters are things like player_name or player_id of the player issuing the command. */
            "player_name": "{player_name}"
          }
        },
        /* Whether the command is enabled or not (true == enabled) */
        "enabled": false,
        /* A short description of what the command does for the 'describe_words' commands */
        "description": "Switch yourself in side"
      },
      {
        "words": [
          "!admin"
        ],
        "message": null,
        "command": {
          "add_admin": {
            "role": "junior",
            "player_id": "{player_id}",
            "description": "{player_name}"
          }
        },
        "enabled": false,
        "description": "Add yourself to admin cam list"
      }
    ],
    /* A list of commands that will send a description of all commands to the player */
    "describe_words": [
      "!help",
      "@help"
    ]
  }
  `

(wip)