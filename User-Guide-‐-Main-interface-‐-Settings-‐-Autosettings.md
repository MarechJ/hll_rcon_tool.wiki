🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Settings / [Autosettings](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Settings-%E2%80%90-Autosettings)
***

# Table of Contents

- [Table of Contents](#table-of-contents)
- [User Guide : Autosettings](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Settings-%E2%80%90-Autosettings#user-guide--autosettings)
    - [What it is and what it is for](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#what-it-is-and-what-it-is-for)
    - [Main structure](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#main-structure)
        - [Defaults](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#defaults)
        - [Rules (commands and conditions)](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#rules-commands-and-conditions)
            - [Conditions](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#conditions)
            - [Using the 'not' parameter](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#using-the-not-parameter)
            - [Syntax](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#syntax)
    - [Uses cases](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#uses-cases)
        - [Map rotation based on the number of players (seed)](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#map-rotation-based-on-the-number-of-players-seed)
        - [Map rotation based on time of day](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#map-rotation-based-on-time-of-day)
        - [Map rotation based on number of players + time of day](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#map-rotation-based-on-number-of-players--time-of-day)
        - [Votemap whitelist](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#votemap-whitelist)
    - [Flow chart](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#flow-chart)

# User Guide : Autosettings

## What it is and what it is for

Autosettings contains a set of parameters and commands that will be automatically applied when defined conditions are met.

They're able to change almost any setting in CRCON.  
(You can see the "auto_settings_capable" endpoints on the `/api/get_api_documentation` endpoint).

If enabled in [Services](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#manage-services), autosettings will always have the precedence over whatever you've manually set in the main [Settings](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings) page.

They're stored as a unique text string that must obey the JSON syntax.  
As the text could be quite large, we advise you use a JSON syntax verifier when editing it.  
For example : [https://jsonlint.com/](https://jsonlint.com/).  
The CRCON interface won't let you save your autosettings if they contain any syntax error.

## Main structure

The set has two main branches :
- [defaults](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#defaults) parameters ;
- [rules](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-:-Autosettings#rules-commands-and-conditions), containing commands to be executed when various conditions are met.

Here is a blank autosettings set, with the empty main branches :  
```json
{
  "always_apply_defaults": true,
  "can_invoke_multiple_rules": true,
  "defaults": {},
  "rules": [],
  "_available_commands": {},
  "_available_conditions": {}
}
```
- `always_apply_defaults` (true/false) defines if the default parameters values are to be applied before any rule applying.  
- `can_invoke_multiple_rules` (true/false) allows multiple rules to be applied when their conditions are met.  
If set to `false`, only the first rule whose conditions are met is applied.  
If set to `true`and different rules conditions are met, it will apply their commands.  
Note : if the same command is present in different met conditions, the last occurence will get over the others.
- `_available_commands` and `_available_conditions` may contain templates. These aren't used for real and can stay empty.

### Defaults

Here you can define the default parameters settings that will be applied on your game server.

We usually find here the main [server parameters](https://github.com/MarechJ/hll_rcon_tool/wiki/Settings-%E2%80%90-Settings#server-parameters) values that should be applied at all time :
- Max queue length ;
- Auto balance enabled ;
- Autobalance threshold ;
- Maximum ping (ms) ;
- Vip slots ;
- Vote kick threshold.

To define a parameter, you have to put its corresponding API command in the "defaults" branch.

ie : if you want to set a "Max queue length" of 6 : 
```json
{
  "always_apply_defaults": true,
  "can_invoke_multiple_rules": true,
  "defaults": {

    "set_queue_length": {
      "value": 6
    } 

  },
  "rules": [],
  "_available_commands": {},
  "_available_conditions": {}
}
```

Here is an usual set of "defaults" commands : 
```json
{
  "always_apply_defaults": true,
  "can_invoke_multiple_rules": true,
  "defaults": {

    "set_profanities": {
      "profanities": [
        "f-word",
        "n-word"
      ]
    },
    "set_queue_length": {
      "value": 6
    },
    "set_vip_slots_num": {
      "value": 1
    },
    "set_max_ping_autokick": {
      "max_ms": 600
    },
    "set_autobalance_enabled": {
      "value": true
    },
    "set_map_shuffle_enabled": {
      "enabled": false
    },
    "set_autobalance_threshold": {
      "max_diff": 2
    }

  },
  "rules": [],
  "_available_commands": {},
  "_available_conditions": {}
}
```

### Rules (commands and conditions)

Now we've set the "defaults" parameters, it's time to unleash the real power of autosettings !

A "rule" is a set of "commands" that will be applied when defined "conditions" are met.

#### Conditions

Different conditions are available : 
- `player_count` : the number of connected players, expressed from a "min" and a "max".  
  You can invert the condition using the "not" parameter.
  ```json
  "player_count": {
    "min": 0,
    "max": 39,
    "not": false
  }
  ```
- `online_mods` : the number of moderators logged in a CRCON session, expressed from a "min" and a "max".  
  You can invert the condition using the "not" parameter.
  ```json
  "online_mods": {
    "min": 0,
    "max": 5,
    "not": false
  }
  ```
- `ingame_mods` : the number of moderators connected on server, expressed from a "min" and a "max".  
  You can invert the condition using the "not" parameter.
  ```json
  "ingame_mods": {
    "min": 0,
    "max": 5,
    "not": false
  }
  ```
- `current_map` : a list of maps in which we'll search for the current one.  
  You can invert the condition using the "not" parameter.
  ```json
  "current_map": {
    "maps": [
      "stmariedumont_warfare",
      "carentan_warfare"
    ],
    "not": false
  }
  ```  
- `time_of_day` : a time period, expressed from a "min" and a "max" hour.
  You can invert the condition using the "not" parameter.
  ```json
  "time_of_day": {
    "min": "00:00",
    "max": "24:00",
    "timezone": "UTC",
    "not": false
  }
  ```
  You'll find your timezone code here : [https://utctime.info/timezone/](https://utctime.info/timezone/)

#### Using the `not` parameter

Each condition can be inverted with the special parameter `"not": true`.  
The main use of it is for the `time_of_day` condition.

For example :  
You want to set some parameters during night hours (10pm to 5am).  
As you can't set a `min` value higher than the `max` value, you can't define such a condition : 
```json
(this one won't work)
"time_of_day": {
  "min": "22:00",
  "max": "5:00",
  "timezone": "UTC"
}
```

So, here comes `not` to the rescue :  
We define the "other part" of the day (5am to 10pm), then invert it, making it "10pm to 5am" :  
```json
"time_of_day": {
  "min": "5:00",
  "max": "22:00",
  "timezone": "UTC",
  "not": true
}
```

#### Syntax

To define a ruleset, you have to put its corresponding commands and conditions in the "rules" branch.

ie :  
You want to set your "Idle autokick" time to 0 when there is less than 40 players connected.
```json
{
  "always_apply_defaults": false,
  "can_invoke_multiple_rules": true,
  "defaults": {

    "set_idle_autokick_time": {
      "minutes": 10
    }

  },
  "rules": [

    { <-- open a ruleset
      "commands": { <-- open a commands set

        "set_idle_autokick_time": {
          "minutes": 0
        }

      }, <-- close the commands set
      "conditions": { <-- open a conditions set

        "player_count": {
          "max": 39,
          "min": 0
        }

      } <-- close the conditions set
    } <-- close the ruleset

  ],
  "_available_commands": {},
  "_available_conditions": {}
}
```
(delete the red comments if you intend to use this as a template)

As you can define multiple rules, be careful about overlapping conditions.  
If, for example, you set two rules, with these conditions :  
- Rule 1 : "if `player_count` is 0 < x < 50, set the parameter value to x" ;  
- Rule 2 : "if `player_count` is 40 < x < 100, set the parameter value to y".

...Your two rules conditions will be met when `player_count` is 41 <= x <= 49.  
During that time, if you set `can_invoke_multiple_rules` to `true`, the second rule will prevail (value = y).  
if you set `can_invoke_multiple_rules` to `false`, only the first rule will be applied (value = x).

## Uses cases

### Map rotation based on the number of players (seed)
As you're trying to seed your server up to 40 players :  
- you do not want the "hard" maps to appear ;
- you do not want the idle players to be kicked ;
- you want to allow the players to change team every 5 min ;
- you want a broadcast message to remind the server is in seed time.

So you either can : 
- **(method 1)** set 2 rulesets : 
  - one for 0-39 players ingame ;
  - another one for 40-100 players ingame.
- **(method 2)** set defaults to the "seeded" conditions and one ruleset that will prevail the defaults if there is less than 40 players ingame.

**Method 1**

```json
{
  "always_apply_defaults": false,
  "can_invoke_multiple_rules": false,
  "defaults": {
    "set_queue_length": {
      "value": 6
    },
    "set_vip_slots_num": {
      "value": 1
    },
    "set_max_ping_autokick": {
      "max_ms": 600
    },
    "set_autobalance_enabled": {
      "value": true
    },
    "set_map_shuffle_enabled": {
      "enabled": false
    },
    "set_autobalance_threshold": {
      "max_diff": 2
    }
  },
  "rules": [
    {
      "commands": {
        "set_maprotation": {
          "map_names": [
            "stmariedumont_warfare",
            "stmereeglise_warfare",
            "carentan_warfare"
          ]
        },
        "set_idle_autokick_time": {
          "minutes": 0
        },
        "set_team_switch_cooldown": {
          "minutes": 5
        },
        "set_broadcast": {
          "message": "The server is seeding until 40 players are connected."
        }
      },
      "conditions": {
        "player_count": {
          "max": 39,
          "min": 0
        }
      }
    },
    {
      "commands": {
        "set_maprotation": {
          "map_names": [
            "elalamein_warfare",
            "foy_warfare",
            "kursk_warfare"
          ]
        },
        "set_idle_autokick_time": {
          "minutes": 10
        },
        "set_team_switch_cooldown": {
          "minutes": 10
        }
      },
      "conditions": {
        "player_count": {
          "max": 100,
          "min": 40
        }
      }
    }
  ],
  "_available_commands": {},
  "_available_conditions": {}
}
```

**Method 2**

```json
{
  "always_apply_defaults": false,
  "can_invoke_multiple_rules": false,
  "defaults": {
    "set_queue_length": {
      "value": 6
    },
    "set_vip_slots_num": {
      "value": 1
    },
    "set_max_ping_autokick": {
      "max_ms": 600
    },
    "set_autobalance_enabled": {
      "value": true
    },
    "set_map_shuffle_enabled": {
      "enabled": false
    },
    "set_autobalance_threshold": {
      "max_diff": 2
    },
    "set_maprotation": {
      "map_names": [
        "elalamein_warfare",
        "foy_warfare",
        "kursk_warfare"
      ]
    },
    "set_idle_autokick_time": {
      "minutes": 10
    },
    "set_team_switch_cooldown": {
      "minutes": 10
    }
  },
  "rules": [
    {
      "commands": {
        "set_maprotation": {
          "map_names": [
            "stmariedumont_warfare",
            "stmereeglise_warfare",
            "carentan_warfare"
          ]
        },
        "set_idle_autokick_time": {
          "minutes": 0
        },
        "set_team_switch_cooldown": {
          "minutes": 5
        },
        "set_broadcast": {
          "message": "The server is seeding until 40 players are connected."
        }
      },
      "conditions": {
        "player_count": {
          "max": 39,
          "min": 0
        }
      }
    }
  ],
  "_available_commands": {},
  "_available_conditions": {}
}
```

### Map rotation based on time of day
You'd like to have a different map set during night hours
```json
{
  "always_apply_defaults": false,
  "can_invoke_multiple_rules": false,
  "defaults": {
    "set_maprotation": {
      "map_names": [
        "elalamein_warfare",
        "foy_warfare",
        "kursk_warfare"
      ]
    },
    "set_broadcast": {
      "message": "Day time map rotation"
    }
  },
  "rules": [
    {
      "commands": {
        "set_maprotation": {
          "map_names": [
            "stmariedumont_warfare",
            "stmereeglise_warfare",
            "carentan_warfare"
          ]
        },
        "set_broadcast": {
          "message": "Night time map rotation"
        }
      },
      "conditions": {
        "time_of_day": {
          "min": "5:00",
          "max": "22:00",
          "timezone": "UTC",
          "not": true
        }
      }
    }
  ],
  "_available_commands": {},
  "_available_conditions": {}
}
```

### Map rotation based on number of players + time of day
You'd like to have a different map set during night hours, and also according to the number of players.  
So, that would give something like : 
 - "Easy" maps during night hours" ;
 - "Easy + hard maps during day time" ;
 - "Skirmish maps if there's less than 40 players, whatever the time".
```json
{
  "always_apply_defaults": false,
  "can_invoke_multiple_rules": true,
  "defaults": {
    "set_maprotation": {
      "map_names": [
        "stmariedumont_warfare",
        "stmereeglise_warfare",
        "carentan_warfare",
        "elalamein_warfare",
        "foy_warfare",
        "kursk_warfare"
      ]
    }
  },
  "rules": [
    {
      "commands": {
        "set_maprotation": {
          "map_names": [
            "stmariedumont_warfare",
            "stmereeglise_warfare",
            "carentan_warfare"
          ]
        },
        "set_broadcast": {
          "message": "Night time map rotation"
        }
      },
      "conditions": {
        "time_of_day": {
          "min": "5:00",
          "max": "22:00",
          "timezone": "UTC",
          "not": true
        }
      }
    },
    {
      "commands": {
        "set_maprotation": {
          "map_names": [
            "mortain_skirmish_day",
            "mortain_skirmish_overcast",
            "SMDM_S_1944_Day_P_Skirmish",
            "SMDM_S_1944_Night_P_Skirmish",
            "SMDM_S_1944_Rain_P_Skirmish"
          ]
        },
        "set_broadcast": {
          "message": "Less than 40 players ingame - Only skirmish maps"
        }
      },
      "conditions": {
        "player_count": {
          "max": 39,
          "min": 0
        }
      }
    }
  ],
  "_available_commands": {},
  "_available_conditions": {}
}
```

### Votemap whitelist
CRCON allows the players to choose the next map to be played.  

Unfortunately, as of v15.2 of the game, this feature is only available to PC (Steam / GamePass) users, as it requires keyboard inputs.

A game server can either run a maps rotation, or offer the players to choose the next map they'll be playing on.  
You CAN'T mix map rotation and votemap : enabling votemap will erase your defined rotations.

You first have to enable and tune the [Votemap feature in the Map manager](https://github.com/MarechJ/hll_rcon_tool/wiki/Map-manager#votemap).  
Then you'll have to decide what will be the available maps in a "whitelist".

Starting from CRCON version >= 10.4.0, you can define whitelists from the UI.

If you're using a CRCON version < 10.4.0, whitelists can only be defined via autosettings.

Defining a whitelists in autosettings is similar as map rotation lists :  
You have to set them in "commands" parts, like this :
```json
"set_votemap_whitelist": {
  "map_names": [
    "carentan_warfare",
    "stmariedumont_warfare",
    "stmereeglise_warfare"
  ]
}
```
You can have different whitelists according to different rules conditions, exactly as map rotations.

## Flow chart
![autosettings_flow](https://github.com/user-attachments/assets/4e893368-b498-4361-a160-d21d1a7fefc9)
