🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Webhooks / [Log Line](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Log-Line)
***

You can send any type of log(s) into one or several Discord channel(s)

> [!NOTE]
> If you dont know how to create a Dicord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#create-a-webhook).

### Examples

#### Send all `TEAM KILL` to a single channel

```json
{
  "webhooks": [
    {
      "log_types": [
        "TEAM KILL"
      ],
      "webhook": {
        "url": "https://discord.com/api/webhooks/...",
        "user_mentions": [],
        "role_mentions": []
      }
    }
  ]
}
```

#### Send differents logs to a single channel

```json
{
  "webhooks": [
    {
      "log_types": [
        "MATCH ENDED",
        "ADMIN PERMA BANNED",
        "ADMIN BANNED",
        "TK AUTO KICKED"
      ],
      "webhook": {
        "url": "https://discord.com/api/webhooks/...",
        "user_mentions": [],
        "role_mentions": []
      }
    }
  ]
}
```

#### Send some logs to a channel, some others to another channel

```json
{
  "webhooks": [
    {
      "log_types": [
        "ADMIN",
        "ADMIN ANTI-CHEAT",
        "ADMIN BANNED",
        "ADMIN KICKED",
        "ADMIN MISC",
        "ADMIN MISC",
        "TK AUTO",
        "TK AUTO BANNED",
        "TK AUTO KICKED",
        "VOTE STARTED",
        "VOTE PASSED"
      ],
      "webhook": {
        "url": "https://discord.com/api/webhooks/...",
        "user_mentions": [],
        "role_mentions": []
      }
    },
    {
      "log_types": [
        "ADMIN PERMA BANNED"
      ],
      "webhook": {
        "url": "https://discord.com/api/webhooks/...",
        "user_mentions": [],
        "role_mentions": []
      }    
    }
  ]
}
```