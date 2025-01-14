🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Webhooks / [Admin Ping](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Admin-Ping)
***

![image](https://github.com/user-attachments/assets/e477291c-aeea-4ec6-9e90-a2ad935b37d3)

A list of Discord webhook URLs and user/role IDs to mention when one of `trigger_words` is used in game chat.

> [!NOTE]
> If you don't know how to create a Discord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#create-a-webhook).

Unfortunately, as of v15.2 of the game, this feature is only available to PC (Steam / GamePass / Epic Games) users,  
as it requires keyboard inputs in game's chat.

You can set as many webhook URLs as you want, but these are updated sequentially, not concurrently.  
So setting more than one will delay the updates of each one.  
Therefore, you should probably not set more than a few.

The syntax to enter users/roles IDs is a bit tricky.  
Have a look at [this](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#how-to-enter-userrole-ids-in-the-code-settings) to get an example.

### Example (CODE view)
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/...",
      "user_mentions": [
        "<@1234...>"
      ],
      "role_mentions": [
        "<@&1234...>"
      ]
    }
  ],
  "trigger_words": [
    "!admin",
    "!modo",
    "aimbot",
    "cheat",
    "glitch",
    "hack",
    "wallhack"
  ]
}
```

If you only want to get the messages in Discord without mentioning anyone, you can use empty lists as a parameter :  
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/...",
      "user_mentions": [],
      "role_mentions": []
    }
  ],
  "trigger_words": [
    "!admin",
    "!modo"
  ]
}
```