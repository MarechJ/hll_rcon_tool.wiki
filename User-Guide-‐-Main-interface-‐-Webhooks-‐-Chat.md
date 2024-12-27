🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#user-guide) / [Main interface](https://github.com/MarechJ/hll_rcon_tool/wiki/Home#main-interface) / Webhooks / [Chat](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Webhooks-%E2%80%90-Chat)
***

A list of Discord webhook URLs and user/role IDs to send in game chat to.

> [!NOTE]
> If you dont know how to create a Dicord webhook, you can have a look at [this video](https://github.com/MarechJ/hll_rcon_tool/wiki/Additional-Setup-%E2%80%90-Discord-Integration#create-a-webhook).

Unfortunately, as of v15.2 of the game, this feature is only available to PC (Steam / GamePass) users, as it requires keyboard inputs.

You can set as many URLs as you want, but these are updated sequentially not concurrently, so setting more than one will delay the updates of each one. Therefore, you should probably not set more than a few.

### Example
```json
{
  "hooks": [
    {
      "url": "https://discord.com/api/webhooks/..."
    }
  ],
  "allow_mentions": false
}
```