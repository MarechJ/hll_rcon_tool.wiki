# Table of Contents
- [Table of Contents](#table-of-contents)
- [CRCON API](#crcon-api)
  * [CRCON API Endpoint Documentation](#crcon-api-endpoint-documentation)
- [Accessing CRCON API](#accessing-crcon-api)
  * [Curl Example](#curl-example)
  * [Python Example](#python-example)
- [API Browser Tools](#api-browser-tools)

# CRCON API
There is an API for CRCON available at ```http://(your VPS IP):8010/api/```

## CRCON API Endpoint Documentation
You'll find a list of endpoints and related documentation at ```http://(your VPS IP):8010/api/get_api_documentation```

# Generation API Token
You can generate an API token through the Admin interface at Login to the Admin interface at `http://(your VPS IP):8010/admin`

> [!NOTE]  
> You don't have to create a user, you can use the admin account. However, if you wish to control an API key's permissions, you need to create a user and apply those permissions to the user and then generate an API key for the user.

## Create User
Create new User with permissions you wish for the API key to have.

1. Login to the Admin interface at ```http://(your VPS IP):8010/admin```
2. Click '+Add' next to users
> <img src="https://private-user-images.githubusercontent.com/345869/311334810-c17d3a3a-0932-4ebf-b4e3-6fc03c318e7c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDk5MjQyNTEsIm5iZiI6MTcwOTkyMzk1MSwicGF0aCI6Ii8zNDU4NjkvMzExMzM0ODEwLWMxN2QzYTNhLTA5MzItNGViZi1iNGUzLTZmYzAzYzMxOGU3Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMwOFQxODUyMzFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zYmRmOGUwNTQxNjA2MTJjOGQzNGM2ODhjNjA3NTMyZTZiNTA2MTZjYmM2OGJmNjFkYzBkOWI3YTQwMDFmNjQzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.IwuX8SuzfER4PUknPXRIj-1Fqo0rkAkNbsv5UwupAEQ" width="300">
3. Enter Username and Password and Click `Save and continue editing`
  * The password can be random and forgotten, SteamID not required.
4. Ensure that the account has the `Active` checkbox checked.
> <img src="https://private-user-images.githubusercontent.com/345869/311335650-b0106da3-1ae7-45cd-834c-30ee102c07b9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDk5MjQyNTEsIm5iZiI6MTcwOTkyMzk1MSwicGF0aCI6Ii8zNDU4NjkvMzExMzM1NjUwLWIwMTA2ZGEzLTFhZTctNDVjZC04MzRjLTMwZWUxMDJjMDdiOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMwOFQxODUyMzFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xMWQyOWVkY2RiM2U3Y2VhNDc0MGM3YTY4ZmI2NjQ5ZTAwNzQ1ZDc5NTUzYzUxYjc1M2E0NWY4N2Y2NjM2MmNkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.-AXPVov6EFHH2JYujjp3g-QkuCbNNSDO4588otENiFw" width="400">
5. Provide Permission to User via Permissions
  * You can give specific permissions to each user via the Permissions Section or Groups.
> <img src="https://private-user-images.githubusercontent.com/345869/311336120-7f8d4ecf-bee6-4402-b2a3-20a61bd9ccfd.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDk5MjQyNTEsIm5iZiI6MTcwOTkyMzk1MSwicGF0aCI6Ii8zNDU4NjkvMzExMzM2MTIwLTdmOGQ0ZWNmLWJlZTYtNDQwMi1iMmEzLTIwYTYxYmQ5Y2NmZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMwOFQxODUyMzFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xNWY3MjliZTZhYWRkYTYwMWQzZTg4NDZkZjk1YjNjMmJhN2Q4NmE2NzNkZDkyODk5ODMxNDVhOGUxZGVjMmNjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.7hFQMccu0hA4r0bHowysjmoCkRtrUwLQVyDJ0wSc9NE" width="500">
> <img src="https://private-user-images.githubusercontent.com/345869/311335876-67b5b5da-a5ce-451b-9d0e-918be0b2be50.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDk5MjQyNTEsIm5iZiI6MTcwOTkyMzk1MSwicGF0aCI6Ii8zNDU4NjkvMzExMzM1ODc2LTY3YjViNWRhLWE1Y2UtNDUxYi05ZDBlLTkxOGJlMGIyYmU1MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMwOFQxODUyMzFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jZDM3MmUzMWRmZTg3OTAxZGIyYTliMTcwMmM5YWFmMjc2OTYyMTcwZTE5MWUwNDNiZTI3OTBhYzk2OGEzYzlhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.BuxG6SnuBGw8PY8vnjmvNTFKup_9Vwy_roJOgoW1RvI" width="500">

## Create API Key
1. Login to the Admin interface at ```http://(your VPS IP):8010/admin```
2. Click `+Add` next to `Django API Keys`
> ![image](https://github.com/MarechJ/hll_rcon_tool/assets/345869/db80a036-192c-4a12-8a4f-08e67dfd2e29)
> [!IMPORTANT]  
> The next step the API key will be provided, make sure you copy this down and save it. You will not see it again.

3. Fill out API Details and click `Save`
  * Select the User for the API Key.
  * Add Notes (great for tracking API keys)
  > <img src="https://github.com/MarechJ/hll_rcon_tool/assets/345869/70a76404-c235-4c60-9e96-fe51c01e0014" width="500">

# Accessing CRCON API
You can access them through the various endpoints available at ```http://(your VPS IP):8010/api/``` most of which require authentication.

You must generate an API token through the [CRCON Admin interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Admin-Interface).

## Curl Examples
### Get Current Map Rotation
```curl https://(your VPS IP):8010/api/get_map_rotation -H "Authorization: Bearer <django-api-token>"```
### Get Historical Logs
```curl -X POST https://(your VPS IP):8010/api/get_historical_logs -H "Authorization: Bearer <django-api-token>" -d '{"log_type":"KILL", "limit":9999}'```
### Get Game State (hll_seed_vip)
```curl -X POST https://(your VPS IP):8010/api/get_gamestate -H "Authorization: Bearer <django-api-token>"```

## Python Example
```
import requests

headers = {
    "Authorization": "bearer 12345678-your-api-token-123456789",
    "Connection": "keep-alive",
    "Content-Type": "application/json"
}

data_request={
    "player": "ThisGuy",
    "steam_id_64": "765611981123456952",
    "message": "test"
}

foo = requests.post("http://(your VPS IP):8010/api/do_message_player", data=json.dumps(data_request), headers=headers)
```

# API Browser Tools
* [Postman](https://www.postman.com/)

# CRCON API FAQ
## Why do some endpoints require POST versus GET (eg. /api/get_map_rotation)?

From emathey on Discord
```
I believe it is currently coded to only accept POST requests because historically that's what it's accepted, on an unreleased branch it accepts both
```

# API Documentation 03-07-2024
The following is the output of the /get_api_documentation
```
{
  "result": [
    {
      "endpoint": "async_upload_vips",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "async_upload_vips_result",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "blacklist_player",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "clear_cache",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "date_scoreboard",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_admin_pings_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_audit_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_auto_broadcasts_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_auto_mod_level_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_auto_mod_no_leader_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_auto_mod_seeding_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_auto_mod_solo_tank_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_camera_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_camera_notification_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_chat_commands_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_chat_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_expired_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_kills_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_log_line_webhook_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_name_kick_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_rcon_connection_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_rcon_server_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_real_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_scorebot_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_server_name_change_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_standard_broadcast_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_standard_punishments_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_standard_welcome_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_steam_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_tk_ban_on_connect_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_vac_game_bans_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_votekick_autotoggle_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_votemap_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "describe_watchlist_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_add_admin",
      "arguments": {
        "steam_id_64": {
          "default": null,
          "annotation": null
        },
        "role": {
          "default": null,
          "annotation": null
        },
        "name": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_add_map_to_rotation",
      "arguments": {
        "map_name": {
          "default": null,
          "annotation": null
        },
        "after_map_name": {
          "default": "None",
          "annotation": "str | None"
        },
        "after_map_name_number": {
          "default": "None",
          "annotation": "int | None"
        }
      },
      "return_type": "None",
      "doc_string": null
    },
    {
      "endpoint": "do_add_map_to_whitelist",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_add_maps_to_rotation",
      "arguments": {
        "maps": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "typing.Literal['SUCCESS']",
      "doc_string": null
    },
    {
      "endpoint": "do_add_maps_to_whitelist",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_add_vip",
      "arguments": {
        "name": {
          "default": null,
          "annotation": null
        },
        "steam_id_64": {
          "default": null,
          "annotation": null
        },
        "expiration": {
          "default": "",
          "annotation": "<class 'str'>"
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": "Adds VIP status on the game server and adds or updates their PlayerVIP record."
    },
    {
      "endpoint": "do_ban_profanities",
      "arguments": {
        "profanities": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_kick",
      "arguments": {
        "player": {
          "default": null,
          "annotation": null
        },
        "reason": {
          "default": null,
          "annotation": null
        },
        "by": {
          "default": null,
          "annotation": null
        },
        "steam_id_64": {
          "default": "None",
          "annotation": "str | None"
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_message_player",
      "arguments": {
        "player": {
          "default": "None",
          "annotation": null
        },
        "steam_id_64": {
          "default": "None",
          "annotation": null
        },
        "message": {
          "default": "",
          "annotation": "<class 'str'>"
        },
        "by": {
          "default": "",
          "annotation": "<class 'str'>"
        },
        "save_message": {
          "default": "False",
          "annotation": "<class 'bool'>"
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_perma_ban",
      "arguments": {
        "player": {
          "default": "None",
          "annotation": null
        },
        "steam_id_64": {
          "default": "None",
          "annotation": null
        },
        "reason": {
          "default": "",
          "annotation": null
        },
        "by": {
          "default": "",
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_punish",
      "arguments": {
        "player": {
          "default": null,
          "annotation": null
        },
        "reason": {
          "default": null,
          "annotation": null
        },
        "by": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_reconnect_gameserver",
      "arguments": {},
      "return_type": null,
      "doc_string": "Restart gunicorn workers which reconnects Rcon endpoint instances"
    },
    {
      "endpoint": "do_remove_admin",
      "arguments": {
        "steam_id_64": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_remove_all_vips",
      "arguments": {},
      "return_type": "typing.Literal['SUCCESS']",
      "doc_string": null
    },
    {
      "endpoint": "do_remove_map_from_rotation",
      "arguments": {
        "map_name": {
          "default": null,
          "annotation": null
        },
        "map_number": {
          "default": "None",
          "annotation": "int | None"
        }
      },
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_remove_map_from_whitelist",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_remove_maps_from_rotation",
      "arguments": {
        "maps": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "typing.Literal['SUCCESS']",
      "doc_string": null
    },
    {
      "endpoint": "do_remove_maps_from_whitelist",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_remove_perma_ban",
      "arguments": {
        "ban_log": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_remove_temp_ban",
      "arguments": {
        "ban_log": {
          "default": "None",
          "annotation": "str | None"
        },
        "steam_id_64": {
          "default": "None",
          "annotation": "str | None"
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": "Remove a temp ban by steam ID or game server ban log"
    },
    {
      "endpoint": "do_remove_vip",
      "arguments": {
        "steam_id_64": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": "Removes VIP status on the game server and removes their PlayerVIP record."
    },
    {
      "endpoint": "do_reset_map_whitelist",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_reset_votekick_threshold",
      "arguments": {},
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_save_setting",
      "arguments": {
        "name": {
          "default": null,
          "annotation": null
        },
        "value": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_service",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_set_map_whitelist",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_switch_player_now",
      "arguments": {
        "player": {
          "default": null,
          "annotation": null
        },
        "by": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_switch_player_on_death",
      "arguments": {
        "player": {
          "default": null,
          "annotation": null
        },
        "by": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_temp_ban",
      "arguments": {
        "player": {
          "default": "None",
          "annotation": null
        },
        "steam_id_64": {
          "default": "None",
          "annotation": null
        },
        "duration_hours": {
          "default": "2",
          "annotation": null
        },
        "reason": {
          "default": "",
          "annotation": null
        },
        "by": {
          "default": "",
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_unban",
      "arguments": {
        "steam_id_64": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": "Remove all temporary and permanent bans from the steam_id_64"
    },
    {
      "endpoint": "do_unban_profanities",
      "arguments": {
        "profanities": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "do_unwatch_player",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "do_watch_player",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "download_vips",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "flag_player",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_admin_groups",
      "arguments": {},
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_admin_ids",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[rcon.types.AdminType]",
      "doc_string": null
    },
    {
      "endpoint": "get_admin_pings_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_all_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_all_standard_message_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_audit_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_audit_logs",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_audit_logs_autocomplete",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_auto_broadcasts_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_auto_mod_level_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_auto_mod_no_leader_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_auto_mod_seeding_config",
      "arguments": {},
      "return_type": "<class 'django.http.response.JsonResponse'>",
      "doc_string": null
    },
    {
      "endpoint": "get_auto_mod_solo_tank_config",
      "arguments": {},
      "return_type": "<class 'django.http.response.JsonResponse'>",
      "doc_string": null
    },
    {
      "endpoint": "get_auto_settings",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_autobalance_enabled",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'bool'>",
      "doc_string": null
    },
    {
      "endpoint": "get_autobalance_threshold",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'int'>",
      "doc_string": null
    },
    {
      "endpoint": "get_ban",
      "arguments": {
        "steam_id_64": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[rcon.types.GameServerBanType]",
      "doc_string": "get all bans from steam_id_64\n@param steam_id_64: steam_id_64 of a user\n@return: a array of bans"
    },
    {
      "endpoint": "get_bans",
      "arguments": {},
      "return_type": "list[rcon.types.GameServerBanType]",
      "doc_string": null
    },
    {
      "endpoint": "get_broadcast_message",
      "arguments": {},
      "return_type": "str | bytes",
      "doc_string": null
    },
    {
      "endpoint": "get_camera_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_camera_notification_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_chat_commands_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_chat_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_connection_info",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_current_map_sequence",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_detailed_player_info",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        },
        "player": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'rcon.types.GetDetailedPlayer'>",
      "doc_string": null
    },
    {
      "endpoint": "get_detailed_players",
      "arguments": {},
      "return_type": "<class 'rcon.types.GetDetailedPlayers'>",
      "doc_string": null
    },
    {
      "endpoint": "get_expired_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_gamestate",
      "arguments": {},
      "return_type": "<class 'rcon.types.GameState'>",
      "doc_string": "Returns player counts, team scores, remaining match time and current/next map\n\nPlayers: Allied: 0 - Axis: 1\nScore: Allied: 2 - Axis: 2\nRemaining Time: 0:11:51\nMap: foy_warfare\nNext Map: stmariedumont_warfare"
    },
    {
      "endpoint": "get_historical_logs",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_idle_autokick_time",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'int'>",
      "doc_string": null
    },
    {
      "endpoint": "get_ingame_mods",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_kills_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_live_game_stats",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_log_line_webhook_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_logs",
      "arguments": {
        "args": {
          "default": null,
          "annotation": null
        },
        "kwargs": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "get_map",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "get_map_history",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_map_rotation",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_map_scoreboard",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_map_shuffle_enabled",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'bool'>",
      "doc_string": null
    },
    {
      "endpoint": "get_map_whitelist",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_maps",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_max_ping_autokick",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'int'>",
      "doc_string": null
    },
    {
      "endpoint": "get_name",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "get_name_kick_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_next_map",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": "Return the next map in the rotation as determined by the gameserver through the gamestate command"
    },
    {
      "endpoint": "get_online_console_admins",
      "arguments": {},
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_online_mods",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_own_user_permissions",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_perma_bans",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_player_comment",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_player_info",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        },
        "player": {
          "default": null,
          "annotation": null
        },
        "can_fail": {
          "default": "False",
          "annotation": null
        }
      },
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_player_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_playerids",
      "arguments": {
        "as_dict": {
          "default": "False",
          "annotation": null
        }
      },
      "return_type": "rcon.types.PlayerIdsType | list[tuple[str, str]]",
      "doc_string": null
    },
    {
      "endpoint": "get_players",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[rcon.types.EnrichedGetPlayersType]",
      "doc_string": null
    },
    {
      "endpoint": "get_players_fast",
      "arguments": {},
      "return_type": "list[rcon.types.GetPlayersType]",
      "doc_string": null
    },
    {
      "endpoint": "get_previous_map",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_profanities",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_queue_length",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'int'>",
      "doc_string": null
    },
    {
      "endpoint": "get_rcon_connection_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_rcon_server_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_real_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_recent_logs",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_round_time_remaining",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'datetime.timedelta'>",
      "doc_string": "Returns the amount of time left in the round as a timedelta"
    },
    {
      "endpoint": "get_scoreboard_maps",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_scorebot_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_server_name_change_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_server_settings",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_server_stats",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_services",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_slots",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "get_standard_broadcast_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_standard_punishments_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_standard_welcome_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_status",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'rcon.types.StatusType'>",
      "doc_string": null
    },
    {
      "endpoint": "get_steam_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_structured_logs",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        },
        "since_min_ago": {
          "default": null,
          "annotation": null
        },
        "filter_action": {
          "default": "None",
          "annotation": null
        },
        "filter_player": {
          "default": "None",
          "annotation": null
        }
      },
      "return_type": "<class 'rcon.types.ParsedLogsType'>",
      "doc_string": null
    },
    {
      "endpoint": "get_team_objective_scores",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "tuple[int, int]",
      "doc_string": "Returns the number of objectives held by the allied/axis team respectively"
    },
    {
      "endpoint": "get_team_switch_cooldown",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'int'>",
      "doc_string": null
    },
    {
      "endpoint": "get_team_view",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_temp_bans",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "get_tk_ban_on_connect_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_vac_game_bans_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_version",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_vip_ids",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[rcon.types.VipIdType]",
      "doc_string": null
    },
    {
      "endpoint": "get_vip_slots_num",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "get_vips_count",
      "arguments": {},
      "return_type": "<class 'int'>",
      "doc_string": null
    },
    {
      "endpoint": "get_votekick_autotoggle_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_votekick_enabled",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'bool'>",
      "doc_string": null
    },
    {
      "endpoint": "get_votekick_threshold",
      "arguments": {
        "self": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "get_votemap_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_votemap_status",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_watchlist_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "get_welcome_message",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "is_logged_in",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "live_scoreboard",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "login",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "logout",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "player",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "players_history",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "post_player_comment",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "public_info",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "reset_votemap_state",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "run_raw_command",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "server_list",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_admin_pings_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_audit_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_auto_broadcasts_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_auto_mod_level_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_auto_mod_no_leader_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_auto_mod_seeding_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_auto_mod_solo_tank_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_auto_settings",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_autobalance_enabled",
      "arguments": {
        "bool_": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_autobalance_threshold",
      "arguments": {
        "max_diff": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_broadcast",
      "arguments": {
        "msg": {
          "default": null,
          "annotation": null
        },
        "save": {
          "default": "True",
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_camera_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_camera_notification_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_chat_commands_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_chat_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_expired_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_idle_autokick_time",
      "arguments": {
        "minutes": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_kills_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_log_line_webhook_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_map",
      "arguments": {
        "map_name": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "None",
      "doc_string": null
    },
    {
      "endpoint": "set_map_shuffle_enabled",
      "arguments": {
        "enabled": {
          "default": null,
          "annotation": "<class 'bool'>"
        }
      },
      "return_type": "None",
      "doc_string": null
    },
    {
      "endpoint": "set_maprotation",
      "arguments": {
        "rotation": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "set_max_ping_autokick",
      "arguments": {
        "max_ms": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_name",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_name_kick_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_profanities",
      "arguments": {
        "profanities": {
          "default": null,
          "annotation": "list[str]"
        }
      },
      "return_type": "list[str]",
      "doc_string": null
    },
    {
      "endpoint": "set_queue_length",
      "arguments": {
        "num": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_rcon_connection_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_rcon_server_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_real_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_scorebot_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_server_name_change_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_standard_broadcast_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_standard_punishments_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_standard_welcome_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_steam_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_team_switch_cooldown",
      "arguments": {
        "minutes": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_tk_ban_on_connect_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_vac_game_bans_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_vip_slots_num",
      "arguments": {
        "num": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_votekick_autotoggle_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_votekick_enabled",
      "arguments": {
        "bool_": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "<class 'str'>",
      "doc_string": null
    },
    {
      "endpoint": "set_votekick_threshold",
      "arguments": {
        "threshold_pairs": {
          "default": null,
          "annotation": null
        }
      },
      "return_type": "None",
      "doc_string": null
    },
    {
      "endpoint": "set_votemap_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_watchlist_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "set_welcome_message",
      "arguments": {
        "msg": {
          "default": null,
          "annotation": null
        },
        "save": {
          "default": "True",
          "annotation": null
        }
      },
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "unban",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "unblacklist_player",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "unflag_player",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "upload_vips",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_admin_pings_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_audit_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_auto_broadcasts_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_auto_mod_level_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_auto_mod_no_leader_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_auto_mod_seeding_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_auto_mod_solo_tank_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_camera_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_camera_notification_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_chat_commands_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_chat_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_expired_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_kills_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_log_line_webhook_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_name_kick_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_rcon_connection_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_rcon_server_settings_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_real_vip_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_scorebot_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_server_name_change_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_standard_broadcast_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_standard_punishments_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_standard_welcome_messages",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_steam_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_tk_ban_on_connect_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_vac_game_bans_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_votekick_autotoggle_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_votemap_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    },
    {
      "endpoint": "validate_watchlist_discord_webhooks_config",
      "arguments": {},
      "return_type": null,
      "doc_string": null
    }
  ],
  "command": "get_api_documentation",
  "arguments": null,
  "failed": false,
  "error": null,
  "forwards_results": null
}
```